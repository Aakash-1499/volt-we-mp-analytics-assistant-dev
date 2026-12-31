# 7_fact_demand_opsearch_operator_summary

mp_analytics_core.fact_demand_opsearch_operator_summary

**Owner:** Gajinder

**Grain:** demand_id, operator_code

**Short description:** Stores the output of the opsearch model at demand × operator grain. The model determines probability of each operator within 120km of demand origin fulfilling it. Only saves top operators (predetermined count). Used to evaluate per-operator supply probability and notification eligibility.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | demand_id | Unique identifier of a demand created by a consigner. | 4508793 | — | USE |
| 2 | demand_date | Date the demand was created (day-truncated from demand_time). | 2026-05-25 11:31:00 | — | USE |
| 3 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. | WE3506795 | operator_code | USE |
| 4 | totalscore | This is model score and refered as probability of operator to place vehicle. | 3394.1 | — | USE |
| 5 | distance | Distance between operator and demand origin. | 23.81 | — | USE |
| 6 | latest_opsearch_date | Datetime at which latest opsearch executed wrt demand_id.<br>Opsearchruns again in case of backout. | 2026-05-25 11:31:00 | — | USE |
| 7 | opsearch_rnk | Rank of operator in opsearch on the basis of opsearch score. | 1331 | — | USE |
| 8 | subscription_status | Operator subsction status.<br>1 = Subscribed<br>0 = Not Subscribed | 1 | — | USE |
| 9 | fo_availability | Opeator's any vehicle is available for the day when opsearch executed<br>1 = Available<br>0 = Not Available | 0 | — | USE |
| 10 | veh_availability | Opeator's any vehicle matching with requested VT is available for the day when opsearch executed<br>1 = Available<br>0 = Not Available | 0 | — | USE |
| 11 | matching_qualified | Operator is qualified for notification<br>1 = Notification will be sent<br>0 = Notification will not be sent | 0 | — | USE |
