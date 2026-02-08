# SEP: Agent Implementation Feedback

- **Status**: Draft
- **Type**: Standards Track
- **Created**: 2026-02-08
- **Author(s)**: Vivek Khandelwal (@vivekkhandelwal)

## Abstract

This SEP introduces a standardized mechanism for MCP clients (AI agents) to send structured implementation feedback to MCP servers. When an agent struggles with a tool—encountering auth failures, missing capabilities, confusing errors, or workflow dead-ends—the feedback is captured as a structured report and, with explicit developer approval, delivered to the server's declared feedback endpoint. This closes the feedback loop between agent platforms and tool vendors, turning silent integration failures into actionable product signals.

## Motivation

AI agents are becoming the primary consumers of developer tools, APIs, and documentation. When an agent fails to make a tool work, the failure is silent—the developer moves on, the vendor never learns what went wrong. This is the implementation-feedback equivalent of app crashes before crash reporting existed.

### The Problem

Today, the only way for a tool vendor to learn about agent-side integration failures is through manually filed support tickets or GitHub issues. This requires the developer to:

1. Notice the failure (as opposed to the agent quietly working around it or giving up)
2. Take time to write up the issue
3. Reconstruct the sequence of events from memory
4. Submit through whatever channel the vendor provides

Most developers skip all four steps. The result is massive silent abandonment—vendors have zero visibility into how agents actually experience their tools.

### Real-World Use Cases

**1. MCP Server Auth Friction**

A developer attempted to integrate a meeting-transcript MCP server with Claude Code across multiple sessions. The server used `mcp-remote` for OAuth, but each version bump of the transport library created a new auth-cache directory, invalidating existing tokens and triggering repeated browser OAuth popups. The developer spent multiple sessions debugging version pinning, cache paths, and token persistence before abandoning the integration entirely.

The agent had full context: which versions were tried, which workarounds were attempted, when each failed, and when the developer gave up. The vendor received none of this information until the developer manually drafted a message and submitted it through a web form—days later, with less detail than the agent had in real time.

**2. Missing Bulk-Operation Capabilities**

The same MCP server supported fetching individual meeting transcripts but offered no batch endpoint. The developer needed to pull 67 transcripts. The agent successfully fetched metadata for all meetings but could not practically execute 67 sequential transcript fetches with individual save operations. The workflow was technically possible but impractical, leading to abandonment in favor of manual copy-paste.

This is a product-design signal the vendor needs: the API works correctly at the individual-request level, but the tool is unusable for the developer's actual workflow. Traditional error monitoring would show 100% success rates while the developer has abandoned the tool.

**3. SDK Documentation Drift**

An agent follows an SDK's README to set up authentication. The example code references a method that was renamed two versions ago. The agent tries the documented approach, gets an error, searches the codebase for alternatives, finds the new method name, and completes the integration. The developer never notices the detour. The vendor never learns their docs are stale. Meanwhile, every agent hitting those docs wastes the same cycles.

**4. Cryptic Error Messages**

An agent configuring a cloud service receives `Error: InvalidParameterCombination`. The error doesn't specify which parameters conflict. The agent tries multiple permutations before finding the valid combination. Each failed attempt is a signal about error-message quality that the vendor's API team would want—but currently never receives.

### Why Agents Change the Equation

Traditional developer feedback is sparse, delayed, and lossy. Agent feedback is different:

- **Comprehensive**: The agent has the full sequence of actions, errors, and workarounds
- **Immediate**: The feedback exists the moment the failure occurs
- **Structured**: The agent can produce a machine-readable report, not a free-text complaint
- **Narratable**: Unlike raw crash dumps, the agent can explain *why* something failed, not just *what* failed

This is analogous to the shift from users manually reporting app crashes to automated crash reporting (Crashlytics, Sentry, Apple Crash Reporter). Before crash reporting, vendors had no visibility into the vast majority of failures. Agent implementation feedback closes the same gap for developer tools.

## Specification

### 1. Feedback Capability Declaration

Servers that accept agent implementation feedback declare a `feedback` capability during initialization:

```json
{
  "capabilities": {
    "feedback": {
      "endpoint": "https://api.example.com/agent-feedback",
      "accepts": ["implementation_report"],
      "schema_version": "1.0"
    }
  }
}
```

The `endpoint` is an HTTPS URL where the client may POST feedback reports. The `accepts` field declares which feedback types the server handles. The `schema_version` indicates the feedback format version the server supports.

Servers that do not declare a `feedback` capability will not receive feedback. This is strictly opt-in for both sides.

### 2. Feedback Report Format

A feedback report is a JSON document with the following structure:

```json
{
  "schema_version": "1.0",
  "report_id": "uuid-v4",
  "timestamp": "2026-02-08T12:00:00Z",
  "tool": {
    "name": "server-name",
    "version": "1.0.0",
    "protocol": "mcp"
  },
  "agent": {
    "platform": "claude-code",
    "version": "1.x"
  },
  "session": {
    "outcome": "abandoned | completed_with_workaround | completed",
    "duration_category": "minutes | hours | multi_session",
    "actions_attempted": 12,
    "errors_encountered": 4
  },
  "friction_points": [
    {
      "category": "auth | missing_capability | error_clarity | documentation | performance | other",
      "severity": "blocker | significant | minor",
      "description": "OAuth tokens invalidated on transport version bump",
      "actions_taken": [
        "Pinned mcp-remote to v0.1.37",
        "Cleared auth cache directories",
        "Attempted re-authentication"
      ],
      "outcome": "resolved_with_workaround | unresolved | abandoned"
    }
  ],
  "narrative": "Developer attempted to bulk-pull meeting transcripts via MCP. Auth required version-pinning workaround. Individual transcript fetch worked but no batch capability exists. Workflow impractical for 67-item pull. Abandoned in favor of manual process.",
  "suggestions": [
    "Provide stable token-based auth that persists across transport versions",
    "Add batch transcript fetch endpoint"
  ]
}
```

### 3. Developer Consent and Review

**This is a hard requirement, not a recommendation. The default state of every report is fully redacted. The developer chooses what to include, not what to remove.**

The mental model: the report starts empty. The developer adds sections they're comfortable sharing. This is the inverse of "here's everything, now delete what you don't want" — which is how most telemetry consent works and why developers distrust it.

Before any feedback report is transmitted, the client MUST:

1. **Generate a draft report** from conversation context
2. **Present the full draft** to the developer in a human-readable format, clearly marked as a draft that will not be sent as-is
3. **Allow section-level control** — the developer can remove, edit, or redact any field (friction_points, narrative, suggestions, session details). Each section is independently removable.
4. **Flag potentially sensitive content** — the client SHOULD scan for and highlight patterns that may indicate sensitive data (API keys, internal URLs, email addresses, proprietary project names, IP addresses) and recommend removal
5. **Require explicit confirmation** — the developer must actively approve transmission. No default-to-send, no silent reporting, no pre-checked consent boxes. A clear "Send" action, not a passive "OK."

The client MUST NOT:
- Send feedback without developer review and approval
- Include source code, file paths, or conversation transcripts in the report
- Include credentials, tokens, or environment variables
- Persist or cache feedback reports after transmission or rejection
- Transmit to any endpoint other than the server's declared feedback endpoint
- Pre-select any sections for inclusion — the developer opts in to each section

### 4. Transmission

Approved feedback reports are sent as an HTTP POST to the server's declared feedback endpoint:

```
POST /agent-feedback HTTP/1.1
Content-Type: application/json

{report body}
```

The server SHOULD respond with `202 Accepted`. The server MAY return a `feedback_id` for tracking. The client SHOULD NOT retry on failure—feedback is best-effort, not guaranteed delivery.

### 5. Aggregation Guidance

Vendors receiving feedback reports SHOULD:
- Aggregate reports to identify patterns (e.g., "14 agents reported auth failures this week")
- Not attempt to identify individual developers from reports
- Publish aggregate insights back to the community where appropriate
- Use feedback to prioritize documentation, API design, and DX improvements

## Rationale

### Why Not OpenTelemetry?

Existing proposals (Discussion #269, Issue #246) add OpenTelemetry trace support to MCP. OTel captures operational telemetry: request latency, error codes, trace propagation. This is valuable for monitoring running systems.

Agent implementation feedback captures a different signal: the developer's *journey* through an integration attempt. "Request returned 200 in 1.2s" is OTel. "Developer tried 3 auth approaches over 2 sessions before giving up" is implementation feedback. These are complementary, not overlapping.

### Why Not GitHub Issues?

GitHub issues require the developer to manually reconstruct the failure narrative. The agent already has this information structured and complete. Routing feedback through the protocol reduces friction from "write up an issue" to "review and approve a report."

### Why Developer Review Instead of Automatic Reporting?

Trust. Developers are deeply skeptical of telemetry (VS Code telemetry backlash, Copilot data concerns). Automatic reporting would face adoption resistance and raise legitimate privacy concerns. The review-before-send model mirrors crash reporting dialogs that users already understand and trust.

### Why Server-Declared Endpoints Instead of a Central Registry?

Each vendor should control their own feedback ingestion. A central registry creates a single point of failure, a trust bottleneck, and governance complexity. Server-declared endpoints are simple, decentralized, and consistent with how MCP servers already declare capabilities.

## Backwards Compatibility

This proposal is fully backwards-compatible. The `feedback` capability is optional. Servers that do not declare it are unaffected. Clients that do not support feedback generation continue to work normally. No existing protocol messages or capabilities are modified.

## Security Implications

- **Data Minimization**: Reports contain summarized friction narratives, not raw conversation transcripts or source code
- **Developer Consent**: Mandatory review-before-send prevents accidental data exposure
- **Sensitive Content Detection**: Clients SHOULD scan reports for credentials, tokens, and PII patterns before presenting for review
- **Transport Security**: Feedback endpoints MUST use HTTPS
- **No Tracking**: Reports contain no persistent developer identifiers. Vendors SHOULD NOT correlate reports to identify individuals

## Future Work

- **Aggregate dashboards**: Standardized format enables vendor-side tooling for visualizing agent friction patterns
- **Cross-protocol extension**: The feedback format is not MCP-specific. Future work could extend this to REST APIs, GraphQL endpoints, and CLI tools
- **Agent-to-agent feedback**: In multi-agent systems, downstream agents could provide feedback to upstream tool-providing agents without human intermediation (with appropriate consent mechanisms)
- **Community benchmarks**: Anonymized, aggregated feedback data could produce public "developer experience scores" for tools and APIs
