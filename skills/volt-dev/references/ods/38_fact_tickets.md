# 38_fact_tickets

mp_analytics_core.fact_tickets

**Owner:** Ekta

**Grain:** ticket_code

**Short description:** Every support ticket raised for consigners and operators in last 12 months with ticket owner, issue description, assigned agent, resolution, etc.

Columns

| # | Column | Description | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | ticket_code | Unique code for the support ticket | T2245017 |  | USE |
| 2 | user_code | Identifier for any MP user : CX/FO/WE(internal WE user) | WE8037987 |  | USE |
| 3 | user_role | Consigner (CX) or fleet owner (FO). | FO |  | USE |
| 4 | business_type | FTL/PTL | FTL |  | USE |
| 5 | consignment_code | Unique code assigned to the consignment. | CN1234567 |  | USE |
| 6 | ticket_raised_by | Who raised the ticket: the user themselves (SELF) or an agent on their behalf (AGENT). | SELF |  | USE |
| 7 | chat_session_id | Unique ID of a help chat session. | de702711-3800-4184-81e8-ba35650ce54b |  | USE |
| 8 | ticket_created_at | When the ticket was raised. | 46344.57638888889 |  | USE |
| 9 | ticket_subject | Broad group of the ticket's issue. | MP_UNLOADING |  | USE |
| 10 | ticket_sub_issue | The specific issue on the ticket. | Delay in POD |  | USE |
| 11 | is_right_category | Consigner tickets: Yes if the agent agreed the category the user picked was right. | Yes |  | USE |
| 12 | ticket_description | The ticket's issue in words: what the user typed, or the agent's summary if an agent raised it. | party is saying, no receiving required |  | USE |
| 13 | has_user_text | Yes if the ticket description is the user's own words, not blank, form fields or standard text. | 1 |  | USE |
| 14 | ticket_status | Current state of the ticket, such as open or resolved. | RESOLVED |  | USE |
| 15 | assigned_to_user_code | Code of the agent the ticket is assigned to. | WE1234567 |  | USE |
| 16 | resolved_by_user_code | Code of the agent who resolved the ticket. | WE1234567 |  | USE |
| 17 | ticket_resolved_at | When the ticket was resolved. | 46345.583333333336 |  | USE |
| 18 | ticket_resolution_minutes | Minutes from the ticket being raised to it being resolved. | 540 |  | USE |
| 19 | ticket_last_comment | The latest note an agent added on the ticket. | advance done |  | USE |
| 20 | ticket_second_last_comment | The note an agent added before the latest one on the ticket. | infrm payment team |  | USE |
| 21 | ticket_feedback | Feedback provided by consigner on ticket resolution. | SATISFIED |  | USE |
| 22 | ticket_feedback_reason | Reason for the rating. | Issue resolved |  | USE |
| 23 | table_refreshed_on | Date the table was last refreshed. | 46383 |  | DNU |
