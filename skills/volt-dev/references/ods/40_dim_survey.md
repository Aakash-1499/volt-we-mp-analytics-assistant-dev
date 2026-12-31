# 40_dim_survey

mp_analytics_core.dim_survey

**Owner:** Ekta

**Grain:** question_id + answer_id

**Short description:** The survey template:a question, its type and description

Columns

| # | Column | Description | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | survey_type | Family of survey: NPS, rating, CSAT, exit reasons or app review. | Rating | — | USE |
| 2 | survey_subtype | The specific survey, such as trip rating or chat CSAT. | Trip_rating |  | USE |
| 3 | questionnaire_version | Version of the questionnaire. | v1 |  | USE |
| 4 | question_id | ID of the survey question. | NPS-Q1 |  | USE |
| 5 | question_description | The survey question as asked. | Rate your trip (1-5) |  | USE |
| 6 | question_selection_type | How the user answers the question: a score, one option, several options or typed words. | single_select |  | USE |
| 7 | answer_id | ID of the option or score the user chose. | NPS-Q1-A4 |  | USE |
| 8 | answer_description | Answer options | DELAY_IN_RESOLUTION |  | USE |
| 9 | questionnaire_added_on | Date the questionnaire was added | 46329 |  | USE |
| 10 | table_refreshed_on | Date the table was last refreshed. | 46383 |  | DNU |
