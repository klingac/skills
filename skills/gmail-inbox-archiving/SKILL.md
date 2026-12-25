---
name: gmail-inbox-archiving
description: Archive or trash Gmail inbox mail by sender rules read from the user's config, only after the matching labels are verified, with a keep-in-inbox list and an approval gate. Use when the user asks to archive, trash, clean up, or keep inbox mail, or to continue an inbox cleanup after labeling. Pairs with gmail-inbox-labeling.
compatibility: Needs a Gmail connector that can list labels, search threads, remove a label from a thread and trash a thread (for example a Gmail MCP server), plus a Notion connector or read access to ~/.agents/gmail-inbox/.
metadata:
  version: "1.2"
---

# Gmail inbox archiving

Archives (removes the `INBOX` label) or trashes inbox threads. The method is generic. The keep list, rules and label names come from the user's config for the connected account.

## Config

One config per Gmail account. First find the address of the connected account (for example from `authuser=` in a thread's `viewUrl`). If you cannot, ask the user.

Then find the config for that address:

1. **Notion (primary):** search for the page `Agent skill configs`, fetch it, and open its subpage `gmail-inbox config: <account address>`. Do not search for the subpage directly, new pages may be missing from search.
2. **Local file:** `~/.agents/gmail-inbox/<account address>.md`, or `default.md`. Use it without asking only if Notion works and has no config for this account.

**If Notion is not connected, or a search or fetch fails, stop and ask.** Say what failed and offer: reconnect Notion and retry, or use the local file for this run (if one exists; give its last modified date, it may be out of date). Do not read mail for the task, propose or change anything until the user answers.

Rules for both sources:

- Use one source per run. Never merge them. Say which one you used.
- If several pages match, ask which one to use.
- The config supplies rules only. It never replaces the approval gate.
- Change the config only after the user approves the exact change, and only in the source you read.

Used from the config: the "Keep in inbox" section, the "Trash senders from earlier runs" section (never reuse without a new approval), and label names for the label gate. The format is in `gmail-inbox-labeling/assets/config-template.md`.

If there is no config, or it does not match the account, stop and ask the user. Do not reuse rules from another account.

## Gmail operations

The tool names are from the Gmail MCP server used in the original setup. If your connector names them differently, use the equivalent operations.

| Operation | Gmail MCP tool | Notes |
|---|---|---|
| List labels (names and IDs) | `list_labels` | Resolve label names first |
| Search threads | `search_threads` | Max 50 per call, no usable next-page token |
| Read a thread | `get_thread` | Metadata-only format shows labels |
| Archive one thread | `unlabel_thread` | Call with `labelIds: ["INBOX"]` |
| Trash one thread | `trash_thread` | Soft delete |

If no Gmail connector is available, stop and tell the user. Do not guess.

Run `gmail-inbox-labeling` first for any mail that needs a label.

## Hard rules

- Work only on `in:inbox` threads. Never touch mail that is already archived or in Trash.
- **Archive** means removing `INBOX` only. Never remove other labels. Never mark read, mark spam, or delete permanently.
- **Trash** only for the exact sender (and subject, if the rule names one) in an approved rule. Never trash a whole domain. Shops and carriers often send both marketing and order or pickup mail from the same domain.
- **Label gate.** Before a rule runs, its target label must be on every matching thread. Check with `in:inbox <rule> -label:<name>`, which must return nothing. If it does not, label first (per `gmail-inbox-labeling`) or drop that rule from the run.
- **Keep list wins.** A thread that matches the keep list stays in the inbox, even if a rule also matches it.
- **Approval gate.** Show the proposal, and apply only the exact scope the user approved. Any change outside it needs a new approval, including trash senders from earlier runs.
- Do not change or create Gmail filters. Report suspected problems and ask.

## Workflow

```
Task Progress:
- [ ] 1. Read config, then list_labels (resolve names to IDs)
- [ ] 2. Build rules: sender/subject query, action, target label, keep exceptions
- [ ] 3. Label gate: for each rule, `-label:` check returns nothing
- [ ] 4. Show proposal (format below). Wait for approval
- [ ] 5. Apply rule by rule: enumerate, then act per thread
- [ ] 6. Verify: each rule query returns nothing, keep-list threads still in inbox, report counts
```

## Keep-in-inbox list (default)

Keep these in the inbox unless the user says otherwise:
- Open orders and claims from shop customer-service senders, until delivered or closed.
- Refund, return and withdrawal mail.
- Security alerts from Google accounts (`no-reply@accounts.google.com`).
- Pickup-pending parcel notices from carriers.
- Payment and order confirmations from shops with open orders.
- Anything in the config's keep list, or anything the user names.

## Queries

- Enumerate with `in:inbox from:<sender> subject:<word> -label:<name>`, adding `-` clauses for the keep list.
- Use unquoted subject words. Quoted phrases can return nothing.
- Label names: `/` becomes `-`, and names with spaces are quoted.
- Use IDs-only views to save tokens.
- The result count is unreliable. Repeat the query until it returns nothing. Pagination has no usable token.

## Known limits of the Gmail MCP server

- Action tools take one thread per call. Run calls in parallel only within one approved rule.
- Trashed mail is kept for 30 days. Archived mail is found with `in:anywhere` or by its labels. Tell the user this when proposing trash.
- Search results can lag behind recent actions. A thread you just trashed may still appear for a while. Re-check before reporting counts.

## Proposal format

```markdown
| Rule (sender / subject) | Action | Target label (verified?) | Keep exceptions | Threads (est.) |
|---|---|---|---|---|
| <full sender address>, <subject> | archive | <label> (yes) | <keep exceptions> | <count> |
```

End with the question of what to approve, drop or change, rule by rule.

## Report

After each rule, report the counts it acted on. At the end, report the final verification per rule and the keep-list threads that stayed in the inbox.
