# Consigner Payment

Category: Consigner Payment — 2 metric(s).

## % Payment Discount

```sql
SELECT demand_time::date,
       COUNT(DISTINCT CASE WHEN payment_discount < 0 THEN demand_id END) * 100
     / NULLIF(COUNT(DISTINCT demand_id), 0)
FROM as_trip_payments  -- + sales_team = 'FIELD SALES', discount-eligible modes
WHERE ptl_flag = 0
GROUP BY 1;
```

## # Invoice Pending

```sql
SELECT trip_end_time::date,
       COUNT(DISTINCT CASE WHEN invoice_created_date IS NULL
                            AND ((to_pay = false AND profile_gst <> '') OR (to_pay AND eways <> ''))
                           THEN demand_id END)
FROM fulfilled_ftl_sme_demands  -- wfms_demands + wfms_consignment_document + vasooli GST + odyssey_dockets
GROUP BY 1;
```
