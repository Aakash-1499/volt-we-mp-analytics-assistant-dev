# 44_fact_cx_product_subscription_orders

mp_analytics_core.fact_cx_product_subscription_orders

**Owner:** Bharat

**Grain:** order_id

**Short description:** An order-level fact table of consigner (CX) product subscription orders, currently VIP Pass purchases and renewals. Each row is one order request with its type (PURCHASE / RENEW), source (APP / ODIN), status (CREATED / EXECUTED / CANCELLED), cancel reason, billing flags (credit billed, TDS opted), link to the demand that triggered it, and the previous and resulting subscription. Source is vasooli_user_plan_order (Debezium CDC), refreshed in full on every run. Join subscription_id to fact_cx_product_subscriptions for the subscription itself. Money columns and CDC lineage columns are intentionally not carried.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | order_id | Unique identifier of the subscription order (primary key). | 1231 | Renamed from id | USE |
| 2 | consigner_user_code | Unique identifier of a consigner (CX / customer). WheelsEye internal code, typically starts with 'WE'.<br>It depicts the Unique code assigned to the consigner | WE7672177 | Renamed from user_code | USE |
| 3 | product_offering_id | Unique identifier of the product offering (primary key). | 7 | Renamed from plan_id | USE |
| 4 | product_category | Product family of the offering. | VIP_PASS | Renamed from category | USE |
| 5 | order_type | Kind of order: PURCHASE (new pass) or RENEW (renewal of an earlier subscription). | RENEW | Renamed from operation | USE |
| 6 | order_status | State of the order: CREATED (placed, not yet executed), EXECUTED (subscription created) or CANCELLED. | EXECUTED | Renamed from status | USE |
| 7 | order_source | Channel the order came from: APP (consigner app) or ODIN (internal tool). | APP | Renamed from source | USE |
| 8 | order_cancel_reason | Reason the order was cancelled, e.g. REMOVED_FROM_TRIP, CARRYING_TRIP_LOST. NULL when not cancelled. | (NULL) | Renamed from cancel_reason | USE |
| 9 | demand_id | Unique identifier of a demand created by a consigner. | 5487939 | — | USE |
| 10 | previous_subscription_id | Subscription being renewed. NULL for PURCHASE orders. | 4889 | — | USE |
| 11 | subscription_id | Unique identifier of the subscription. | 5780 | Renamed from result_subscription_id | USE |
| 12 | future_charge_id | Identifier of the charge raised for the order. | 75060 | — | USE |
| 13 | is_credit_billed | Order billed on credit (1 = Yes, 0 = No). | True | Renamed from credit_billed; booleans use is_ prefix | USE |
| 14 | is_tds_opted | Consigner opted to deduct TDS on the order (1 = Yes, 0 = No). | False | Renamed from tds_opted; booleans use is_ prefix | USE |
| 15 | is_deleted | Soft-delete flag (1 = Yes, 0 = No). Filter is_deleted = false for live rows. | False | Renamed from deleted; booleans use is_ prefix | USE |
| 16 | created_at | Datetime when row of the table is created | 46371.584027777775 | Renamed from created; timestamps use _at | USE |
| 17 | updated_at | <missing in Glossary> | 46371.59444444445 | Renamed from updated; timestamps use _at | USE |
| 18 | order_expires_at | Timestamp after which the order lapses if not executed (UTC, truncated to the minute). | 46378.584027777775 | Renamed from expires_at | USE |
| 19 | order_executed_at | Timestamp when the order was executed and the subscription created. NULL until EXECUTED (UTC, truncated to the minute). | 46371.59444444445 | Renamed from executed_at | USE |
| 20 | created_by | User who created the ticket. | WE7672177 | — | USE |
| 21 | updated_by | User who last updated the ticket. | system | — | USE |
| 22 | metadata_json | JSON extras for the offering, e.g. the tier (SILVER / GOLD). Tier labels do not always match the name. | {"gstNumber": "***", "legalName": "***", "tanNumber": "***", ...} | Renamed from metadata; JSON-in-string uses _json | DNU |
