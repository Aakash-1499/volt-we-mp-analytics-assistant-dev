# 25_fact_operator_events_l3m

mp_analytics_core.fact_operator_events_l3m

**Owner:** Aakash

**Grain:** event_date, 
event_name,
event_action,
screen_name

**Short description:** This table contains Operator clickstream data for the last 3 months

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | event_date | Calendar date of the event (or timestamp when the event occurred). | 2026-08-17 | — | USE |
| 2 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. | WE723012 | — | USE |
| 3 | demand_id | Unique identifier of a demand created by a consigner. | 4826862 | — | USE |
| 4 | event_name | Name of the event trigger on certain action on app. | v1_back_btn | — | USE |
| 5 | event_action | Type of action done on app : Click, View, Scroll. | click | — | USE |
| 6 | event_category | It is space identifier on screen for event done on app. | top_nav | — | USE |
| 7 | screen_name | It is name of the page event triggered. | choose_plan | — | USE |
| 8 | entity | It is used to save event attributes. Commonly, it contains demand_id. | {"ph":"","us":"google","uc":"Generic","um":"transport service"} | — | USE |
| 9 | miscellaneous | It is used to save event attributes. Commonly saved as key:value pairs delimited by ::. | up_src:man::up_idx:0 | — | USE |
| 10 | target_product | Product dentification for the event. <br>For consigner event tables = book_truck<br>For operator event tables = (generic, marketplace, login) | book_truck | — | DNU |
| 11 | app_info_id | It identifies event triggered on app or web. | com.wheelseye.driver | — | USE |
| 12 | app_version | App version at the time of the event. | 24.4.0 | — | USE |
| 13 | device_id | Unique identifier for device using app/web. | B014538B-903D-452F-8511-A23812351EE | — | USE |
| 14 | vehicle_id | Unique internal identifier of a specific vehicle in the WheelsEye system. | VD{vehicleNo: DL1LAQ1703, vId: 3557500, isExpiring: false} | — | USE |
| 15 | city | City where event was trigger. Source for this is bigquery. | New Delhi | — | USE |
| 16 | region | Name of region. Defined by grouping the districts on the basis of maturity of the Wheelseye Marketplace business. | Delhi Division | — | USE |
| 17 | source_utm | Install/visit attribution: google-play, whatsapp, organic, google, (not%20set) (URL-encoded). | google-play | — | USE |
| 18 | campaign_utm | Campaign name; blank ~89%. Top: mp_eventBangMSME, sup_to_acq, Generic, Brand, retention_baseline. | Generic_Mumbai | — | USE |
| 19 | medium_utm | UTM medium — for paid search this holds the keyword, not a medium. | organic | — | USE |
| 20 | unique_session | Count of distinct sessions unique on event_date × user/device × event_name × action/category × screen × demand × payload × platform/version/UTM context. | 1 | — | USE |
| 21 | total_counts | Number of times event fires unique on event_date × user/device × event_name × action/category × screen × demand × payload × platform/version/UTM context. | 43 | — | USE |
| 22 | min_timestamp | Epoch microseconds of earliest raw event unique on event_date × user/device × event_name × action/category × screen × demand × payload × platform/version/UTM context. | 1787432768248005 | — | USE |
| 23 | max_timestamp | Epoch microseconds of latest raw event unique on event_date × user/device × event_name × action/category × screen × demand × payload × platform/version/UTM context. | 1787432948204071 | — | USE |
