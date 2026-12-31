# Payment Recovery

Category: Payment Recovery — 7 metric(s).

## % Waived Off

```sql
SELECT date_trunc('week', d.demand_time), transaction_sub_type,
       -1 * SUM(CASE WHEN transacting_user = 'Consigner' AND transaction_amount < 0 THEN transaction_amount END) * 100.0
     / NULLIF(SUM(CASE WHEN transacting_user = 'Consigner' AND transaction_amount > 0 THEN transaction_amount END), 0)
FROM fact_billings b JOIN fact_demands_full d USING (demand_id)
WHERE transaction_type = 'EXPENSE' AND d.demand_status = 'FULFILLED' AND d.load_type = 'FTL'
GROUP BY 1, 2;
```

## % Recovery within Due Date+30 Days

```sql
SELECT date_trunc('month', due_date),
       SUM(ABS(recovered_within_30_days)) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM as_trip_payments
WHERE ptl_flag != 1 AND days_since_due >= 40 AND demand_payment_mode NOT ILIKE '%f%'
GROUP BY 1;
```

## % Payment Cost

```sql
SELECT date_trunc('month', due_date),
       SUM(demand_net_npa + credit_cost + sales_team_cost + central_cost + legal_cost
           + ABS(payment_discount) - payment_mode_fee - delay_amount) * 100.0
     / NULLIF(SUM(receivable_before_settlement), 0)
FROM as_trip_payments
WHERE ptl_flag != 1 AND days_since_due >= 180 AND demand_payment_mode NOT ILIKE '%f%'
GROUP BY 1;
```

## % Payment Fee

```sql
SELECT demand_time::date,
       COUNT(DISTINCT CASE WHEN payment_mode_fee > 0 THEN demand_id END) * 100
     / NULLIF(COUNT(DISTINCT demand_id), 0)
FROM as_trip_payments
WHERE ptl_flag = 0 AND demand_payment_mode IN ('W3','WT30','WW30','W9','WT15','WW60','FB30','WW15',
                                              'W8','WT60','FW60','W4','WB60','W5','WB30','FB60')
GROUP BY 1;
```

## % Recovery within Due Date

```sql
SELECT date_trunc('month', due_date),
       SUM(ABS(recovered_within_due_date)) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag != 1 AND days_since_due >= 0 AND demand_payment_mode NOT ILIKE '%f%'
GROUP BY 1;
```

## % Gross NPA

```sql
SELECT date_trunc('month', due_date),
       SUM(demand_gross_npa) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag != 1 AND days_since_due >= 100 AND demand_payment_mode NOT ILIKE '%f%'
GROUP BY 1;
```

## % Net NPA

```sql
SELECT date_trunc('month', due_date),
       SUM(demand_net_npa) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag != 1 AND days_since_due >= 180 AND demand_payment_mode NOT ILIKE '%f%'
GROUP BY 1;
```
