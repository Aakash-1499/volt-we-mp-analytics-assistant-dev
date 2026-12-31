# 43_fact_fo_segment

mp_analytics_core.fact_fo_segment

**Owner:** Gajinder

**Grain:** operator_code

**Short description:** Operator segment is defined on the basis of trip history. Only Trip FO exists in table

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. |  |  | USE |
| 2 | operator_segment | FO's journey stage by days since last trip (d) and trip group |  |  | USE |
| 3 | trip_count | Lifetime count of completed (TRIP_END) trips up to the score date. |  |  | USE |
| 4 | combined_risk_score | Operator risk score calculated on 45 days revenue and valid bid potential |  |  | USE |
| 5 | trip_group | <= 3 trips or > 3 trips: completed trips in the 60 days up to and including the last trip date. |  |  | USE |
| 6 | update_time | When operator_segment was last set or changed. |  |  | USE |
| 7 | last_trip_time | Timestamp of the consigner's most recent completed trip prior to (or as of) this demand |  |  | USE |
| 8 | return_rate | % Trip FO tends to trip again within 45 days |  |  | USE |
| 9 | last_consignment_time | datetime when last consignment was created |  |  | USE |
| 10 | reactivation_eligible | Flag (1/0/0.5) if FO is eligible for reactivation |  |  | USE |
