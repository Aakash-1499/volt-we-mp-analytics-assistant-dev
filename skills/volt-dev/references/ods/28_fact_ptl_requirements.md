# 28_fact_ptl_requirements

mp_analytics_core.fact_ptl_requirements

**Owner:** Aniket

**Grain:** browsing_id (one price check; unique)

**Short description:** PTL funnel fact from price check to delivery. There is one row per PTL price check (from Jan 2026), plus extra rows for ODIN demands that had no price check (browsing_id = D/<demand_id>). Each row is flagged through requirement → demand (including would-be demands, B/ ids) → placement → pickup → trip → delivered. This is the canonical source for PTL requirement and conversion metrics, so use it instead of rebuilding from fact_ptl_browsing. Count requirements with sum(requirement_flag), never by counting rows. Funnel flags are filled only where requirement_flag = 1. Apply use_for_demand_funnel = 1 to the demand steps, always split by channel, and exclude BULK_UPLOAD from conversion rates.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description | Sample | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | browsing_id | Unique identifier generated when a customer requests a PTL lane price quote. | 496714 |  | USE |
| 2 | demand_id | Unique identifier of a demand created by a consigner. | 5192584 |  | USE |
| 3 | consigner_user_code | Unique identifier of a consigner (CX / customer). WheelsEye internal code, typically starts with 'WE'.<br>It depicts the Unique code assigned to the consigner | WE8308309 |  | USE |
| 4 | channel | APP (includes consignor web), WEB PORTAL, ODIN, BULK_UPLOAD, UNKNOWN. | APP· WEB PORTAL · ODIN |  | USE |
| 5 | requirement_source | PRICE_CHECK, MANUAL, NO_PRICE_CHECK_LINK, EXTRA_DEMAND. | PRICE_CHECK · MANUAL · NO_PRICE_CHECK_LINK · EXTRA_DEMAND |  | USE |
| 6 | booking_platform | Platform the booking was placed on. Blank when there is no booking, so it can’t split unbooked rows. | CONSIGNER_APP  · IOS  · CONSIGNER_WEB  · WEB_PORTAL |  | USE |
| 7 | price_check_time | Price-check time, in IST. | 46322.37569444445 |  | USE |
| 8 | month | YYYY-MM of price_check_time. | 46296 |  | USE |
| 9 | pickup_pincode | 6-digit postal code (PIN) for the PTL pickup location | 302021 |  | USE |
| 10 | drop_pincode | 6-digit postal code (PIN) for the PTL drop location | 201301 |  | USE |
| 11 | requested_weight | Total weight of the PTL shipment in kg. | 15 |  | USE |
| 12 | requirement_flag | 1 on exactly one row per requirement. A requirement is a consignor’s price checks on the same lane with gaps under 30 minutes, kept only if it was booked, came from portal/bulk/ODIN, changed the prefill, or tapped continue. 0 = edit trail or idle visit. | 1 , 0 |  | USE |
| 13 | demand_flag | 1 = actual or would-be demand (always trustworthy). 0 = no demand, trustworthy only where use_for_demand_funnel = 1. NULL = can’t tell. For real demands only, add demand_id not like 'B/%'. | 1 , 0 |  | USE |
| 14 | demand_source | How the demand is known. BACKEND_DEMAND and BOOKED_OLD_FLOW are real demands; EVENT_PRIMARY and EVENT_FALLBACK are backfilled from app events. | NOT_A_REQUIREMENT · NO_DEMAND_SIGNAL  · BOOKED_OLD_FLOW · EVENT_PRIMARY  · BACKEND_DEMAND  · NOT_MEASURABLE  · MANUAL_NO_PRICE_CHECK  · EVENT_FALLBACK |  | USE |
| 15 | coverage_tier | How completely the would-be-demand event was tracked for this channel and month (RELIABLE ≥90%, PARTIAL 60–90%, NOT_MEASURABLE <60%). Not a supply metric. | RELIABLE  · TOO_FEW_TO_JUDGE  · PARTIAL  · NOT_MEASURABLE  · NOT_APPLICABLE · NO_OLD_FLOW_BOOKINGS |  | USE |
| 16 | use_for_demand_funnel | 1 = demand 0s are reliable. Apply it only to requirement → demand → placement steps. Today it excludes app Jan–May. | 1  , 0 |  | USE |
| 17 | is_new_flow | 1 = demand created at transporter select (new flow); 0 = created at Pay & Book (old flow). | 1  , 0 |  | USE |
| 18 | demand_time | Exact timestamp when the demand was created. | 46322.375925925924 |  | USE |
| 19 | placement_flag | 1 = vehicle placed. | 15281 |  | USE |
| 20 | pickup_flag | 1 = picked up; this is how the POD defines PTL acquisition. | 11283 |  | USE |
| 21 | delivered_flag | 1 = trip ended. | 10895 |  | USE |
| 22 | trip_flag | Indicates if the demand resulted in a trip (1 = Yes, 0 = No) | 11131 |  | USE |
| 23 | data_upto | Data is complete up to this time. Use it only to check freshness. | 46322.415972222225 |  | DNU |
