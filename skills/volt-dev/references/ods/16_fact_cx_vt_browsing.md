# 16_fact_cx_vt_browsing

mp_analytics_core.fact_cx_vt_browsing

**Owner:** Ekta

**Grain:** price_browsing_id

**Short description:** Stores vehicle-type (VT) price-browsing event data for consigners, including origin-to-destination lane details and tonnage quote lookups.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | price_browsing_id | One price browsing session | 2943463 | — | USE |
| 2 | consigner_code | Consigner user code | NEW DELHI | — | USE |
| 3 | created_ts | Timestamp when price browsing happened | Ambala | — | USE |
| 4 | origin_key | Origin district key, STATE_weye_DISTRICT. | RAJASTHAN_weye_KHAIRTHAL-TIJARA | — | USE |
| 5 | destination_key | Destination district key. | HARYANA_weye_AMBALA | — | USE |
| 6 | origin_district | Browse Origin | {"viaPoint": [{"unloadingDistrict": {"name": "Bangalore Urban", "placeId": "ChIJ..."}}]} | — | USE |
| 7 | destination_district | Browse Destination | 4.5 | — | USE |
| 8 | browse_region | Browse region | 1787131793842000 | — | USE |
| 9 | browse_cluster | Browse cluster | WE1002149 | — | USE |
| 10 | browse_state | Browse state | 117719 | — | USE |
| 11 | browse_city | Browse city | ChIJ9fKGzFLwDDkRpIRCk-KlO84 | — | USE |
| 12 | latlng_origin | Browse Origin coordinates. | 1001 | — | USE |
| 13 | latlng_destination | Browse Destination coordinates. | df190fae1289493c805c883c3f0ca3b7 | — | USE |
| 14 | distance | Lane distance in km | false | — | USE |
| 15 | body_type | Body type of the vehicle (e.g., 'Open', 'Container', 'Trailer'). | 1787131793844000 | — | USE |
| 16 | weight | Load weight in tonnes, entered by the consigner. | 1784814204057000 | — | USE |
| 17 | price_source | DO NOT USE | abhishek.patel@wheelseye.com | — | DNU |
| 18 | price_metadata | The prices the consigner was shown during price browsing | NULL | — | USE |
| 19 | clicked_vehicle_ids | Which vehicle types they clicked during price browsing | 163049 | — | USE |
| 20 | destination_place_id | <missing in Glossary> | ChIJEW8eQiq2DzkRFI0l9ymK0us | — | DNU |
| 21 | ts_ms | <missing in Glossary> | 1787111993848 | — | DNU |
| 22 | lsn | DO NOT USE | 48610904308088 | — | DNU |
| 23 | _event_time | DO NOT USE | 2026-08-18 22:29:53 | — | DNU |
| 24 | created_ts | Timestamp when price browsing happened | 2026-07-23 08:12:59.643 | — | DNU |
| 25 | dpyear | DO NOT USE(Use for Partition) | 2026 | — | DNU |
| 26 | dpmonth | DO NOT USE(Use for Partition) | 7 | — | DNU |
| 27 | dpday | DO NOT USE(Use for Partition) | 23 | — | DNU |
| 28 | dphour | DO NOT USE(Use for Partition) | 13 | — | DNU |
| 29 | dpymd | DO NOT USE(Use for Partition) | 20260723 | — | DNU |
| 30 | body_type | Body type of the vehicle (e.g., 'Open', 'Container', 'Trailer'). | CONTAINER | — | USE |
| 31 | latlng_origin | Browse Origin coordinates. | {"lat": 28.7032552, "lng": 77.45342219999999} | — | DNU |
| 32 | latlng_destination | Browse Destination coordinates. | {"lat": 30.900965, "lng": 75.8572758} | — | DNU |
| 33 | price_source | DO NOT USE | DS_PRICING_V2 | — | DNU |
| 34 | price_metadata | The prices the consigner was shown during price browsing | [{"id": "218", "priceShown": 32500.0}] | — | DNU |
| 35 | distance | Lane distance in km | 389045.6 | — | DNU |
