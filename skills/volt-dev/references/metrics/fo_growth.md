# FO Growth

Category: FO Growth — 39 metric(s).

## # Acquired FOs

```sql
SELECT COUNT(DISTINCT operator_code)
FROM (
  SELECT operator_code, MIN(event_date) AS first_trip_date
  FROM fact_operators_mp_events
  WHERE trips_till_date > 0
  GROUP BY operator_code
) t
WHERE first_trip_date BETWEEN :start_date AND :end_date;
```

## # Acquired FOs - 2nd Trip

```sql
SELECT COUNT(DISTINCT operator_code)
FROM (
  SELECT operator_code, MIN(event_date) AS second_trip_date
  FROM fact_operators_mp_events
  WHERE trips_till_date > 1
  GROUP BY operator_code
) t
WHERE second_trip_date BETWEEN :start_date AND :end_date;
```

## # FO Visitors

```sql
SELECT COUNT(DISTINCT operator_code)
FROM fact_operators_mp_events
WHERE landed_on_mp = 1;
```

## # LDP FO

```sql
SELECT COUNT(DISTINCT operator_code)
FROM fact_operators_mp_events
WHERE landed_on_mp = 1
  AND is_checked_loads > 0;
```

## # Ready FOs

```sql
SELECT COUNT(DISTINCT operator_code)
FROM analytics.fact_operators_onb
WHERE ready_date IS NOT NULL
  AND mp_status = 'MP Ready';
```

## # Ready FOs Vehicle

```sql
SELECT SUM(v.veh_count)
FROM analytics.fact_operators_onb f
JOIN (
  SELECT operator_code, COUNT(vehicle_number) AS veh_count
  FROM analytics.fact_vehicle_info
  WHERE vehicle_class = 'TRUCK'
  GROUP BY operator_code
) v ON f.operator_code = v.operator_code
WHERE f.ready_date IS NOT NULL
  AND f.mp_status = 'MP Ready';
```

## # Ready FOs Verified Vehicle

```sql
-- Same as # Ready FOs Vehicle but vehicle filter restricted to verified rows.
```

## # Subscribed FOs

```sql
SELECT COUNT(DISTINCT operator_code)
FROM analytics.fact_operators_onb
WHERE sub_date BETWEEN :start_date AND :end_date;
```

## # Token Paid FO

```sql
SELECT COUNT(DISTINCT operator_code)
FROM fact_operators_mp_events
WHERE landed_on_mp = 1
  AND is_token_paid > 0;
```

## # Trip FO

```sql
SELECT COUNT(DISTINCT operator_code)
FROM fact_operators_mp_events
WHERE landed_on_mp = 1
  AND total_trips_loads > 0;
```

## # WAU

```sql
SELECT COUNT(DISTINCT operator_code)
FROM fact_operators_mp_events
WHERE landed_on_mp = 1
  AND event_date >= CURRENT_DATE - 7;
```

## % Acquired to 2nd Trip

```sql
SELECT
  COUNT(DISTINCT CASE WHEN second_trip_date <= first_trip_date + 30 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS pct_2nd_30d
FROM (
  SELECT operator_code,
         MIN(CASE WHEN trips_till_date >= 1 THEN event_date END) AS first_trip_date,
         MIN(CASE WHEN trips_till_date >= 2 THEN event_date END) AS second_trip_date
  FROM fact_operators_mp_events
  GROUP BY operator_code
) c
WHERE first_trip_date IS NOT NULL;
```

## % Acquired to 3rd Trip

```sql
-- Same shape as % Acquired to 2nd Trip but with trips_till_date >= 3 for the third_trip_date.
```

## % LDP FO

```sql
SELECT
  COUNT(DISTINCT CASE WHEN is_checked_loads > 0 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS pct_ldp
FROM fact_operators_mp_events
WHERE landed_on_mp = 1;
```

## % LDP to Token Paid

```sql
SELECT
  COUNT(DISTINCT CASE WHEN is_token_paid > 0 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT CASE WHEN is_checked_loads > 0 THEN operator_code END), 0) AS pct_ldp_to_token
FROM fact_operators_mp_events
WHERE landed_on_mp = 1;
```

## % Matching Feature FO

```sql
SELECT
  COUNT(DISTINCT CASE WHEN is_checked_loads_matching > 0 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS pct_matching
FROM fact_operators_mp_events
WHERE landed_on_mp = 1
  AND event_date >= '2025-06-01';
```

## % ODVT Filter FO

```sql
SELECT
  COUNT(DISTINCT CASE WHEN is_loading_filter_used = 1
                        OR is_unloading_filter_used = 1
                      THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS pct_filter_used
FROM fact_operators_mp_events
WHERE landed_on_mp = 1;
```

## % Onboarding Rate (Subs → 1st Trip)

```sql
SELECT
  s.sub_date_window,
  COUNT(DISTINCT CASE WHEN e.event_date <= s.sub_date + 7 AND e.trips_till_date > 0
                      THEN s.operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT s.operator_code), 0) AS pct_sub_to_trip_7d
FROM analytics.fact_operators_onb s
LEFT JOIN fact_operators_mp_events e ON s.operator_code = e.operator_code
WHERE s.has_sub = 1
GROUP BY s.sub_date_window;
```

## % Plc to Trip (FO)

```sql
SELECT
  COUNT(DISTINCT CASE WHEN total_trips_loads > 0 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT CASE WHEN total_placed_loads > 0 THEN operator_code END), 0) AS pct_plc_to_trip
FROM fact_operators_mp_events;
```

## % Ready FO

```sql
SELECT
  COUNT(DISTINCT CASE WHEN ready_fo = 1 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS pct_ready
FROM fact_operators_mp_events
WHERE landed_on_mp = 1;
```

## % Ready FO (No Plc in 90 days)

```sql
WITH ready AS (
  SELECT DISTINCT operator_code
  FROM fact_operators_mp_events
  WHERE ready_fo = 1
),
recent_plc AS (
  SELECT DISTINCT operator_code
  FROM fact_operators_mp_events
  WHERE total_placed_loads > 0
    AND event_date >= CURRENT_DATE - 90
)
SELECT
  (COUNT(DISTINCT r.operator_code) - COUNT(DISTINCT p.operator_code)) * 1.0
  / NULLIF(COUNT(DISTINCT v.operator_code), 0) AS pct_dormant_ready
FROM (SELECT DISTINCT operator_code FROM fact_operators_mp_events WHERE landed_on_mp = 1) v
LEFT JOIN ready r ON v.operator_code = r.operator_code
LEFT JOIN recent_plc p ON v.operator_code = p.operator_code;
```

## % Reverse Trip FO

```sql
SELECT
  COUNT(DISTINCT CASE WHEN second_trip_date <= first_trip_date + 30 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS pct_2nd_30d
FROM (
  SELECT operator_code,
         MIN(CASE WHEN trips_till_date >= 1 THEN event_date END) AS first_trip_date,
         MIN(CASE WHEN trips_till_date >= 2 THEN event_date END) AS second_trip_date
  FROM fact_operators_mp_events
  GROUP BY operator_code
) c
WHERE first_trip_date IS NOT NULL;
```

## % Token Paid FO

```sql
SELECT
  COUNT(DISTINCT CASE WHEN is_token_paid > 0 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS pct_token_paid
FROM fact_operators_mp_events
WHERE landed_on_mp = 1;
```

## % Token Paid to Plc

```sql
SELECT
  COUNT(DISTINCT CASE WHEN total_placed_loads > 0 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT CASE WHEN is_token_paid > 0 THEN operator_code END), 0) AS pct_token_to_plc
FROM fact_operators_mp_events;
```

## % VA Feature FO

```sql
SELECT
  COUNT(DISTINCT CASE WHEN is_marked_veh_available = 1
                        OR is_marked_veh_not_available = 1
                      THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS pct_va_feature
FROM fact_operators_mp_events
WHERE landed_on_mp = 1
  AND event_date >= '2025-11-01';
```

## % Vehicle Available

```sql
SELECT
  COUNT(DISTINCT CASE WHEN is_marked_veh_available = 1 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS pct_va_positive
FROM fact_operators_mp_events
WHERE landed_on_mp = 1;
```

## % WAU

```sql
SELECT
  COUNT(DISTINCT CASE WHEN event_date >= CURRENT_DATE - 7 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS pct_wau
FROM fact_operators_mp_events
WHERE landed_on_mp = 1;
```

## Churned FOs

```sql
WITH cohort AS (
  SELECT DISTINCT operator_code, DATE_TRUNC('month', event_date) AS cohort_month
  FROM fact_operators_mp_events
  WHERE total_trips_loads > 0
),
last_trip AS (
  SELECT operator_code, MAX(event_date) AS last_trip_date
  FROM fact_operators_mp_events
  WHERE total_trips_loads > 0
  GROUP BY operator_code
)
SELECT
  c.cohort_month,
  COUNT(DISTINCT CASE WHEN l.last_trip_date < CURRENT_DATE - INTERVAL '1 month'
                      THEN c.operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT c.operator_code), 0) AS churn_pct
FROM cohort c JOIN last_trip l USING (operator_code)
GROUP BY c.cohort_month;
```

## FO Segment (Trip-Rank Cohort)

```sql
SELECT DISTINCT fo_segment
FROM fact_operators_mp_events;
-- (table sometimes referred to as fact_fo_mp_events)

-- Common usage as a split:
SELECT
  fo_segment,
  COUNT(DISTINCT operator_code) AS fo_count
FROM fact_operators_mp_events
WHERE landed_on_mp = 1
GROUP BY fo_segment;
```

## Token per FO

```sql
SELECT
  SUM(CASE WHEN is_token_paid > 0 THEN is_token_paid_loads END) * 1.0
  / NULLIF(COUNT(DISTINCT CASE WHEN is_token_paid > 0 THEN operator_code END), 0) AS tokens_per_fo
FROM fact_operators_mp_events;
-- WARN: is_token_paid_loads is doubled in source; dashboard divides accordingly.
```

## Visitors - Vehicle Attributes - Collection

```sql
-- Visitors scope: landed_on_mp = 1 AND fo_sub_type = 'Subs' from 2026-04-01.
-- Vehicle attributes parsed from operator_app_events_current.miscellaneous on screens:
--   web_active_loads, web_confirm_load, web_preffered_vehicle.
-- Output: % attr verified overall, split by Onboarding flow / Token flow / Homepage,
--         and % vehicles verified (apollo_operator_vehicle.attribute_verified_by NOT NULL).
```

## Operator Fleet Size

```sql
select operator_code, count(vehicle_id) as vehicle_count,
case when count(vehicle_id)=1 then 'SVO'
when count(vehicle_id)<=4 then 'SFO'
when count(vehicle_id)>=5 then 'MFO'
else null end as fleet_size
from mp_analytics_core.fact_vehicle_info
where live_date is not null
and deboarding_date is null
group by 1
```

## Operator Base Location

```sql
select a.operator_code, b.district, b.cluster, b.region, b.sub_cluster, b.tier
from mp_analytics_core.dim_operator_base_district a
left join mp_analytics_core.dim_mp_districts b on a.district_id=b.district_id
```

## Avg Opsearch FOs per DR

```sql
SELECT
    DATE_TRUNC('week', f.demand_date)::date              AS week_start,
    f.demand_region                                      AS split,
    COUNT(DISTINCT CASE WHEN f.dr_flag = 1 THEN f.demand_id END) AS total_drs,

    -- Avg Opsearch FOs per DR
    ROUND(AVG(CASE WHEN f.dr_flag = 1 THEN o.total_operators::float END), 1) AS avg_opsearch_fos_per_dr,


FROM mp_analytics_core.mp_demand_details f
LEFT JOIN mp_analytics_core.fact_demand_opsearch_summary o
       ON o.demandid = f.demand_id
WHERE f.metadata_plt != 'true'
  AND f.customer_type != 'ENTERPRISE'
  AND f.customer_flag  = 'WE_Customer'
  AND (f.consigner_freight_fare > 1000 OR f.consigner_freight_fare IS NULL)
  AND f.demand_date >= DATEADD(week, -12, DATE_TRUNC('week', CURRENT_DATE))
  AND f.demand_date <  DATE_TRUNC('week', CURRENT_DATE)
GROUP BY 1, 2
ORDER BY 1, 2;
```

## Avg Trip FO Ratio per DR

```sql
SELECT
    DATE_TRUNC('week', f.demand_date)::date              AS week_start,
    f.demand_region                                      AS split,
    COUNT(DISTINCT CASE WHEN f.dr_flag = 1 THEN f.demand_id END) AS total_drs,


    -- Avg Trip FOs per DR
    ROUND(AVG(CASE WHEN f.dr_flag = 1 THEN o.trip_fo::float END), 1)         AS avg_trip_fos_per_dr,

    -- Trip FO Ratio
    AVG(CASE WHEN f.dr_flag = 1 THEN o.trip_fo::float END)
      / NULLIF(AVG(CASE WHEN f.dr_flag = 1 THEN o.total_operators::float END), 0) AS trip_fo_ratio

FROM mp_analytics_core.mp_demand_details f
LEFT JOIN mp_analytics_core.fact_demand_opsearch_summary o
       ON o.demandid = f.demand_id
WHERE f.metadata_plt != 'true'
  AND f.customer_type != 'ENTERPRISE'
  AND f.customer_flag  = 'WE_Customer'
  AND (f.consigner_freight_fare > 1000 OR f.consigner_freight_fare IS NULL)
  AND f.demand_date >= DATEADD(week, -12, DATE_TRUNC('week', CURRENT_DATE))
  AND f.demand_date <  DATE_TRUNC('week', CURRENT_DATE)
GROUP BY 1, 2
ORDER BY 1, 2;
```

## # New Token FOs

```sql
SELECT DATE_TRUNC('week', e.event_date)::date AS week_start,
       COUNT(DISTINCT CASE WHEN e.is_token_paid > 0
                            AND (e.token_till_date - e.is_token_paid_loads) = 0
                           THEN e.operator_code END) AS new_token_fos
FROM analytics.fact_operators_mp_events e
WHERE e.landed_on_mp = 1 AND e.fo_sub_type = 'Subs'
GROUP BY 1;
```

## # Newly Activated FOs

```sql
SELECT DATE_TRUNC('week', e.event_date)::date AS week_start,
       COUNT(DISTINCT CASE WHEN e.total_trips_loads > 0
                            AND (e.trips_till_date - e.total_trips_loads) = 0
                           THEN e.operator_code END) AS newly_activated_fos
FROM analytics.fact_operators_mp_events e
WHERE e.fo_sub_type = 'Subs'
GROUP BY 1;
```

## % Visitor to VA

```sql
WITH veh_avail AS (
  SELECT DATE_TRUNC('week', avs.snapshot_time)::date AS week_start,
         COUNT(DISTINCT CASE WHEN avs.remark='AVAILABLE' THEN avs.op_code END) AS avail_fos
  FROM analytics.apollo_vehicle_availability_snapshot avs
  JOIN analytics.fact_operators_onb onb ON avs.op_code = onb.operator_code AND onb.sub_date > '1970-01-01'
  JOIN analytics.fact_operators_mp_events fp ON fp.operator_code = avs.op_code AND fp.landed_on_mp = 1
  GROUP BY 1)
SELECT DATE_TRUNC('week', e.event_date)::date AS week_start,
       100.0 * va.avail_fos / NULLIF(COUNT(DISTINCT e.operator_code),0) AS visitor_to_va_pct
FROM analytics.fact_operators_mp_events e
LEFT JOIN veh_avail va ON va.week_start = DATE_TRUNC('week', e.event_date)::date
WHERE e.landed_on_mp = 1 AND e.fo_sub_type = 'Subs'
GROUP BY 1, va.avail_fos;
```

## % 1st Trip to 2nd Trip (n-day cohort)

```sql
WITH raw_ AS (
  SELECT c.operator_code, c.consignment_time::date AS placement_date,
         ROW_NUMBER() OVER (PARTITION BY c.operator_code ORDER BY c.consignment_time) AS ranker
  FROM mp_analytics_critical.fact_consignments_full c
  WHERE c.consignment_state != 'CANCELLED'
    AND c.demand_id IN (SELECT demand_id FROM mp_analytics_core.mp_demand_details
                        WHERE metadata_plt != 'true' AND customer_type != 'ENTERPRISE'
                          AND customer_flag = 'WE_Customer'
                          AND (consigner_freight_fare > 1000 OR consigner_freight_fare IS NULL))
), cohort AS (
  SELECT operator_code,
         MAX(CASE WHEN ranker=1 THEN placement_date END) AS first_trip_date,
         MAX(CASE WHEN ranker=2 THEN placement_date END) AS second_trip_date
  FROM raw_ GROUP BY 1)
SELECT date_trunc('week', first_trip_date)::date AS week,
       COUNT(DISTINCT operator_code) AS first_trip_fos,
       100.0 * COUNT(DISTINCT CASE WHEN second_trip_date <= first_trip_date + 30 THEN operator_code END)
             / NULLIF(COUNT(DISTINCT operator_code),0) AS pct_2nd_trip_30d
FROM cohort GROUP BY 1;
```
