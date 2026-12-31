# 13_dim_mp_districts

mp_analytics_core.dim_mp_districts

**Owner:** Gajinder

**Grain:** District

**Short description:** This table contains all possible districts where demand can be created.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | district_id | Unique identifier of district's. <br>This columns will be joined on origin_id, destination_id, district_id, ect. | 1 | — | USE |
| 2 | key | Natural join key in STATE_weye_DISTRICT format (literal _weye_ separator). Exists in mp_analytics_core.dim_mp_districts | HARYANA_weye_FARIDABAD | — | USE |
| 3 | district | Name of district. | FARIDABAD_HARYANA | — | USE |
| 4 | state | Name of district's state. | HARYANA | — | USE |
| 5 | cluster_id | Unique identifier of district's cluster. <br>This columns will be joined on origin_cluster_id, destination_cluster_id, ect. | 0 | — | USE |
| 6 | cluster | Name of the cluster. It is group of districts. | NCR | — | USE |
| 7 | region | NCR if the demand origin is in the NCR region; Non_NCR otherwise. | NCR | — | USE |
| 8 | sub_cluster | <missing in Glossary> | NCR (NORTH WEST DELHI_DELHI) | — | USE |
| 9 | zone | <missing in Glossary> | NORTH | — | USE |
| 10 | tier |  | Tier1 | - | USE |
