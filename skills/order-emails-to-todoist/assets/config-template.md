# Order tracking config: <account name>

Optional. The skill works without it. Copy this content to a Notion subpage `order-tracking config: <account address>` under the page `Agent skill configs`, or to the local file `~/.agents/order-tracking/<account address>.md`, to save preferences so they are not re-asked. It is read by `order-emails-to-todoist`. Store names, not IDs.

Do not list shops here to enable them. The skill finds orders from any shop by itself. Shops appear below only as exceptions.

## Account

- Gmail address: <address>
- Notes: <anything the agent should know, for example "orders arrive on plus-addresses">

## Lookback

Default window in days: 3

## Todoist target

- Project: `<project name>`
- Section: `<section name>` (leave empty if none)
- Labels to add: `<waiting label>`
- Priority: p4
- One task per: order

Title format: `[<Shop> #<number> (<n> items, <carrier>)](<plain order url>)`

Due date means: latest expected delivery day.

## Ignore

Mail that is never an order, even if it looks like one:

- `<sender or subject pattern>`

## Overrides (optional, per shop or carrier)

Only for shops that need special handling. Everything else is detected.

| Shop or carrier | Override |
|---|---|
| `<name>` | `<for example: ETA fallback dispatch + 3 working days; extra label <label>; plain status URL pattern <url>>` |

## Decisions already made

- <decision the user made earlier, so it is not re-asked>
