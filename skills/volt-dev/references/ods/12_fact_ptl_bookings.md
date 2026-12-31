# 12_fact_ptl_bookings

mp_analytics_core.fact_ptl_bookings

**Owner:** Aniket

**Grain:** demand_id

**Short description:** Demand-to-delivery fact for PTL bookings. Carries the consigner, lane, transporter/consignment, manifest status, money, and the full timestamp + ETA-breach chain.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | consigner_name | Business name of the consigner — variant of customer_name. | cosmos eco friends | — | USE |
| 2 | consigner_user_code | Unique identifier of a consigner (CX / customer). WheelsEye internal code, typically starts with 'WE'.<br>It depicts the Unique code assigned to the consigner | WE4634228 | — | USE |
| 3 | browsing_id | Unique identifier generated when a customer requests a PTL lane price quote. | 178807 | — | USE |
| 4 | demand_time | Exact timestamp when the demand was created. | 2024-10-10 18:09:25.273 | — | USE |
| 5 | demand_id | Unique identifier of a demand created by a consigner. | 2674174 | — | USE |
| 6 | demand_status | Status of the demand (e.g.,PENDING<br>FULFILLED<br>EXPIRED). | FULFILLED | — | USE |
| 7 | consignment_code | Unique code assigned to the consignment. | WE35392-2197975 | — | USE |
| 8 | consignment_id | Unique identifier of the consignment. | 2197975 | — | USE |
| 9 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. | WE5475326 | — | USE |
| 10 | transporter_name | Name of the transporter / driver executing the trip. | DP WORLD | — | USE |
| 11 | lr_number | Lorry Receipt / docket number. 40,120 distinct — only once manifested, so NULL on expired demands. | 1301526501 | — | USE |
| 12 | in_transit_time | Timestamp when the shipment moved to In-Transit. | 2024-10-11 05:14:44 | — | USE |
| 13 | at_unloading_time | Timestamp when the vehicle arrived at the unloading point. | 2024-10-17 03:55:37 | — | USE |
| 14 | trip_end_time | Timestamp when the trip officially ended. | 2024-10-16 15:31:00 | — | USE |
| 15 | requested_pickup_eta | Pickup slot requested at demand creation. Clusters on 03:30 / 08:30 / 18:30 boundaries. | 2024-10-07 08:30:00 | — | USE |
| 16 | pd_remarks_time | When the pickup-done remark was logged; equals pickup_done_time. | 2024-10-08 19:12:38 | — | USE |
| 17 | pp_reason | Free-text ops remark on pickup status, tagged with #PD markers, often naming the carrier. Casing/spacing inconsistent. | WE35392-2196333 : #PD For DP by porter | — | USE |
| 18 | pickup_done_time | Actual pickup completion — drives the ETA-diff columns. | 2024-10-11 05:14:44 | — | USE |
| 19 | latest_pickup_eta | Most recent re-promised pickup ETA; equals requested when unrevised. | 2026-06-09 06:30:00 | — | USE |
| 20 | original_delivery_eta | Delivery ETA originally committed at booking. | 2024-10-07 03:00:00 | — | USE |
| 21 | latest_delivery_eta | Most recent revised delivery ETA. NULL if never progressed. | 2024-10-11 05:14:44 | — | USE |
| 22 | ptl_trip_rank | Sequence of this PTL trip for the consigner (0 = first). Range 0–2,952; steep decay. | 3 | — | USE |
| 23 | cx_segments_ptl | Tenure segment: 4+ (42,495), New (8,037), 1-4 (4,850). | 1-4 | — | USE |
| 24 | requested_pickup_eta_diff | Signed days late vs requested pickup ETA. Range −364 to 12,466 (dirty tail). | 3 | — | USE |
| 25 | latest_pickup_eta_diff | Same vs revised ETA. Identical distribution — pickup ETAs are rarely revised in practice. | 3 | — | USE |
| 26 | original_delivery_eta_diff | Signed days late vs original delivery promise. Range −357 to 402, mean 6. | 9 | — | USE |
| 27 | latest_delivery_eta_diff | Days late vs revised delivery ETA. Range −180 to 198, mean 4 — tighter, as expected after re-promising. | 5 | — | USE |
| 28 | topay_flag | 1 if the demand is To-Pay (consignee pays at delivery); 0 if pre-paid. | 1 | — | USE |
| 29 | selected_transporter_name | Carrier the consigner selected at booking, mixed case (vs upper-cased actual). NULL 33,628. Casing duplicates exist (DP World vs Dp World). | Lalji Mulji | — | USE |
| 30 | manifested | Boolean-as-string: false (15,340), true (2,969), NULL (37,073 older rows). | false | — | USE |
| 31 | loading_pincode | 6-digit origin PIN. Concentrated in Delhi-NCR (201009, 201301, 110041, 201306). | 122004 | — | USE |
| 32 | unloading_pincode | 6-digit destination PIN. Far more dispersed — consistent with hub-to-many PTL distribution. | 751010 | — | USE |
| 33 | source | Channel through which the ticket was raised (e.g., App, Call, Email). Also in ss_1_mp_system_tickets. | ODIN | — | USE |
