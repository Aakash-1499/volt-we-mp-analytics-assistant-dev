# 19_fact_leads

mp_analytics_core.fact_leads

**Owner:** Ekta

**Grain:** prospectid

**Short description:** Contains lead-level tracking for consigners, including prospect creation details, acquisition sources, assigned sales teams, and CRM outreach/engagement activities.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | prospectid | Prospect / lead ID linked to the consigner before they became a registered consigner_user_code (pre-signup identifier). | 599cb94a-f812-4e20-a799-cab2c0fc3187 | — | USE |
| 2 | prospect_id_created_time | Timestamp when the prospect record was first created. | 2026-08-05 11:22:25 | — | USE |
| 3 | prospect_id_created_date | Date when the prospect record was first created. | 2025-03-01 | — | USE |
| 4 | prospect_id_created_week | Week-start of the prospect's creation date. | 2025-02-23 | — | USE |
| 5 | prospect_id_created_month | Month-start of the prospect's creation date. | 2025-02-28 | — | USE |
| 6 | lead_source_detailed | Channel bucket, 8 values: App (Organic) 358,679; Field Sales 300,641; App (Paid) 104,556; Web (Paid) 77,489; Web (Organic) 69,501; Others; SEO; Paid. | App (Paid) | — | USE |
| 7 | source | Channel through which the ticket was raised (e.g., App, Call, Email). Also in ss_1_mp_system_tickets. | UAC | — | USE |
| 8 | utm_source | UTM parameter for campaign tracking (source) | PRO_App_InAppAction_DemandCreation_Mumbai_100326 | — | USE |
| 9 | consigner_user_code | Unique identifier of a consigner (CX / customer). WheelsEye internal code, typically starts with 'WE'.<br>It depicts the Unique code assigned to the consigner | WE5156752 | — | USE |
| 10 | signup_time | Signup timestamp stored as text — needs casting. Can precede lead creation. | 2026-05-07 20:12:01.585 | — | USE |
| 11 | signup_date | Date the consigner signed up. | 2026-05-07 | — | USE |
| 12 | signup_week | It defines the week of the signup date | 2026-05-04 | — | USE |
| 13 | signup_month | It defines the month of the signup date | 2026-04-30 | — | USE |
| 14 | assigned_sales_team | The current sales team aligned with the consigner: <br>FIELD SALES<br>INSIDE SALES<br>NOT ASSIGNED | INSIDE SALES | — | USE |
| 15 | assigned_sales_sub_team | The current sales sub team aligned with the consigner: <br>ONBOARDING<br>RETENTION<br>NOT ASSIGNED | ONBOARDING | — | USE |
| 16 | first_sales_team | Sales team prospect was assigned to the first time: INSIDE SALES, FIELD SALES, etc. | INSIDE SALES | — | USE |
| 17 | first_sales_sub_team | Sales sub team prospect was assigned to the first time: RETENTION, ONBOARDING, etc. | ONBOARDING | — | USE |
| 18 | first_sales_team_time | DO NOT USE | 2026-05-07 20:27:13.948 | — | DNU |
| 19 | first_sales_team_date | DO NOT USE | 2026-08-12 (= 13 Aug IST) | — | DNU |
| 20 | consigner_city | Do Not Use | NEW DELHI | — | DNU |
| 21 | consigner_state | It depicts the state of the consigner | NCR | — | USE |
| 22 | consigner_region | Consigner's resolved region (sales geography region).<br>It depicts the region of the consigner and can have three values :<br>R2 (Next 24 clusters)<br>R3 (ROI)<br>NCR<br>R1 (Top 5 clusters) | ROI | — | USE |
| 23 | consigner_state_segment | Consigner's state-level segment classification (sales geography segmentation).<br>Consigner region is extracted from the very first source in this priority - FIELD SALES>SIGNUP>VT>DEMAND>WEB | SIGNUP | — | USE |
| 24 | cx_potential | Consigner Potential as provided by Sales team | LP | — | USE |
| 25 | cx_business_category | Business Category provided by user during signup like<br>MANUFACTURER, TRADER, INDIVIDUAL, SERVICE PROVIDER, etc. | TRANSPORTER | — | USE |
| 26 | app_potential | Trip potential provided by user during signup | 20 | — | USE |
| 27 | cx_called_up_flag | 0/1 — dialled at least once | 1 | — | USE |
| 28 | cx_called_in_7_days_flag | 0/1 — first attempt within 7 days (SLA) | 1 | — | USE |
| 29 | cx_call_connected_flag | 0/1 — a call actually connected | 1 | — | USE |
| 30 | cx_meeting_flag | 0/1 — meeting logged. Can be 1 without a dial (field sales). | 1 | — | USE |
| 31 | cx_signup_post_meeting_flag | 0/1 — signed up after a meeting. 5.0% of all leads. | 0 | — | USE |
|  | ai_heard_via |  |  |  | USE |
