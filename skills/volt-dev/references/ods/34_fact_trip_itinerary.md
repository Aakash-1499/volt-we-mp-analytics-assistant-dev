# 34_fact_trip_itinerary

mp_analytics_core.fact_trip_itinerary

**Owner:** Ekta

**Grain:** consignment_id

**Short description:** A trip-level fact table that shows where the vehicle actually was at each trip status, compared with the demand's loading (LA) and unloading (ULA) addresses. For every trip it carries the 6 status times (placement, GTL, at loading, in transit, at unloading, trip end), the GPS lat/long of the vehicle at each of them, the longest GPS stoppage between at-loading and in-transit (likely real loading spot) and between at-unloading and trip end (likely real unloading spot), and straight-line km from each of these points to LA / ULA. Use it for status-marking accuracy (e.g. 'at loading' marked far from site), address-pin accuracy, placement distance and actual loading/unloading duration. Sources: fact_consignments, fact_demands, fact_vehicle_info, deanalytics.fact_gps_itinerary. Rolling last 150 days by consignment_time; last 45 days rebuilt daily. Times are IST.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | consignment_id | Unique identifier of the consignment. | 2767578 | — | USE |
| 2 | consignment_code | Unique code assigned to the consignment. | WE35392-2767578 | — | USE |
| 3 | demand_id | Unique identifier of a demand created by a consigner. | 5147643 | — | USE |
| 4 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. | WE7126970 | — | USE |
| 5 | vehicle_id | Unique internal identifier of a specific vehicle in the WheelsEye system. | 4220432 | — | USE |
| 6 | vehicle_number | Vehicle registration / number plate (RTO number). | UP16PT1202 | — | USE |
| 7 | consignment_state | Status/state of the consignment. | TRIP_END | — | USE |
| 8 | placement_type | Mode of placement: Manual or Automation. | Automation | — | USE |
| 9 | consignment_time | Timestamp when consignment was created. | 46315.46255787037 | — | USE |
| 10 | gtl_time | Timestamp when the vehicle started moving towards the loading point. | 46315.471354166664 | — | USE |
| 11 | at_loading_time | Timestamp when the vehicle arrived at the loading point. | 46315.55871527778 | — | USE |
| 12 | in_transit_time | Timestamp when the shipment moved to In-Transit. | 46315.60928240741 | — | USE |
| 13 | at_unloading_time | Timestamp when the vehicle arrived at the unloading point. | 46315.81743055556 | — | USE |
| 14 | trip_end_time | Timestamp when the trip officially ended. | 46315.85 | — | USE |
| 15 | loading_lat | Latitude of the demand's loading address (LA). | 29 | Same data as fact_demands.from_lat - canonical name: from_lat | USE |
| 16 | loading_long | Longitude of the demand's loading address (LA). | 78 | Same data as fact_demands.from_long - canonical name: from_long | USE |
| 17 | unloading_lat | Latitude of the demand's unloading address (ULA). | 29 | Same data as fact_demands.to_lat - canonical name: to_lat | USE |
| 18 | unloading_long | Longitude of the demand's unloading address (ULA). | 79 | Same data as fact_demands.to_long - canonical name: to_long | USE |
| 19 | plc_lat | GPS latitude of the vehicle at placement (consignment_time). Nearest GPS point within ±30 min of the status time (interpolated inside a segment). NULL if no GPS in that window (~19-20% of trips). Whiteboard point A. | 29 | — | USE |
| 20 | plc_long | GPS longitude of the vehicle at placement (consignment_time). Same logic as plc_lat. | 77 | — | USE |
| 21 | plc_gps_time | Timestamp (IST) of the GPS point used for plc_lat / plc_long. Gap vs the status time shows how fresh the position is (max 30 min). | 46315.46255787037 | — | USE |
| 22 | gtl_lat | GPS latitude of the vehicle at Going To Loading (gtl_time). Nearest GPS point within ±30 min of the status time (interpolated inside a segment). NULL if no GPS in that window (~19-20% of trips). Whiteboard point B. | 29 | — | USE |
| 23 | gtl_long | GPS longitude of the vehicle at Going To Loading (gtl_time). Same logic as gtl_lat. | 77 | — | USE |
| 24 | gtl_gps_time | Timestamp (IST) of the GPS point used for gtl_lat / gtl_long. Gap vs the status time shows how fresh the position is (max 30 min). | 46315.471354166664 | — | USE |
| 25 | atl_lat | GPS latitude of the vehicle at At Loading (at_loading_time). Nearest GPS point within ±30 min of the status time (interpolated inside a segment). NULL if no GPS in that window (~19-20% of trips). Whiteboard point C. | 29 | — | USE |
| 26 | atl_long | GPS longitude of the vehicle at At Loading (at_loading_time). Same logic as atl_lat. | 78 | — | USE |
| 27 | atl_gps_time | Timestamp (IST) of the GPS point used for atl_lat / atl_long. Gap vs the status time shows how fresh the position is (max 30 min). | 46315.55871527778 | — | USE |
| 28 | intransit_lat | GPS latitude of the vehicle at In Transit (in_transit_time). Nearest GPS point within ±30 min of the status time (interpolated inside a segment). NULL if no GPS in that window (~19-20% of trips). Whiteboard point D. | 29 | — | USE |
| 29 | intransit_long | GPS longitude of the vehicle at In Transit (in_transit_time). Same logic as intransit_lat. | 78 | — | USE |
| 30 | intransit_gps_time | Timestamp (IST) of the GPS point used for intransit_lat / intransit_long. Gap vs the status time shows how fresh the position is (max 30 min). | 46315.60928240741 | — | USE |
| 31 | atul_lat | GPS latitude of the vehicle at At Unloading (at_unloading_time). Nearest GPS point within ±30 min of the status time (interpolated inside a segment). NULL if no GPS in that window (~19-20% of trips). Whiteboard point E. | 29 | — | USE |
| 32 | atul_long | GPS longitude of the vehicle at At Unloading (at_unloading_time). Same logic as atul_lat. | 79 | — | USE |
| 33 | atul_gps_time | Timestamp (IST) of the GPS point used for atul_lat / atul_long. Gap vs the status time shows how fresh the position is (max 30 min). | 46315.81743055556 | — | USE |
| 34 | te_lat | GPS latitude of the vehicle at Trip End (trip_end_time). Nearest GPS point within ±30 min of the status time (interpolated inside a segment). NULL if no GPS in that window (~19-20% of trips). Whiteboard point F. | 29 | — | USE |
| 35 | te_long | GPS longitude of the vehicle at Trip End (trip_end_time). Same logic as te_lat. | 79 | — | USE |
| 36 | te_gps_time | Timestamp (IST) of the GPS point used for te_lat / te_long. Gap vs the status time shows how fresh the position is (max 30 min). | 46315.85 | — | USE |
| 37 | loading_window_ok | TRUE when at_loading_time and in_transit_time both exist, in_transit is after at_loading, and the gap is <= 72 h. Loading-stop columns are computed only when TRUE (~92% of trips). | True | — | USE |
| 38 | loading_window_minutes | Minutes between at_loading_time and in_transit_time (status-marked loading duration). NULL when loading_window_ok is FALSE. | 73 | — | USE |
| 39 | loading_max_stop_minutes | Longest single GPS STOPPAGE (minutes) between At Loading and In Transit (window padded ±15 min). Proxy for actual loading duration. Whiteboard G. Filled for ~72% of trips. | 81 | — | USE |
| 40 | loading_max_stop_lat | Latitude where the longest loading-window stoppage happened - the likely real loading spot. Whiteboard H. | 29 | — | USE |
| 41 | loading_max_stop_long | Longitude of the longest loading-window stoppage. Whiteboard H. | 78 | — | USE |
| 42 | loading_max_stop_start | Start time (IST) of the longest loading-window stoppage. | 46315.557118055556 | — | USE |
| 43 | loading_max_stop_end | End time (IST) of the longest loading-window stoppage. | 46315.61349537037 | — | USE |
| 44 | loading_total_stop_minutes | Total minutes the vehicle was stopped (all STOPPAGE segments) between At Loading and In Transit. | 81 | — | USE |
| 45 | loading_n_stops | Number of STOPPAGE segments between At Loading and In Transit. | 1 | — | USE |
| 46 | loading_gps_segments | Number of GPS segments (DRIVING + STOPPAGE) found in the loading window. NULL/0 = no GPS. | 3 | — | USE |
| 47 | dist_loading_max_stop_to_la_km | Straight-line (haversine) km from the longest loading stoppage to the loading address. <=2 km = loaded at the right place. Whiteboard I. | 0 | — | USE |
| 48 | dist_plc_to_la_km | Km from the vehicle's position at placement to the loading address - how far the truck was when placed. Whiteboard J. | 47 | — | USE |
| 49 | dist_gtl_to_la_km | Km from the vehicle's position at Going To Loading to the loading address. Whiteboard K. | 47 | — | USE |
| 50 | dist_atl_to_la_km | Km from the vehicle's position when marked At Loading to the loading address. Large values = status marked before reaching. Whiteboard L. | 0 | — | USE |
| 51 | dist_intransit_to_la_km | Km from the vehicle's position when marked In Transit to the loading address. Whiteboard M. | 0 | — | USE |
| 52 | unloading_window_ok | TRUE when at_unloading_time and trip_end_time both exist, trip_end is after at_unloading, and the gap is <= 72 h (~89% of trips; ~8% have trip_end <= at_unloading). | True | — | USE |
| 53 | unloading_window_minutes | Minutes between at_unloading_time and trip_end_time. NULL when unloading_window_ok is FALSE. | 47 | — | USE |
| 54 | unloading_max_stop_minutes | Longest single GPS STOPPAGE (minutes) between At Unloading and Trip End. Proxy for actual unloading duration. Whiteboard N. Filled for ~66% of trips. | 27 | — | USE |
| 55 | unloading_max_stop_lat | Latitude where the longest unloading-window stoppage happened - the likely real unloading spot. Whiteboard O. | 29 | — | USE |
| 56 | unloading_max_stop_long | Longitude of the longest unloading-window stoppage. Whiteboard O. | 79 | — | USE |
| 57 | unloading_max_stop_start | Start time (IST) of the longest unloading-window stoppage. | 46315.83497685185 | — | USE |
| 58 | unloading_max_stop_end | End time (IST) of the longest unloading-window stoppage. | 46315.85358796296 | — | USE |
| 59 | unloading_total_stop_minutes | Total minutes stopped between At Unloading and Trip End. | 53 | — | USE |
| 60 | unloading_n_stops | Number of STOPPAGE segments between At Unloading and Trip End. | 2 | — | USE |
| 61 | unloading_gps_segments | Number of GPS segments found in the unloading window. NULL/0 = no GPS. | 5 | — | USE |
| 62 | dist_unloading_max_stop_to_ula_km | Km from the longest unloading stoppage to the unloading address. Whiteboard P. | 6 | — | USE |
| 63 | dist_atul_to_ula_km | Km from the vehicle's position when marked At Unloading to the unloading address. Whiteboard Q. | 2 | — | USE |
| 64 | dist_te_to_ula_km | Km from the vehicle's position at Trip End to the unloading address. Whiteboard R. | 6 | — | USE |
| 65 | gps_shift_min | Minutes added to raw GPS times to align them to IST (auto-detected per run; currently 330). Technical column. | 0 | — | DNU |
| 66 | etl_loaded_at | Timestamp the row was last (re)built by the daily job. Last 45 days are rebuilt every run. | 46332.13861111111 | — | USE |
