# n8n Audit Events Dashboard

Who did what on the instance, from n8n's audit events in Loki: identity and access, per-user attribution, workflow lifecycle, credential, API key and MFA changes, execution-data reveals, MCP calls, role mapping and a raw event tail.

## Screenshots

Synthetic audit events from fictional users, shipped to Loki as JSON lines. The top of the dashboard: summary, severity and activity over time.

![n8n Audit Events](n8n-audit-events-screenshot.png)

Identity and access, and audit activity per user:

![Identity and access](n8n-audit-events-identity-screenshot.png)

Workflow lifecycle, credential, API key and MFA changes, variables and packages, and execution-data reveals:

![Workflow, credential and execution-data audit](n8n-audit-events-workflows-screenshot.png)

MCP tool calls, role mapping and authorisation rejections, and the raw audit stream:

![MCP, role mapping and raw stream](n8n-audit-events-mcp-screenshot.png)

## Prerequisites

This dashboard reads logs, not metrics. It needs:

- an n8n licence with **Log Streaming**
- a log-streaming destination of type **syslog**, pointed at a receiver that ships each JSON event to Loki as one log line
- the log stream selected by the **Stream selector** variable (default `source="n8n-log-streaming"`)

Every panel parses the line with `| json`, so the fields are n8n's own event schema (`eventName`, `payload_userId`, `payload__email`, `payload_workflowName` and so on). The **Severity & facility** panels group on `severity` and `facility` labels on the log stream, so the receiver has to set them (from the syslog PRI field); without them those two panels are empty and the rest still works. With `anonymizeAuditMessages` on, the actor shows as `*`; the dashboard then falls back to the user ID.

## Import into Grafana

1. **Dashboards → Import**
2. **Upload dashboard JSON file** → [`n8n-audit-events.json`](n8n-audit-events.json)
3. **Import**, then pick your Loki datasource in the **Loki** picker at the top of the dashboard

## How to read it

Open **Audit summary** for the volume and the failed logins and email sends in the range. **Identity & access** and **Audit activity by user** attribute events to people. **Workflow audit** shows who changed which workflow. **Credentials, API keys, MFA** is the security-sensitive subset. **Execution data access** lists who revealed redacted execution data, and **MCP & role mapping** shows MCP tool calls and authorisation rejections. The last row is the raw event tail.

## Panels

| Panel | Shows |
|-------|-------|
| **Audit summary** | |
| Total audit events | All n8n.audit.* events received in the selected time range. |
| Distinct event types | Unique `eventName` values seen, for example `n8n.audit.workflow.created`. |
| Distinct users | Unique userIds appearing in any n8n.audit.* event. |
| Failed login + email events | Auth and email-send failures. |
| **Severity & facility** | |
| Events by severity | All log-streaming events split by the `severity` label on the stream. Empty without that label. |
| Counts by severity & facility | Cross-tab of the `severity` and `facility` labels. Empty without them. |
| **Activity over time** | |
| Audit events by name | Every audit event, broken down by full eventName. |
| **Identity & access** | |
| Auth & user lifecycle | login.* / signedup / updated / invited / invitation.accepted / reinvited / deleted / reset.requested / reset. |
| Most active users (audit events) | Top 10 users by n8n.audit.user.* event count in the selected range. |
| **Audit activity by user** | |
| Top users by audit activity | Top 20 (user, event-name) pairs across all n8n.audit.* events. |
| Top users by credential / API / MFA action | Same cross-tab restricted to credentials, API keys, and MFA events. |
| **Workflow audit** | |
| Workflow lifecycle | created / updated / deleted / activated / deactivated / archived / executed. |
| Most-touched workflows | Workflows with the most audit activity, attributed to the user who triggered each event; (trigger) = run started by a trigger, no user. |
| **Credentials, API keys, MFA** | |
| Credential, API key & MFA events | credentials.created / shared / updated / deleted, api.created / deleted, mfa.enabled / disabled. |
| Variables & community packages | variable.created / updated / deleted, package.installed / updated / deleted. |
| **Execution data access** | |
| Execution data reveals | When users reveal redacted execution data in the editor (n8n.audit.execution.data.revealed / reveal_failure). |
| Recent execution-data reveals | Who revealed (or failed to reveal) which execution payload in the selected range. |
| **MCP & role mapping** | |
| MCP events | mcp.tool.called / mcp.oauth.completed and other n8n.audit.mcp.* events. |
| MCP tool calls by user & client | Top 20 (user, tool, client ID, client name, status) for n8n.audit.mcp.tool.called. Clients are told apart by client ID, because the client name is not unique or verified. The client ID is only present for OAuth callers. |
| Role mapping & authorization rejections | role-mapping.* (roles-resolved, rule.created/updated) and credentials.authorize.rejected. |
| **Raw audit stream** | |
| Recent audit events | Live tail of all n8n.audit.* events. |

## Variables

- **Loki**: the Loki datasource. Grafana preselects the first Loki datasource it finds; with several, pick the one that holds your log-streaming stream, or every panel shows **No data**.
- **Environment** and **Cluster**: optional labels on the log stream. Leave both on **All** if your streams do not carry them.
- **Stream selector**: the label matchers of the log-streaming stream, without braces. Change it if your receiver uses other labels.

## Easy things to get wrong

- **The actor can be an email, a user ID or `(no user)`.** `(trigger)` in the workflow table means the run was started by a trigger.
- **Execution-data reveals are only emitted for workflows with an execution-data redaction policy.**
- **Counts are of events Loki received.** A gap in the log-streaming destination shows up as a gap here, not as zero activity.
