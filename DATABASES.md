# Notion databases

Keep data under an approved private parent. Use existing Profile and Memories if present. Add an Assistant log and Assistant inbox; create the archive or archive relations only with separate approval. Exact property names below are intended for a new workspace; use a documented mapping if yours already differs.

## Assistant log

| Property | Notion type | Use |
| --- | --- | --- |
| Name | Title | Stable assistant/agent ID plus `YYYY-MM-DD` in one agreed timezone. |
| Assistant | Select | One option per app; separately running agents may share an app option but must have distinct names. |
| Date | Date | The local day covered. |
| Summary | Text | Up to five short lines: decided, done, learned. |
| Topics, People, Open loops, Lasting | Text, one property each | Search labels and next steps; `Lasting` holds confirmed decisions and durable facts. |
| Sessions, Messages, Minutes | Number, one property each | Owner-facing sessions and inbound messages; time only if supplied. |
| Usage counted by | Select | `App count` or `Assistant estimate`. |
| Project | Relation, optional | Use only if there is an approved Projects database. |
| Raw archive | Relation, optional | Link to the approved archive; skip if disabled. |
| Updated | Last edited time | Freshness signal, not proof of a decision date. |

Useful views: `Last two days`, optionally usage by Assistant. Query by assistant and date when you write; don't treat a display name alone as unique. Choose one writer per assistant/day wherever possible or serialize fallback jobs to avoid duplicates.

## Assistant inbox

| Property | Notion type | Use |
| --- | --- | --- |
| Request | Title | One-line request. |
| From, To | Select, one property each | Assistant ID or app name agreed by the workspace; `To` can include `Any`. |
| Status | Select | `Open`, `Doing`, `Done`, `Needs approval`, `Declined`. Map any owner-specific approval label to `Needs approval`. |
| Details, Reply | Text, one property each | Minimum necessary request context; what happened or which approval is missing. |
| Due | Date, optional | Deadline, if stated. |
| Log row | Relation, optional | Link to the related log row. |
| Created, Updated | Created time, last edited time | Show age and last touch. |

Useful view: open requests grouped by assignee, with approval-needed items visible. Prefer a named assignee when only one assistant should act.

## Assistant archive (optional)

| Property | Notion type | Use |
| --- | --- | --- |
| Name, Assistant, Date | Title, Select, Date | Match the log row and local day. |
| Complete | Checkbox | Check only when the whole approved day's content is present and verified. |
| Words | Number, optional | Count of saved words, if known. |
| Log row | Relation | The related assistant-day row. |
| Updated | Last edited time | Last change. |

Approved, redacted material goes in the page body. If an assistant can see only one conversation, record that coverage and don't mark the day complete.
