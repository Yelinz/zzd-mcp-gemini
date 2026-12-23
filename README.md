# zzd: Swiss everyday data (Gemini CLI extension)

Adds the public MCP server of [zzd](https://zzd.ch) to Gemini CLI. It answers
everyday questions about Switzerland from zzd's own sites:

| Tool | What it answers | Site |
|---|---|---|
| `search_grocery_prices`, `compare_grocery_prices` | What a product costs at Migros, Coop, Lidl, Aldi, Denner and Volg, plus Aligro's weekly promotions | [Schnäppchen Jäger](https://schnaeppchenjaeger.zzd.ch) |
| `watch_grocery_price` | A mail when one product gets cheaper: the user gives their address and confirms by mail; the first drop is free | [Schnäppchen Jäger](https://schnaeppchenjaeger.zzd.ch) |
| `show_shopping_list`, `add_to_shopping_list`, `update_shopping_list_item`, `remove_from_shopping_list` | The user's own shopping list and what it costs at each shop | [Schnäppchen Jäger](https://schnaeppchenjaeger.zzd.ch) |
| `check_shopping_list_offers`, `shopping_list_mails` | What on the list is cheaper now, and which mails about it are on | [Schnäppchen Jäger](https://schnaeppchenjaeger.zzd.ch) |
| `find_wedding_venues`, `get_wedding_venue`, `watch_wedding_venue` | Places for a civil wedding, by canton and town, and a mail when a date is published or comes free | [Trauungslokale Schweiz](https://traulokale.zzd.ch) |
| `rent_reference` | Usual rents by canton, from the federal statistics | Mietcheck |
| `ev_cost_per_km` | What electric cars cost per km | EV cost comparison |
| `find_map_posters` | Map posters of a town or place | [MappaMuse](https://mappamuse.zzd.ch) |

## Install

```
gemini extensions install https://github.com/Yelinz/zzd-mcp-gemini
```

No key. Only the shopping-list tools need a free Schnäppchen Jäger account: the user signs in
once in the browser, and can end the connection there at any time. The server is at `https://mcp.zzd.ch/mcp` (streamable HTTP); the same
endpoint works in any MCP client.

## Skills

Six skills tell Gemini how to answer the common questions with these tools:
`cheapest-grocery`, `grocery-basket` (a whole shopping list across shops),
`grocery-price-alert`, `civil-wedding-venue`, `rent-check` and
`ev-running-cost`. They are in `skills/` and load with the extension.

## Good to know

- Every result names its source and the date it was read, and links the page on the zzd site.
- Grocery prices are the shops' online prices, not the shelf label in a branch.
- A published wedding date is not always a free one. Rents are cantonal averages. EV offers are a dated snapshot.
- Grocery searches count against the site's free daily allowance.
- The two `watch_` tools pass the address the user gave to the site's double opt-in, and the
  shopping-list tools change the user's own list and mail settings. All others only read. The
  server itself stores no address.

## Contact

hi@zzd.ch · [Privacy](https://zzd.ch/en/privacy) · [mcp.zzd.ch](https://mcp.zzd.ch)
