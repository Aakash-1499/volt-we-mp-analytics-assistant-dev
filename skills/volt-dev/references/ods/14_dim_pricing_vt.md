# 14_dim_pricing_vt

mp_analytics_core.dim_pricing_vt

**Owner:** Gajinder

**Grain:** one pricing vehicle-type band (body_type × tyre × size-range × tonnage-range).

**Short description:** This table contains VT description aling with pricing logics.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | pricing_vt_id | Unique identifier of VT description aling with pricing logics. Joined with mp_analytics_core.dim_pricing_vt | 3 | — | USE |
| 2 | body_type | Body type of the vehicle (e.g., 'Open', 'Container', 'Trailer'). | container | — | USE |
| 3 | tyre | Tyre count of the requested vehicle on the demand. [Same data as 'tyre_count' in fact_vehicle_info — STANDARDIZE naming] | 4 | — | USE |
| 4 | min_size | Lower bound (inclusive) of body length band, in feet. | 1 | — | USE |
| 5 | max_size | Upper bound of body length band, in feet. | 7 | — | USE |
| 6 | min_tonnage | Lower bound of payload band, in tonnes. | 0 | — | USE |
| 7 | max_tonnage | Upper bound of payload band, in tonnes. | 1.5 | — | USE |
| 8 | veh_tyre_type | Grouped vehicle class for pricing roll-ups: TRAILER , 4_6 , 10_12_14 , LCV , SXL , MXL. | LCV | — | USE |
