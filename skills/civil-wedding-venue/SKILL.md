---
name: civil-wedding-venue
description: Find official places for a civil wedding in Switzerland, by canton, town, date or number of guests, with what the registry office publishes about dates, capacity and costs. Use for questions about where or when someone can get married at a registry office or an outside venue.
---

# Civil wedding venues in Switzerland

1. Call `find_wedding_venues` with what the person gave: `canton` (code, name or slug), `town`, `minGuests`, `type` ("office" for the registry office itself, "external" for castles, town halls and other outside venues), and `date` or `from`/`to` (YYYY-MM-DD) for a wedding day or period. Use `lang` for the conversation's language.
2. For one venue the person is interested in, call `get_wedding_venue` with its `id` for the full details: address, capacity, surcharge, published dates, and how to reach the office when the result gives it.
3. Answer with venue, town, guests, surcharge in CHF when published, and published dates, each with its link. Group by registry office or outside venue when that helps.

Rules:
- A published date is not always a free date. When the result says the office publishes dates without availability, tell the person to confirm with the registry office before planning.
- Booking happens with the registry office, never through these tools. Say who to contact.
- If no venue matches, widen the search (whole canton, no date) and say what you changed.
