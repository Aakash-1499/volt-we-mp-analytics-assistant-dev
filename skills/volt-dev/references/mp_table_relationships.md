# mp_table_relationships

## mp_table_relationships.csv

| primary_table | primary_table_schema | primary_table_grain | ftl_ptl | secondary_table | secondary_table_schema | primary_table_join_column | secondary_table_join_column | relationship |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_consignments | mp_analytics_core | demand_id | demand_id | 1:N |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_consignments | mp_analytics_core | latest_consignment_id | consignment_id | 1:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_trip_itinerary | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_operator_bidding | mp_analytics_core | demand_id | demand_id | 1:N |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_operators_demand_mp_events | mp_analytics_core | demand_id | demand_id | 1:N |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_operator_events_l3m | mp_analytics_core | demand_id | demand_id | 1:N |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_demand_opsearch_summary | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_demand_opsearch_operator_summary | mp_analytics_core | demand_id | demand_id | 1:N |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_consigner_service_stats | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_cx_vt_browsing | mp_analytics_core | price_browsing_id | price_browsing_id | 1:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_consigner_demands_lead_source | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_system_alerts | mp_analytics_core | demand_id | demand_id | 1:N |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | dim_pricing_vt | mp_analytics_core | pricing_vt_id | pricing_vt_id | N:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | dim_supply_vt | mp_analytics_core | supply_vt_id | supply_vt_id | N:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_ptl_requirements | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_ptl_bookings | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | dim_consigners | mp_analytics_core | consigner_user_code | consigner_user_code | N:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | dim_mp_districts | mp_analytics_core | origin_id | district_id | N:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_trip_payments | mp_analytics_critical | demand_id | demand_id | 1:1 |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_cx_trip_expenses | mp_analytics_core | demand_id | demand_id | 1:N |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_cx_tickets | mp_analytics_core | demand_id | demand_id::bigint | 1:N |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_cx_events_l3m | mp_analytics_core | demand_id | demand_id | 1:N |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_call_logs | mp_analytics_core | demand_id | demand_id | 1:N |
| fact_demands | mp_analytics_core | demand_id | FTL + PTL (filter load_type) | fact_user_feedback | mp_analytics_core | demand_id | demand_id | 1:N |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_demands | mp_analytics_core | demand_id | demand_id | N:1 |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_demands | mp_analytics_core | consignment_id | latest_consignment_id | 1:1 |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_trip_itinerary | mp_analytics_core | consignment_id | consignment_id | 1:1 |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_consigner_service_stats | mp_analytics_core | consignment_code | code | 1:1 |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_system_alerts | mp_analytics_core | consignment_code | consignment_code | 1:N |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_operator_tickets | mp_analytics_core | consignment_code | trip_id | 1:N |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_vehicle_info | mp_analytics_core | vehicle_id | vehicle_id | N:1 |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_operators_onb | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_fo_segment | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_ptl_bookings | mp_analytics_core | consignment_code | consignment_code | 1:1 |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_cx_tickets | mp_analytics_core | consignment_code | consignment_code | 1:N |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_call_logs | mp_analytics_core | consignment_code | consignment_code | 1:N |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_chat_logs | mp_analytics_core | consignment_code | consignment_code | 1:N |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_tickets | mp_analytics_core | consignment_code | consignment_code | 1:N |
| fact_consignments | mp_analytics_core | consignment_id | FTL + PTL | fact_user_feedback | mp_analytics_core | consignment_code | consignment_code | 1:N |
| fact_trip_itinerary | mp_analytics_core | consignment_id | FTL | fact_demands | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_trip_itinerary | mp_analytics_core | consignment_id | FTL | fact_consignments | mp_analytics_core | consignment_id | consignment_id | 1:1 |
| fact_trip_itinerary | mp_analytics_core | consignment_id | FTL | fact_vehicle_info | mp_analytics_core | vehicle_id | vehicle_id | N:1 |
| fact_trip_itinerary | mp_analytics_core | consignment_id | FTL | fact_operators_onb | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_trip_itinerary | mp_analytics_core | consignment_id | FTL | fact_fo_segment | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_trip_itinerary | mp_analytics_core | consignment_id | FTL | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operator_bidding | mp_analytics_core | bid_id | FTL only (PTL demands have no bids) | fact_demands | mp_analytics_core | demand_id | demand_id | N:1 |
| fact_operator_bidding | mp_analytics_core | bid_id | FTL only (PTL demands have no bids) | fact_operators_onb | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operator_bidding | mp_analytics_core | bid_id | FTL only (PTL demands have no bids) | fact_fo_segment | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operator_bidding | mp_analytics_core | bid_id | FTL only (PTL demands have no bids) | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operator_bidding | mp_analytics_core | bid_id | FTL only (PTL demands have no bids) | fact_ptl_bookings | mp_analytics_core | demand_id | demand_id | No relationship |
| fact_operators_demand_mp_events | mp_analytics_core | operator_code + demand_id + event_date | FTL | fact_demands | mp_analytics_core | demand_id | demand_id | N:1 |
| fact_operators_demand_mp_events | mp_analytics_core | operator_code + demand_id + event_date | FTL | fact_operators_mp_events | mp_analytics_core | operator_code + event_date | operator_code + event_date | N:1 |
| fact_operators_demand_mp_events | mp_analytics_core | operator_code + demand_id + event_date | FTL | fact_operators_onb | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operators_demand_mp_events | mp_analytics_core | operator_code + demand_id + event_date | FTL | fact_fo_segment | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operators_demand_mp_events | mp_analytics_core | operator_code + demand_id + event_date | FTL | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operators_demand_mp_events | mp_analytics_core | operator_code + demand_id + event_date | FTL | dim_mp_districts | mp_analytics_core | district_id | district_id | N:1 |
| fact_operators_mp_events | mp_analytics_core | operator_code + event_date | FTL | fact_operators_demand_mp_events | mp_analytics_core | operator_code + event_date | operator_code + event_date | 1:N |
| fact_operators_mp_events | mp_analytics_core | operator_code + event_date | FTL | fact_operators_onb | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operators_mp_events | mp_analytics_core | operator_code + event_date | FTL | fact_fo_segment | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operators_mp_events | mp_analytics_core | operator_code + event_date | FTL | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operator_events_l3m | mp_analytics_core | event_date + operator_code + event_name + event_action + screen_name | FTL | fact_demands | mp_analytics_core | demand_id | demand_id | N:1 |
| fact_operator_events_l3m | mp_analytics_core | event_date + operator_code + event_name + event_action + screen_name | FTL | fact_operators_onb | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operator_events_l3m | mp_analytics_core | event_date + operator_code + event_name + event_action + screen_name | FTL | fact_fo_segment | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operator_events_l3m | mp_analytics_core | event_date + operator_code + event_name + event_action + screen_name | FTL | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_demand_opsearch_summary | mp_analytics_core | demand_id | FTL + PTL | fact_demands | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_demand_opsearch_summary | mp_analytics_core | demand_id | FTL + PTL | fact_ptl_bookings | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_demand_opsearch_operator_summary | mp_analytics_core | demand_id + operator_code | FTL + PTL | fact_demands | mp_analytics_core | demand_id | demand_id | N:1 |
| fact_demand_opsearch_operator_summary | mp_analytics_core | demand_id + operator_code | FTL + PTL | fact_operators_onb | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_demand_opsearch_operator_summary | mp_analytics_core | demand_id + operator_code | FTL + PTL | fact_fo_segment | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_demand_opsearch_operator_summary | mp_analytics_core | demand_id + operator_code | FTL + PTL | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_consigner_service_stats | mp_analytics_core | demand_id | FTL + PTL (business_type column) | fact_demands | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_consigner_service_stats | mp_analytics_core | demand_id | FTL + PTL (business_type column) | fact_consignments | mp_analytics_core | code | consignment_code | 1:1 |
| fact_consigner_service_stats | mp_analytics_core | demand_id | FTL + PTL (business_type column) | fact_trip_payments | mp_analytics_critical | demand_id | demand_id | 1:1 |
| fact_cx_vt_browsing | mp_analytics_core | price_browsing_id | FTL only | fact_demands | mp_analytics_core | price_browsing_id | price_browsing_id | 1:1 |
| fact_cx_vt_browsing | mp_analytics_core | price_browsing_id | FTL only | fact_consigner_demands_lead_source | mp_analytics_core | price_browsing_id | price_browsing_id | 1:1 |
| fact_cx_vt_browsing | mp_analytics_core | price_browsing_id | FTL only | dim_consigners | mp_analytics_core | consigner_code | consigner_user_code | N:1 |
| fact_cx_vt_browsing | mp_analytics_core | price_browsing_id | FTL only | dim_mp_districts | mp_analytics_core | origin_district_id | district_id | N:1 |
| fact_cx_vt_browsing | mp_analytics_core | price_browsing_id | FTL only | fact_ptl_browsing | mp_analytics_core | price_browsing_id | browsing_id | No relationship |
| fact_cx_vt_browsing | mp_analytics_core | price_browsing_id | FTL only | fact_ptl_requirements | mp_analytics_core | price_browsing_id | browsing_id | No relationship |
| fact_consigner_demands_lead_source | mp_analytics_core | demand_id (one row per demand) | FTL | fact_demands | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_consigner_demands_lead_source | mp_analytics_core | demand_id (one row per demand) | FTL | fact_cx_vt_browsing | mp_analytics_core | price_browsing_id | price_browsing_id | 1:1 |
| fact_consigner_demands_lead_source | mp_analytics_core | demand_id (one row per demand) | FTL | dim_consigners | mp_analytics_core | consigner_user_code | consigner_user_code | N:1 |
| fact_consigner_demands_lead_source | mp_analytics_core | demand_id (one row per demand) | FTL | dim_mp_districts | mp_analytics_core | origin_id | district_id | N:1 |
| fact_consigner_demands_lead_source | mp_analytics_core | demand_id (one row per demand) | FTL | fact_leads | mp_analytics_core | prospectid | prospectid | N:1 |
| fact_system_alerts | mp_analytics_core | ticket_code | FTL | fact_demands | mp_analytics_core | demand_id | demand_id | N:1 |
| fact_system_alerts | mp_analytics_core | ticket_code | FTL | fact_consignments | mp_analytics_core | consignment_code | consignment_code | N:1 |
| fact_system_alerts | mp_analytics_core | ticket_code | FTL | fact_operators_onb | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_system_alerts | mp_analytics_core | ticket_code | FTL | fact_fo_segment | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_system_alerts | mp_analytics_core | ticket_code | FTL | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_operator_tickets | mp_analytics_core | ticket_code | FTL + PTL | fact_consignments | mp_analytics_core | trip_id | consignment_code | N:1 |
| fact_operator_tickets | mp_analytics_core | ticket_code | FTL + PTL | fact_tickets | mp_analytics_core | ticket_code | ticket_code | 1:1 |
| fact_operator_tickets | mp_analytics_core | ticket_code | FTL + PTL | fact_cx_tickets | mp_analytics_core | ticket_code | ticket_code | No relationship |
| fact_vehicle_info | mp_analytics_core | vehicle_id | FTL + PTL | fact_consignments | mp_analytics_core | vehicle_id | vehicle_id | 1:N |
| fact_vehicle_info | mp_analytics_core | vehicle_id | FTL + PTL | fact_trip_itinerary | mp_analytics_core | vehicle_id | vehicle_id | 1:N |
| fact_vehicle_info | mp_analytics_core | vehicle_id | FTL + PTL | fact_operators_onb | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_vehicle_info | mp_analytics_core | vehicle_id | FTL + PTL | fact_fo_segment | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_vehicle_info | mp_analytics_core | vehicle_id | FTL + PTL | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_vehicle_info | mp_analytics_core | vehicle_id | FTL + PTL | dim_pricing_vt | mp_analytics_core | vt_pricing_id | pricing_vt_id | N:1 |
| fact_vehicle_info | mp_analytics_core | vehicle_id | FTL + PTL | dim_supply_vt | mp_analytics_core | vt_id | supply_vt_id | N:1 |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_consignments | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_trip_itinerary | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_operator_bidding | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_operators_demand_mp_events | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_operators_mp_events | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_operator_events_l3m | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_demand_opsearch_operator_summary | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_system_alerts | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_vehicle_info | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_fo_segment | mp_analytics_core | operator_code | operator_code | 1:1 |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | 1:1 |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_ptl_bookings | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_experiment_user_allocation | mp_analytics_core | operator_code | user_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_call_logs | mp_analytics_core | operator_code | receiver_user_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_chat_logs | mp_analytics_core | operator_code | user_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_tickets | mp_analytics_core | operator_code | user_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_user_feedback | mp_analytics_core | operator_code | user_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_interaction_topics | mp_analytics_core | operator_code | user_code | 1:N |
| fact_operators_onb | mp_analytics_core | operator_code | FTL + PTL | fact_experiment_user_allocation | mp_analytics_core | operator_code | operator_code | No relationship |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | fact_consignments | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | fact_trip_itinerary | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | fact_operator_bidding | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | fact_operators_demand_mp_events | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | fact_operators_mp_events | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | fact_operator_events_l3m | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | fact_demand_opsearch_operator_summary | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | fact_system_alerts | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | fact_vehicle_info | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | fact_operators_onb | mp_analytics_core | operator_code | operator_code | 1:1 |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | 1:1 |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | fact_ptl_bookings | mp_analytics_core | operator_code | operator_code | 1:N |
| fact_fo_segment | mp_analytics_core | operator_code | FTL + PTL | fact_experiment_user_allocation | mp_analytics_core | operator_code | operator_code | No relationship |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_consignments | mp_analytics_core | operator_code | operator_code | 1:N |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_trip_itinerary | mp_analytics_core | operator_code | operator_code | 1:N |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_operator_bidding | mp_analytics_core | operator_code | operator_code | 1:N |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_operators_demand_mp_events | mp_analytics_core | operator_code | operator_code | 1:N |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_operators_mp_events | mp_analytics_core | operator_code | operator_code | 1:N |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_operator_events_l3m | mp_analytics_core | operator_code | operator_code | 1:N |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_demand_opsearch_operator_summary | mp_analytics_core | operator_code | operator_code | 1:N |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_system_alerts | mp_analytics_core | operator_code | operator_code | 1:N |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_vehicle_info | mp_analytics_core | operator_code | operator_code | 1:N |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_operators_onb | mp_analytics_core | operator_code | operator_code | 1:1 |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_fo_segment | mp_analytics_core | operator_code | operator_code | 1:1 |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_ptl_bookings | mp_analytics_core | operator_code | operator_code | 1:N |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | dim_mp_districts | mp_analytics_core | district_id | district_id | N:1 |
| dim_operator_base_district | mp_analytics_core | operator_code | FTL + PTL | fact_experiment_user_allocation | mp_analytics_core | operator_code | operator_code | No relationship |
| dim_pricing_vt | mp_analytics_core | pricing_vt_id | FTL | fact_demands | mp_analytics_core | pricing_vt_id | pricing_vt_id | 1:N |
| dim_pricing_vt | mp_analytics_core | pricing_vt_id | FTL | fact_vehicle_info | mp_analytics_core | pricing_vt_id | vt_pricing_id | 1:N |
| dim_pricing_vt | mp_analytics_core | pricing_vt_id | FTL | dim_supply_vt | mp_analytics_core | pricing_vt_id | supply_vt_id | No relationship |
| dim_supply_vt | mp_analytics_core | supply_vt_id | FTL | fact_demands | mp_analytics_core | supply_vt_id | supply_vt_id | 1:N |
| dim_supply_vt | mp_analytics_core | supply_vt_id | FTL | fact_vehicle_info | mp_analytics_core | supply_vt_id | vt_id | 1:N |
| dim_supply_vt | mp_analytics_core | supply_vt_id | FTL | dim_pricing_vt | mp_analytics_core | supply_vt_id | pricing_vt_id | No relationship |
| fact_ptl_browsing | mp_analytics_core | browsing_id | PTL only | fact_ptl_requirements | mp_analytics_core | browsing_id | browsing_id | 1:1 |
| fact_ptl_browsing | mp_analytics_core | browsing_id | PTL only | fact_ptl_bookings | mp_analytics_core | browsing_id | browsing_id | 1:1 |
| fact_ptl_browsing | mp_analytics_core | browsing_id | PTL only | dim_consigners | mp_analytics_core | consigner_user_code | consigner_user_code | N:1 |
| fact_ptl_browsing | mp_analytics_core | browsing_id | PTL only | fact_cx_vt_browsing | mp_analytics_core | browsing_id | price_browsing_id | No relationship |
| fact_ptl_requirements | mp_analytics_core | browsing_id | PTL only | fact_demands | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_ptl_requirements | mp_analytics_core | browsing_id | PTL only | fact_ptl_browsing | mp_analytics_core | browsing_id | browsing_id | 1:1 |
| fact_ptl_requirements | mp_analytics_core | browsing_id | PTL only | fact_ptl_bookings | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_ptl_requirements | mp_analytics_core | browsing_id | PTL only | dim_consigners | mp_analytics_core | consigner_user_code | consigner_user_code | N:1 |
| fact_ptl_requirements | mp_analytics_core | browsing_id | PTL only | fact_cx_vt_browsing | mp_analytics_core | browsing_id | price_browsing_id | No relationship |
| fact_ptl_bookings | mp_analytics_core | demand_id | PTL only | fact_demands | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_ptl_bookings | mp_analytics_core | demand_id | PTL only | fact_consignments | mp_analytics_core | consignment_code | consignment_code | 1:1 |
| fact_ptl_bookings | mp_analytics_core | demand_id | PTL only | fact_demand_opsearch_summary | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_ptl_bookings | mp_analytics_core | demand_id | PTL only | fact_operators_onb | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_ptl_bookings | mp_analytics_core | demand_id | PTL only | fact_fo_segment | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_ptl_bookings | mp_analytics_core | demand_id | PTL only | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | N:1 |
| fact_ptl_bookings | mp_analytics_core | demand_id | PTL only | fact_ptl_browsing | mp_analytics_core | browsing_id | browsing_id | 1:1 |
| fact_ptl_bookings | mp_analytics_core | demand_id | PTL only | fact_ptl_requirements | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_ptl_bookings | mp_analytics_core | demand_id | PTL only | dim_consigners | mp_analytics_core | consigner_user_code | consigner_user_code | N:1 |
| fact_ptl_bookings | mp_analytics_core | demand_id | PTL only | fact_trip_payments | mp_analytics_critical | demand_id | demand_id | 1:1 |
| fact_ptl_bookings | mp_analytics_core | demand_id | PTL only | fact_operator_bidding | mp_analytics_core | demand_id | demand_id | No relationship |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_demands | mp_analytics_core | consigner_user_code | consigner_user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_cx_vt_browsing | mp_analytics_core | consigner_user_code | consigner_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_consigner_demands_lead_source | mp_analytics_core | consigner_user_code | consigner_user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_ptl_browsing | mp_analytics_core | consigner_user_code | consigner_user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_ptl_requirements | mp_analytics_core | consigner_user_code | consigner_user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_ptl_bookings | mp_analytics_core | consigner_user_code | consigner_user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | dim_consigners | mp_analytics_core | consigner_user_code | parent_user_code | 1:N (self join) |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_trip_payments | mp_analytics_critical | consigner_user_code | consigner_user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_cx_trip_expenses | mp_analytics_core | consigner_user_code | consigner_user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_leads | mp_analytics_core | consigner_user_code | consigner_user_code | 1:1 |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_cx_events_l3m | mp_analytics_core | consigner_user_code | user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_experiment_user_allocation | mp_analytics_core | consigner_user_code | user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_cx_product_subscriptions | mp_analytics_core | consigner_user_code | consigner_user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_ivr | mp_analytics_core | consigner_user_code | user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_call_logs | mp_analytics_core | consigner_user_code | caller_user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_chat_logs | mp_analytics_core | consigner_user_code | user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_chat_details | mp_analytics_core | consigner_user_code | user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_tickets | mp_analytics_core | consigner_user_code | user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_user_feedback | mp_analytics_core | consigner_user_code | user_code | 1:N |
| dim_consigners | mp_analytics_core | consigner_user_code | FTL + PTL | fact_interaction_topics | mp_analytics_core | consigner_user_code | user_code | 1:N |
| dim_mp_districts | mp_analytics_core | district_id | FTL + PTL | fact_demands | mp_analytics_core | district_id | origin_id | 1:N |
| dim_mp_districts | mp_analytics_core | district_id | FTL + PTL | fact_operators_demand_mp_events | mp_analytics_core | district_id | district_id | 1:N |
| dim_mp_districts | mp_analytics_core | district_id | FTL + PTL | fact_cx_vt_browsing | mp_analytics_core | district_id | origin_district_id | 1:N |
| dim_mp_districts | mp_analytics_core | district_id | FTL + PTL | fact_consigner_demands_lead_source | mp_analytics_core | district_id | origin_id | 1:N |
| dim_mp_districts | mp_analytics_core | district_id | FTL + PTL | dim_operator_base_district | mp_analytics_core | district_id | district_id | 1:N |
| fact_trip_payments | mp_analytics_critical | demand_id | FTL + PTL (filter ptl_flag) | fact_demands | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_trip_payments | mp_analytics_critical | demand_id | FTL + PTL (filter ptl_flag) | fact_consigner_service_stats | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_trip_payments | mp_analytics_critical | demand_id | FTL + PTL (filter ptl_flag) | fact_ptl_bookings | mp_analytics_core | demand_id | demand_id | 1:1 |
| fact_trip_payments | mp_analytics_critical | demand_id | FTL + PTL (filter ptl_flag) | dim_consigners | mp_analytics_core | consigner_user_code | consigner_user_code | N:1 |
| fact_trip_payments | mp_analytics_critical | demand_id | FTL + PTL (filter ptl_flag) | fact_cx_trip_expenses | mp_analytics_core | demand_id | demand_id | 1:N |
| fact_cx_trip_expenses | mp_analytics_core | demand_id + expense_name | FTL + PTL | fact_demands | mp_analytics_core | demand_id | demand_id | N:1 |
| fact_cx_trip_expenses | mp_analytics_core | demand_id + expense_name | FTL + PTL | dim_consigners | mp_analytics_core | consigner_user_code | consigner_user_code | N:1 |
| fact_cx_trip_expenses | mp_analytics_core | demand_id + expense_name | FTL + PTL | fact_trip_payments | mp_analytics_critical | demand_id | demand_id | N:1 |
| fact_cx_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | fact_demands | mp_analytics_core | demand_id::bigint | demand_id | N:1 |
| fact_cx_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | fact_consignments | mp_analytics_core | consignment_code | consignment_code | N:1 |
| fact_cx_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | fact_tickets | mp_analytics_core | ticket_code | ticket_code | 1:1 |
| fact_cx_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | fact_operator_tickets | mp_analytics_core | ticket_code | ticket_code | No relationship |
| fact_leads | mp_analytics_core | prospectid | FTL + PTL | fact_consigner_demands_lead_source | mp_analytics_core | prospectid | prospectid | 1:N |
| fact_leads | mp_analytics_core | prospectid | FTL + PTL | dim_consigners | mp_analytics_core | consigner_user_code | consigner_user_code | 1:1 |
| fact_cx_events_l3m | mp_analytics_core | event_date + user_code + event_name + screen_name + demand_id | FTL + PTL | fact_demands | mp_analytics_core | demand_id | demand_id | N:1 |
| fact_cx_events_l3m | mp_analytics_core | event_date + user_code + event_name + screen_name + demand_id | FTL + PTL | dim_consigners | mp_analytics_core | user_code | consigner_user_code | N:1 |
| fact_experiment_user_allocation | mp_analytics_core | id | FTL + PTL | fact_operators_onb | mp_analytics_core | user_code | operator_code | N:1 |
| fact_experiment_user_allocation | mp_analytics_core | id | FTL + PTL | dim_consigners | mp_analytics_core | user_code | consigner_user_code | N:1 |
| fact_experiment_user_allocation | mp_analytics_core | id | FTL + PTL | fact_operators_onb | mp_analytics_core | operator_code | operator_code | No relationship |
| fact_experiment_user_allocation | mp_analytics_core | id | FTL + PTL | fact_fo_segment | mp_analytics_core | operator_code | operator_code | No relationship |
| fact_experiment_user_allocation | mp_analytics_core | id | FTL + PTL | dim_operator_base_district | mp_analytics_core | operator_code | operator_code | No relationship |
| fact_cx_product_subscriptions | mp_analytics_core | subscription_id | FTL + PTL | dim_consigners | mp_analytics_core | consigner_user_code | consigner_user_code | N:1 |
| fact_cx_product_subscriptions | mp_analytics_core | subscription_id | FTL + PTL | dim_product_offerings | mp_analytics_core | product_id | product_offering_id | N:1 |
| dim_product_offerings | mp_analytics_core | product_offering_id | FTL + PTL | fact_cx_product_subscriptions | mp_analytics_core | product_offering_id | product_id | 1:N |
| fact_ivr | mp_analytics_core | id | FTL + PTL | dim_consigners | mp_analytics_core | user_code | consigner_user_code | N:1 |
| fact_call_logs | mp_analytics_core | call_log_id | FTL + PTL | fact_demands | mp_analytics_core | demand_id | demand_id | N:1 |
| fact_call_logs | mp_analytics_core | call_log_id | FTL + PTL | fact_consignments | mp_analytics_core | consignment_code | consignment_code | N:1 |
| fact_call_logs | mp_analytics_core | call_log_id | FTL + PTL | fact_operators_onb | mp_analytics_core | receiver_user_code | operator_code | N:1 |
| fact_call_logs | mp_analytics_core | call_log_id | FTL + PTL | dim_consigners | mp_analytics_core | caller_user_code | consigner_user_code | N:1 |
| fact_call_logs | mp_analytics_core | call_log_id | FTL + PTL | fact_call_transcripts | mp_analytics_core | call_log_id | call_log_id | 1:1 |
| fact_call_logs | mp_analytics_core | call_log_id | FTL + PTL | fact_chat_logs | mp_analytics_core | call_log_id | followup_call_log_id | 1:N |
| fact_call_logs | mp_analytics_core | call_log_id | FTL + PTL | fact_chat_logs | mp_analytics_core | chat_session_id | chat_session_id | N:1 |
| fact_call_logs | mp_analytics_core | call_log_id | FTL + PTL | fact_tickets | mp_analytics_core | ticket_code | ticket_code | N:1 |
| fact_call_logs | mp_analytics_core | call_log_id | FTL + PTL | fact_interaction_topics | mp_analytics_core | call_log_id | interaction_id | 1:N |
| fact_call_transcripts | mp_analytics_core | call_log_id | FTL + PTL | fact_call_logs | mp_analytics_core | call_log_id | call_log_id | 1:1 |
| fact_chat_logs | mp_analytics_core | chat_session_id | FTL + PTL | fact_consignments | mp_analytics_core | consignment_code | consignment_code | N:1 |
| fact_chat_logs | mp_analytics_core | chat_session_id | FTL + PTL | fact_operators_onb | mp_analytics_core | user_code | operator_code | N:1 |
| fact_chat_logs | mp_analytics_core | chat_session_id | FTL + PTL | dim_consigners | mp_analytics_core | user_code | consigner_user_code | N:1 |
| fact_chat_logs | mp_analytics_core | chat_session_id | FTL + PTL | fact_call_logs | mp_analytics_core | followup_call_log_id | call_log_id | N:1 |
| fact_chat_logs | mp_analytics_core | chat_session_id | FTL + PTL | fact_call_logs | mp_analytics_core | chat_session_id | chat_session_id | 1:N |
| fact_chat_logs | mp_analytics_core | chat_session_id | FTL + PTL | fact_chat_details | mp_analytics_core | chat_session_id | chat_session_id | 1:N |
| fact_chat_logs | mp_analytics_core | chat_session_id | FTL + PTL | fact_tickets | mp_analytics_core | ticket_code | ticket_code | 1:1 |
| fact_chat_logs | mp_analytics_core | chat_session_id | FTL + PTL | fact_tickets | mp_analytics_core | chat_session_id | chat_session_id | 1:1 |
| fact_chat_logs | mp_analytics_core | chat_session_id | FTL + PTL | fact_user_feedback | mp_analytics_core | chat_session_id | chat_session_id | 1:N |
| fact_chat_details | mp_analytics_core | chat_message_id | FTL + PTL | dim_consigners | mp_analytics_core | user_code | consigner_user_code | N:1 |
| fact_chat_details | mp_analytics_core | chat_message_id | FTL + PTL | fact_chat_logs | mp_analytics_core | chat_session_id | chat_session_id | N:1 |
| fact_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | fact_consignments | mp_analytics_core | consignment_code | consignment_code | N:1 |
| fact_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | fact_operator_tickets | mp_analytics_core | ticket_code | ticket_code | 1:1 |
| fact_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | fact_operators_onb | mp_analytics_core | user_code | operator_code | N:1 |
| fact_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | dim_consigners | mp_analytics_core | user_code | consigner_user_code | N:1 |
| fact_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | fact_cx_tickets | mp_analytics_core | ticket_code | ticket_code | 1:1 |
| fact_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | fact_call_logs | mp_analytics_core | ticket_code | ticket_code | 1:N |
| fact_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | fact_chat_logs | mp_analytics_core | ticket_code | ticket_code | 1:1 |
| fact_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | fact_chat_logs | mp_analytics_core | chat_session_id | chat_session_id | 1:1 |
| fact_tickets | mp_analytics_core | ticket_code | FTL + PTL (filter business_type) | fact_user_feedback | mp_analytics_core | ticket_code | ticket_code | 1:N |
| fact_user_feedback | mp_analytics_core | question_id + user_code + survey_asked_at + answer_id | FTL + PTL | fact_demands | mp_analytics_core | demand_id | demand_id | N:1 |
| fact_user_feedback | mp_analytics_core | question_id + user_code + survey_asked_at + answer_id | FTL + PTL | fact_consignments | mp_analytics_core | consignment_code | consignment_code | N:1 |
| fact_user_feedback | mp_analytics_core | question_id + user_code + survey_asked_at + answer_id | FTL + PTL | fact_operators_onb | mp_analytics_core | user_code | operator_code | N:1 |
| fact_user_feedback | mp_analytics_core | question_id + user_code + survey_asked_at + answer_id | FTL + PTL | dim_consigners | mp_analytics_core | user_code | consigner_user_code | N:1 |
| fact_user_feedback | mp_analytics_core | question_id + user_code + survey_asked_at + answer_id | FTL + PTL | fact_chat_logs | mp_analytics_core | chat_session_id | chat_session_id | N:1 |
| fact_user_feedback | mp_analytics_core | question_id + user_code + survey_asked_at + answer_id | FTL + PTL | fact_tickets | mp_analytics_core | ticket_code | ticket_code | N:1 |
| fact_user_feedback | mp_analytics_core | question_id + user_code + survey_asked_at + answer_id | FTL + PTL | dim_survey | mp_analytics_core | question_id + answer_id | question_id + answer_id | N:1 |
| fact_user_feedback | mp_analytics_core | question_id + user_code + survey_asked_at + answer_id | FTL + PTL | fact_interaction_topics | mp_analytics_core | question_id + user_code + survey_asked_at | interaction_id | No relationship |
| dim_survey | mp_analytics_core | question_id + answer_id | FTL + PTL | fact_user_feedback | mp_analytics_core | question_id + answer_id | question_id + answer_id | 1:N |
| dim_taxonomy | mp_analytics_core | topic_id | FTL + PTL | fact_interaction_topics | mp_analytics_core | topic_id | topic_id | 1:N |
| fact_interaction_topics | mp_analytics_core | interaction_id + l1_issue | FTL + PTL | fact_operators_onb | mp_analytics_core | user_code | operator_code | N:1 |
| fact_interaction_topics | mp_analytics_core | interaction_id + l1_issue | FTL + PTL | dim_consigners | mp_analytics_core | user_code | consigner_user_code | N:1 |
| fact_interaction_topics | mp_analytics_core | interaction_id + l1_issue | FTL + PTL | fact_call_logs | mp_analytics_core | interaction_id | call_log_id | N:1 |
| fact_interaction_topics | mp_analytics_core | interaction_id + l1_issue | FTL + PTL | dim_taxonomy | mp_analytics_core | topic_id | topic_id | N:1 |
| fact_interaction_topics | mp_analytics_core | interaction_id + l1_issue | FTL + PTL | fact_user_feedback | mp_analytics_core | interaction_id | question_id + user_code + survey_asked_at | No relationship |
