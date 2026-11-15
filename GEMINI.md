# zzd: Swiss everyday data

The `zzd` MCP server answers everyday questions about Switzerland from zzd's own public sites.
All tools are read-only.

Use it when the user asks about:

- **Grocery prices in Switzerland** (`search_grocery_prices`, `compare_grocery_prices`): Migros, Coop,
  Lidl, Aldi, Denner, Volg and Aligro's weekly promotions. German product names match best.
- **Places for a civil wedding** (`find_wedding_venues`, `get_wedding_venue`).
- **Usual rents by canton** (`rent_reference`), from the federal statistics.
- **What an electric car costs per km** (`ev_cost_per_km`).
- **Map posters of a town or place** (`find_map_posters`).

When you answer from a result:

- Say the date a price was read. Prices are the shops' online prices, not the shelf label in a branch.
- A published wedding date is not always a free one. Rents are cantonal averages. EV offers are a dated snapshot.
- Each result names its source and links the page on the zzd site: pass the link on.
