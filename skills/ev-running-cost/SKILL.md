---
name: ev-running-cost
description: Work out what an electric car costs per km and per year in Switzerland, everything included (depreciation, capital, tax, insurance, tyres, servicing, electricity), and rank current offers. Use for questions about running costs or which electric car is cheapest to own.
---

# Electric car cost per km in Switzerland

1. Call `ev_cost_per_km`. Pass what the person told you: `annualKm` (default 15,000), `holdingYears` (default 5), `homeElectricityChfPerKwh`, `homeChargingShare` (0 to 1), `publicChargingChfPerKwh`, `acquisitionType` (purchase_new, purchase_used, import_de, lease, subscription) and `make`.
2. Answer with a short table: car, how it is obtained, CHF per km, CHF per year, cheapest first, with links. State the assumptions you used (km per year, years, charging).
3. If the person's situation differs from the defaults (little home charging, high mileage), run the tool again with their numbers rather than adjusting figures yourself.

Rules:
- The offers are a dated snapshot; give the date the tool returns.
- Never compute or invent a cost the tool did not return.
