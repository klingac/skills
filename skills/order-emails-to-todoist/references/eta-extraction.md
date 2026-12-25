# ETA extraction

Goal: one due date per order, meaning "latest day I expect it". Todoist tasks with the waiting label stay open until the parcel arrives, so a late date is safer than an early one.

## Order of sources

1. **Stated delivery date or range in the mail.** Take the latest date of a range.
   - Czech/Slovak: `Předpokládané datum doručení`, `doručení`, `termín dodání`, `dodanie`
   - Polish: `przewidywana data dostawy`, `termin dostawy`
   - English: `estimated delivery`, `expected delivery`, `arrives by`, `delivery date`
   - German: `voraussichtliche Lieferung`, `Zustellung`
2. **Carrier or tracking estimate** in a shipping mail.
3. **Dispatch date plus transit.** Dispatch from `Předpokládané datum odeslání`, `shipping time`, `ships within`, or the shipped-status mail date. Add the carrier transit from the table below.
4. **Config fallback** for that shop.
5. **Nothing usable:** ask the user for a date. Do not guess a date from nothing.

## Rough transit times (working days, after dispatch)

Estimates only. Config values for a shop win over this table.

| Route | Working days |
|---|---|
| Same country, courier (DPD, PPL, GLS, InPost) | 1 to 2 |
| Same country, pickup point (Zásilkovna, Z-BOX, Packeta) | 1 to 3 |
| EU cross-border courier (for example PL to CZ via DPD) | 2 to 3 |
| EU cross-border postal | 4 to 8 |
| Outside EU, standard tracked | 10 to 25 |
| AliExpress and similar marketplaces | Use the date shown in the order, usually a range |

Count working days from the dispatch date. If the dispatch day is a weekend, count from the next Monday. Skip public holidays when you know them.

## Notes

- "Shipping time: 48 hours" in a shop's item table means dispatch within 48 hours, not delivery.
- A status mail "shipped" arriving on a Saturday often means pickup on the next working day.
- Mixed items with different availability dates: use the latest ready date.
- Pre-orders and back-orders: use the stated release or ready date, and say so in the description.
- If dates in the mail use another format, convert to `YYYY-MM-DD`. Czech `1.12.2026` is 1 December. Polish `27-11-2026` is 27 November.
- Always write in the description whether the ETA was stated or estimated.
