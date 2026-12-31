# Pricing

Category: Pricing — 2 metric(s).

## % Trip Gross Take Rate

```sql
select sum(pnl_expected)*1.0/sum(consigner_freight_fare)
from mp_analytics_core.fact_consigner_demands_lead_source
where trip_flag=1
```

## % Trip Net Take Rate

```sql
select 
sum(coalesce(pnl_expected,0) + coalesce(e.discount,0))*1.0/sum(consigner_freight_fare)
from
(
select demand_id, pnl_expected, consigner_freight_fare, trip_flag
from mp_analytics_core.fact_consigner_demands_lead_source
where trip_flag=1) a

left join

( 
select demand_id, sum(transaction_amount) as discount
from mp_analytics_critical.fact_billings
where transaction_sub_type='GROWTH_DISCOUNT' or transaction_type='NON COUPON DISCOUNT'
group by 1 ) e
on a.demand_id=e.demand_id
```
