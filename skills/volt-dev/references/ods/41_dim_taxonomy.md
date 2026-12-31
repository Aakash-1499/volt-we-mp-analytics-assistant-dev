# 41_dim_taxonomy

mp_analytics_core.dim_taxonomy

**Owner:** Ekta

**Grain:** topic_id

**Short description:** List of known issues that we want to lookup in the qualitative data points (calls/chats/surveys/tickets)

Columns

**#:** 1

| 2 | issue_category | Known if the issue is in the known issue list, Unknown if not. | Known | col_5 | USE |
| --- | --- | --- | --- | --- | --- |
| 3 | pod | Product team that owns the issue. | Supply |  | USE |
| 4 | issue_user_type | Whose issue it is: consigner (CX) or fleet owner (FO). | FO |  | USE |
| 5 | l1_issue | The broad issue, such as payment delayed. | fo_payment_delayed |  | USE |
| 6 | l2_issue | The specific issue, such as advance not received. | advance_not_received |  | USE |
| 7 | l3_issue | Extra details about the issue, such as the reason for a delay. | {"detail":"truck waiting 48 hours for unloading"} |  | USE |
| 8 | issue_valid_from | Date the issue was added to the issue list. Optional. | 46360 |  | USE |
| 9 | issue_valid_to | Date the issue was retired from the issue list. Empty if still in use. Optional. |  |  | USE |
| 10 | table_refreshed_on | Date the table was last refreshed. | 46383 |  | DNU |
