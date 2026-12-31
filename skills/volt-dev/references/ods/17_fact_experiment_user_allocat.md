# 17_fact_experiment_user_allocat

mp_analytics_core.fact_experiment_user_allocation

**Owner:** Ekta

**Grain:** flow_type_config_id

**Short description:** Tracks the experiment variant allocations assigned to consigners for each active experiment.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | id | Unique identifier of a demand (indent / freight request) created by a consigner.<br>Commonly refer as demand_id | 311681 | — | USE |
| 2 | created | Epoch microseconds of source write. Basis of created_ts. | 1774027274257000 | — | USE |
| 3 | updated | <missing in Glossary> | 1774088180961936 | — | DNU |
| 4 | deleted | Filter is_deleted = false for live rows. | false | — | DNU |
| 5 | created_by | User who created the ticket. | bhim.singh@wheelseye.com | — | DNU |
| 6 | updated_by | User who last updated the ticket. | ptl@wheelseye.com | — | DNU |
| 7 | user_code | Identifier for any MP user : CX/FO/WE(internal WE user) | WE8414272 | — | USE |
| 8 | variant_id | Variant identifier per experiment. Used to tag Test and Control consigners in each experiment | 18 | — | USE |
| 9 | ts_ms | <missing in Glossary> | 1775736600873 | — | DNU |
| 10 | lsn | DO NOT USE | 0 | — | DNU |
| 11 | _event_time | DO NOT USE | 2026-04-09 06:40:00 | — | DNU |
| 12 | created_ts | Timestamp when price browsing happened | 2026-03-20 11:51:14.257 | — | DNU |
| 13 | dpyear | DO NOT USE(Use for Partition) | 2026 | — | DNU |
| 14 | dpmonth | DO NOT USE(Use for Partition) | 3 | — | DNU |
| 15 | dpday | DO NOT USE(Use for Partition) | 13 | — | DNU |
| 16 | dphour | DO NOT USE(Use for Partition) | 20 | — | DNU |
| 17 | dpymd | DO NOT USE(Use for Partition) | 20260320 | — | DNU |
| 18 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. | NULL | — | USE |
