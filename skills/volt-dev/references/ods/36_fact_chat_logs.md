# 36_fact_chat_logs

mp_analytics_core.fact_chat_logs

**Owner:** Ekta

**Grain:** chat_session_id

**Short description:** This table contains all the unique chat sessions that happened on the consigner and operator apps and whether it resulted in a ticket creation or a call

Columns

| # | Column | Description | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | chat_session_id | Unique ID of a help chat session. | de702711-3800-4184-81e8-ba35650ce54b |  | USE |
| 2 | user_code | Identifier for any MP user : CX/FO/WE(internal WE user) | WE8037987 |  | USE |
| 3 | user_role | Consigner (CX) or fleet owner (FO). | FO |  | USE |
| 4 | related_trip_consigner_user_code | Code of the consigner whose trip the chat is about, when known. | WE1234567 |  | USE |
| 5 | consignment_code | Unique code assigned to the consignment. | CN1234567 |  | USE |
| 6 | trip_stage | Stage of the trip when the chat started, such as loading or in transit. | MP_UNLOADING |  | USE |
| 7 | chat_started_at | When the chat started. | 46344.575694444444 |  | USE |
| 8 | chat_last_message_at | When the last message in the chat was sent. | 46344.57638888889 |  | USE |
| 9 | issue_selected | The help menu option the user picked in the chat. | DELAY_POD |  | USE |
| 10 | has_free_text | Yes if the user typed their own words in the chat, not just tapped options. | 1 |  | USE |
| 11 | chat_outcome | How the chat ended: ticket raised, ended by the bot, abandoned, or still going. | TICKET_RAISED |  | USE |
| 12 | ticket_code | Unique code for the support ticket | T2245017 |  | USE |
| 13 | had_call | Yes if the user called support within 60 minutes after the chat. | 1 |  | USE |
| 14 | followup_call_log_id | The call the user made to support after the chat, if any. | SPARKTG-6b2a5152aded20ee3ea56f8f |  | USE |
| 15 | chat_rating | The user's rating of the chat: satisfied or not satisfied. | NOT_SATISFIED |  | USE |
| 16 | chat_rating_reasons | Reasons the user picked with their chat rating, such as delay in resolution or no updates. | DELAY_IN_RESOLUTION, NO_UPDATES |  | USE |
| 17 | chat_rating_comment | Words the user typed with their chat rating. | no one called me back |  | USE |
| 18 | table_refreshed_on | Date the table was last refreshed. | 46383 |  | DNU |
