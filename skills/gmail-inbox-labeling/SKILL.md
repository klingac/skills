---
name: gmail-inbox-labeling
description: Label Gmail inbox threads by sender rules read from the user's config, with an approval gate, additive-only changes, and workarounds for Gmail tool limits. Use when the user asks to label, categorize, sort, or clean up Gmail inbox mail, or to continue an inbox labeling cleanup.
compatibility: Needs a Gmail connector that can list labels, search threads, read a thread and add a label to a thread (for example a Gmail MCP server), plus a Notion connector or read access to ~/.agents/gmail-inbox/.
metadata:
  version: "1.2"
---

# Gmail inbox labeling

Labels inbox threads by sender, and optionally by order. The method is generic. Sender rules, label names and exceptions come from the user's config for the connected account.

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

It defines sender-to-label rules, label names, labels that must not be created, the review label, and decisions the user already made. The format is in [assets/config-template.md](assets/config-template.md).

If there is no config, or it does not match the account (for example, its sender addresses never appear in `in:inbox`), stop and ask the user for the rules, or offer to draft a config from the template. Do not reuse rules from another account.

## Gmail operations

The tool names are from the Gmail MCP server used in the original setup. If your connector names them differently, use the equivalent operations.

| Operation | Gmail MCP tool | Notes |
|---|---|---|
| List labels (names and IDs) | `list_labels` | Always call first |
| List filters (report only) | `list_filters` | Never change filters |
| Search threads | `search_threads` | Max 50 per call, no usable next-page token |
| Read a thread | `get_thread` | Metadata-only format is enough for IDs, senders and labels |
| Add a label to one thread | `label_thread` | One thread per call, `labelIds` required |

If no Gmail connector is available, stop and tell the user. Do not guess.

## Hard rules

- Work only on **inbox** threads (`in:inbox` in every query). Never touch archived mail.
- **Additive only.** Add labels. Never remove labels, archive, trash, mark spam, or mark read unless the user explicitly asks for that specific action.
- **Approval gate.** Show a proposal first. Apply only after the user approves that scope. Anything beyond the approved scope needs a new approval.
- Do not create labels that the config excludes. Creating any other new label needs approval first.
- Map by full sender address when the config gives one. Never map by a shared domain, since many shops share one.
- Unclear product, or a mixed order you cannot resolve: add the review label (default `4review`, or the name in the config) instead of guessing.
- Multiple category labels per mail are allowed.
- Do not change or delete existing Gmail filters. Report suspected problems instead. Do not create filters for future mail unless the user asks.

## Workflow

```
Task Progress:
- [ ] 1. Read config, then list_labels (resolve names to IDs), list_filters
- [ ] 2. Sample inbox senders, map them with the config's rules
- [ ] 3. Show proposal: sender/rule, labels to add, estimated threads
- [ ] 4. Wait for approval
- [ ] 5. Apply in batches, one rule at a time
- [ ] 6. Verify by label search, report counts per rule
```

1. **Read state.** Read the config. Call `list_labels` and use only the IDs it returns. Label names are authoritative. IDs are never stored.
2. **Propose.** Use the config's sender rules. Unknown senders: propose the closest existing label by name, or list them as "unmapped" and ask. Do not label one-off mail such as security alerts.
3. **Apply** after approval, rule by rule, using the enumeration loop below. Report counts per rule after each batch.
4. **Verify.** Search by label name, for example `label:<name>`, and run the "still missing" query once more to confirm it returns nothing.
5. **Order-based mapping** is a separate, optional phase. Only start it if the user asks. See [references/order-mapping.md](references/order-mapping.md).

## Known limits of the Gmail MCP server

Other connectors may behave differently. Test before relying on it.

- `label_thread` takes one `threadId` and **one call per thread**. There is no batch labeling tool. Success returns an empty result.
- `search_threads` returns at most 50 results per call and **no usable next-page token**. Do not rely on pagination.
- The result count estimate is unreliable. Overlapping date windows return duplicates. Treat counts as rough.
- **Reliable enumeration:** query only what is still missing, label the returned threads, repeat until the query returns nothing:
  ```
  in:inbox from:<sender> subject:<word> -label:<label name>
  ```
- Label names in queries: `/` becomes `-`, spaces are quoted or replaced. Label IDs in queries match nothing.
- Quoted subject phrases may return nothing. Use unquoted words.
- Use metadata-only or IDs-only views to save tokens when you only need IDs and senders.
- Run independent `label_thread` calls in parallel, but only within one approved rule.

## Proposal format

```markdown
| Rule (sender / mail type) | Labels to add | Inbox threads (est.) |
|---|---|---|
| <full sender address> | <label>, <label> | <count> |
```

Add an "unmapped / needs decision" list and a "not labeled" list. End with the question of what to approve, drop, or change.
