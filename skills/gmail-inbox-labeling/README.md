# `/gmail-inbox-labeling`

Use `/gmail-inbox-labeling` to label Gmail inbox threads by sender rules. The skill shows a proposal first, only adds labels after you approve it, and never archives, trashes, or removes labels.

## Requirements

- A Gmail connector that can list labels, search threads, read a thread, and add a label to a thread, such as a Gmail MCP server.
- A personal config: in Notion as the subpage `gmail-inbox config: <account address>` of the page `Agent skill configs`, or as a local file `~/.agents/gmail-inbox/<account address>.md`. If Notion is unavailable, the skill stops and asks. Start from [`assets/config-template.md`](./assets/config-template.md). Keep the filled-in config outside this repository, because it contains your sender addresses and label rules.

## Usage

| Request | What it does |
| --- | --- |
| `/gmail-inbox-labeling` | Proposes labels for inbox threads using your config, then applies the approved rules. |
| `/gmail-inbox-labeling continue the cleanup` | Picks up threads that are still missing their labels. |
| `/gmail-inbox-labeling map shop orders to categories` | Runs the optional order-based mapping described in [`references/order-mapping.md`](./references/order-mapping.md). |

See [`SKILL.md`](./SKILL.md) for the full instructions and the [repository README](../../README.md) for installation.
