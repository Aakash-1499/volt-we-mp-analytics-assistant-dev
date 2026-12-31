# 26_fact_demands

mp_analytics_core.fact_demands

**Owner:** Gajinder

**Grain:** demand_id

**Short description:** A demand-level fact table capturing the full lifecycle of a consigner's demand — creation, DR, placement, and trip outcome — across lane, consigner, vehicle-type, special-request, and pricing dimensions. It is serving as the master base for placement, fulfilment, and pricing dashboards.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | demand_id | Unique identifier of a demand created by a consigner. |  | — | USE |
| 2 | demand_time | Exact timestamp when the demand was created. |  | — | USE |
| 3 | app_version | App version at the time of the event. |  | — | USE |
| 4 | app_platform | Type of platform used to create a demand.<br>[Same data as 'platform' in fact_consigner_demands_lead_source — standardize naming] |  | — | USE |
| 5 | price_browsing_id | One price browsing session |  |  | USE |
| 6 | variant_ids | Variant details of the A/B experiment if live at demand level. It contains experiment ids in list format. These ids are joined at exp_id in mp_analytics_core.dim_pricing_experiments. |  | — | USE |
| 7 | confirm_demand_flag | Indicates if a Required Details was given by consigner <br>(1 = Yes, 0 = No) |  | — | USE |
| 8 | confirm_demand_time | Datetime when details were completed by consigner |  | — | USE |
| 9 | dr_type | Classification of the DR  eg BEST PRICE, QUICK CONFIRMATION, SCHEDULED, etc |  | — | USE |
| 10 | dr_flag | Indicates if vehicle search is started for demand.<br>(1 = Yes, 0 = No) |  |  | USE |
| 11 | dr_time | Timestamp when vehicle search was started |  | — | USE |
| 12 | demand_cancel_by_cx_time | Timestamp when the demand was cancelled by consigner. |  | — | USE |
| 13 | demand_cancel_by_sys_time | Timestamp when the demand was cancelled by system. |  | — | USE |
| 14 | plc_flag | Indicates if demand was placed with a vehicle (1 = Yes, 0 = No) |  | — | USE |
| 15 | acceptance_flag | Consigner accepted the placement (1 = Yes, 0 = No). |  | — | USE |
| 16 | auto_cancel_flag | After placement, consigner need to fill address details for demand. Acceptance is considered incomplete without this step. If consigner fails to update address within x minutes, then demand is cancel automatically (1 = Yes, 0 = No). |  | — | USE |
| 17 | trip_flag | Indicates if the demand resulted in a trip (1 = Yes, 0 = No) |  | — | USE |
| 18 | demand_status | Status of the demand (e.g.,PENDING<br>FULFILLED<br>EXPIRED). |  | — | USE |
| 19 | plc_demand_type | Placement demand-type classification. |  | — | USE |
| 20 | replacement_flag | Placed vehicle is replaced once for the demand (1 = Yes, 0 = No). |  | — | USE |
| 21 | operator_induced_backout | Consignment cancelled due to FO reasons (1 = Yes, 0 = No). |  | — | USE |
| 22 | operator_triggered_backout | Consignment cancelled by FO via the operator app (1 = Yes, 0 = No). |  | — | USE |
| 23 | consigner_induced_backout | Consignment cancelled due to consigner reasons (1 = Yes, 0 = No). |  | — | USE |
| 24 | consigner_triggered_backout | Consignment cancelled by consigner via the app (1 = Yes, 0 = No). |  | — | USE |
| 25 | non_plc_reason | Reason a demand was not placed. |  | — | USE |
| 26 | drop_points | Drop/destination points associated with the demand. |  | — | USE |
| 27 | special_req | 1 = demand had a special request; 0 = no special request. |  | — | USE |
| 28 | special_type | Type of special request (overheight, overweight, expressdeliverytat, opendala, extrawidth, extraperson, dieselvehicle). |  | — | USE |
| 29 | pricing_special_req | 1/0 flag for special request per pricing VT definitions (overheight & overweight defined per pricing rules). |  | — | USE |
| 30 | pricing_special_type | Type of special request per pricing definitions (overheight, overweight, expressdeliverytat, opendala, extrawidth, extraperson, dieselvehicle). |  | — | USE |
| 31 | load_type | Load type: PTL (Part Truck Load) / FTL (Full Truck Load). |  | — | USE |
| 32 | from_lat | Latitude of pickup/origin location. |  | — | USE |
| 33 | from_long | Longitude of pickup/origin location. |  | — | USE |
| 34 | to_lat | Latitude of drop/destination location. |  | — | USE |
| 35 | to_long | Longitude of drop/destination location. |  | — | USE |
| 36 | route_distance | Origin → destination route distance (km). Used as a filter (min_distance / max_distance) on the Placement and FO dashboards and to derive 'haul'. |  | — | USE |
| 37 | shortest_route_distance | Straight-line distance between origin and destination. |  | — | USE |
| 38 | load_reach_time | DNU |  | — | DNU |
| 39 | consigner_user_code | Unique identifier of a consigner (CX / customer). WheelsEye internal code, typically starts with 'WE'.<br>It depicts the Unique code assigned to the consigner |  | — | USE |
| 40 | consigner_payment_status | Consigner's ability to complete DR based on outstanding payment: RESTRICTED / UNRESTRICTED. This is defined at the creation of demand. |  | — | USE |
| 41 | consigner_payment_status_at_dr | Consigner's ability to complete DR based on outstanding payment: RESTRICTED / UNRESTRICTED. This is defined at the DR. |  | — | USE |
| 42 | consigner_type | Classification of the consigner at time of demand (New / Repeat). |  | — | USE |
| 43 | body_type | Body type of the vehicle (e.g., 'Open', 'Container', 'Trailer'). |  | — | USE |
| 44 | tyre_count | Tyre count of the specific vehicle.  [Same data as 'tyre' in fact_consigner_demands_lead_source — STANDARDIZE naming] |  | — | USE |
| 45 | size_in_ft | Vehicle size in feet (length of the cargo body). |  | — | USE |
| 46 | tonnage | Vehicle tonnage capacity in metric tons. |  | — | USE |
| 47 | pricing_vt_id | Unique identifier of VT description aling with pricing logics. Joined with mp_analytics_core.dim_pricing_vt |  | — | USE |
| 48 | supply_vt_id | Vehicle type ID — canonical identifier combining body type, size, and tyre count. Joined with mp_analytics_core.fact_demand_vt |  | — | USE |
| 49 | latest_consignment_id | Unique identifier of the latest consignment/placement wrt demand |  | — | USE |
| 50 | total_consignments | Number of unique vehicles found for the demand. Count is >1 in case of operator backout. |  | — | USE |
| 51 | origin_id | District id of the demand's origin. Joined with id in mp_analytics_core.dim_mp_districts |  | — | USE |
| 52 | destination_id | District id of the demand's destination. Joined with id in mp_analytics_core.dim_mp_districts |  | — | USE |
| 53 | predicted_rate_flag | Indicates if predicted price exists (1 = Yes, 0 = No). |  | — | USE |
| 54 | l1 | Lower end of the price range shown to the consigner before vehicle search starts. Derived by multiplying l2 by a factor that may vary across ODVTs. |  | — | USE |
| 55 | l2 | Predicted consigner freight fare for the given ODVT. Derived by multiplying supply_l2 (predicted supply_fare from the pricing model) by a factor that may vary across ODVTs. |  | — | USE |
| 56 | l3 | Upper end of the price range shown to the consigner before vehicle search starts. Derived by multiplying l2 by a factor that may vary across ODVTs. |  | — | USE |
| 57 | to_pay | DNU |  | — | DNU |
| 58 | consignee_payment_mode | Payment mode used by the consignee (e.g., 'PAY_AT_LOADING', 'PAY_AT_UNLOADING'). |  | — | USE |
| 59 | created_by | User who created the ticket. |  | — | USE |
| 60 | demand_remarks | DNU |  | — | DNU |
| 61 | demand_remarks_category | DNU |  | — | DNU |
| 62 | expiry_remarks | DNU |  | — | DNU |
| 63 | expiry_remarks_category | DNU |  | — | DNU |
| 64 | payment_submode | DNU |  | — | DNU |
| 65 | demand_start_time | DNU |  | — | DNU |
| 66 | shipper_tat_in_hr | DNU |  | — | DNU |
| 67 | lane_name | DNU |  | — | DNU |
| 68 | chargeable_weight | DNU |  | — | DNU |
