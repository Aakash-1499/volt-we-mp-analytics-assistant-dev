# Cost

Category: Cost — 1 metric(s).

## % GMV - Cancellation Paid to Operator

```sql
WITH charges AS (
  SELECT SUM(transaction_amount) AS paid
  FROM mp_analytics_critical.fact_billings
  WHERE transaction_sub_type = 'CANCELLATION'
    AND transacting_user = 'Operator'
    AND DATE(transaction_time) BETWEEN :start_date AND :end_date
),
gmv AS (
  SELECT SUM(revenue) AS gmv
  FROM mp_analytics_core.fact_consignments
  WHERE DATE(trip_end_time) BETWEEN :start_date AND :end_date
)
SELECT c.paid * 1.0 / NULLIF(g.gmv, 0) AS pct_cancellation_paid_to_fo
FROM charges c CROSS JOIN gmv g;
```
