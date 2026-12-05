---
name: grocery-basket
description: Compare what a whole shopping list costs at each Swiss supermarket. Use when someone gives several items and asks which shop is cheapest overall, or wants a weekly basket priced.
---

# Price a shopping list across Swiss shops

1. Write the list back as items with a form and amount (for example "butter 250 g", "milk 1 l", "pasta 500 g"). If an amount is missing, assume the most common pack and say which.
2. For each item call `search_grocery_prices` once with `sort: "unit-price"`. Use German names ("Butter", "Milch", "Teigwaren").
3. For each shop, pick the cheapest product that matches the item in the same form: a piece of cheese, not grated; a budget line against a budget line, a brand against the same brand when the person named one. Skip shops that have no match for an item and say so.
4. Show a small table: one row per item, one column per shop, the price scaled to the amount asked for, then a total per shop that counts only the items every shop has.
5. End with one sentence on what the numbers mean, for example which shop is cheapest and by how much.

Rules:
- Every number must come from a tool result, with the date it was read. Prices are online prices.
- Do not mix offer prices and regular prices without saying which is which.
- Keep the number of searches to one per item; each search counts against a daily allowance.
