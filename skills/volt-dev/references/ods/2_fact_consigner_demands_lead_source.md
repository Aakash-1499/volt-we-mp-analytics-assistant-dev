# 2_fact_consigner_demands_lead_source

mp_analytics_core.fact_consigner_demands_lead_source

**Owner:** Ekta

**Grain:** login_date+consigner_user_code+app_platform

**Short description:** The MASTER FACT for Cx Growth: one row per (consigner_user_code × login_date × demand_id). For every demand a consigner created on a given login day, this captures consigner attributes (segment, region, sales team, potential, business category, lead source), demand attributes (route, vehicle type, origin/destination, pricing — base_price, ODVT, CODVT), funnel flags (dr_flag, plc_flag, trip_flag), pricing/supply confidence signals, and full sales attribution. Start here for almost any Cx Growth funnel analysis.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Descriptions | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | consigner_user_code | Unique identifier of a consigner (CX / customer). WheelsEye internal code, typically starts with 'WE'.<br>It depicts the Unique code assigned to the consigner | WE69409 | — | USE |
| 2 | login_month | It defines the month when the consigner was active on the app | 2020-03-31T18:30:00.000Z | — | USE |
| 4 | platform | App platform through whcih demand was created: App/Web | android | — | USE |
| 5 | signup_date | Date the consigner signed up. | 2020-03-31T18:30:00.000Z | — | USE |
| 6 | signup_week | It defines the week of the signup date | 2020-03-29T18:30:00.000Z | — | USE |
| 7 | signup_month | It defines the month of the signup date | 2020-03-31T18:30:00.000Z | — | USE |
| 8 | demand_time | Exact timestamp when the demand was created. | 2020-04-01T10:33:20.092Z | — | USE |
| 9 | demand_date | Date the demand was created (day-truncated from demand_time). | 2020-03-31T18:30:00.000Z | — | USE |
| 10 | demand_week | Week-start timestamp of the demand. | 2020-03-29T18:30:00.000Z | — | USE |
| 11 | demand_month | It depicts the Month in which demand was created | 2020-03-31T18:30:00.000Z | — | USE |
| 12 | sales_team | The sales team that was aligned with the consigner at a given point of time | NOT ASSIGNED | — | USE |
| 13 | sales_sub_team | The sales sub team that was aligned with the consigner at a given point of time | NOT ASSIGNED | — | USE |
| 17 | demand_id | Unique identifier of a demand created by a consigner. | 2006163 | — | USE |
| 18 | dr_flag | Indicates if vehicle search is started for demand.<br>(1 = Yes, 0 = No) | 0 | — | USE |
| 19 | plc_flag | Indicates if demand was placed with a vehicle (1 = Yes, 0 = No) | 0 | — | USE |
| 20 | trip_flag | Indicates if the demand resulted in a trip (1 = Yes, 0 = No) | 0 | — | USE |
| 21 | demand_restriction | This defines the status of the consigner at the time of demand creation<br>Restricted<br>Unrestricted | Unrestricted | — | USE |
| 22 | dr_restriction | It depicts whether the consigner is allowed to give DR or not based upon its previous balance clearance <br>It can have the following values ( restricted / unrestricted ) | Unrestricted | — | USE |
| 25 | trip_rank | Rank of this demand within the consigner's trip history (1 = first trip, etc.). | 1 | — | USE |
| 26 | active_cx_trip_rank | Rank of consigner's trip which resets if the consigner becomes dormant | 0 | — | USE |
| 27 | latest_acq_time | Timestamp of the latest 'acquisition' event for the consigner | 2020-03-18T15:21:39.918Z | — | USE |
| 29 | cx_segment | Consigner trip-bucket segment: 'New' (0 trips), '1-4' (1-4 lifetime trips), '4+' (4+ trips) | 1-4 | — | USE |
| 31 | auto_plc | 'YES' / 'NO' — whether the placement was done automatically by the system (vs. manually by ops). | NO | — | USE |
| 35 | app_version | App version at the time of the event. | (NULL) | — | USE |
| 36 | demand_region | Demand origin region | OTHERS | — | USE |
| 37 | demand_state | State of the demand's origin. | DELHI NCR | — | USE |
| 38 | demand_city | City of the demand's origin. |  | — | USE |
| 39 | demand_cluster | Demand origin cluster | NOT AVAILABLE | — | USE |
| 42 | destination_id | District id of the demand's destination. Joined with id in mp_analytics_core.dim_mp_districts | (NULL) | — | USE |
| 43 | destination_cluster_id | Cluster id of the demand's destination. Derived from mp_analytics_core.dim_mp_districts. | (NULL) | — | USE |
| 44 | destination_region | Demand destination id | OTHERS | — | USE |
| 46 | destination_city | City of the demand's destination. | (NULL) | — | USE |
| 47 | destination_cluster | Cluster of the demand's destination. Derived from mp_analytics_core.dim_mp_districts. | OTHERS | — | USE |
| 48 | vt_id | <missing in Glossary> | (NULL) | — | DNU |
| 49 | vt_pricing_id | <missing in Glossary> | (NULL) | — | DNU |
| 50 | cod | Combination of Consigner_user_code,Demand_date,Origin_id,Destination_id | (NULL) | — | USE |
| 51 | codvt | Combination of Consigner_user_code,Demand_date,Origin_id,Destination_id,vehicle_type_id | (NULL) | — | USE |
| 52 | codvt_pricing | Do Not Use | (NULL) | — | DNU |
| 55 | base_price | Supply fare with our margin ('Middle Share') which should have been shown to the consignor in case there is zero non-coupon discount applicable. | (NULL) | — | USE |
| 56 | base_rate1 | This is the lower end of the price range shown to the consigner before we start searching for the vehicle. It is derived by multiplying base_rate2 with a factor which might vary across ODVTs. | (NULL) | — | USE |
| 57 | base_rate2 | This is the predicted consigner freight fare for the given ODVT.<br>It is derived by multiplying supply_l2 (predicted supply_fare for the given ODVT by our pricing model) with a factor which might vary across ODVTs. | (NULL) | — | USE |
| 58 | base_rate3 | This is the upper end of the price range shown to the consigner before we start searching for the vehicle. It is derived by multiplying base_rate2 with a factor which might vary across ODVTs. | (NULL) | — | USE |
| 61 | consigner_freight_fare | Final freight fare quoted to the consigner (₹). | (NULL) | — | USE |
| 63 | cx_plc_cancel_time | Timestamp when placement was cancelled by consigner | (NULL) | — | USE |
| 64 | ccvt_fo | <missing in Glossary> | (NULL) | — | DNU |
| 74 | consigner_city | Do Not Use | NOT AVAILABLE | — | DNU |
| 75 | consigner_state | It depicts the state of the consigner | NOT AVAILABLE | — | USE |
| 76 | consigner_region | Consigner's resolved region (sales geography region).<br>It depicts the region of the consigner and can have three values :<br>R2 (Next 24 clusters)<br>R3 (ROI)<br>NCR<br>R1 (Top 5 clusters) | NEW SERVICEABLE | — | USE |
| 77 | consigner_state_segment | Consigner's state-level segment classification (sales geography segmentation).<br>Consigner region is extracted from the very first source in this priority - FIELD SALES>SIGNUP>VT>DEMAND>WEB | NOT AVAILABLE | — | USE |
| 83 | original_lead_source_detailed | This defines the first source of any given lead: <br>App (Organic)<br>App (Paid)<br>Cold Visit<br>Web (Organic)<br>Web (Paid)<br>Others | App (Organic) | — | USE |
| 84 | utm_source | UTM parameter for campaign tracking (source) |  | — | USE |
| 85 | latest_lead_source_detailed | This defines the latest source of any given lead: <br>App (Organic)<br>App (Paid)<br>Cold Visit<br>Web (Organic)<br>Web (Paid)<br>Others | App (Organic) | — | USE |
| 87 | assigned_sales_team | The current sales team aligned with the consigner: <br>FIELD SALES<br>INSIDE SALES<br>NOT ASSIGNED | INSIDE SALES | — | USE |
| 88 | assigned_sales_sub_team | The current sales sub team aligned with the consigner: <br>ONBOARDING<br>RETENTION<br>NOT ASSIGNED | RETENTION | — | USE |
| 89 | relevant_sales_team | Do Not Use | NOT ASSIGNED | — | DNU |
| 90 | cx_potential | Consigner Potential as provided by Sales team | NOT AVAILABLE | — | USE |
| 91 | cx_business_category | Business Category provided by user during signup like<br>MANUFACTURER, TRADER, INDIVIDUAL, SERVICE PROVIDER, etc. | NOT AVAILABLE | — | USE |
| 97 | app_potential | Trip potential provided by user during signup | (NULL) | — | USE |
| 98 | body_type | Body type of the vehicle (e.g., 'Open', 'Container', 'Trailer'). | UNKNOWN | — | USE |
| 99 | login_date | Day-truncated login timestamp. Granularity of the (consigner_user_code × login_date × demand_id) primary key — i.e., one row per day the consigner was active.<br>Used to get Daily Active Users (DAU), Monthly Active Users (MAU), etc. |  | — | USE |
|  | sales_state | DO NOT USE |  | ⚠ SALES_STATE — should be 'sales_state' | DNU |
|  | sales_city | DO NOT USE |  | ⚠ SALES_CITY — should be 'sales_city' | DNU |
|  | sales_cluster | DO NOT USE |  | — | DNU |
|  | placement_rn | DO NOT USE |  | — | DNU |
|  | placement_rank | Sequence of trips for a user (ONLY for fulfilled demands)<br> Counts successful trips only<br> Ignores non-trip demands (sets them to 0) |  | — | USE |
|  | last_trip_time | Timestamp of the consigner's most recent completed trip prior to (or as of) this demand |  | — | USE |
|  | dr_type | DO NOT USE |  | — | DNU |
|  | route_distance | Origin → destination route distance (km). Used as a filter (min_distance / max_distance) on the Placement and FO dashboards and to derive 'haul'. |  | — | USE |
|  | tyre | Tyre count of the requested vehicle on the demand. [Same data as 'tyre_count' in fact_vehicle_info — STANDARDIZE naming] |  | ⚠ TYRE_COUNT — should be 'tyre_count' | USE |
|  | origin_id | District id of the demand's origin. Joined with id in mp_analytics_core.dim_mp_districts |  | — | USE |
|  | origin_cluster_id | Cluster id of the demand's origin. Derived from mp_analytics_core.dim_mp_districts. |  | — | USE |
|  | destination_state | State of the demand's destination. Derived from mp_analytics_core.dim_mp_districts. |  | — | USE |
|  | odvt | Origin × Destination × Vehicle Type key (pricing dimension WITHOUT the consigner). Combination of origin_id, destination_id, vehicle_type_id. |  | — | USE |
|  | odvt_pricing | DO NOT USE |  | — | DNU |
|  | pnl | Realised net P&L on the demand (₹) wrt final freight fare. |  | — | USE |
|  | pnl_expected | Expected (pre-cost) P&L on the demand (₹) wrt final freight fare. |  | — | USE |
|  | time_to_plc | Time in minutes between DR creation and the final placement on the demand. |  | — | USE |
|  | opsearch_fo | Flag/count for FOs returned by the OpSearch (matching) algorithm for this demand. Used in North Star OpSearch-FO bucketing. |  | — | USE |
|  | supply_confidence | Do Not Use |  | — | DNU |
|  | price_confidence | Do Not Use |  | — | DNU |
|  | plc_price_range | Bucket label for the consigner fare vs base rate 1,2,3 |  | — | USE |
|  | haul | Haul type derived from route_distance (e.g., 'Short Haul', 'Long Haul','Medium Haul') |  | — | USE |
|  | dr_time | Timestamp when vehicle search was started |  | — | USE |
|  | first_plc_time | Timestamp of the first placement event on the demand |  | — | USE |
|  | last_plc_time | Timestamp of the most recent placement event on the demand |  | — | USE |
|  | total_plc | DO NOT USE |  | — | DNU |
|  | prospectid | Prospect / lead ID linked to the consigner before they became a registered consigner_user_code (pre-signup identifier). |  | — | USE |
|  | prospect_id_created_time | Timestamp when the prospect record was first created. |  | — | USE |
|  | prospect_id_created_date | Date when the prospect record was first created. |  | — | USE |
|  | prospect_id_created_week | Week-start of the prospect's creation date. |  | — | USE |
|  | prospect_id_created_month | Month-start of the prospect's creation date. |  | — | USE |
|  | latest_utm_source | <missing in Glossary> |  | — | DNU |
|  | first_sales_team | Sales team prospect was assigned to the first time: INSIDE SALES, FIELD SALES, etc. |  | — | USE |
|  | first_sales_sub_team | Sales sub team prospect was assigned to the first time: RETENTION, ONBOARDING, etc. |  | — | USE |
|  | first_sales_team_time | DO NOT USE |  | — | DNU |
|  | first_sales_team_date | DO NOT USE |  | — | DNU |
|  | last_updated_date | Timestamp of the most recent ETL refresh of this row. Operational column. |  | — | USE |
