# 9_fact_operators_demand_mp_events

mp_analytics_core.fact_operators_demand_mp_events

**Owner:** Aakash

**Grain:** operator_code, demand_id,event_date

**Short description:** FO engagement events aggregated at demand × operator level x event_date. Captures whether a specific FO checked, bid, matched, paid token, was placed, or completed a trip on each demand. Demand-level complement to fact_operators_mp_events (day-level). Used for per-demand FO funnel analysis.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | demand_id | Unique identifier of a demand created by a consigner. | 4605454 | — | USE |
| 2 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. | WE4629721 | — | USE |
| 3 | event_date | Calendar date of the event (or timestamp when the event occurred). | 2025-09-01 | — | USE |
| 4 | is_load_checked | 1 if the FO checked this specific demand load; 0 otherwise (demand-level, cf. is_checked_loads which is day-level). | 1 | — | USE |
| 5 | is_bid_submitted | Do Not Use | 0 | — | DNU |
| 6 | is_matching_submit | Do Not Use | 1 | — | DNU |
| 7 | is_token_paid | Do Not Use | 0 | — | DNU |
| 8 | is_placed | Do Not Use | 0 | — | DNU |
| 9 | is_cancelled_by_cx | Do Not Use | 0 | — | DNU |
| 10 | is_trip | Do Not Use | 0 | — | DNU |
| 11 | landed_on_mp | Do Not Use | 1 | — | DNU |
| 12 | is_landed_on_bid | Do Not Use | 0 | — | DNU |
| 13 | is_landed_on_confirm | Do Not Use | 0 | — | DNU |
| 14 | is_marked_veh_available | Do Not Use | 0 | — | DNU |
| 15 | is_marked_veh_not_available | Do Not Use | 0 | — | DNU |
| 16 | is_loading_filter_used | Do Not Use | 0 | — | DNU |
| 17 | is_unloading_filter_used | Do Not Use | 0 | — | DNU |
| 18 | is_subscribed_at_event | Do Not Use | 1 | — | DNU |
| 19 | has_rate_card | Do Not Use | 1 | — | DNU |
| 20 | rate_card_collected_date | Do Not Use | 2025-08-01 | — | DNU |
| 21 | verified_vehicles | Do Not Use | 2 | — | DNU |
| 22 | life_time_trips | Do Not Use | 12 | — | DNU |
| 23 | trip_bucket | Do Not Use | 2+ | — | DNU |
| 24 | fleet_size | Do Not Use | SFO | — | DNU |
| 25 | fo_district | Do Not Use | GURUGRAM | — | DNU |
| 26 | district_id | Do Not Use | 21 | — | DNU |
| 27 | cluster_id | Do Not Use | 5 | — | DNU |
| 28 | fo_base_district | Do Not Use | GURUGRAM | — | DNU |
| 29 | fo_base_state | Do Not Use | HARYANA | — | DNU |
| 30 | fo_base_region | Do Not Use | NCR | — | DNU |
| 31 | ready_fo | Do Not Use | 1 | — | DNU |
| 32 | fo_segment | Do Not Use | 2+ | — | DNU |
| 33 | lifetime_loads_checked | Do Not Use | 45 | — | DNU |
| 34 | fo_load_impressions | Do Not Use | 5+ | — | DNU |
| 35 | fo_sub_type | Do Not Use | Subs | — | DNU |
| 36 | demand_cards_seen | Number of demand cards viewed by the FO for this demand. | 3 | — | USE |
