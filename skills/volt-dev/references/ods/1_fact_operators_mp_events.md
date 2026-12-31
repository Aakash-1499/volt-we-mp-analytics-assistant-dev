# 1_fact_operators_mp_events

mp_analytics_core.fact_operators_mp_events

**Owner:** Aakash / Mohit

**Grain:** Operator_code, event_date

**Short description:** This table captures daily activity summary of the operators from landing to trip. Eg. # of loads checked, # of bids placed / # of tokens paid / # of completed trips, plus lifetime cumulative metrics (life_time_trips, plc_till_date) and dimensions like fleet_size, fo_segment, fo_sub_type. Used for FO daily activation, engagement funnel, and supply-side cohort analysis.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | event_date | Calendar date of the event (or timestamp when the event occurred). | 2025-03-30T18:30:00.000Z | — | USE |
| 2 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. | WE3987982 | — | USE |
| 3 | landed_on_mp | 1 if the FO landed on the our app ; 0 otherwise. | 1 | — | USE |
| 4 | is_checked_loads | 1 if the FO checked at least one load on this day; 0 otherwise (operator-day grain). | 1 | — | USE |
| 5 | is_checked_loads_matching | 1 if the FO checked at least one load in the matching flow on this day. | 0 | — | USE |
| 6 | is_checked_loads_bid | 1 if the FO checked at least one load in the bidding flow on this day. | 0 | — | USE |
| 7 | is_landed_on_bid | 1 if the FO landed on the bidding screen on this day. | 0 | — | USE |
| 8 | is_landed_on_confirm | 1 if the FO landed on the booking confirmation screen on this day. | 0 | — | USE |
| 9 | is_marked_veh_available | 1 if the FO marked their vehicle as 'available' on this day. | 0 | — | USE |
| 10 | is_marked_veh_not_available | 1 if the FO marked their vehicle as 'NOT available' on this day. | 0 | — | USE |
| 11 | is_loading_filter_used | 1 if the FO used the loading-location filter on this day. | 0 | — | USE |
| 12 | is_unloading_filter_used | 1 if the FO used the unloading-location filter on this day. | 0 | — | USE |
| 13 | is_matching_submit | 1 if the FO submitted a matching response on this day. | 0 | — | USE |
| 14 | count_of_loads_checked | Number of distinct loads the FO checked on this day. | 0 | — | USE |
| 15 | count_of_loads_bid_submit | Number of bids the FO submitted on this day. | 0 | — | USE |
| 16 | count_of_loads_matching_submit | Do not use | 0 | — | DNU |
| 17 | is_matching_submit_loads | Mohit Kumar | 0 | — | DNU |
| 18 | is_token_paid | 1 if the FO paid the booking token on this day. | 0 | — | USE |
| 19 | is_token_paid_loads | Count of token paid on that day | 0 | — | USE |
| 20 | is_subscribed_at_event | 1 if the FO had an active subscription at the time of the event. | 1 | — | USE |
| 21 | total_placed_loads | Total loads on which the FO was placed on this day. | 100 | — | USE |
| 22 | total_placed_loads_cancelled_by_cx | Of the placements this day, how many were subsequently cancelled by the consigner. | 0 | — | USE |
| 23 | total_trips_loads | Total trips completed by the FO on this day. | 78 | — | USE |
| 24 | reverse_loads_trips | Count of reverse-load (return-leg) trips completed by the FO on this day. | 0 | — | USE |
| 25 | life_time_trips | Cumulative trips completed by the FO across their entire history on the marketplace. | 84 | — | USE |
| 26 | fleet_size | Fleet-size segment of the FO: SVO (Single Vehicle FO),SFO (Small FO), MFO (Multi-vehicle FO), LFO (Large FO),XLFO (Extra Large FO).<br>XLFO>=50<br>LFO-25-49,SFO 2-3,MFO 4-24 ,SVO 1 | SFO | — | USE |
| 27 | fo_base_region | "(do not use this )" | NCR | — | DNU |
| 28 | first_trip_date | First Trip date of FO | 2022-10-03T12:04:04.649Z | ⚠ FIRST_TRIP_DATE — should be 'first_trip_date (NEEDS context prefix)' | USE |
| 29 | trips_till_date | Cumulative trips up to and including this event date. | 78 | — | USE |
| 30 | plc_till_date | Cumulative placements up to and including this event date. | 100 | — | USE |
| 31 | token_till_date | Cumulative tokens paid up to and including this event date. | 103 | — | USE |
| 32 | first_placement_date | Date the consigner where demand_status = 'FULFILLED' first time | 2022-10-02T18:30:00.000Z | — | USE |
| 33 | life_time_placements | Cumulative placements the FO has received across their entire history. | 110 | — | USE |
| 34 | trip_bucket | Bucketed FO lifetime trip count | 3+ | — | USE |
| 35 | fo_segment | FO segment is the FO Trip segmentation , 0=0 trip, 1-2 = 1st trip or 2nd trip  and 2+ fo who have done more than 2+trip | 3+ | — | USE |
| 36 | lifetime_loads_checked | Cumulative loads checked by the FO across their entire history. | 0 | — | USE |
| 37 | fo_load_impressions | Bucketed count of load impressions or checking of load in lifetime for the FO (e.g., '0', '1-4', '5+'). | 0 | — | USE |
| 38 | fo_sub_type | Subscription type / status: 'Subs' (subscribed)=1, 'Non-Subs',=0 | Subs | — | USE |
| 39 | qualified_in_opsearch | 1 if the FO qualified in the opsearch (matching) algorithm for at least one demand on this day. | 0 | — | USE |
| 40 | qualified_in_matching | 1 if the FO qualified in the matching engine for at least one demand on this day. | 0 | — | USE |
| 41 | ready_fo | Marketplace readiness flag — 1 if the FO is MP Ready, 0 otherwise. | 0 | — | USE |
