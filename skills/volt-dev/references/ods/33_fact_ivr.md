# 33_fact_ivr

mp_analytics_core.fact_ivr

**Owner:** Ekta

**Grain:** id (one row per IVR call request)

**Short description:** A call-level table of automated IVR (Sanchar AI) calls made to consigners about a specific demand / consignment. It carries who was called, OD city, whether the request reached the IVR vendor (status, http_status, api_status), the final call outcome and talk time.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | id | Unique identifier of a demand (indent / freight request) created by a consigner.<br>Commonly refer as demand_id | 228598 | — | USE |
| 2 | deleted | Filter is_deleted = false for live rows. | False | — | DNU |
| 3 | phone_number | Masked Phone number called | aa37b724…2090880 (64-char hash) | — | USE |
| 4 | origin | Origin city of the demand the call was about | north delhi | — | USE |
| 5 | destination | Destination city of the demand the call was about | mehsana | — | USE |
| 6 | user_code | Identifier for any MP user : CX/FO/WE(internal WE user) | WE9475653 | Same data as consigner_user_code - canonical name: consigner_user_code | USE |
| 7 | service_name | Internal service that triggered the call. Always 'vasooli' (consigner service); ignore 1 test row. | vasooli | — | USE |
| 8 | analytics_label | JSON context of the call: demandId and consignmentId | {"demandId": "5258275", "consignmentId": "2811535"} | — | USE |
| 9 | callback_topic | Callback topic configured for the call. Always NULL in practice | (NULL) | — | DNU |
| 10 | status | Demand status: EXPIRED (closed without a trip), FULFILLED (trip started), PENDING (active, searching vehicle). Consider all values by default. | SENT | — | USE |
| 11 | http_status | HTTP code returned by the IVR vendor API: 200 (98.3%), 404 (1.7%), 0/400/502 (rare). | 200 | — | USE |
| 12 | api_status | Vendor API acknowledgement status: queued, or NULL when the request failed. | queued | — | USE |
| 13 | response_message | Vendor API response message (e.g. done). | done | — | USE |
| 14 | execution_id | Vendor execution / run ID of the call. Use to trace a call with the IVR vendor. | 24bdbdb2-6f5c-4a40-a9e2-d513a89dba75 | — | USE |
| 15 | error_message | Error text when the call request failed (status = FAILED); NULL otherwise. | (NULL) | — | USE |
| 16 | raw_response | Full JSON response returned by the IVR vendor API (status, message, execution_id, run_id). No PII. | {"status":"queued","message":"done","execution_id":"24bdbdb2-…","run_id":"24bdbdb2-…"} | — | USE |
| 17 | created_at | Datetime when row of the table is created | 1793916455372758 | — | DNU |
| 18 | updated_at | <missing in Glossary> | 1793916755461852 | — | DNU |
| 19 | agent_id | ID of the IVR voice agent / flow used for the call (3 distinct agents). | 07354461-46bd-4c41-9411-3f058068553e | — | USE |
| 20 | ts_ms | <missing in Glossary> | 1793916755462 | — | DNU |
| 21 | lsn | DO NOT USE | 169315083519912 | — | DNU |
| 22 | _event_time | DO NOT USE | 46331.925405092596 | — | DNU |
| 23 | created_ts | Timestamp when price browsing happened | 46331.92193287037 | — | USE |
| 24 | dpyear | DO NOT USE(Use for Partition) | 2026 | — | DNU |
| 25 | dpmonth | DO NOT USE(Use for Partition) | 11 | — | DNU |
| 26 | response_status | Final call outcome: completed (43%), busy (36%), no-answer (14%), failed, call-disconnected, in-progress states; NULL/blank ~6%. Use this for connect rate. | completed | — | USE |
| 27 | duration | Total duration of ticket lifecycle from creation to resolution (seconds). | 11 | — | USE |
