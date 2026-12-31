# Matching

Category: Matching — 4 metric(s).

## Bid per Demand

```sql
select demand_id, 
count(distinct operator_code) as bids
from mp_analytics_core.fact_operator_bidding
where bid_amount>0
group by 1
```

## Token Bid per Demand

```sql
select demand_id, 
count(distinct case when status in ('SUCCESS','PAYMENT_SUCCESS','REFUNDED','PAYMENT_INITIATED','PARTIALLY_REFUNDED','FORFEITED') then operator_code else null end) as token_bids
from mp_analytics_core.fact_operator_bidding
group by 1
```

## Valid Bid per Demand

```sql
select demand_id, 
count(distinct case when vehicle_submitted_time is not null then operator_code else null end) as valid_bids
from mp_analytics_core.fact_operator_bidding
group by 1
```

## DR with minimum time for Matching

```sql
select count(a.demand_id)
from mp_analytics_core.fact_demands a
left join mp_analytics_core.dim_consigners b on a.consigner_user_code=b.consigner_user_code
where a.load_type='FTL' and b.customer_type ilike '%%sme%%' and b.customer_flag='WE_Customer'
and (case when a.plc_flag=0 then datediff('minutes', a.dr_time, coalesce(a.demand_cancel_by_cx_time, a.demand_cancel_by_sys_time)) else 10000 end) >= 30
```
