# 3_dim_operator_base_district

mp_analytics_core.dim_operator_base_district

**Owner:** Gajinder

**Grain:** operator_code

**Short description:** This tabe contains fleet operator base location information at district level. Corresponding to district cluster is also mentioned.
District name and cluster name can be identified using table anaytics.dim_mp_districts

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. | WE1000021 | — | USE |
| 5 | district_id | Integer ID of a district. Joinable via dim_mp_districts. | 21 | — | USE |
| 6 | cluster_id | Integer ID of a geographic cluster .Joinable via dim_mp_districts. | 21 | — | USE |
