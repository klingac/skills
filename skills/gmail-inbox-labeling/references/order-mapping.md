# Order-based category mapping (optional phase)

For shops whose sender does not name the product, category labels come from the order contents. Only run this phase if the user asks. The same hard rules apply: inbox only, additive only, approval before applying.

## Steps

1. Find each order's confirmation mail. Shops use wording such as "order confirmed", "thank you for your order", or "you bought …". Read the thread to get the product names.
2. Choose every fitting category label from the product names. Use only the category labels listed in the user's config. Multiple labels are allowed. Confirm the names with `list_labels`.
3. Copy those labels to every inbox mail with the same order number (confirmation, shipped, sorting center, package updates).
4. If the product cannot be identified, or the order mixes items you cannot resolve, add the review label to the whole order. Use it only for these cases.
5. Show the user a review table before applying:

   | Order | Products | Proposed labels | Confidence |
   |---|---|---|---|

6. Apply only after approval. Use the enumeration loop from `../SKILL.md` and report counts.

## Notes

- Order and package numbers appear in subjects. A package notice may not carry the order number, so match carefully and use the review label when the link is uncertain.
- Do not store order numbers, tracking numbers, or personal data in this skill or in the config. Re-derive them from Gmail each time.
