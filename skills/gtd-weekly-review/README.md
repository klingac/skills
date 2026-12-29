# `/gtd-weekly-review`

Use `/gtd-weekly-review` to run a Getting Things Done weekly review on your Todoist: clear the inboxes, bring projects and lists up to date, and plan a realistic week.

The skill reads first and changes nothing until you approve. It proposes changes in numbered batches, so you can accept some and skip others. It follows your own review checklist if you keep one in Todoist.

## Requirements

- A Todoist connector that can read activity and find, update, reschedule, and complete tasks, such as the Todoist MCP server.
- Optional: a calendar connector. Without one, the skill asks you to check your calendar yourself.
- Optional: a personal config with your list names, inboxes, and preferences: in Notion as the subpage `gtd-weekly-review config` of the page `Agent skill configs`, or as the local file `~/.agents/gtd-weekly-review/config.md`. Start from [`assets/config-template.md`](./assets/config-template.md). Keep the filled-in config outside this repository.

## Usage

| Request | What it does |
| --- | --- |
| `/gtd-weekly-review` | Runs the full review and proposes changes. |
| `/gtd-weekly-review quick` | Covers the essentials in about 15 minutes. |
| `/gtd-weekly-review step by step` | Goes through the review one phase at a time. |
| `/gtd-weekly-review resume` | Continues a review you started in the same conversation. |

See [`SKILL.md`](./SKILL.md) for the full instructions and the [repository README](../../README.md) for installation.
