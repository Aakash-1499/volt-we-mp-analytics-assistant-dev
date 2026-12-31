# 11_fact_cx_tickets

mp_analytics_core.fact_cx_tickets

**Owner:** Mohit

**Grain:** ticket_code

**Short description:** Support tickets raised by or for consigners. Captures ticket lifecycle (created → assigned → resolved), TAT metrics, issue categorization (right_cat, right_subject, sub_issue), and consigner feedback. Used for CX ops SLA tracking and issue root-cause analysis.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | ticket_id | <missing in Glossary> | 1917184 | — | USE |
| 2 | ticket_code | Unique code for the support ticket | TKT-20251119-001 | — | USE |
| 3 | ticket_created_time | Timestamp when the support ticket was created. | 2025-11-19 10:00:00 | — | USE |
| 4 | kam | Key Account Manager assigned to handle this ticket. | rahul.sharma@wheelseye.com | — | USE |
| 5 | assigned_to | Agent or team to whom the ticket is assigned. | cx_ops_team | — | USE |
| 6 | source | Channel through which the ticket was raised (e.g., App, Call, Email). Also in ss_1_mp_system_tickets. | App | — | USE |
| 7 | subject | <missing in Glossary> | PAYMENTS & CHARGES ISSUES | — | USE |
| 8 | description | Free-text complaint body, mostly Hinglish. | "As per driver dusra vehicle jaayega but gaadi maalik number update nahi kar raha hai..." | — | USE |
| 9 | context | Contextual metadata or notes associated with the ticket. | "Payment. Map" | — | USE |
| 10 | created_by | User who created the ticket. | neeraj.kumar@wheelseye.com / WE4687764 | — | USE |
| 11 | right_issue | Corrected sub-issue after QA audit | VEHICLE NUMBER DIFFERENT | — | USE |
| 12 | consignment_code | Unique code assigned to the consignment. | WE35392-2560793 | — | USE |
| 13 | right_cat | Correct/validated category of the ticket issue (post-ops review). | DELAY | — | USE |
| 14 | right_subject | Correct/validated subject of the ticket issue (post-ops review). | LOADING DELAY | — | USE |
| 15 | sub_issue | Sub-category of the ticket issue | DELAY_AT_LOADING | — | USE |
| 16 | status | it shows the status of ticket (like - ACTIVE,HOLD,RESOLVED) | Resolved | — | USE |
| 17 | ticket_feedback | Feedback provided by consigner on ticket resolution. | SATISFIED | — | USE |
| 18 | tat | Turnaround time for ticket resolution (hours/days). | 2.5 | — | USE |
| 19 | duration | Total duration of ticket lifecycle from creation to resolution (seconds). | 9000 | — | USE |
| 20 | resolve_dif | Difference between target SLA and actual resolution time (positive = breached). | -0.5 | — | USE |
| 21 | tat_resolve_cat | Bucketed TAT resolution category (e.g., within SLA, 1-day breach). Also in ss_1_consignerservice_stats_table_pms. | 1 | — | USE |
| 22 | demand_id | Unique identifier of a demand created by a consigner. | 4605454 | — | USE |
| 23 | resolve_time | Timestamp when the ticket was resolved. Also in ss_1_mp_system_tickets. | 2025-11-19 12:30:00 | — | USE |
| 24 | workflow | MP_CONSIGNER_TICKET (114,125), PTL_CONSIGNER_USER_TICKET (7,167), PTL_CONSIGNER_TICKET (276). | MP_CONSIGNER_TICKET | — | USE |
| 25 | business_type | FTL/PTL | FTL | — | USE |
