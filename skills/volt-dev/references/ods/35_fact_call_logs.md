# 35_fact_call_logs

mp_analytics_core.fact_call_logs

**Owner:** Ekta

**Grain:** call_log_id

**Short description:** This tables contains all the call logs that happened between Consigner and Operator or Consigner and Internal User or Operator and Internal User

Columns

| # | Column | Description | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | call_log_id | Unique ID of a call: the calling system's name followed by its own call ID. | MCUBE-2be2f174-c210-11f1-97d1-06c00c075c11 |  | USE |
| 2 | caller_user_code | Code of the person who made the call. | WE2827925 |  | USE |
| 3 | caller_role | Who made the call: consigner (CX), fleet owner (FO) or WheelsEye staff (WE). | CX |  | USE |
| 4 | receiver_user_code | Code of the person who received the call. | WE2827925 |  | USE |
| 5 | receiver_role | Who received the call: consigner (CX), fleet owner (FO) or WheelsEye staff (WE). | WE |  | USE |
| 6 | call_direction | Whether the call was inbound or outbound from Wheelseye point of view | inbound |  | USE |
| 7 | call_at | When the call started. |  |  | USE |
| 8 | is_call_answered | Flag (1/0) if call was answered | 1 |  | USE |
| 9 | call_duration_sec | Length of call in secs | 120 |  | USE |
| 10 | demand_id | Unique identifier of a demand created by a consigner. | 5446606 |  | USE |
| 11 | consignment_code | Unique code assigned to the consignment. | CN1234567 |  | USE |
| 12 | chat_session_id | Unique ID of a help chat session. | de702711-3800-4184-81e8-ba35650ce54b |  | USE |
| 13 | ticket_code | Unique code for the support ticket | T2245017 |  | USE |
| 14 | table_refreshed_on | Date the table was last refreshed. | 46383 |  | DNU |
