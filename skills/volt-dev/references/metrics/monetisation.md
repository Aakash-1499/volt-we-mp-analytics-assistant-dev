# Monetisation

Category: Monetisation — 5 metric(s).

## % Expense Added

```sql
SELECT date_trunc('week', d.demand_time), transaction_sub_type,
       SUM(CASE WHEN transacting_user = 'Consigner' AND transaction_amount > 0 THEN transaction_amount END) * 100.0
     / NULLIF(SUM(CASE WHEN transacting_user = 'Operator' THEN transaction_amount END), 0)
FROM fact_billings b JOIN fact_demands_full d USING (demand_id)
WHERE transaction_type = 'EXPENSE' AND d.demand_status = 'FULFILLED' AND d.load_type = 'FTL'
GROUP BY 1, 2;
```

## % Discount on Trip Revenue

```sql
with discount_data as (
select demand_id, sum(transaction_amount) as discount
from mp_analytics_critical.fact_billings
where (transaction_sub_type='GROWTH_DISCOUNT' or transaction_type='NON COUPON DISCOUNT')
and transacting_user='Consigner'
group by 1 )


select -sum(c.discount)*1.0/sum(d.revenue)
from mp_analytics_core.fact_demands a
left join mp_analytics_core.dim_consigners b on a.consigner_user_code=b.consigner_user_code
left join discount_data c on a.demand_id=c.demand_id
left join mp_analytics_core.fact_consignments d on a.latest_consignment_id=d.consignment_id
where a.load_type='FTL' and b.customer_type ilike '%%sme%%' and b.customer_flag='WE_Customer' and a.status='FULFILLED'
```

## % Gross Take Rate

```sql
select sum(pnl_expected)*1.0/sum(consigner_freight_fare)
from mp_analytics_core.fact_consigner_demands_lead_source
where trip_flag=1
```

## % Net Take Rate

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

## % FO Pnl

```sql
select 
sum(coalesce(operator_ntr,0))*1.0/sum(consigner_freight_fare)
from
(
select demand_id, pnl_expected, consigner_freight_fare, trip_flag
from mp_analytics_core.fact_consigner_demands_lead_source
where trip_flag=1) a

left join

( 
select demand_id, latest_consignment_id
from mp_analytics_core.fact_demands ) b
on a.demand_id=b.demand_id

left join

( 
select consignment_id, supplyfare, operator_ntr
from mp_analytics_core.fact_consignments ) c
on b.latest_consignment_id=c.consignment_id
```
