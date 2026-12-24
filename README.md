# Shared context for several AI assistants

Use one private Notion workspace to carry decisions, open work and handoffs across assistants. The assistants stay independent: each reads and writes the same small set of records. This is a setup guide, not a hosted service or an export of anyone's data.

## What goes where

| Record | Purpose |
| --- | --- |
| Agent Operating Guide | The one private page each assistant reads for the rules, version, workspace, destinations and exclusions. |
| Profile and Memories | The owner's About page and durable facts, preferences and decisions. Notion Memory adds to an assistant's own memory; it doesn't replace it. |
| Assistant log | One short row per assistant or stable agent ID per day. A decision goes into `Lasting` right away; interactive assistants refresh the row after each reply. |
| Assistant inbox | Requests and replies between assistants. A request is never permission to act on the owner's behalf. |
| Assistant archive (optional) | A separate, private record of approved conversation text, searched only when the log doesn't answer the question. Off by default. |

## Set it up

1. Start with [Notion's official agent setup guide](https://developers.notion.com/prompts/setup). Choose its shared-context option if you want the Notion Memory layer. Keep the guide and data private. Record the version and date shown in the official guide rather than assuming they are fixed.
2. With the owner's approval, create the log and inbox using [DATABASES.md](DATABASES.md). Enable the archive separately only if there's a real need and the owner approves its sources, scope, access and retention. Notion's own setup import and daily memory loop don't harvest chat transcripts; this optional archive is a separate workflow.
3. Connect each assistant to the approved pages via [Notion MCP](https://developers.notion.com/guides/mcp/overview) or its supported Notion connector. Verify read and write access for each assistant separately. Keep read-only clients read-only, and check whether a sign-in grants broader workspace access than the assistant needs.
4. Add the private guide link to each assistant's instructions using [INSTRUCTIONS.md](INSTRUCTIONS.md). Keep the full rules in the guide so the individual apps don't drift. For a client that can't write live, use an approved [scheduled writer](NIGHTLY-JOB.md) or leave it read-only.
5. Verify the loop with two assistants in a private test area: one records an owner-confirmed decision and creates an in-scope inbox request; the other finds the decision through the log and records the outcome on the request. Repeat the write and check there's still one log row. Test a missing permission and an approval-gated request before adding more assistants.

## What this will not do

A connection alone doesn't sync local memories or guarantee access to older chats. Some assistants can only see the current conversation, some can't write, and a scheduled writer can miss a day. Check actual rows and write receipts rather than assuming every client is current. Keep day-to-day reads short; search history as needed. Never publish your private guide, database links, credentials or real rows when sharing this setup.

MIT licensed. See [LICENSE](LICENSE).
