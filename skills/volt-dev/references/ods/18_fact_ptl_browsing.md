# 18_fact_ptl_browsing

mp_analytics_core.fact_ptl_browsing

**Owner:** Aniket

**Grain:** browsing_id

**Short description:** that table carries browsing_id as varchar, so cast. Also lane demand heatmaps, weight/service-type mix, and channel-wise funnel drop-off.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | browsing_time | Timestamp when the customer requested the PTL lane price quote. | 2025-04-03 05:59:43 | — | USE |
| 2 | browsing_id | Unique identifier generated when a customer requests a PTL lane price quote. | 163 | — | USE |
| 3 | consigner_user_code | Unique identifier of a consigner (CX / customer). WheelsEye internal code, typically starts with 'WE'.<br>It depicts the Unique code assigned to the consigner | WE7562357 | — | USE |
| 4 | uom | Unit of measurement for PTL package dimensions (width, height, length), typically INCH or CM. | CM | — | USE |
| 5 | width | PTL package width measured in uom units, stored as a decimal string. Typically 0.0 if dimensions are skipped. | 15.0 | — | USE |
| 6 | height | PTL package height measured in uom units, stored as a decimal string. Typically 0.0 if dimensions are skipped. | 12.0 | — | USE |
| 7 | length | PTL package length measured in uom units, stored as a decimal string. Typically 0.0 if dimensions are skipped. | 20.0 | — | USE |
| 8 | service_type | PTL service leg configuration (e.g., DOOR_TO_DOOR, WAREHOUSE_TO_WAREHOUSE, WAREHOUSE_TO_DOOR, DOOR_TO_WAREHOUSE). | DOOR_TO_DOOR | — | USE |
| 9 | pickup_pincode | 6-digit postal code (PIN) for the PTL pickup location | 201306 | — | USE |
| 10 | drop_pincode | 6-digit postal code (PIN) for the PTL drop location | 570016 | — | USE |
| 11 | requested_weight | Total weight of the PTL shipment in kg. | 352 | — | USE |
| 12 | request_quantity | DO NOT USE | 1 | — | DNU |
| 13 | appointmentrequired | Indicates whether an appointment slot is required for the PTL shipment (stored as a string boolean: true/false) | false | — | USE |
| 14 | topay | Indicates if freight charges are billed to the consignee upon PTL delivery (stored as a string boolean: true/false). | true | — | USE |
| 15 | insurance | Indicates if cargo insurance was opted for the PTL shipment (stored as a string boolean: true/false). | false | — | USE |
| 16 | materiallist | DO NOT USE | [{"length":15.0,"width":15.0,"height":15.0,"quantity":16}] | — | DNU |
| 17 | source | Channel through which the ticket was raised (e.g., App, Call, Email). Also in ss_1_mp_system_tickets. | WEB PORTAL | — | USE |
