---
name: cheapest-grocery
description: Find where a grocery product is cheapest in Switzerland right now (Migros, Coop, Lidl, Aldi, Denner, Volg, Aligro). Use when someone asks what a product costs, which shop sells it for less, or whether a price is good.
---

# Cheapest grocery product in Switzerland

1. Call `search_grocery_prices` with the product as the `query`. German product names match best, so search "Butter" or "Vollmilch" even when the person writes in English. Use `sort: "unit-price"` when they care about value rather than pack price, and `store` when they name one shop.
2. If the results mix different things (butter and margarine, grated and whole cheese, 1 l and 6 × 1 l), keep only the items that match what the person asked for, and say what you left out.
3. When one product needs a closer look, call `compare_grocery_prices` with its `productId` to get the same article and comparable products at the other shops.
4. Answer with, for each product: shop, pack price, price per kg, litre or piece, and the date the price was read. Put the cheapest first and link each product's comparison page.

Rules:
- These are the shops' online prices. Say so once; a branch shelf price can differ.
- Never invent a price, shop or date that the tools did not return. If nothing matches, say so and suggest a broader search term.
- If the search allowance is used up, pass on the link to the site's own search that the tool returns.
