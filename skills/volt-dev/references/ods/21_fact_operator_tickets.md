# 21_fact_operator_tickets

mp_analytics_core.fact_operator_tickets

**Owner:** Mohit

**Grain:** ticket_code

**Short description:** it consist all support tickets created for operators through App / Manual

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | ticket_code | Unique code for the support ticket | T1636426 | — | USE |
| 2 | trip_id | Unique identifier of the trip associated with the demand. | WE35392-2410953 | — | USE |
| 3 | description | Free-text complaint body, mostly Hinglish. | "Message : Do p o d Mili hai" | — | USE |
| 4 | issue_identified | Agent-assigned root cause — the analytically useful classification. Top: No Response from Customer, Balance Payment, Refund Amount in bank Account, Unloading Detention, Delay in Unloading, Extra Distance. | Balance Payment | — | USE |
| 5 | subject | <missing in Glossary> | MP_TRIP_END | — | USE |
| 6 | status | it shows the status of ticket (like - ACTIVE,HOLD,RESOLVED) | RESOLVED | — | USE |
| 7 | a_created | Creation timestamp stored as a string — must be cast. | 2026-01-08 09:49:57.713 | — | USE |
| 8 | hold_time | String timestamp of hold/pending-third-party. Usually NULL. | 2026-05-23 00:44:09.667 | — | USE |
| 9 | resolved_time | String timestamp of resolution; NULL while ACTIVE. | 2026-01-08 12:33:47.666 | — | USE |
| 10 | resolved_dur | Resolution duration in hours (floored). 0 for sub-hour. Range 0–8,232. | 2 | — | USE |
| 11 | created_by | User who created the ticket. | WE45945 | — | USE |
| 12 | assigned_to | Agent or team to whom the ticket is assigned. | sumit.y@wheelseye.com | — | USE |
| 13 | reporting_to | Escalation owner — usually a functional mailbox (aftertrip@, fo_kyc@, finance@, resolution_mp@). Good department proxy. | aftertrip@wheelseye.com | — | USE |
| 14 | updated_by | User who last updated the ticket. | mohd.arsh@wheelseye.com | — | USE |
| 15 | consigner_type | Classification of the consigner at time of demand (New / Repeat). | SME_HP | — | USE |
| 16 | a_hour | Hour-of-day 0–23 of creation — for shift/staffing analysis. | 9 | — | USE |
| 17 | a_date | Creation date, stored as IST calendar date at UTC-midnight offset. Compare on date parts. | 2026-01-07 (= 8 Jan IST) | — | USE |
| 18 | a_month | Month number 1–12. Peak Jul/Aug, trough Jan. | 1 | — | USE |
| 19 | a_week | ISO-style week number 1–52. | 2 | — | USE |
| 20 | r_date | Resolution date, same shifted convention. NULL if unresolved. | 2026-01-07 | — | USE |
| 21 | cmnt_first | String timestamp of the first agent comment — the first-response marker. | 2026-01-08 11:43:04.336 | — | USE |
| 22 | open_from | Days open, populated only for the small live backlog (NULL 99.5%). Contains negatives — treat with caution. | 12 | — | DNU |
| 23 | created_day | Day-of-month 1–31. | 8 | — | USE |
| 24 | day_chck | Creation-vs-reporting-day flag. Near-constant "previous" (111,728) vs "same_day" (70) — little value. | previous | — | DNU |
| 25 | rank_tkt | Dedupe rank. Filter rank_tkt = 1 to guarantee one row per ticket. | 1 | — | DNU |
| 26 | cmnt_diff | First-response time in minutes (a_created → cmnt_first). Mean ~401. | 7 | — | USE |
| 27 | cmnt_res_diff | Gap from first comment to resolution — unreliable: inconsistent units and negative values. Derive from timestamps instead. | 21 | — | USE |
| 28 | ticket_feedback | Feedback provided by consigner on ticket resolution. | SATISFIED | — | USE |
| 29 | ticket_feedback_reason | Reason for the rating. | NO_UPDATES | — | USE |
| 30 | resolved_by | Agent who actually resolved. Use this, not assigned_to, for productivity metrics. | mohd.arsh@wheelseye.com | — | USE |
| 31 | ticket_id | <missing in Glossary> | 1676122 | — | USE |
