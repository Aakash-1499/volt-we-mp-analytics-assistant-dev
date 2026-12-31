# 42_fact_interaction_topics

mp_analytics_core.fact_interaction_topics

**Owner:** Ekta

**Grain:** interaction_id + l1_issue

**Short description:** Issue labels (known and unknown) against each qualitative data point (calls/surveys) derived by DE

Columns

**#:** 1

| 2 | interaction_id | ID of the conversation the issue was found in. | SPARKTG-6b192e0eacdc7f834f09cfc3 | col_5 | USE |
| --- | --- | --- | --- | --- | --- |
| 3 | topic_id | ID of the issue in the issue list. | K41 |  | USE |
| 4 | issue_category | Known if the issue is in the known issue list, Unknown if not. | Known |  | USE |
| 5 | l1_issue | The broad issue, such as payment delayed. | fo_payment_delayed |  | USE |
| 6 | l2_issue | The specific issue, such as advance not received. | advance_not_received |  | USE |
| 7 | l3_issue | Extra details about the issue, such as the reason for a delay. | {"detail":"truck waiting 48 hours for unloading"} |  | USE |
| 8 | user_code | Identifier for any MP user : CX/FO/WE(internal WE user) | WE8037987 |  | USE |
| 9 | user_role | Consigner (CX) or fleet owner (FO). | FO |  | USE |
| 10 | interaction_at | When the conversation in which the issue was found took place. | 46365.31527777778 |  | USE |
| 11 | table_refreshed_on | Date the table was last refreshed. | 46383 |  | DNU |
