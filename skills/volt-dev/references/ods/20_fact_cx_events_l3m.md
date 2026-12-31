# 20_fact_cx_events_l3m

mp_analytics_core.fact_cx_events_l3m

**Owner:** Gajinder

**Grain:** pre-aggregated daily rollup per event_date × user/device × event_name × action/category × screen × demand × payload × platform/version/UTM context

**Short description:** This table contains consigner app events data for last 3 months.
Use below tables for olders events analysis,
mp_analytics_core.fact_cx_events_l12m
mp_analytics_core.fact_cx_events_l24m

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | event_date | Calendar date of the event (or timestamp when the event occurred). | 2026-08-17 | — | USE |
| 2 | user_code | Identifier for any MP user : CX/FO/WE(internal WE user) | WE2477229 | — | USE |
| 3 | demand_id | Unique identifier of a demand created by a consigner. | 4826862 | — | USE |
| 4 | event_name | Name of the event trigger on certain action on app. | v1_add_lr | — | USE |
| 5 | event_action | Type of action done on app : Click, View, Scroll. | click | — | USE |
| 6 | event_category | It is space identifier on screen for event done on app. | trip_details | — | USE |
| 7 | screen_name | It is name of the page event triggered. | at_loading | — | USE |
| 8 | entity | It is used to save event attributes. Commonly, it contains demand_id. | {"ph":"","us":"google","uc":"Generic","um":"transport service"} | — | USE |
| 9 | miscellaneous | It is used to save event attributes. Commonly saved as key:value pairs delimited by ::. | up_src:man::up_idx:0 | — | USE |
| 10 | target_product | Product dentification for the event. <br>For consigner event tables = book_truck<br>For operator event tables = (generic, marketplace, login) | book_truck | — | DNU |
| 11 | app_info_id | It identifies event triggered on app or web. | com.wheelseye.consigner | — | USE |
| 12 | event_platform | android (~71%), ios, mweb, '', web. | android | — | USE |
| 13 | city | City where event was trigger. Source for this is bigquery. | Ghaziabad | — | USE |
| 14 | region | Geo-IP state, title-cased. Top: Delhi, Mumbai, Bengaluru, Ahmedabad, Pune. | Karnataka | — | USE |
| 15 | app_version | App version at the time of the event. | 17.5.0 | — | USE |
| 16 | device_id | Unique identifier for device using app/web. | 34dc7ef278efe177 | — | USE |
| 17 | source_utm | Install/visit attribution: google-play, whatsapp, organic, google, (not%20set) (URL-encoded). | google-play | — | USE |
| 18 | campaign_utm | Campaign name; blank ~89%. Top: mp_eventBangMSME, sup_to_acq, Generic, Brand, retention_baseline. | Generic_Mumbai | — | USE |
| 19 | medium_utm | UTM medium — for paid search this holds the keyword, not a medium. | organic | — | USE |
| 20 | unique_session | Count of distinct sessions unique on event_date × user/device × event_name × action/category × screen × demand × payload × platform/version/UTM context. | 1 | — | USE |
| 21 | total_counts | Number of times event fires unique on event_date × user/device × event_name × action/category × screen × demand × payload × platform/version/UTM context. | 32 | — | USE |
| 22 | min_timestamp | Epoch microseconds of earliest raw event unique on event_date × user/device × event_name × action/category × screen × demand × payload × platform/version/UTM context. | 1786961546350021 | — | USE |
| 23 | max_timestamp | Epoch microseconds of latest raw event unique on event_date × user/device × event_name × action/category × screen × demand × payload × platform/version/UTM context. | 1786961659179048 | — | USE |
