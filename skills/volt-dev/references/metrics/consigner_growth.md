# Consigner Growth

Category: Consigner Growth — 38 metric(s).

## #Signups

```sql
SELECT signup_month, COUNT(DISTINCT consigner_user_code)
FROM fact_consigner_demands_lead_source
WHERE cx_segment = 'New'
  AND login_date <= CURRENT_DATE - 60
GROUP BY 1;
```

## %Signup to acquisition

```sql
SELECT COUNT(DISTINCT CASE WHEN DATEDIFF(day, login_date, acq_date) <= 29 THEN consigner_user_code END) * 1.0/ NULLIF(COUNT(DISTINCT consigner_user_code), 0)
FROM (SELECT consigner_user_code, login_date,MAX(CASE WHEN trip_rank = 1 THEN latest_acq_time END) OVER (PARTITION BY consigner_user_code)::date AS acq_date
      FROM fact_consigner_demands_lead_source WHERE cx_segment = 'New')
WHERE login_date <= CURRENT_DATE - 30;
```

## %Signup to VT

```sql
SELECT COUNT(DISTINCT CASE WHEN DATEDIFF(day, f.login_date, v.vt_time) <= 29
                           THEN f.consigner_user_code END) * 1.0
     / NULLIF(COUNT(DISTINCT f.consigner_user_code), 0)
FROM fact_consigner_demands_lead_source f
LEFT JOIN (SELECT consigner_code,
                  MIN(TIMESTAMP 'epoch' + created / 1000000.0 * INTERVAL '1 second') AS vt_time
           FROM fact_cx_vt_browsing GROUP BY 1) v
       ON v.consigner_code = f.consigner_user_code
WHERE f.cx_segment = 'New' AND f.login_date <= CURRENT_DATE - 30;
```

## %Signup to Demand

```sql
SELECT COUNT(DISTINCT CASE WHEN DATEDIFF(day, login_date, demand_date) <= 29
                           THEN consigner_user_code END) * 1.0
     / NULLIF(COUNT(DISTINCT consigner_user_code), 0)
FROM fact_consigner_demands_lead_source
WHERE cx_segment = 'New' AND login_date <= CURRENT_DATE - 30;
```

## %Signup to DR

```sql
SELECT COUNT(DISTINCT CASE WHEN DATEDIFF(day, login_date, dr_date) <= 29
                           THEN consigner_user_code END) * 1.0
     / NULLIF(COUNT(DISTINCT consigner_user_code), 0)
FROM (SELECT consigner_user_code, login_date,
             MIN(CASE WHEN dr_flag = 1 THEN demand_date END)
                 OVER (PARTITION BY consigner_user_code) AS dr_date
      FROM fact_consigner_demands_lead_source WHERE cx_segment = 'New')
WHERE login_date <= CURRENT_DATE - 30;
```

## %Signup to Plc

```sql
SELECT COUNT(DISTINCT CASE WHEN DATEDIFF(day, login_date, plc_date) <= 29
                           THEN consigner_user_code END) * 1.0
     / NULLIF(COUNT(DISTINCT consigner_user_code), 0)
FROM (SELECT consigner_user_code, login_date,
             MIN(CASE WHEN plc_flag = 1 THEN demand_date END)
                 OVER (PARTITION BY consigner_user_code) AS plc_date
      FROM fact_consigner_demands_lead_source WHERE cx_segment = 'New')
WHERE login_date <= CURRENT_DATE - 30;
```

## %Acq to 2nd trip

```sql
SELECT COUNT(DISTINCT CASE WHEN b.demand_date < a.demand_date + 30
                           THEN a.consigner_user_code END) * 1.0
     / NULLIF(COUNT(DISTINCT a.consigner_user_code), 0)
FROM fact_consigner_demands_lead_source a
LEFT JOIN fact_consigner_demands_lead_source b
       ON b.consigner_user_code = a.consigner_user_code
      AND b.demand_time > a.demand_time
      AND b.trip_flag = 1 AND b.placement_rank = 2
WHERE a.cx_segment = 'New' AND a.trip_flag = 1
  AND a.demand_date <= CURRENT_DATE - 30;
```

## %Acq to Onboarding

```sql
SELECT COUNT(DISTINCT CASE WHEN b.demand_date < a.demand_date + 30
                           THEN a.consigner_user_code END) * 1.0
     / NULLIF(COUNT(DISTINCT a.consigner_user_code), 0)
FROM fact_consigner_demands_lead_source a
LEFT JOIN fact_consigner_demands_lead_source b
       ON b.consigner_user_code = a.consigner_user_code
      AND b.demand_time > a.demand_time
      AND b.trip_flag = 1 AND b.placement_rank = 4
WHERE a.cx_segment = 'New' AND a.trip_flag = 1
  AND a.demand_date <= CURRENT_DATE - 30;
```

## %Retention

```sql
WITH acq AS (
    SELECT consigner_user_code,
           MIN(CASE WHEN trip_rank = 1 THEN latest_acq_time END)::date AS acq_date
    FROM fact_consigner_demands_lead_source GROUP BY 1
),
qualified AS (
    SELECT a.consigner_user_code, a.acq_date
    FROM acq a
    JOIN fact_consigner_demands_lead_source f
      ON f.consigner_user_code = a.consigner_user_code AND f.trip_flag = 1
     AND f.demand_date >= a.acq_date AND f.demand_date < a.acq_date + 90
    WHERE a.acq_date IS NOT NULL
    GROUP BY 1, 2
)
SELECT COUNT(DISTINCT CASE WHEN x.active = 1 THEN x.consigner_user_code END) * 1.0
     / NULLIF(COUNT(DISTINCT x.consigner_user_code), 0)
FROM (SELECT q.consigner_user_code, q.acq_date,
             MAX(CASE WHEN f.trip_flag = 1
                       AND f.demand_date >= q.acq_date + 181
                       AND f.demand_date <  q.acq_date + 271 THEN 1 ELSE 0 END) AS active
      FROM qualified q
      JOIN fact_consigner_demands_lead_source f
        ON f.consigner_user_code = q.consigner_user_code
      GROUP BY 1, 2) x
WHERE CURRENT_DATE >= x.acq_date + 271
```

## Penetration in Q3

```sql
SELECT COUNT(DISTINCT CASE WHEN x.active = 1 THEN x.consigner_user_code END) * 1.0
     / NULLIF(COUNT(DISTINCT x.consigner_user_code), 0)
FROM (SELECT q.consigner_user_code, q.acq_date,
             MAX(CASE WHEN f.demand_date >= q.acq_date + 181
                       AND f.demand_date <  q.acq_date + 271 THEN 1 ELSE 0 END) AS active
      FROM qualified q
      JOIN fact_consigner_demands_lead_source f
        ON f.consigner_user_code = q.consigner_user_code
      GROUP BY 1, 2) x
WHERE CURRENT_DATE >= x.acq_date + 271;
```

## %Trip activeness

```sql
SELECT COUNT(DISTINCT CASE WHEN x.active = 1 THEN x.consigner_user_code END) * 1.0
     / NULLIF(COUNT(DISTINCT x.consigner_user_code), 0)
FROM (SELECT q.consigner_user_code, q.acq_date,
             MAX(CASE WHEN f.trip_flag = 1
                       AND f.demand_date >= q.acq_date + 181
                       AND f.demand_date <  q.acq_date + 271 THEN 1 ELSE 0 END) AS active
      FROM qualified q
      JOIN fact_consigner_demands_lead_source f
        ON f.consigner_user_code = q.consigner_user_code
      GROUP BY 1, 2) x
WHERE CURRENT_DATE >= x.acq_date + 271;
```

## %App activeness

```sql
SELECT COUNT(DISTINCT CASE WHEN x.active = 1 THEN x.consigner_user_code END) * 1.0
     / NULLIF(COUNT(DISTINCT x.consigner_user_code), 0)
FROM (SELECT q.consigner_user_code, q.acq_date,
             MAX(CASE WHEN f.login_date >= q.acq_date + 181
                       AND f.login_date <  q.acq_date + 271 THEN 1 ELSE 0 END) AS active
      FROM qualified q
      JOIN fact_consigner_demands_lead_source f
        ON f.consigner_user_code = q.consigner_user_code
      GROUP BY 1, 2) x
WHERE CURRENT_DATE >= x.acq_date + 271;
```

## %Demand activenss

```sql
SELECT COUNT(DISTINCT CASE WHEN x.active = 1 THEN x.consigner_user_code END) * 1.0
     / NULLIF(COUNT(DISTINCT x.consigner_user_code), 0)
FROM (SELECT q.consigner_user_code, q.acq_date,
             MAX(CASE WHEN f.demand_date >= q.acq_date + 181
                       AND f.demand_date <  q.acq_date + 271 THEN 1 ELSE 0 END) AS active
      FROM qualified q
      JOIN fact_consigner_demands_lead_source f
        ON f.consigner_user_code = q.consigner_user_code
      GROUP BY 1, 2) x
WHERE CURRENT_DATE >= x.acq_date + 271;
```

## # Demands

```sql
-- Demand grain (default):
SELECT COUNT(DISTINCT demand_id) FROM fact_consigner_demands_lead_source;

-- CODVT grain: SELECT COUNT(DISTINCT codvt) FROM ...
-- COD grain:   SELECT COUNT(DISTINCT cod) FROM ...
-- Cx grain:    SELECT COUNT(DISTINCT consigner_user_code) FROM ...
```

## # DRs

```sql
SELECT COUNT(DISTINCT demand_id)
FROM fact_consigner_demands_lead_source
WHERE dr_flag = 1;

-- North Star regional cuts add:  AND demand_region = 'NCR'  (or 'ROI', or NOT IN ('NCR','ROI'))
```

## # Trips

```sql
SELECT COUNT(DISTINCT demand_id)
FROM fact_consigner_demands_lead_source
WHERE trip_flag = 1;
```

## % Auto Placements

```sql
SELECT
  COUNT(DISTINCT CASE WHEN plc_flag = 1 AND auto_plc = 'YES' THEN demand_id END) * 1.0
  / NULLIF(COUNT(DISTINCT CASE WHEN plc_flag = 1 THEN demand_id END), 0) AS pct_auto_plc
FROM fact_consigner_demands_lead_source;
```

## % Auto Trips

```sql
SELECT
  COUNT(DISTINCT CASE WHEN trip_flag = 1 AND auto_plc = 'YES' THEN demand_id END) * 1.0
  / NULLIF(COUNT(DISTINCT CASE WHEN trip_flag = 1 THEN demand_id END), 0) AS pct_auto_trips
FROM fact_consigner_demands_lead_source;
```

## % DR Cancelled by Cx

```sql
WITH post_dr AS (
    SELECT demand_id, sub_status, created_by
    FROM (SELECT demand_id, sub_status, created_by,
                 MAX(CASE WHEN sub_status LIKE 'DR%' THEN created END) OVER (PARTITION BY demand_id) AS last_dr_time,
                 LAG(created) OVER (PARTITION BY demand_id ORDER BY created) AS prev_time
          FROM mp_analytics_core.fact_demand_sub_status
          WHERE created >= '2025-10-01')
    WHERE prev_time = last_dr_time
)
SELECT demand_date,
       COUNT(DISTINCT CASE WHEN a.plc_flag = 0 AND p.sub_status = 'CANCELLED' AND p.created_by = 'consigner@wheelseye.com' THEN a.demand_id END) * 1.0
       / NULLIF(COUNT(DISTINCT CASE WHEN a.dr_flag = 1 THEN a.demand_id END), 0) AS "% DR (Cx Cancel)"
FROM mp_analytics_core.fact_consigner_demands_lead_source a
LEFT JOIN post_dr p ON p.demand_id = a.demand_id
GROUP BY 1
ORDER BY 1 DESC
```

## % DR to Plc (≤ L2 and ≤ 90 min)

```sql
SELECT
  COUNT(DISTINCT CASE WHEN plc_flag = 1
                        AND base_price <= base_rate2
                        AND time_to_plc <= 90
                      THEN demand_id END) * 1.0
  / NULLIF(COUNT(DISTINCT CASE WHEN dr_flag = 1 THEN demand_id END), 0) AS pct_fast_cheap_plc
FROM fact_consigner_demands_lead_source;
```

## % DR to Trip

```sql
SELECT
  COUNT(DISTINCT CASE WHEN trip_flag = 1 THEN demand_id END) * 1.0
  / NULLIF(COUNT(DISTINCT CASE WHEN dr_flag = 1 THEN demand_id END), 0) AS pct_dr_to_trip
FROM fact_consigner_demands_lead_source;
```

## % GTL Cancellations

```sql
select demand_date
, count(distinct case when accepted<cancelled then demand_id end)*1.0/nullif(count(distinct case when accepted is not null then demand_id end),0)as "% Plc Accepted then cancelled"
from (
        select * from mp_analytics_core.fact_consigner_demands_lead_source a 
        left join (
                        select demand_id, min(gtl_time) as accepted
                        from mp_analytics_critical.fact_consignments_full
                        group by demand_id
                ) fc on a.demand_id = fc.demand_id
                
                left join (
                        select demand_id, min(cancel_time) as cancelled 
                        from mp_analytics_core.fact_consignment_cancellations
                        group by demand_id
                ) cx on a.demand_id = cx.demand_id               
                where plc_flag=1
      )
group by 1
```

## % Placement Cancellations (<30 mins)

```sql
SELECT
  COUNT(DISTINCT CASE WHEN plc_flag = 1 AND trip_flag = 0
                        AND DATEDIFF('minute', last_plc_time, cx_plc_cancel_time) <= 30
                      THEN demand_id END) * 1.0
  / NULLIF(COUNT(DISTINCT CASE WHEN plc_flag = 1 AND trip_flag = 0 THEN demand_id END), 0) AS pct_quick_cancel
FROM mp_analytics_core.fact_consigner_demands_lead_source;
```

## %App adoption

```sql
SELECT
  count(DISTINCT case when WHEN cast(split_part(app_version,'.',1) as int)*10000
         + cast(split_part(app_version,'.',2) as int)*100
         + cast(split_part(app_version,'.',3) as int) >= 170109   -- For >17.1.9
      THEN user_code END) * 1.0 then user_code end) * 1.0
  / NULLIF(COUNT(DISTINCT user_code end), 0) AS perc_app_adoption
FROM mp_analytics_core.fact_cx_event_l3m
WHERE app_version IS NOT NULL AND app_version <> ''
```

## CX Initiated, CX Induced GTL cancellation

```sql
select demand_date, 
,count(distinct case when cx_initiated_cx_induced=1 then demand_id end)*1.0/nullif(count(distinct case when accepted=1 then demand_id end),0) as "% cx_initiated_cx_induced"
from (
                select a.*, acc.accepted
                , case when acc.accepted = 1 and cxl.cx_cx = 1 then 1 else 0 end as cx_initiated_cx_induced
                from mp_analytics_core.fact_consigner_demands_lead_source a 
                join (
                        select demand_id, max(case when gtl_time is not null then 1 else 0 end) as accepted
                        from mp_analytics_critical.fact_consignments_full
                        group by demand_id
                        ) acc on a.demand_id = acc.demand_id
                left join (
                        select demand_id
                        , max(case when cancelled_by in ('consigner@wheelseye.com','SYSTEM') and induced_party = 'Consigner' then 1 else 0 end) as cx_cx
                        from mp_analytics_core.fact_consignment_cancellations
                        group by demand_id
                        ) cxl on a.demand_id = cxl.demand_id
        )a
group by 1
```

## CX Initiated, FO Induced GTL cancellation

```sql
select demand_date, 
 ,count(distinct case when cx_initiated_fo_induced=1 then demand_id end)*1.0/nullif(count(distinct case when accepted=1 then demand_id end),0) as "% cx_initiated_fo_induced"
from (
                select a.*, acc.accepted
                , case when acc.accepted = 1 and cxl.fo_fo = 1 then 1 else 0 end as fo_initiated_fo_induced
                from mp_analytics_core.fact_consigner_demands_lead_source a 
                join (
                        select demand_id, max(case when gtl_time is not null then 1 else 0 end) as accepted
                        from mp_analytics_critical.fact_consignments_full
                        group by demand_id
                        ) acc on a.demand_id = acc.demand_id
                left join (
                        select demand_id
                        , max(case when cancelled_by = 'OPERATOR_APP'        and induced_party = 'Operator'  then 1 else 0 end) as fo_fo
                        from mp_analytics_core.fact_consignment_cancellations
                        group by demand_id
                        ) cxl on a.demand_id = cxl.demand_id
        )a
group by 1
```

## FO Initiated, FO Induced GTL cancellation

```sql
select demand_date
 ,count(distinct case when fo_initiated_fo_induced=1 then demand_id end)*1.0/nullif(count(distinct case when accepted=1 then demand_id end),0) as "% fo_initiated_fo_induced"
from (
                select a.*, acc.accepted
                , case when acc.accepted = 1 and cxl.cx_cx = 1 then 1 else 0 end as cx_initiated_cx_induced
                , case when acc.accepted = 1 and cxl.cx_fo = 1 then 1 else 0 end as cx_initiated_fo_induced
                , case when acc.accepted = 1 and cxl.fo_fo = 1 then 1 else 0 end as fo_initiated_fo_induced
                , min(a.demand_date) over (partition by 1) as min_demand_date
                from mp_analytics_core.fact_consigner_demands_lead_source a 
                join (
                        select demand_id, max(case when gtl_time is not null then 1 else 0 end) as accepted
                        from mp_analytics_critical.fact_consignments_full
                        group by demand_id
                        ) acc on a.demand_id = acc.demand_id
                left join (
                        select demand_id
                        , max(case when cancelled_by in ('consigner@wheelseye.com','SYSTEM') and induced_party = 'Consigner' then 1 else 0 end) as cx_cx
                        , max(case when cancelled_by in ('consigner@wheelseye.com','SYSTEM') and induced_party = 'Operator'  then 1 else 0 end) as cx_fo
                        , max(case when cancelled_by = 'OPERATOR_APP'        and induced_party = 'Operator'  then 1 else 0 end) as fo_fo
                        , max(case when cancelled_by = 'OPERATOR_APP'        and induced_party = 'Consigner'  then 1 else 0 end) as fo_cx
                        from mp_analytics_core.fact_consignment_cancellations
                        group by demand_id
                        ) cxl on a.demand_id = cxl.demand_id
        )a
group by 1
```

## Trips / Customer

```sql
SELECT
  sum(DISTINCT case when trip_flag=1 then demand_id end) * 1.0
  / NULLIF(COUNT(DISTINCT case when trip_flag=1 then customer_code end), 0) AS trips_per_cx
FROM analytics.fact_payment_summary
WHERE demand_status = 'FULFILLED';
```

## Vehicle replacement post GTL Cancellation(Reason : CX Initiated,CX Induced)

```sql
with cx_cancel as (
    select demand_id, min(cancel_time) as cx_cancel_time
    from mp_analytics_core.fact_consignment_cancellations
    where cancelled_by in ('consigner@wheelseye.com','SYSTEM')
      and induced_party = 'Consigner'
    group by 1
),
fo as (
    select c.demand_id,
           max(case when f.consignment_time > c.cx_cancel_time then 1 else 0 end) as conv
    from cx_cancel c
    join mp_analytics_critical.fact_consignments_full f on f.demand_id = c.demand_id
    group by 1
    having max(case when f.gtl_time is not null then 1 else 0 end) = 1   -- post-GTL
)
select a.demand_date, 
    count(distinct case when fo.conv = 1 then a.demand_id end) * 1.0
      / nullif(count(distinct a.demand_id), 0) as "% cx_init_cx_ind_replaced"
from mp_analytics_core.fact_consigner_demands_lead_source a
join fo on fo.demand_id = a.demand_id
group by 1
```

## %Acceptance to Trip

```sql
SELECT
    demand_date,
    COUNT(DISTINCT CASE WHEN accepted IS NOT NULL AND auto_cancelled IS NULL AND trip_flag = 1 THEN demand_id END) * 1.0
      / NULLIF(COUNT(DISTINCT CASE WHEN accepted IS NOT NULL AND auto_cancelled IS NULL THEN demand_id END), 0) AS "% Acceptance to Trip"
FROM (
    SELECT a.demand_id, a.demand_date, a.trip_flag,
           fc.accepted, cx.auto_cancelled
    FROM mp_analytics_core.fact_consigner_demands_lead_source a
    LEFT JOIN (
        SELECT demand_id, MAX(gtl_time) AS accepted
        FROM mp_analytics_core.fact_consignments
        GROUP BY 1
    ) fc ON fc.demand_id = a.demand_id
    LEFT JOIN (
        SELECT demand_id,
               MAX(CASE WHEN cancel_remarks = 'AUTO_CANCELLED_NO_ACTIVITY' THEN cancel_time END) AS auto_cancelled
        FROM mp_analytics_core.fact_consignment_cancellations
        GROUP BY 1
    ) cx ON cx.demand_id = a.demand_id
    WHERE a.plc_flag = 1
)
GROUP BY 1
ORDER BY 1 DESC
```

## % Trips with discount

```sql
with discount_data as (
select demand_id, sum(transaction_amount) as discount
from mp_analytics_critical.fact_billings
where (transaction_sub_type='GROWTH_DISCOUNT' or transaction_type='NON COUPON DISCOUNT')
and transacting_user='Consigner'
group by 1 )


select count(case when c.discount is not null then distinct a.demand_id else null end)*1.0/nullif(count(distinct a.demand_id),0)
from mp_analytics_core.fact_demands a
left join mp_analytics_core.dim_consigners b on a.consigner_user_code=b.consigner_user_code
left join discount_data c on a.demand_id=c.demand_id
where a.load_type='FTL' and b.customer_type ilike '%%sme%%' and b.customer_flag='WE_Customer' and a.status='FULFILLED'
```

## Revenue

```sql
select sum(revenue)
from mp_analytics_core.fact_demands a
left join mp_analytics_core.dim_consigners b on a.consigner_user_code=b.consigner_user_code
left join mp_analytics_core.fact_consignments c on a.latest_consignment_id=c.consignment_id
where a.load_type='FTL' and b.customer_type ilike '%%sme%%' and b.customer_flag='WE_Customer' and a.status='FULFILLED'
```

## Total discount

```sql
with discount_data as (
select demand_id, sum(transaction_amount) as discount
from mp_analytics_critical.fact_billings
where (transaction_sub_type='GROWTH_DISCOUNT' or transaction_type='NON COUPON DISCOUNT')
and transacting_user='Consigner'
group by 1 )


select -sum(c.discount)
from mp_analytics_core.fact_demands a
left join mp_analytics_core.dim_consigners b on a.consigner_user_code=b.consigner_user_code
left join discount_data c on a.demand_id=c.demand_id
where a.load_type='FTL' and b.customer_type ilike '%%sme%%' and b.customer_flag='WE_Customer' and a.status='FULFILLED'
```

## %Coupon discount

```sql
with discount_data as (
select demand_id, 
sum(transaction_amount) as discount, 
sum(case when transaction_sub_type='GROWTH_DISCOUNT' then transaction_amount else 0 end) as coupon_discount,
sum(case when transaction_type='NON COUPON DISCOUNT' then transaction_amount else 0 end) as noncoupon_discount
from mp_analytics_critical.fact_billings
where (transaction_sub_type='GROWTH_DISCOUNT' or transaction_type='NON COUPON DISCOUNT')
and transacting_user='Consigner'
group by 1 )


select sum(c.coupon_discount)*1.0/sum(c.discount)
from mp_analytics_core.fact_demands a
left join mp_analytics_core.dim_consigners b on a.consigner_user_code=b.consigner_user_code
left join discount_data c on a.demand_id=c.demand_id
left join mp_analytics_core.fact_consignments d on a.latest_consignment_id=d.consignment_id
where a.load_type='FTL' and b.customer_type ilike '%%sme%%' and b.customer_flag='WE_Customer' and a.status='FULFILLED'
```

## % Non-Coupon Discount

```sql
"with discount_data as (
select demand_id, 
sum(transaction_amount) as discount, 
sum(case when transaction_sub_type='GROWTH_DISCOUNT' then transaction_amount else 0 end) as coupon_discount,
sum(case when transaction_type='NON COUPON DISCOUNT' then transaction_amount else 0 end) as noncoupon_discount
from mp_analytics_critical.fact_billings
where (transaction_sub_type='GROWTH_DISCOUNT' or transaction_type='NON COUPON DISCOUNT')
and transacting_user='Consigner'
group by 1 )


select sum(c.noncoupon_discount)*1.0/sum(c.discount)
from mp_analytics_core.fact_demands a
left join mp_analytics_core.dim_consigners b on a.consigner_user_code=b.consigner_user_code
left join discount_data c on a.demand_id=c.demand_id
left join mp_analytics_core.fact_consignments d on a.latest_consignment_id=d.consignment_id
where a.load_type='FTL' and b.customer_type ilike '%%sme%%' and b.customer_flag='WE_Customer' and a.status='FULFILLED'"
```

## % Middle Share

```sql
select sum(c.base_price - c.supplyfare)*1.0/nullif(sum(c.revenue), 0)
from mp_analytics_core.fact_demands a
left join mp_analytics_core.dim_consigners b on a.consigner_user_code=b.consigner_user_code
left join mp_analytics_core.fact_consignments c on a.latest_consignment_id=c.consignment_id
where a.load_type='FTL' and b.customer_type ilike '%%sme%%' and b.customer_flag='WE_Customer' and a.status='FULFILLED'
```

## % Cx Service Charge

```sql
SELECT SUM(consigner_freight_fare - base_price) * 1.0 / NULLIF(SUM(base_price), 0)
FROM fact_consigner_demands_lead_source WHERE trip_flag = 1;
```

## Avg Trip Revenue

```sql
SELECT AVG(pnl_expected)
FROM fact_consigner_demands_lead_source WHERE trip_flag = 1;
```
