# 6_fact_demand_opsearch_summary

mp_analytics_core.fact_demand_opsearch_summary

**Owner:** Gajinder

**Grain:** demand_id

**Short description:** Aggregate table built on mp_analytics.fact_demand_fo_opsearch. For each demand, counts FOs from the opsearch output meeting various qualification thresholds (score, distance, subscription, availability, VT match, notification readiness). Used to evaluate supply depth and opsearch funnel quality per demand.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | demand_id | Unique identifier of a demand created by a consigner. | 4039447 | — | USE |
| 2 | demand_date | Date the demand was created (day-truncated from demand_time). | 2026-01-05 | — | USE |
| 3 | total_operators | Total FOs returned by opsearch within 120km of demand origin. | 1230 | — | USE |
| 4 | more_than_10l | Count of FOs with opsearch score > 10 lakh. | 111 | — | USE |
| 5 | more_than_20l | Count of FOs with opsearch score > 20 lakh. | 81 | — | USE |
| 6 | more_than_10l_and_60km | Count of FOs with score > 10L and within 60km of demand origin. | 90 | — | USE |
| 7 | more_than_20l_and_60km | Count of FOs with score > 20L and within 60km of demand origin. | 62 | — | USE |
| 8 | sub_operators | Count of subscribed FOs in the opsearch list. | 288 | — | USE |
| 9 | nonsub_operators | Count of non-subscribed FOs in the opsearch list. | 942 | — | USE |
| 10 | sub_more_than_10l | Count of subscribed FOs with opsearch score > 10L. | 82 | — | USE |
| 11 | sub_more_than_20l | Count of subscribed FOs with opsearch score > 20L. | 68 | — | USE |
| 12 | sub_more_than_10l_and_60km | Count of subscribed FOs with score > 10L and within 60km. | 62 | — | USE |
| 13 | sub_more_than_20l_and_60km | Count of subscribed FOs with score > 20L and within 60km. | 49 | — | USE |
| 14 | available_operators | Count of FOs with at least one vehicle marked available. | 30 | — | USE |
| 15 | sub_available_operators | Count of subscribed FOs with vehicle available. | 30 | — | USE |
| 16 | nonsub_available_operators | Count of non-subscribed FOs with vehicle available. | 0 | — | USE |
| 17 | va_operators | Count of FOs with a matching vehicle type available. | 30 | — | USE |
| 18 | sub_va_operators | Count of subscribed FOs with matching VT available. | 30 | — | USE |
| 19 | nonsub_va_operators | Count of non-subscribed FOs with matching VT available. | 0 | — | USE |
| 20 | ready_va_operators | Count of MP-ready FOs with matching VT available. | 24 | — | USE |
| 21 | sub_ready_va_operators | Count of subscribed MP-ready FOs with matching VT available. | 24 | — | USE |
| 22 | nonsub_ready_va_operators | Count of non-subscribed MP-ready FOs with matching VT available. | 0 | — | USE |
| 23 | matching_qualified_operators | Count of FOs qualified for notification by the matching engine. | 0 | — | USE |
| 24 | sub_matching_qualified_operators | Count of subscribed FOs qualified for notification. | 0 | — | USE |
| 25 | nonsub_matching_qualified_operators | Count of non-subscribed FOs qualified for notification. | 0 | — | USE |
| 26 | sub_available_matching_qualified_operators | Count of subscribed, available FOs qualified for notification. | 0 | — | USE |
| 27 | sub_va_matching_qualified_operators | Count of subscribed FOs with matching VT that qualified for notification. | 0 | — | USE |
