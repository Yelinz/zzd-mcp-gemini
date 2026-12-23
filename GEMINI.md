# zzd: Swiss everyday data

The `zzd` MCP server answers everyday questions about Switzerland from zzd's own public sites.
All tools only read, except the two `watch_` tools and the ones that change the user's own shopping list.

Use it when the user asks about:

- **Grocery prices in Switzerland** (`search_grocery_prices`, `compare_grocery_prices`): Migros, Coop,
  Lidl, Aldi, Denner, Volg and Aligro's weekly promotions. German product names match best.
- **Being told when a product gets cheaper** (`watch_grocery_price`): only when the user asks for it
  and gives their own email address. They get a confirmation mail; nothing is watched until they
  click its link. The first price drop is mailed free.
- **Their shopping list** (`show_shopping_list`, `add_to_shopping_list`, `update_shopping_list_item`,
  `remove_from_shopping_list`, `check_shopping_list_offers`, `shopping_list_mails`): it is on the user's own
  account, and the first call asks them to sign in. Change the list or its mails only when they ask.
- **Places for a civil wedding** (`find_wedding_venues`, `get_wedding_venue`), and a mail when a date is
  published or comes free (`watch_wedding_venue`), only when the user asks and gives their address.
- **Usual rents by canton** (`rent_reference`), from the federal statistics.
- **What an electric car costs per km** (`ev_cost_per_km`).
- **Map posters of a town or place** (`find_map_posters`).

When you answer from a result:

- Say the date a price was read. Prices are the shops' online prices, not the shelf label in a branch.
- A published wedding date is not always a free one. Rents are cantonal averages. EV offers are a dated snapshot.
- Each result names its source and links the page on the zzd site: pass the link on.
