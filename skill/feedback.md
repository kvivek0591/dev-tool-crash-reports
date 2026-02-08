# /feedback — Agent Implementation Feedback

Generate a structured feedback report about your experience with a developer tool, API, or MCP server in this session. The report captures what was tried, what went wrong, and what would improve the tool.

**Privacy by default: The report is fully redacted until you choose to include details.** You review every section and decide what to share. Nothing is sent without your explicit approval.

## Instructions

When the developer invokes `/feedback`, follow these steps:

### Step 1: Identify Tool Interactions

Scan the current conversation for interactions with external tools, APIs, MCP servers, SDKs, or CLIs. For each tool identified, note:
- Tool name and version (if known)
- Protocol type (MCP, REST, GraphQL, CLI, SDK)
- What the developer was trying to accomplish

If multiple tools were used, ask which one the developer wants to report on.

### Step 2: Analyze the Implementation Journey

Review the conversation to identify:
- **Actions attempted**: What approaches were tried, in what order
- **Errors encountered**: Specific failures, error messages, unexpected behaviors
- **Workarounds**: Any alternative approaches that were tried
- **Outcome**: Whether the task was completed, completed with workarounds, or abandoned
- **Friction points**: Categorize each issue (auth, missing capability, error clarity, documentation, performance, rate limiting, configuration, breaking change)

### Step 3: Generate the Draft Report

Produce a structured feedback report with these sections:

1. **Tool** — name, version, protocol
2. **Session Summary** — outcome, rough duration category (minutes/hours/multi-session), action count, error count
3. **Friction Points** — each categorized with severity (blocker/significant/minor), description, actions taken, and outcome
4. **Narrative** — a 2-4 sentence summary of the implementation experience
5. **Suggestions** — actionable improvements for the vendor

### Step 4: Present for Developer Review

**This is the critical step.** Present the report to the developer and explicitly state:

> **Review your feedback report below.** Everything is visible to you before anything is shared. You can:
> - **Remove** any section or friction point you don't want to share
> - **Edit** any description or narrative text
> - **Redact** specific details (project names, internal URLs, team names, etc.)
>
> **Nothing is sent until you approve the final version.**

Display the full report in a readable format. After each section, remind the developer they can remove or edit it.

**Sensitive content scanning:** Before presenting the report, scan for and flag:
- API keys, tokens, or credentials
- Internal URLs or IP addresses
- Email addresses or personal names (beyond the vendor's team)
- File paths that reveal project structure
- Proprietary project or product names

If any are found, highlight them with a warning and suggest redaction.

### Step 5: Developer Decision

After the developer has reviewed, ask:

> **How would you like to proceed?**
> 1. **Send** — Submit the report to the vendor's feedback endpoint (if declared)
> 2. **Copy** — Copy the report to clipboard so you can send it manually (email, GitHub issue, support form)
> 3. **Save** — Save the report as a local file for your records
> 4. **Discard** — Delete the report entirely

If the tool has a declared feedback endpoint, use option 1. Otherwise, default to option 2 (copy) with the report formatted for pasting into a GitHub issue or support form.

## Report Format

Use this JSON structure for the report:

```json
{
  "schema_version": "1.0",
  "report_id": "<generated-uuid>",
  "timestamp": "<ISO-8601>",
  "tool": {
    "name": "<tool-name>",
    "version": "<version>",
    "protocol": "mcp | rest | graphql | grpc | cli | sdk | other"
  },
  "agent": {
    "platform": "<agent-platform>",
    "version": "<agent-version>"
  },
  "session": {
    "outcome": "abandoned | completed_with_workaround | completed",
    "duration_category": "minutes | hours | multi_session",
    "actions_attempted": 0,
    "errors_encountered": 0
  },
  "friction_points": [
    {
      "category": "auth | missing_capability | error_clarity | documentation | performance | rate_limiting | configuration | breaking_change | other",
      "severity": "blocker | significant | minor",
      "description": "<what happened>",
      "actions_taken": ["<what was tried>"],
      "outcome": "resolved | resolved_with_workaround | unresolved | abandoned"
    }
  ],
  "narrative": "<2-4 sentence summary>",
  "suggestions": ["<actionable improvement>"]
}
```

## Key Principles

1. **Developer controls everything.** The report is a draft. The developer decides what stays, what goes, and whether it's sent at all.
2. **No sensitive data by default.** Never include source code, file paths, credentials, conversation transcripts, or environment variables in the report.
3. **Structured, not raw.** The report is an AI-summarized narrative, not a log dump. This makes it useful for vendors and safe for developers.
4. **Best-effort delivery.** If sending fails, don't retry. Offer to copy or save instead.
5. **Vendor opt-in.** Only send to endpoints the vendor has explicitly declared. No unsolicited feedback to arbitrary URLs.
