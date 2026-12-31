# 15_dim_supply_vt

mp_analytics_core.dim_supply_vt

**Owner:** Gajinder

**Grain:** one suply vehicle-type band (body_type × tyre × size).

**Short description:** This table contains VT description aling with supply onboarding.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | supply_vt_id | Unique identifier of VT description aling with supply onboarding | 18 | — | USE |
| 2 | body_type | Body type of the vehicle (e.g., 'Open', 'Container', 'Trailer'). | open | — | USE |
| 3 | tyre | Tyre count of the requested vehicle on the demand. [Same data as 'tyre_count' in fact_vehicle_info — STANDARDIZE naming] | 6 | — | USE |
| 4 | size | Exact body length in feet. | 19 | — | USE |
