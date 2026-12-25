# Gmail inbox config: <account name>

Copy this content to a Notion subpage `gmail-inbox config: <account address>` under the page `Agent skill configs`, or to the local file `~/.agents/gmail-inbox/<account address>.md`, and fill it in. It is read by `gmail-inbox-labeling` and `gmail-inbox-archiving`. Store label names, not label IDs. IDs are resolved with `list_labels` for each account.

## Account

- Gmail address: <address>
- Notes: <anything the agent should know about this mailbox>

## Sender-to-label rules

Each rule adds the listed labels. Nothing is removed. Use the full sender address where possible.

| Sender or mail type | Labels to add |
|---|---|
| `<sender@example.com>` | `<label>`, `<label>` |

Not labeled: <one-off mail types to leave alone, for example security alerts>

## Label names

List the labels the rules use, grouped as you like. Include category labels, if any.

## Review label

Name of the label for mail the agent cannot classify: `4review`

## Labels that must not be created

- `<label name>` (reason)

## Decisions already made

- <decision the user made earlier, so it is not re-asked>

## Existing filters (report only, do not change)

- <filter or suspicion>

## Keep in inbox (archiving)

- <sender or mail type that must stay in the inbox>

## Trash senders from earlier runs

Re-approve in each run. Never assume.

- `<sender>`, subject "<subject>"
