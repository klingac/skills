# `/gmail-inbox-archiving`

Use `/gmail-inbox-archiving` to archive or trash Gmail inbox threads by sender rules. The skill shows a proposal first and acts only on the rules you approve. Before a rule runs, it checks that every matching thread already has its label. Threads on your keep list stay in the inbox.

Archiving only removes the `INBOX` label. Trash is used only for the exact senders you approve, and Gmail keeps trashed mail for 30 days.

## Requirements

- A Gmail connector that can list labels, search threads, remove a label from a thread, and trash a thread, such as a Gmail MCP server.
- The same personal config as [`/gmail-inbox-labeling`](../gmail-inbox-labeling/README.md), stored in Notion or in `~/.agents/gmail-inbox/<account address>.md`. If Notion is unavailable, the skill stops and asks. Start from the [config template](../gmail-inbox-labeling/assets/config-template.md). Keep the filled-in config outside this repository, because it contains your sender addresses and rules.
- Run `/gmail-inbox-labeling` first, so the label check passes.

## Usage

| Request | What it does |
| --- | --- |
| `/gmail-inbox-archiving` | Proposes archive and trash rules from your config, then applies the approved ones. |
| `/gmail-inbox-archiving continue the cleanup` | Continues an inbox cleanup after labeling. |
| `/gmail-inbox-archiving keep mail from <sender>` | Keeps that sender's mail in the inbox during this run. |

See [`SKILL.md`](./SKILL.md) for the full instructions and the [repository README](../../README.md) for installation.
