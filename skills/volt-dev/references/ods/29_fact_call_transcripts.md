# 29_fact_call_transcripts

mp_analytics_core.fact_call_transcripts

**Owner:** Ekta

**Grain:** call_log_id - one row per SAMPLED call

**Short description:** Call transcripts (speech-to-text) with user codes and roles.

Columns

| # | Column | Description | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | call_log_id | Unique ID of a call: the calling system's name followed by its own call ID. | MCUBE-fc00818f-e3e8-11f1-97d1-06c00c075c11 | — | USE |
| 2 | caller_user_code | Code of the person who made the call. | WE2827925 | — | USE |
| 3 | caller_role | Who made the call: consigner (CX), fleet owner (FO) or WheelsEye staff (WE). | CX | — | USE |
| 4 | receiver_user_code | Code of the person who received the call. | WE9278617 | — | USE |
| 5 | receiver_role | Who received the call: consigner (CX), fleet owner (FO) or WheelsEye staff (WE). | WE | — | USE |
| 6 | call_at | When the call started. | 46345.072222222225 | UTC - add 5:30 for IST: col + INTERVAL '330 minutes' | USE |
| 7 | call_duration_sec | Length of call in secs | 39.08 | — | USE |
| 8 | transcript_text | The full call conversation as text, turn by turn. | speaker_0: Hello. \| speaker_1: हां जी, नमस्कार sir. \| ... | — | USE |
| 9 | transcript_length | Number of characters in the call text. | 816 | — | USE |
| 10 | table_refreshed_on | Date the table was last refreshed. |  |  | DNU |
