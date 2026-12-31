# 37_fact_chat_details

mp_analytics_core.fact_chat_details

**Owner:** Ekta

**Grain:** chat_message_id

**Short description:** This table contains all the unique chat messages that happened on the consigner and operator apps

Columns

| # | Column | Description | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | chat_message_id | Unique ID of a chat message. | 65f1c2a9e4b0a1b2c3d4e5f6 |  | USE |
| 2 | chat_session_id | Unique ID of a help chat session. | de702711-3800-4184-81e8-ba35650ce54b |  | USE |
| 3 | message_order | Position of the message in the chat: 1 is the first. | 1 |  | USE |
| 4 | message_sent_at | When the chat message was sent. | 46344.575694444444 |  | USE |
| 5 | user_code | Identifier for any MP user : CX/FO/WE(internal WE user) | WE8037987 |  | USE |
| 6 | message_sender_type | Who sent the chat message: the user, the bot or an agent. | USER |  | USE |
| 7 | message_text | What the chat message said: a tapped option, typed words or the bot's reply. | Delay in POD |  | USE |
| 8 | is_free_text | Yes if the chat message is words the user typed, not a tapped option. | 1 |  | USE |
| 9 | table_refreshed_on | Date the table was last refreshed. | 46383 |  | DNU |
