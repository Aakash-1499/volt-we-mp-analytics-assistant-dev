# 39_fact_user_feedback

mp_analytics_core.fact_user_feedback

**Owner:** Ekta

**Grain:** question_id+user_code+asked_at+answer_id

**Short description:** This table contains consigner or operator responses to NPS (score, reasons, comment), ratings, feedback, ticket/chat CSAT, placement/DR cancel reasons

Columns

| # | Column | Description | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | survey_type | Family of survey: NPS, rating, CSAT, exit reasons or app review. | Rating |  | USE |
| 2 | survey_subtype | The specific survey, such as trip rating or chat CSAT. | Trip_rating |  | USE |
| 3 | questionnaire_version | Version of the questionnaire. | v1 |  | USE |
| 4 | question_id | ID of the survey question. | NPS-Q1 |  | USE |
| 5 | answer_id | ID of the option or score the user chose. | NPS-Q1-A4 |  | USE |
| 6 | survey_free_text | Words the user typed as their survey answer, if any. | no one called me back |  | USE |
| 7 | user_code | Identifier for any MP user : CX/FO/WE(internal WE user) | WE8037987 |  | USE |
| 8 | user_role | Consigner (CX) or fleet owner (FO). | FO |  | USE |
| 9 | survey_asked_at | When the survey question was answered or shown. | 46357.427083333336 |  | USE |
| 10 | demand_id | Unique identifier of a demand created by a consigner. | 5446606 |  | USE |
| 11 | consignment_code | Unique code assigned to the consignment. | CN1234567 |  | USE |
| 12 | ticket_code | Unique code for the support ticket | T2245017 |  | USE |
| 13 | chat_session_id | Unique ID of a help chat session. | de702711-3800-4184-81e8-ba35650ce54b |  | USE |
| 14 | cancel_induced_party | For cancellations: who caused the cancellation. | CONSIGNER |  | USE |
| 15 | table_refreshed_on | Date the table was last refreshed. | 46383 |  | DNU |
