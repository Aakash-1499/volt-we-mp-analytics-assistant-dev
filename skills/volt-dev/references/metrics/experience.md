# Experience

Category: Experience — 4 metric(s).

## Avg Customer Rating

```sql
with a as (
  select date_trunc('month', s.unloading_done_time) as trip_end,
         s.rating,
         coalesce(d.region, 'Unmapped') as region
  from mp_analytics_core.fact_consigner_service_stats s
  join mp_analytics_core.fact_demands fd         on fd.demand_id = s.demand_id
  left join mp_analytics_core.dim_consigners b   on fd.consigner_user_code = b.consigner_user_code
  left join mp_analytics_core.dim_mp_districts d on fd.origin_id = d.district_id
  where s.rating > 0
    and fd.load_type = 'FTL'
    and b.customer_type ilike '%sme%'
    and b.customer_flag = 'WE_Customer'
),
b as (
  select trip_end as interval,
        'ALL' as level,
         case when grouping(region) = 1 then 'ALL' else region end as cx_region,
         'ALL' as sales_team,
         avg(rating * 1.0) as avg_rating
  from a
  group by grouping sets ((trip_end, region), (trip_end))
)
select interval, cx_region AS region, avg_rating,
       case when cx_region in ('ALL','NCR') then 4.5 else 4.3 end as baseline_target
from b
where cx_region <> 'Unmapped'
order by interval desc, cx_region
```

## # Tickets per Trip

```sql
SELECT month,
       (system_tickets + fo_tickets + cx_tickets) * 1.0 / NULLIF(trips_done, 0)
FROM monthly_ticket_and_trip_counts;  -- sources: fact_system_alerts, fact_operator_tickets, fact_cx_tickets, fact_consignments_full
```

## % Damage Actual vs Trips Completed

```sql
SELECT date_trunc('month', unloading_done_time),
       COUNT(DISTINCT CASE WHEN type NOT IN ('nan','NO_DAMAGE','None') THEN demand_id END) * 100.0
     / NULLIF(COUNT(DISTINCT demand_id), 0)
FROM fact_consigner_service_stats
GROUP BY 1;  -- + FTL, SME, WE_Customer filter via fact_demands / dim_consigners
```

## % Operator Backout

```sql
SELECT DATE(consignment_time),
       100.0 * COUNT(DISTINCT CASE WHEN cancel_time > gtl_time AND induced_party = 'Operator' THEN demand_id END)
     / NULLIF(COUNT(DISTINCT CASE WHEN gtl_time IS NOT NULL THEN demand_id END), 0)
FROM fact_consignments_full LEFT JOIN fact_consignment_cancellations USING (consignment_code)
GROUP BY 1;
```
