---
name: rent-check
description: Check a Swiss rent against the usual rent in the canton, from the Federal Statistical Office. Use when someone asks what a flat usually costs in a canton or town, or whether their rent is high.
---

# Is this rent usual?

1. Call `rent_reference` with `canton` or `place` (postal code or municipality), `rooms` (6 means 6 or more), and the person's monthly `netRent` in CHF if they gave one. Net rent excludes service charges and heating; if they gave a gross figure, ask for the net amount or say the comparison is rough.
2. If the tool answers that the place is ambiguous, show the candidates and ask which one they mean.
3. Answer with the usual net rent for that number of rooms in the canton, the margin, the source and year, and, when they gave a rent, the tool's verdict in plain words. Link the canton page.

Rules:
- The figure is an average for the whole canton and for all current tenancies, including long-running ones. Say that new listings, especially in cities, often cost more.
- This is a reference, not legal advice about a rent increase or a challenge.
