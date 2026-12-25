# `/order-emails-to-todoist`

Use `/order-emails-to-todoist` to find new online orders in recent Gmail and create one Todoist "waiting for" task per order, with the expected delivery date as the due date. The skill works with any e-shop. It recognizes orders from the mail content, in any language, so no shop list is needed.

The skill only reads mail and never changes it. It shows the proposed tasks first, skips orders that already have a task, and copies the style of your existing waiting tasks. Links that contain edit, payment, or login keys never go into tasks.

## Requirements

- A Gmail connector that can search and read threads, such as a Gmail MCP server.
- A Todoist connector that can find and add tasks, sections, and labels, such as a Todoist MCP server.
- Optional: a personal config with your Todoist target, ignored senders, and per-shop overrides: in Notion as the subpage `order-tracking config: <account address>` of the page `Agent skill configs`, or as a local file `~/.agents/order-tracking/<account address>.md`. If Notion is unavailable, the skill stops and asks. Start from [`assets/config-template.md`](./assets/config-template.md). The skill works without it and offers to save your choices at the end. Keep the filled-in config outside this repository, because it contains your account and preferences.

## Usage

| Request | What it does |
| --- | --- |
| `/order-emails-to-todoist` | Checks the last 3 days of mail and proposes one task per new order. |
| `/order-emails-to-todoist last 7 days` | Uses a longer lookback window. |
| `/order-emails-to-todoist refresh my orders` | Proposes due-date updates or completions for orders that are already tracked. |

Delivery dates come from the mail when stated, otherwise they are estimated as described in [`references/eta-extraction.md`](./references/eta-extraction.md). Estimated dates are marked in the task description.

See [`SKILL.md`](./SKILL.md) for the full instructions and the [repository README](../../README.md) for installation.
