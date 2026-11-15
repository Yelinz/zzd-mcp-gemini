# zzd: Swiss everyday data (Gemini CLI extension)

Adds the public, read-only MCP server of [zzd](https://zzd.ch) to Gemini CLI. It answers
everyday questions about Switzerland from zzd's own sites:

| Tool | What it answers | Site |
|---|---|---|
| `search_grocery_prices`, `compare_grocery_prices` | What a product costs at Migros, Coop, Lidl, Aldi, Denner and Volg, plus Aligro's weekly promotions | [Schnäppchen Jäger](https://schnaeppchenjaeger.zzd.ch) |
| `find_wedding_venues`, `get_wedding_venue` | Places for a civil wedding, by canton and town | [Trauungslokale Schweiz](https://traulokale.zzd.ch) |
| `rent_reference` | Usual rents by canton, from the federal statistics | Mietcheck |
| `ev_cost_per_km` | What electric cars cost per km | EV cost comparison |
| `find_map_posters` | Map posters of a town or place | [MappaMuse](https://mappamuse.zzd.ch) |

## Install

```
gemini extensions install https://github.com/Yelinz/zzd-mcp-gemini
```

No account, no key. The server is at `https://mcp.zzd.ch/mcp` (streamable HTTP); the same
endpoint works in any MCP client.

## Good to know

- Every result names its source and the date it was read, and links the page on the zzd site.
- Grocery prices are the shops' online prices, not the shelf label in a branch.
- A published wedding date is not always a free one. Rents are cantonal averages. EV offers are a dated snapshot.
- Grocery searches count against the site's free daily allowance.

## Contact

hi@zzd.ch · [Privacy](https://zzd.ch/en/privacy) · [mcp.zzd.ch](https://mcp.zzd.ch)
