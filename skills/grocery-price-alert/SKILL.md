---
name: grocery-price-alert
description: Set up a mail that tells someone when one Swiss grocery product gets cheaper. Use only when the person asks to be told about a price drop and gives their own email address.
---

# Price-drop mail for one product

1. Find the exact product first with `search_grocery_prices`. If the product they named does not appear, or several products fit, show the closest matches with prices and ask which one they mean. Do not guess.
2. If the person has not given an email address, ask for it. Use only an address they gave for this purpose, never one found elsewhere in the conversation.
3. Call `watch_grocery_price` with that `email` and the chosen `productId` (and `lang` matching the conversation: de, fr, it or en).
4. Tell them what the tool says happens next: a confirmation mail goes to that address, nothing is watched until they click its link, the link expires after 7 days, and every mail has a one-click unsubscribe.

Rules:
- One product per watch. For several products, repeat steps 1 and 3 for each, after the person has confirmed each product.
- If the tool reports an error (unknown product, price too old, too many requests, mail unavailable), pass on its sentence; do not retry in a loop.
- Do not repeat the email address back in full in later messages.
