# 5_fact_operators_onb

mp_analytics_core.fact_operators_onb

**Owner:** Mohit

**Grain:** operator_code

**Short description:** Operator onboarding / readiness fact. One row per operator capturing their subscription date, marketplace-ready date, current MP status (MP Ready / Not Ready), and flags indicating whether they have completed key readiness steps (has_sub, has_vt, has_preferred_state). Used to track the FO activation funnel from signup to marketplace-ready.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | operator_code | Unique identifier of a fleet operator (FO). WheelsEye internal code, typically starts with 'WE'. | WE212659 | — | USE |
| 2 | sub_date | Date the operator subscribed (took a paid plan). NULL if never subscribed. | (NULL) | — | USE |
| 3 | ready_date | Date the operator became 'MP Ready' (all readiness criteria met). | 2020-07-05T18:30:00.000Z | — | USE |
| 4 | mp_status | Marketplace status of the FO: 'MP Ready', 'MP Not Ready', etc. | MP Ready | — | USE |
| 5 | has_sub | 1 if the operator has an active subscription. (String '0'/'1' in onboarding table.) | 1 | — | USE |
| 6 | has_vt | 1 if the operator has at least one vehicle type registered. | 1 | — | USE |
| 7 | has_preferred_state | 1 if the operator has set a preferred operating state. | 1 | — | USE |
| 8 | readiness_source | Source of the operator readiness data — e.g., 'Self Input Attributes', 'Ops Verified'. | Self Input Attributes | — | USE |
