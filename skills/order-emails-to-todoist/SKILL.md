---
name: order-emails-to-todoist
description: Scan recent Gmail for new online orders from any e-shop (detected from mail content, no shop list needed), extract order number, items and delivery ETA, and create one Todoist "waiting for" task per order with the ETA as due date, matching the conventions of the user's existing tasks. Use when the user asks to check emails for new orders, track incoming parcels or deliveries, or create Todoist tasks for orders.
compatibility: Needs a Gmail connector that can search and read threads (for example a Gmail MCP server) and a Todoist connector that can find and add tasks, sections and labels (for example a Todoist MCP server). Optional: a Notion connector or read access to ~/.agents/order-tracking/.
metadata:
  version: "2.1"
---

# Order emails to Todoist

Finds new orders in recent mail and creates one Todoist task per order, so the user knows what is still on the way.

The skill is **not tied to any shop**. Orders are recognized by what the mail says (order confirmation, payment, shipping, tracking), in any language. The Todoist target and task style are learned from the user's existing tasks. An optional config only holds preferences and exceptions.

## Config (optional)

One config per Gmail account. First find the address of the connected account (for example from `authuser=` in a thread's `viewUrl`). If you cannot, ask the user.

Then find the config for that address:

1. **Notion (primary):** search for the page `Agent skill configs`, fetch it, and open its subpage `order-tracking config: <account address>`. Do not search for the subpage directly, new pages may be missing from search.
2. **Local file:** `~/.agents/order-tracking/<account address>.md`, or `default.md`. Use it without asking only if Notion works and has no config for this account.

**If Notion is not connected, or a search or fetch fails, stop and ask.** Say what failed and offer: reconnect Notion and retry, or use the local file for this run (if one exists; give its last modified date, it may be out of date). For this skill, also offer to continue without a config. Do not read mail for the task, propose or change anything until the user answers.

Rules for both sources:

- Use one source per run. Never merge them. Say which one you used.
- If several pages match, ask which one to use.
- The config supplies rules only. It never replaces the approval gate.
- Change the config only after the user approves the exact change, and only in the source you read.

It can hold: default lookback, Todoist project, section and labels, senders to ignore, per-shop overrides (for example a custom ETA fallback or extra label), and decisions already made. Format: [assets/config-template.md](assets/config-template.md).

No config is fine. Detect everything, ask only about what cannot be learned (usually nothing), and at the end offer to save the choices as a config: in Notion if it is connected, otherwise as a local file. Never reuse another account's config.

## Tools

Tool names are from the Gmail and Todoist MCP servers used in the original setup. Use the equivalent operations if yours differ.

| Operation | Tool | Notes |
|---|---|---|
| Search threads | Gmail `search_threads` | Max 50 per call |
| Read a thread | Gmail `get_thread` | Full body needed for ETA and items. Use the plain-text part, HTML is huge |
| Find projects | Todoist `find-projects` | Resolve the target project by name |
| List sections | Todoist `find-sections` | Resolve the section by name |
| Find tasks | Todoist `find-tasks` | By label, text (order number), project |
| List labels | Todoist `find-labels` | Never create labels without approval |
| Create tasks | Todoist `add-tasks` | Batch all approved tasks in one call |

If a connector is missing, say which one and stop. Do not guess.

## Hard rules

- **Read mail, never change it.** No labeling, archiving or trashing.
- **Approval gate.** Show the proposed tasks first and create only what the user approves. Skip the gate only if the user said to just create them.
- **One task per order**, not per item, unless existing tasks show otherwise.
- **No duplicates.** Before proposing, search Todoist for the order number. If a task for that order exists, report it and do not add another.
- **Never put secrets into tasks.** Links with an edit, cancel, payment or access key (`edit_key=`, `token=`, `pk=`, `key=`, magic-login links) must not go into the title or description. Use a plain order-status URL without keys, or no link.
- **Never invent an ETA.** Source order is in [references/eta-extraction.md](references/eta-extraction.md). Say in the description when a date is an estimate. No usable basis: ask the user.
- **Do not create labels, sections or projects.** Use existing ones. If a needed one is missing, ask.
- **Do not complete or edit existing tasks** unless the user asks (see "Updates").
- **Do not assume a shop.** Never skip or special-case a mail because of which shop sent it. Skip it only because of what it is (marketing, account mail).

## Workflow

```
Task Progress:
- [ ] 1. Read config if any, resolve window (default: last 3 days)
- [ ] 2. Find order mails (detect, do not assume shops)
- [ ] 3. Learn the Todoist conventions from existing tasks
- [ ] 4. Group mails by order, extract fields
- [ ] 5. Check for duplicates in Todoist
- [ ] 6. Show proposal, wait for approval
- [ ] 7. Create tasks, verify, report
```

### 1. Window

Default lookback is 3 days. If the user says "last N days", use `newer_than:Nd` and add one extra day, since mail lands near midnight and time zones differ. State the window in the report.

If the user names shops ("should be from X and Y"), treat that as a hint to check those first, not as a filter. Still report other orders you find.

### 2. Find orders by content

Do not search by shop. Search by order-related words across languages, newest window only:

```
newer_than:4d (order OR objednávka OR objednavka OR zamówienie OR zamowienie OR bestellung OR commande OR pedido OR ordine OR "order confirmation" OR "tracking" OR shipped OR zásilka OR odesláno OR dispatched OR "payment received" OR platba)
```

Run extra searches when the first looks thin: transport words (`DPD`, `GLS`, `PPL`, `InPost`, `Packeta`, `Zásilkovna`, `UPS`, `FedEx`, `DHL`, `Allegro`, `AliExpress`), `invoice`, `faktura`, and the user's language. Add more terms in the user's language if the mailbox is mostly in one language.

Classify each thread by content, not by sender:

- **Order mail (keep):** confirmation, payment received, status change, shipped, tracking, ready for pickup.
- **Not an order (ignore):** newsletters, promotions, price or stock alerts, "create an account", reviews, loyalty, abandoned-cart mail, bank or card statements.
- Shops send order mail and marketing from the same domain, so judge by subject and body.
- Mail may arrive on plus-addresses (`name+shop@gmail.com`). Useful context, not a filter.
- Mail from carriers alone (no shop mail) can reveal an order not seen in shop mail. Link it to a shop order if numbers or names match, else propose it as "carrier only".
- One order usually has several mails. Group them and take the newest status.

Identify the shop from the sender display name, footer or site name in the mail. If unknown, use the sender domain.

### 3. Learn the Todoist conventions

Do this before proposing, so new tasks look like the old ones.

1. Resolve the target: config, else a place the user named. A path like "subfolder Nakupy" is usually a section of a project (for example project Shopping, section Nakupy). Check `find-sections`. Else infer from where existing waiting tasks about orders live, and confirm.
2. `find-tasks` with the waiting label (config, else `waiting for`) and read 3 to 7 existing ones: title style (for example a markdown link to the order), description, what the due date means, priority, extra labels (for example a label per marketplace), section.
3. Copy that pattern. Only labels that exist (`find-labels`, including shared labels) may be used. If the user has a label for a shop or marketplace, use it, otherwise skip it. Do not invent one.

### 4. Extract fields

For each order:

| Field | Where |
|---|---|
| Shop | Sender name, footer, site |
| Order number | Subject or body |
| Order date | Mail date or body |
| Items (count, main names) | Item table |
| Total and currency | Body |
| Payment status | Payment mail, body |
| Carrier and delivery point | Body |
| Status | Newest mail (ordered, paid, shipped) |
| ETA | [references/eta-extraction.md](references/eta-extraction.md) |
| Order link | Plain URL without keys |

Never print tokens or key-bearing links into the chat.

### 5. Duplicates

`find-tasks` with the order number as `searchText` (no label filter), then by the target section. Compare shop plus date for tasks written without a number. A match goes to "already tracked" and is skipped.

### 6. Proposal

```markdown
| Shop | Order | Items | Total | Status | ETA (due date) | ETA source |
|---|---|---|---|---|---|---|
| <shop> | <number> | <n> | <amount> | <status> | <YYYY-MM-DD> | stated / estimated: <how> |
```

Then, briefly: the target (project, section, labels, learned from which tasks), orders already tracked, mail ignored as not an order, and orders with no usable ETA (ask for a date). End with what to approve, drop or change.

### 7. Create and report

Create all approved tasks in one `add-tasks` call, with project, section, labels, due date and priority as learned in step 3. Default title when no pattern exists: `[<Shop> #<number> (<n> items, <carrier>)](<plain order url>)`, or a plain title without a safe link.

Description (user's language, short): order date, payment status, carrier and delivery point, total, and the ETA source (stated, or "ETA estimate: <reason>").

Pass the due date as ISO `YYYY-MM-DD`. Check the response for failures. Report created tasks (ID, title, due date), skipped orders and why, and call out estimated ETAs. Offer to save the learned target and preferences as a config.

## Updates (only when asked)

If the user asks to refresh orders: for tasks already tracked, re-read the newest mail for that order. Propose, and apply only after approval:

- ETA changed: update the due date and note it in the description.
- Delivered or picked up: complete the task.
- Cancelled or refunded: propose completing or deleting, never do it silently.

## Limits

- Most order mails do not contain a delivery date. Estimates are approximations.
- Shops that only notify in an app or by SMS will not appear. Say so if the user expects one.
- Gmail search counts are rough and results can lag. Re-run a narrower query before saying an order is missing.
- Detection is heuristic. When a thread is ambiguous (looks like an order, no number), list it under "unclear" and ask.
