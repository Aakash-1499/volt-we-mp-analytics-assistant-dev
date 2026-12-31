# 22_fact_system_alerts

mp_analytics_core.fact_system_alerts

**Owner:** Mohit

**Grain:** Ticket code

**Short description:** it consist all internal tickets/alerts created by system for trip management / flags

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | ticket_id | <missing in Glossary> | 1962141 | — | USE |
| 2 | ticket_code | Unique code for the support ticket | T1922445 | — | USE |
| 3 | subject | <missing in Glossary> | POD_DAMAGE | — | USE |
| 4 | context | Contextual metadata or notes associated with the ticket. | "The operator has a outstanding recovery of Rs.-50.01" | — | USE |
| 5 | description | Free-text complaint body, mostly Hinglish. | "The operator has a outstanding recovery of Rs.-890.51" | — | USE |
| 6 | status | it shows the status of ticket (like - ACTIVE,HOLD,RESOLVED) | ACTIVE | — | USE |
| 7 | created | Epoch microseconds of source write. Basis of created_ts. | 2026-07-05 15:34:35.618 | — | USE |
| 8 | updated | <missing in Glossary> | 2026-08-12 12:33:47.310 | — | DNU |
| 9 | created_by | User who created the ticket. | SYSTEM | — | USE |
| 10 | updated_by | User who last updated the ticket. | ashish.kr@wheelseye.com | — | USE |
| 11 | source | Channel through which the ticket was raised (e.g., App, Call, Email). Also in ss_1_mp_system_tickets. | SYSTEM | — | USE |
| 12 | demand_id | Unique identifier of a demand created by a consigner. | 0 | — | USE |
| 13 | consignment_code | Unique code assigned to the consignment. | WE35392-2588877 | — | USE |
| 14 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. | WE7117273 | — | USE |
| 15 | resolve_time | Timestamp when the ticket was resolved. Also in ss_1_mp_system_tickets. | 2026-08-12 12:33:47 | — | USE |
| 16 | assigned_to | Agent or team to whom the ticket is assigned. | damage@wheelseye.com | — | USE |
