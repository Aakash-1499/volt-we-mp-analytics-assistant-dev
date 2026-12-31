# Demand Journey

Category: Demand Journey — 12 metric(s).

## % Browse to Demand

```sql
SELECT COUNT(DISTINCT CASE WHEN d.price_browsing_id IS NOT NULL THEN v.consigner_code END) * 100.0 / NULLIF(COUNT(DISTINCT v.consigner_code), 0) FROM mp_analytics_core.fact_cx_vt_browsing v LEFT JOIN (SELECT DISTINCT price_browsing_id FROM mp_analytics_core.fact_demands WHERE price_browsing_id IS NOT NULL AND demand_time >= DATEADD(month,-7,CURRENT_DATE)) d ON d.price_browsing_id = v.price_browsing_id WHERE NVL(v.deleted, FALSE) = FALSE AND v.price_browsing_id IS NOT NULL AND v.created_ts < CURRENT_DATE
```

## % Browse to DR

```sql
SELECT COUNT(DISTINCT CASE WHEN d.dr_flag = 1 THEN v.consigner_code END) * 100.0 / NULLIF(COUNT(DISTINCT v.consigner_code), 0) FROM mp_analytics_core.fact_cx_vt_browsing v LEFT JOIN (SELECT price_browsing_id, MAX(dr_flag) AS dr_flag FROM mp_analytics_core.fact_demands WHERE price_browsing_id IS NOT NULL AND demand_time >= DATEADD(month,-7,CURRENT_DATE) GROUP BY 1) d ON d.price_browsing_id = v.price_browsing_id WHERE NVL(v.deleted, FALSE) = FALSE AND v.price_browsing_id IS NOT NULL AND v.created_ts < CURRENT_DATE
```

## % Browse to Trip

```sql
SELECT COUNT(DISTINCT CASE WHEN d.trip_flag = 1 THEN v.consigner_code END) * 100.0 / NULLIF(COUNT(DISTINCT v.consigner_code), 0) FROM mp_analytics_core.fact_cx_vt_browsing v LEFT JOIN (SELECT price_browsing_id, MAX(trip_flag) AS trip_flag FROM mp_analytics_core.fact_demands WHERE price_browsing_id IS NOT NULL AND demand_time >= DATEADD(month,-7,CURRENT_DATE) GROUP BY 1) d ON d.price_browsing_id = v.price_browsing_id WHERE NVL(v.deleted, FALSE) = FALSE AND v.price_browsing_id IS NOT NULL AND v.created_ts < CURRENT_DATE
```

## DAU

```sql
SELECT COUNT(DISTINCT user_code) FROM mp_analytics_core.fact_daily_active_consigners WHERE login_date = CURRENT_DATE - 1
```

## % DAU to Browsing

```sql
SELECT COUNT(DISTINCT CASE WHEN v.consigner_code IS NOT NULL THEN d.user_code END) * 100.0 / NULLIF(COUNT(DISTINCT d.user_code), 0) FROM mp_analytics_core.fact_daily_active_consigners d LEFT JOIN (SELECT DISTINCT consigner_code, created_ts::date AS browse_date FROM mp_analytics_core.fact_cx_vt_browsing WHERE NVL(deleted, FALSE) = FALSE AND price_browsing_id IS NOT NULL) v ON v.consigner_code = d.user_code AND v.browse_date = d.login_date WHERE d.login_date = CURRENT_DATE - 1
```

## % Acceptance to Trip

```sql
select demand_date, count(distinct case when accepted is not null and auto_cancelled is null and trip_flag = 1 then demand_id end)*1.0/nullif(count(distinct case when accepted is not null and auto_cancelled is null then demand_id end),0) as "% Acceptance to Trip"
from (
        select a.*
                        , fc.accepted
                        , cx.auto_cancelled
                        , cx.demand_id as cancelled 
                        from mp_analytics_core.fact_consigner_demands_lead_source a 
                        left join (
                                select demand_id, max(gtl_time) as accepted
                                from mp_analytics_critical.fact_consignments_full
                                group by demand_id
                        ) fc on a.demand_id = fc.demand_id
                        
                        left join (
                                select demand_id, max(case when cancel_remarks = 'AUTO_CANCELLED_NO_ACTIVITY' then cancel_time end) as auto_cancelled
                                from mp_analytics_core.fact_consignment_cancellations
                                group by demand_id
                        ) cx on a.demand_id = cx.demand_id
                        
                        where plc_flag=1 
)
group by 1
```

## % Demand to DR

```sql
SELECT
  COUNT(DISTINCT CASE WHEN dr_flag = 1 THEN demand_id END) * 1.0
  / NULLIF(COUNT(DISTINCT demand_id), 0) AS pct_demand_to_dr
FROM fact_consigner_demands_lead_source;
```

## % Demand to Trip

```sql
SELECT
  COUNT(DISTINCT CASE WHEN trip_flag = 1 THEN demand_id END) * 1.0
  / NULLIF(COUNT(DISTINCT demand_id), 0) AS pct_demand_to_trip
FROM fact_consigner_demands_lead_source;
```

## % DR to Plc

```sql
SELECT
  COUNT(DISTINCT CASE WHEN plc_flag = 1 THEN demand_id END) * 1.0
  / NULLIF(COUNT(DISTINCT CASE WHEN dr_flag = 1 THEN demand_id END), 0) AS pct_dr_to_plc
FROM fact_consigner_demands_lead_source;
```

## % Plc to Acceptance

```sql
SELECT
    demand_date,
    COUNT(DISTINCT CASE WHEN accepted IS NOT NULL AND auto_cancelled IS NULL THEN demand_id END) * 1.0
      / NULLIF(COUNT(DISTINCT demand_id), 0)                   AS "% Plc to accepted"
FROM (
    SELECT a.demand_id, a.demand_date,
           fc.accepted, cx.auto_cancelled
    FROM mp_analytics_core.fact_consigner_demands_lead_source a
    LEFT JOIN (
        SELECT demand_id, MAX(gtl_time) AS accepted
        FROM mp_analytics_core.fact_consignments
        GROUP BY 1
    ) fc ON fc.demand_id = a.demand_id
    LEFT JOIN (
        SELECT demand_id,
               MAX(CASE WHEN cancel_remarks = 'AUTO_CANCELLED_NO_ACTIVITY'
                        THEN cancel_time END) AS auto_cancelled
        FROM mp_analytics_core.fact_consignment_cancellations
        GROUP BY 1
    ) cx ON cx.demand_id = a.demand_id
    WHERE a.plc_flag = 1
)
GROUP BY 1
```

## % Plc to Trip

```sql
SELECT
  COUNT(DISTINCT CASE WHEN trip_flag = 1 THEN demand_id END) * 1.0
  / NULLIF(COUNT(DISTINCT CASE WHEN plc_flag = 1 THEN demand_id END), 0) AS pct_plc_to_trip
FROM fact_consigner_demands_lead_source;
```

## % Plc Auto Cancelled

```sql
SELECT demand_week,
       COUNT(DISTINCT CASE WHEN fc.accepted IS NULL AND cx.auto_cancelled IS NOT NULL THEN unit END) * 1.0
     / NULLIF(COUNT(DISTINCT unit), 0)
FROM fact_consigner_demands_lead_source  -- unit = CASE cx_segment WHEN 'New' THEN consigner_user_code ELSE codvt END
WHERE plc_flag = 1
GROUP BY 1;
```
