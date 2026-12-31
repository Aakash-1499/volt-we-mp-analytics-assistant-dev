# 4_fact_vehicle_info

mp_analytics_core.fact_vehicle_info

**Owner:** Gajinder

**Grain:** operator_code * vehicle_id

**Short description:** Consider this GPS master data. This serves as base for marketplace as only GPS operators can be converted to Marketplace operators.
This table captures operator_code, the vehicle registration number, body type, tyre count, size, tonnage, vehicle category, and onboarding / deboarding dates, and vehicle category.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. | WE123741 | — | USE |
| 2 | vehicle_id | Unique internal identifier of a specific vehicle in the WheelsEye system. | 3533241 | — | USE |
| 3 | vehicle_number | Vehicle registration / number plate (RTO number). | HR35X3108 | — | USE |
| 4 | live_date | Date a vehicle went live on the GPS | 2025-05-24T07:04:13.000Z | — | USE |
| 5 | deboarding_date | Date a vehicle was deboarded from the GPS | (NULL) | — | USE |
| 6 | body_type | Body type of the vehicle (e.g., 'Open', 'Container', 'Trailer'). | Not Known | — | USE |
| 7 | tyre_count | Tyre count of the specific vehicle.  [Same data as 'tyre' in fact_consigner_demands_lead_source — STANDARDIZE naming] | 0 | ⚠ TYRE_COUNT — should be 'tyre_count' | USE |
| 8 | size_in_ft | Vehicle size in feet (length of the cargo body). | 0 | — | USE |
| 9 | tonnage | Vehicle tonnage capacity in metric tons. | 0 | — | USE |
| 10 | pricing_vt_id | Unique identifier of VT description aling with pricing logics. Joined with mp_analytics_core.dim_pricing_vt | -1 | — | USE |
| 11 | supply_vt_id | Vehicle type ID — canonical identifier combining body type, size, and tyre count. Joined with mp_analytics_core.fact_demand_vt | -1 | — | USE |
| 12 | vehicle_category | Coarse vehicle category code (e.g., 'LMV', 'HMV'). | LMV | — | USE |
| 13 | vehicle_category_desc | Detailed description of the vehicle category (e.g., 'Agricultural Tractor(LMV)'). | Agricultural Tractor(LMV) | — | USE |
| 14 | vehicle_class | Vehicle class code (more specific than category, e.g., 'TRUCK'). | TRACTOR_AGRICULTURE | — | USE |
