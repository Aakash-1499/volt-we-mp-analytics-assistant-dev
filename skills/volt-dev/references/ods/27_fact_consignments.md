# 27_fact_consignments

mp_analytics_core.fact_consignments

**Owner:** Gajinder

**Grain:** consignment_id

**Short description:** A consignment-level fact table tracking the full placement-to-trip lifecycle — state transitions with timestamps, placement type/stage, backouts, and replacements. It carries the complete demand economics: consigner and operator fares, commissions, bonuses, discounts, ancillary charges (damage, penalty, detention, etc.), realised/expected P&L, and predicted price ranges — serving as the master base for placement, fulfilment, and pricing/P&L dashboards.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | consignment_id | Unique identifier of the consignment. |  | — | USE |
| 2 | consignment_code | Unique code assigned to the consignment. |  | — | USE |
| 3 | consignment_time | Timestamp when consignment was created. |  | — | USE |
| 4 | demand_id | Unique identifier of a demand created by a consigner. |  | — | USE |
| 5 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. |  | — | USE |
| 6 | vehicle_id | Unique internal identifier of a specific vehicle in the WheelsEye system. |  | — | USE |
| 7 | consignment_state | Status/state of the consignment. |  | — | USE |
| 8 | reference_id | This is not relevent columns. DNU |  | — | USE |
| 9 | consignment_rank | In case of multiple consignments for a single demand, represents order of consignment creation. |  | — | USE |
| 10 | scheduled_time | Timestamp when vehicle is placed and waiting for consigner acceptance. |  | — | USE |
| 11 | gtl_time | Timestamp when the vehicle started moving towards the loading point. |  | — | USE |
| 12 | at_loading_time | Timestamp when the vehicle arrived at the loading point. |  | — | USE |
| 13 | in_transit_time | Timestamp when the shipment moved to In-Transit. |  | — | USE |
| 14 | at_unloading_time | Timestamp when the vehicle arrived at the unloading point. |  | — | USE |
| 15 | trip_end_time | Timestamp when the trip officially ended. |  | — | USE |
| 16 | backout_time | Timestamp when the consignment was cancelled. |  | — | USE |
| 17 | demand_cancel_time | Timestamp when the demand was cancelled. |  | — | USE |
| 18 | placement_type | Mode of placement: Manual or Automation. |  | — | USE |
| 19 | operator_induced_backout | Consignment cancelled due to FO reasons (1 = Yes, 0 = No). |  | — | USE |
| 20 | operator_triggered_backout | Consignment cancelled by FO via the operator app (1 = Yes, 0 = No). |  | — | USE |
| 21 | consigner_induced_backout | Consignment cancelled due to consigner reasons (1 = Yes, 0 = No). |  | — | USE |
| 22 | consigner_triggered_backout | Consignment cancelled by consigner via the app (1 = Yes, 0 = No). |  | — | USE |
| 23 | replacement_consignment_id | Unique identifier of the consignment/placement that replaced the current consignment. |  | — | USE |
| 24 | replacement_supplyfare | Supply fare of the consignment/placement that replaced the current consignment. |  | — | USE |
| 25 | replacement_time | Timestamp when replacement consignment was created. |  | — | USE |
| 26 | revenue | It is gross GMV. It is sum of all base prices plus service charge amount (base price*service charge rate) of the trips |  | — | USE |
| 27 | payable_to_operator | Final price payable to operator post deducting fo commission |  | — | USE |
| 29 | supplyfare | Final fare at which we got the vehicle |  | — | USE |
| 28 | base_price | Supply fare with our margin ('Middle Share') which should have been shown to the consignor in case there is zero non-coupon discount applicable. |  | — | USE |
| 30 | base_price_shown | Price shown to the consignor post non-coupons discounts. |  | — | USE |
| 31 | final_price | This is the price shown to the consignor post non-coupon and coupon discounts. |  | — | USE |
| 32 | payable_by_consigner | Final price owed by the consignor post the service charge. |  | — | USE |
| 33 | consigner_freight_difference | Manual consigner price change. |  | — | USE |
| 34 | operator_freight_difference | Manual operator price change. |  |  | USE |
| 35 | service_charge | Commission charged to consigner over wfms_consigner_freight_fare. It is a % of base_price. |  | — | USE |
| 36 | coupon_discount | These are discount given to consigner for damages, delays, service issues, new user discount, etc. These are visible to consigners. |  | — | USE |
| 37 | noncoupon_discount | These are discount given to consigner to change their payble amount. These are not visible to consigners and could be a negative discount. |  | — | USE |
| 38 | fo_commission | Commission charged to operator. Flat amount based on vehicle type (vt_category) or fare amount. |  | — | USE |
| 39 | token_forfeit | Penalty amount charged to the operator in case of backout. |  | — | USE |
| 40 | gross_take_rate | Expected (pre-cost) P&L on the demand (₹) wrt final freight fare. |  | — | USE |
| 41 | net_take_rate | Realised net P&L on the demand (₹) wrt final freight fare. |  | — | USE |
| 42 | consigner_gtr | Consigner share in Gross Take Rate |  | — | USE |
| 43 | consigner_ntr | Consigner share in Net Take Rate (Consigner share in Gross Take Rate - Discounts) |  | — | USE |
| 44 | operator_ntr | Operator share in Gross Take Rate / Net Take Rate |  | — | USE |
| 45 | replacement_cost | This is difference in operator fares of first and latest consignments. This is relevant for demands with multiple conignments. |  | — | USE |
| 46 | predicted_rate_flag | Indicates if predicted price exists (1 = Yes, 0 = No). |  | — | USE |
| 47 | supply_l1 | Lower end of the supply fare range. |  | — | USE |
| 48 | supply_l2 | Predicted supply fare for the given ODVT. |  | — | USE |
| 49 | supply_l3 | Upper end of the supply fare range. |  | — | USE |
| 50 | l1 | Lower end of the price range shown to the consigner before vehicle search starts. Derived by multiplying l2 by a factor that may vary across ODVTs. |  | — | USE |
| 51 | l2 | Predicted consigner freight fare for the given ODVT. Derived by multiplying supply_l2 (predicted supply_fare from the pricing model) by a factor that may vary across ODVTs. |  | — | USE |
| 52 | l3 | Upper end of the price range shown to the consigner before vehicle search starts. Derived by multiplying l2 by a factor that may vary across ODVTs. |  | — | USE |
| 53 | delay_anxiety_response | DNU |  | — | DNU |
| 54 | next_elt | DNU |  | — | DNU |
