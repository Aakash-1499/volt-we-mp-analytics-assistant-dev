# PTL

Category: PTL — 133 metric(s).

## % PTL Conversion by Segment

```sql
-- cohort (denominator)
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_experiment_user_allocation
WHERE experiment_name = 'SHOW_PTL' AND deleted = false;
-- reached trip stage (numerator)
SELECT COUNT(DISTINCT consigner_user_code)
FROM mp_analytics_core.fact_ptl_requirements
WHERE trip_flag = 1;
```

## PTL Conversion Curve (Fixed Cohort)

```sql
-- cohort (denominator)
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_experiment_user_allocation
WHERE experiment_name = 'SHOW_PTL' AND deleted = false;
-- reached trip stage (numerator)
SELECT COUNT(DISTINCT consigner_user_code)
FROM mp_analytics_core.fact_ptl_requirements
WHERE trip_flag = 1;
```

## PTL Sellable Cx Funnel by Sellable Month

```sql
-- cohort (denominator)
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_experiment_user_allocation
WHERE experiment_name = 'SHOW_PTL' AND deleted = false;
-- reached trip stage (numerator)
SELECT COUNT(DISTINCT consigner_user_code)
FROM mp_analytics_core.fact_ptl_requirements
WHERE trip_flag = 1;
```

## PTL Conversion Curve by Day N

```sql
-- cohort (denominator)
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_experiment_user_allocation
WHERE experiment_name = 'SHOW_PTL' AND deleted = false;
-- reached trip stage (numerator)
SELECT COUNT(DISTINCT consigner_user_code)
FROM mp_analytics_core.fact_ptl_requirements
WHERE trip_flag = 1;
```

## PTL Transporter Listing Funnel

```sql
SELECT COUNT(DISTINCT browsing_id)
FROM mp_analytics_core.fact_ptl_requirements
WHERE requirement_flag = 1 AND channel = 'APP' AND browsing_id NOT LIKE 'D/%' AND price_check_time >= '2026-07-24';
```

## PTL Transporter Listing Funnel (MoM)

```sql
SELECT COUNT(DISTINCT browsing_id)
FROM mp_analytics_core.fact_ptl_requirements
WHERE requirement_flag = 1 AND channel = 'APP' AND browsing_id NOT LIKE 'D/%' AND price_check_time >= '2026-07-24';
```

## PTL Sellable Cx Funnel within N Days (MoM)

```sql
SELECT COUNT(*) AS consignors, SUM(rq) AS requirement, SUM(dm) AS demand,
       SUM(pl) AS placement, SUM(tr) AS trip,
       SUM(tr) * 100.0 / NULLIF(COUNT(*), 0) AS trip_pct
FROM (SELECT consigner_user_code,
             MAX(requirement_flag) AS rq, MAX(demand_flag) AS dm,
             MAX(placement_flag) AS pl, MAX(trip_flag) AS tr
      FROM mp_analytics_core.fact_ptl_requirements
      GROUP BY 1) c;
```

## PTL Sellable Cx Funnel (Till Date)

```sql
SELECT COUNT(*) AS consignors, SUM(rq) AS requirement, SUM(dm) AS demand,
       SUM(pl) AS placement, SUM(tr) AS trip,
       SUM(tr) * 100.0 / NULLIF(COUNT(*), 0) AS trip_pct
FROM (SELECT consigner_user_code,
             MAX(requirement_flag) AS rq, MAX(demand_flag) AS dm,
             MAX(placement_flag) AS pl, MAX(trip_flag) AS tr
      FROM mp_analytics_core.fact_ptl_requirements
      GROUP BY 1) c;
```

## PTL NCR Retention A/B Funnel

```sql
SELECT COUNT(*) AS consignors, SUM(rq) AS requirement, SUM(dm) AS demand,
       SUM(pl) AS placement, SUM(tr) AS trip,
       SUM(tr) * 100.0 / NULLIF(COUNT(*), 0) AS trip_pct
FROM (SELECT consigner_user_code,
             MAX(requirement_flag) AS rq, MAX(demand_flag) AS dm,
             MAX(placement_flag) AS pl, MAX(trip_flag) AS tr
      FROM mp_analytics_core.fact_ptl_requirements
      GROUP BY 1) c;
```

## PTL NCR Retention A/B Cx List

```sql
SELECT consigner_user_code,
       MIN(price_check_time) AS first_price_check,
       COUNT(*) AS requirements,
       SUM(trip_flag) AS ptl_trips
FROM mp_analytics_core.fact_ptl_requirements
WHERE requirement_flag = 1
GROUP BY consigner_user_code;
```

## PTL Coverage of New FTL Cx

```sql
-- new FTL consignors by month of first FTL trip (base: first trip on/after 2026-04-01)
SELECT DATE_TRUNC('month', first_trip)::date AS ftl_month, COUNT(*) AS new_ftl_consignors
FROM (SELECT consigner_user_code, MIN(demand_date) AS first_trip
      FROM mp_analytics_core.fact_consigner_demands_lead_source
      WHERE trip_flag = 1
      GROUP BY 1)
WHERE first_trip >= '2026-04-01'
GROUP BY 1;
-- PTL-live subset and PTL stages: see Meaning (SHOW_PTL allocation + mp_analytics_core.fact_ptl_requirements flags)
```

## PTL Live at Signup Check

```sql
SELECT DATE_TRUNC('month', signup_date) AS signup_month,
       COUNT(DISTINCT consigner_user_code) AS signups
FROM mp_analytics_core.fact_leads
WHERE consigner_user_code IS NOT NULL
GROUP BY 1;
```

## PTL Sellable Cx List

```sql
SELECT consigner_user_code,
       MIN(COALESCE(demand_time, price_check_time)) AS first_ptl_activity,
       MIN(price_check_time) AS first_price_check
FROM mp_analytics_core.fact_ptl_requirements
GROUP BY consigner_user_code;
```

## PTL Live Coverage & Conversion by Region

```sql
SELECT COUNT(DISTINCT consigner_user_code) AS consignors_with_ptl_trip
FROM mp_analytics_core.fact_ptl_requirements
WHERE trip_flag = 1;
-- base / PTL-live per set: see Meaning
```

## PTL App Funnel by Period

```sql
-- app active
SELECT DATE_TRUNC('week', login_date) AS period_start, COUNT(DISTINCT consigner_user_code) AS app_active
FROM mp_analytics_core.fact_consigner_demands_lead_source
GROUP BY 1;
-- requirement / demand / placement / trip (APP channel): repeat with the matching flag
SELECT DATE_TRUNC('week', COALESCE(price_check_time, demand_time)) AS period_start,
       COUNT(DISTINCT consigner_user_code) AS trip_consignors
FROM mp_analytics_core.fact_ptl_requirements
WHERE channel = 'APP' AND trip_flag = 1
GROUP BY 1;
```

## PTL App Funnel (Selected Period)

```sql
SELECT COUNT(DISTINCT consigner_user_code) AS app_active
FROM mp_analytics_core.fact_consigner_demands_lead_source;
-- requirement / demand / placement / trip: repeat on the table below with the matching flag
SELECT COUNT(DISTINCT consigner_user_code) AS trip_consignors
FROM mp_analytics_core.fact_ptl_requirements
WHERE channel = 'APP' AND trip_flag = 1;
```

## PTL App Funnel (Latest Period)

```sql
-- app active
SELECT DATE_TRUNC('week', login_date) AS period_start, COUNT(DISTINCT consigner_user_code) AS app_active
FROM mp_analytics_core.fact_consigner_demands_lead_source
GROUP BY 1;
-- requirement / demand / placement / trip (APP channel): repeat with the matching flag
SELECT DATE_TRUNC('week', COALESCE(price_check_time, demand_time)) AS period_start,
       COUNT(DISTINCT consigner_user_code) AS trip_consignors
FROM mp_analytics_core.fact_ptl_requirements
WHERE channel = 'APP' AND trip_flag = 1
GROUP BY 1;
```

## PTL App Funnel Cx List

```sql
SELECT consigner_user_code, DATE_TRUNC('week', login_date) AS period_start
FROM mp_analytics_core.fact_consigner_demands_lead_source
WHERE consigner_user_code IS NOT NULL
GROUP BY 1, 2;
```

## PTL Web Portal Funnel by Period

```sql
SELECT DATE_TRUNC('week', COALESCE(price_check_time, demand_time)) AS period_start,
       COUNT(DISTINCT consigner_user_code) AS trip_consignors
FROM mp_analytics_core.fact_ptl_requirements
WHERE channel = 'WEB PORTAL' AND requirement_flag = 1 AND trip_flag = 1
GROUP BY 1;
-- other stages: swap trip_flag for demand_flag / placement_flag
```

## PTL Web Portal Funnel (Selected Period)

```sql
SELECT COUNT(DISTINCT consigner_user_code) AS trip_consignors
FROM mp_analytics_core.fact_ptl_requirements
WHERE channel = 'WEB PORTAL' AND requirement_flag = 1 AND trip_flag = 1;
-- other stages: swap trip_flag for demand_flag / placement_flag
```

## # PTL Trips by Channel

```sql
SELECT DATE_TRUNC('week', pickup_done_time) AS period_start, COUNT(*) AS trips
FROM mp_analytics_core.fact_ptl_bookings
WHERE pickup_done_time IS NOT NULL
  AND COALESCE(demand_status, '') <> 'EXPIRED'
  AND COALESCE(vib_demand_status, '') <> 'CANCELLED'
  AND COALESCE(vib_demand_state, '') <> 'CANCELLED'
GROUP BY 1;
```

## # PTL Trips & Acquisitions by Channel

```sql
SELECT DATE_TRUNC('week', pickup_done_time) AS period_start, COUNT(*) AS trips, COUNT(DISTINCT consigner_user_code) AS trip_consignors
FROM mp_analytics_core.fact_ptl_bookings
WHERE pickup_done_time IS NOT NULL
  AND COALESCE(demand_status, '') <> 'EXPIRED'
  AND COALESCE(vib_demand_status, '') <> 'CANCELLED'
  AND COALESCE(vib_demand_state, '') <> 'CANCELLED'
GROUP BY 1;
```

## PTL Price Search to Trip Funnel by Channel

```sql
SELECT coalesce(price_check_time, demand_time)::date AS req_date, channel,
  COUNT(*) AS requirements, SUM(demand_flag) AS demands,
  SUM(placement_flag) AS placements, SUM(trip_flag) AS trips,
  SUM(trip_flag) * 1.0 / NULLIF(COUNT(*), 0) AS trip_of_req
FROM mp_analytics_core.fact_ptl_requirements
WHERE requirement_flag = 1
GROUP BY 1, 2;
```

## % PTL ToPay Trips

```sql
-- numerator
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag = 1 AND topay_flag = 1 AND due_date::date <= current_date
  AND demand_id IN (SELECT demand_id FROM mp_analytics_core.fact_ptl_bookings WHERE trip_flag = 1);
-- denominator
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag = 1 AND due_date::date <= current_date
  AND demand_id IN (SELECT demand_id FROM mp_analytics_core.fact_ptl_bookings WHERE trip_flag = 1);
```

## % PTL Recovery Acq Cx (D+7/15/30)

```sql
-- within due date
SELECT date_trunc('month', due_date)::date,
       SUM(-1 * recovered_within_due_date) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag = 1 AND due_date::date <= current_date AND trip_rank <= 3
GROUP BY 1;
-- D+7 recovery (same shape for D+15 / D+30 / NPA with days_since_due >= N)
SELECT date_trunc('month', due_date)::date,
       SUM(-1 * recovered_within_7_days) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag = 1 AND days_since_due >= 7 AND trip_rank <= 3
GROUP BY 1;
```

## % PTL Recovery Retention Cx (D+7/15/30)

```sql
-- within due date
SELECT date_trunc('month', due_date)::date,
       SUM(-1 * recovered_within_due_date) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag = 1 AND due_date::date <= current_date AND trip_rank > 3
GROUP BY 1;
-- D+7 recovery (same shape for D+15 / D+30 / NPA with days_since_due >= N)
SELECT date_trunc('month', due_date)::date,
       SUM(-1 * recovered_within_7_days) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag = 1 AND days_since_due >= 7 AND trip_rank > 3
GROUP BY 1;
```

## % PTL Gross NPA

```sql
SELECT date_trunc('month', due_date)::date,
       SUM(demand_gross_npa) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag = 1 AND days_since_due >= 90 AND due_date::date <= current_date - 90
  AND demand_id IN (SELECT demand_id FROM mp_analytics_core.fact_ptl_bookings WHERE trip_flag = 1)
GROUP BY 1;
```

## % PTL Net NPA

```sql
SELECT date_trunc('month', due_date)::date,
       SUM(demand_net_npa) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag = 1 AND days_since_due >= 180 AND due_date::date <= current_date - 180
  AND demand_id IN (SELECT demand_id FROM mp_analytics_core.fact_ptl_bookings WHERE trip_flag = 1)
GROUP BY 1;
```

## % PTL Recovery D+3

```sql
SELECT SUM(-1 * recovered_within_3_days) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag = 1
  AND days_since_due >= 3
  AND due_date::date <= current_date
  AND demand_id IN (SELECT demand_id FROM mp_analytics_core.fact_ptl_bookings WHERE trip_flag = 1);
```

## % PTL Recovery D+15

```sql
SELECT SUM(-1 * recovered_within_15_days) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag = 1
  AND days_since_due >= 15
  AND due_date::date <= current_date
  AND demand_id IN (SELECT demand_id FROM mp_analytics_core.fact_ptl_bookings WHERE trip_flag = 1);
```

## % PTL Recovery D+60

```sql
SELECT SUM(-1 * recovered_within_60_days) * 100.0 / NULLIF(SUM(receivable_before_settlement), 0)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag = 1
  AND days_since_due >= 60
  AND due_date::date <= current_date
  AND demand_id IN (SELECT demand_id FROM mp_analytics_core.fact_ptl_bookings WHERE trip_flag = 1);
```

## % PTL Trips with Billing GST

```sql
-- numerator
SELECT trip_end_time::date AS dt, COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_ptl_bookings
WHERE trip_end_time IS NOT NULL AND vib_demand_state = 'COMPLETED' AND billing_gst_flag = 1
GROUP BY 1;
-- denominator
SELECT trip_end_time::date AS dt, COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_ptl_bookings
WHERE trip_end_time IS NOT NULL AND vib_demand_state = 'COMPLETED'
GROUP BY 1;
```

## % PTL GST-billed Trips with Invoice

```sql
-- numerator (demand_ids must be trips from the denominator)
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_documents
WHERE document_type = 'INVOICE';
-- denominator
SELECT trip_end_time::date AS dt, COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_ptl_bookings
WHERE trip_end_time IS NOT NULL AND vib_demand_state = 'COMPLETED' AND billing_gst_flag = 1
GROUP BY 1;
```

## PTL A1 Payment Funnel

```sql
SELECT placement_time::date AS dt, COUNT(DISTINCT demand_id) AS plc
FROM mp_analytics_core.fact_ptl_bookings
WHERE placement_flag = 1
  AND source LIKE 'APP%'
GROUP BY 1;
```

## % PTL Recovery within Due Date

```sql
SELECT date_trunc('week', a.due_date),
       SUM(-1 * a.recovered_within_due_date) * 100.0
     / NULLIF(SUM(COALESCE(NULLIF(b.receivable_amount, 0), a.receivable_before_settlement)), 0)
FROM mp_analytics_core.as_trip_payments a JOIN mp_analytics_core.fact_ptl_bookings b ON b.demand_id = a.demand_id
WHERE a.ptl_flag = 1 AND b.trip_flag = 1 AND a.due_date <= current_date
GROUP BY 1;
```

## % PTL Recovery within Due Date+7

```sql
SELECT date_trunc('week', a.due_date),
       SUM(-1 * a.recovered_within_7_days) * 100.0
     / NULLIF(SUM(COALESCE(NULLIF(b.receivable_amount, 0), a.receivable_before_settlement)), 0)
FROM mp_analytics_core.as_trip_payments a JOIN mp_analytics_core.fact_ptl_bookings b ON b.demand_id = a.demand_id
WHERE a.ptl_flag = 1 AND b.trip_flag = 1 AND a.days_since_due >= 7
GROUP BY 1;
```

## % PTL Recovery within Due Date+30

```sql
SELECT date_trunc('month', a.due_date),
       SUM(-1 * a.recovered_within_30_days) * 100.0
     / NULLIF(SUM(COALESCE(NULLIF(b.receivable_amount, 0), a.receivable_before_settlement)), 0)
FROM mp_analytics_core.as_trip_payments a JOIN mp_analytics_core.fact_ptl_bookings b ON b.demand_id = a.demand_id
WHERE a.ptl_flag = 1 AND b.trip_flag = 1 AND a.days_since_due >= 30
GROUP BY 1;
```

## % PTL Invoice Generated

```sql
SELECT date_trunc('week', a.trip_end_time),
       COUNT(DISTINCT i.demand_id) * 100.0 / NULLIF(COUNT(DISTINCT a.demand_id), 0)
FROM mp_analytics_core.fact_ptl_bookings a
LEFT JOIN (SELECT DISTINCT demand_id FROM mp_analytics_core.fact_documents WHERE document_type = 'INVOICE') i ON i.demand_id = a.demand_id
WHERE a.vib_demand_state = 'COMPLETED' AND a.trip_end_time IS NOT NULL AND a.trip_end_time <= current_date
GROUP BY 1;
```

## # PTL Trips Without Payment

```sql
SELECT demand_time::date,
       COUNT(CASE WHEN recovered_within_due_date >= 0 THEN demand_id END)
FROM mp_analytics_core.as_trip_payments
WHERE ptl_flag = 1 AND demand_payment_mode = 'A1' AND days_since_due > 0
  AND demand_time >= current_date - 30
GROUP BY 1;
```

## # PTL Live Cx

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_experiment_user_allocation
WHERE variant_id = 17 AND deleted = false;
```

## % PTL Live Cx with Price Search (D1/D7/D30)

```sql
-- denominator: PTL-live consignors
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_experiment_user_allocation
WHERE variant_id = 17 AND deleted = false;
-- numerator: consignors with a requirement (restrict to PTL-live Cx, price_check_time within N days of live_time)
SELECT COUNT(DISTINCT consigner_user_code)
FROM mp_analytics_core.fact_ptl_requirements
WHERE requirement_flag = 1;
```

## # PTL Acquisitions by Channel

```sql
SELECT COUNT(*)
FROM (SELECT consigner_user_code, MIN(pickup_done_time) AS first_pickup
      FROM mp_analytics_core.fact_ptl_bookings
      WHERE pickup_done_time IS NOT NULL
      GROUP BY 1);
```

## % PTL FTL Cx Cross-sell Penetration

```sql
-- denominator: FTL-active Cx
SELECT date_trunc('month', demand_time)::date AS m, COUNT(DISTINCT consigner_user_code)
FROM mp_analytics_core.fact_demands
WHERE load_type = 'FTL' AND trip_flag = 1
GROUP BY 1;
-- numerator: Cx with a PTL requirement (intersect with FTL-active Cx, same month)
SELECT date_trunc('month', price_check_time)::date AS m, COUNT(DISTINCT consigner_user_code)
FROM mp_analytics_core.fact_ptl_requirements
WHERE requirement_flag = 1
GROUP BY 1;
```

## % PTL Repeat Cx (D30/D60)

```sql
-- numerator (repeat D30), denominator = COUNT(*) without the datediff filter
SELECT date_trunc('month', pickup_done_time)::date AS acq_month, COUNT(*)
FROM (SELECT consigner_user_code, pickup_done_time,
             ROW_NUMBER() OVER (PARTITION BY consigner_user_code ORDER BY pickup_done_time, demand_id) AS rn,
             LEAD(pickup_done_time) OVER (PARTITION BY consigner_user_code ORDER BY pickup_done_time, demand_id) AS second_pickup
      FROM mp_analytics_core.fact_ptl_bookings
      WHERE pickup_done_time IS NOT NULL)
WHERE rn = 1 AND datediff(day, pickup_done_time, second_pickup) <= 30
GROUP BY 1;
```

## PTL FTL Guardrail: FTL Trips per 1,000 Cx

```sql
-- arm size (denominator)
SELECT variant_id, COUNT(DISTINCT user_code) AS cx
FROM mp_analytics_core.fact_experiment_user_allocation
WHERE variant_id IN (17, 18) AND deleted = false
GROUP BY 1;
-- FTL trips (numerator, restrict to alloc_time to alloc_time + 30 days)
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_demands
WHERE load_type = 'FTL' AND trip_flag = 1;
```

## % PTL Latest Delivery SLA

```sql
-- numerator (on-time vs latest ETA)
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_ptl_bookings
WHERE trip_flag = 1 AND source <> 'ODIN' AND source <> ''
  AND latest_delivery_eta::date >= '2026-01-01' AND latest_delivery_eta::date <= current_date - 3
  AND trip_end_time IS NOT NULL AND latest_delivery_eta_diff <= 0;
-- denominator (trips)
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_ptl_bookings
WHERE trip_flag = 1 AND source <> 'ODIN' AND source <> ''
  AND latest_delivery_eta::date >= '2026-01-01' AND latest_delivery_eta::date <= current_date - 3;
```

## # PTL Trips Ended

```sql
SELECT trip_end_time::date, COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_ptl_bookings
WHERE trip_end_time >= '2026-06-15'
GROUP BY 1;
```

## # PTL Trips with Cx Back on Home

```sql
-- base: delivered PTL trips (came-back = consignor's latest ptl_home_page event > trip_end_time, from mp_analytics_core.fact_cx_events_l12m)
SELECT trip_end_time::date, COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_ptl_bookings
WHERE trip_end_time >= '2026-06-15'
GROUP BY 1;
```

## % PTL Cx Back on Home after Trip

```sql
-- denominator: delivered PTL trips (trips_ended)
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_ptl_bookings
WHERE trip_end_time >= '2026-06-15';
-- numerator: trips where latest ptl_home_page event time > trip_end_time
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Rating Page Viewed

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE event_name = 'v1_ptl_rating_page';
-- event time must be later than trip_end_time in mp_analytics_core.fact_ptl_bookings (and consignor came back)
```

## % PTL Rating Page Viewed (of Came Back)

```sql
-- numerator: viewed rating page after trip end
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE event_name = 'v1_ptl_rating_page';
-- denominator: came back after trip end
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Rated Trips

```sql
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_consigner_service_stats
WHERE business_type = 'PTL'
  AND rating > 0;
```

## % PTL Rated Trips (of Came Back)

```sql
-- numerator: rated trips
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_consigner_service_stats
WHERE business_type = 'PTL' AND rating > 0;
-- denominator: came-back trips
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Bad Rated Trips (<4)

```sql
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_consigner_service_stats
WHERE business_type = 'PTL'
  AND rating > 0
  AND rating < 4;
```

## % PTL Bad Rated Trips (of Rated)

```sql
-- numerator
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_consigner_service_stats
WHERE business_type = 'PTL' AND rating > 0 AND rating < 4;
-- denominator
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_consigner_service_stats
WHERE business_type = 'PTL' AND rating > 0;
```

## PTL Avg Rating (Came Back Trips)

```sql
SELECT AVG(rating::float)
FROM mp_analytics_core.fact_consigner_service_stats
WHERE business_type = 'PTL'
  AND rating > 0;
```

## % PTL Bad Rating Reasons (Trend)

```sql
-- denominator: bad-rated trips
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_consigner_service_stats
WHERE business_type = 'PTL' AND rating > 0 AND rating < 4;
-- numerator for one reason (e.g. DELIVERY_DELAY)
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_consigner_service_stats
WHERE business_type = 'PTL' AND rating > 0 AND rating < 4
  AND reasons LIKE '%DELIVERY_DELAY%';
```

## % PTL Bad Rating Reasons (Breakdown)

```sql
-- denominator: bad-rated trips
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_consigner_service_stats
WHERE business_type = 'PTL' AND rating > 0 AND rating < 4;
-- numerator for one reason (e.g. DELIVERY_DELAY)
SELECT COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_consigner_service_stats
WHERE business_type = 'PTL' AND rating > 0 AND rating < 4
  AND reasons LIKE '%DELIVERY_DELAY%';
```

## % PTL Pickup SLA (D+1)

```sql
SELECT date_trunc('week', requested_pickup_eta),
       COUNT(DISTINCT CASE WHEN pickup_done_time IS NOT NULL AND requested_pickup_eta_diff <= 1 THEN demand_id END) * 100.0
     / NULLIF(COUNT(DISTINCT demand_id), 0)
FROM mp_analytics_core.fact_ptl_bookings
WHERE placement_flag = 1 AND source NOT IN ('ODIN', '')
  AND requested_pickup_eta >= '2026-01-01' AND requested_pickup_eta < current_date - 3
GROUP BY 1;
```

## % PTL Delivery SLA (D+1)

```sql
SELECT date_trunc('week', original_delivery_eta),
       COUNT(DISTINCT CASE WHEN trip_end_time IS NOT NULL AND original_delivery_eta_diff <= 1 THEN demand_id END) * 100.0
     / NULLIF(COUNT(DISTINCT demand_id), 0)
FROM mp_analytics_core.fact_ptl_bookings
WHERE placement_flag = 1 AND source NOT IN ('ODIN', '')
  AND original_delivery_eta >= '2026-01-01' AND original_delivery_eta < current_date - 3
GROUP BY 1;
```

## % PTL Pickup Expired

```sql
SELECT date_trunc('week', requested_pickup_eta),
       COUNT(DISTINCT CASE WHEN demand_status = 'EXPIRED' AND pickup_done_time IS NULL THEN demand_id END) * 100.0
     / NULLIF(COUNT(DISTINCT demand_id), 0)
FROM mp_analytics_core.fact_ptl_bookings
WHERE placement_flag = 1 AND source NOT IN ('ODIN', '')
  AND requested_pickup_eta >= '2026-01-01' AND requested_pickup_eta < current_date - 3
GROUP BY 1;
```

## % PTL Pickup Delayed (>D+1)

```sql
SELECT date_trunc('week', latest_pickup_eta),
       COUNT(DISTINCT CASE WHEN demand_status = 'FULFILLED' AND latest_pickup_eta_diff > 1 THEN demand_id END) * 100.0
     / NULLIF(COUNT(DISTINCT demand_id), 0)
FROM mp_analytics_core.fact_ptl_bookings
WHERE source NOT IN ('ODIN', '')
  AND latest_pickup_eta < date_trunc('week', CURRENT_DATE) - 7
GROUP BY 1;
```

## % PTL Manifested (Day on Day)

```sql
SELECT demand_time::date,
       SUM(is_manifested) * 100.0 / NULLIF(COUNT(DISTINCT demand_id), 0) AS pct_manifested
FROM mp_analytics_core.fact_ptl_bookings
WHERE placement_flag = 1
  AND demand_time::date >= current_date - interval '60 days'
  AND (prospective_trip_rank >= 2
       OR (app_platform = 'CONSIGNER_APP' AND app_version >= 1770)
       OR (app_platform = 'IOS_CONSIGNER_APP' AND app_version >= 1080)
       OR (app_platform = 'CONSIGNER_WEB' AND app_version >= 240))
  AND transporter_name IN ('DELHIVERY', 'DP WORLD')
GROUP BY 1;
```

## PTL Manifestation Raw Data

```sql
SELECT demand_id, consigner_user_code, demand_time, transporter_name, should_be_manifested, manifested_failure_reason
FROM mp_analytics_core.fact_ptl_bookings
WHERE placement_flag = 1
  AND demand_time::date >= current_date - interval '60 days'
  AND (prospective_trip_rank >= 2
       OR (app_platform = 'CONSIGNER_APP' AND app_version >= 1770)
       OR (app_platform = 'IOS_CONSIGNER_APP' AND app_version >= 1080)
       OR (app_platform = 'CONSIGNER_WEB' AND app_version >= 240))
  AND transporter_name IN ('DELHIVERY', 'DP WORLD')
  AND is_manifested = 1;
```

## % PTL Manifested (Trend)

```sql
SELECT demand_time::date,
       SUM(is_manifested) * 100.0 / NULLIF(COUNT(DISTINCT demand_id), 0) AS pct_manifested
FROM mp_analytics_core.fact_ptl_bookings
WHERE placement_flag = 1
  AND (prospective_trip_rank >= 2
       OR (app_platform = 'CONSIGNER_APP' AND app_version >= 1770)
       OR (app_platform = 'IOS_CONSIGNER_APP' AND app_version >= 1080)
       OR (app_platform = 'CONSIGNER_WEB' AND app_version >= 240))
  AND transporter_name IN ('DELHIVERY', 'DP WORLD')
GROUP BY 1;
```

## PTL Shipping Label Clicks Raw

```sql
SELECT demand_id, SUM(total_counts) AS clicks
FROM mp_analytics_core.fact_cx_events_l12m
WHERE event_name = 'v1_ptl_doc_download'
  AND screen_name = 'ptl_shipment_tracking'
  AND split_part(split_part(miscellaneous, '::', 1), ':', 2) = 'shipping_label'
GROUP BY 1;
```

## % PTL Manifested (Day-wise)

```sql
SELECT trunc(placement_time) AS placement_date, COUNT(*) AS placements,
  SUM(should_be_manifested) AS should_be_manifested,
  SUM(is_manifested * should_be_manifested) * 1.0 / NULLIF(SUM(should_be_manifested), 0) AS manifested_pct_of_eligible
FROM mp_analytics_core.fact_ptl_bookings
WHERE placement_flag = 1
GROUP BY 1;
```

## PTL Manifestation Demand List

```sql
SELECT demand_id, placement_time, is_manifested, manifested_failure_reason
FROM mp_analytics_core.fact_ptl_bookings
WHERE placement_flag = 1
  AND should_be_manifested = 1;
```

## % PTL Shipping Label Availability

```sql
SELECT DATE(event_date + INTERVAL '330 minutes') AS ist_day, SUM(total_counts) AS clicks
FROM mp_analytics_core.fact_cx_events_l12m
WHERE event_name = 'v1_ptl_doc_download'
  AND screen_name = 'ptl_shipment_tracking'
  AND split_part(split_part(miscellaneous, '::', 1), ':', 2) = 'shipping_label'
GROUP BY 1;
```

## # PTL Daily Assignment & Scheduler Removal

```sql
-- PTL assigned (SHOW_PTL)
SELECT (TIMESTAMP 'epoch' + created/1000000 * INTERVAL '1 second')::date AS day_ist, COUNT(*)
FROM mp_analytics_core.fact_experiment_user_allocation
WHERE variant_id = 17 AND deleted = false GROUP BY 1;
-- removed by scheduler: variant_id = 18 AND updated - created > 300000000
```

## # PTL Non-NCR Live Cx without Demand by Region

```sql
SELECT COUNT(*) AS ptl_live_no_demand
FROM (SELECT user_code, MIN(timestamp 'epoch' + created/1000000 * interval '1 second') AS live_ts
   FROM mp_analytics_core.fact_experiment_user_allocation WHERE variant_id = 17 AND deleted = false GROUP BY 1) v
WHERE v.live_ts::date < (getdate() + interval '330 minutes')::date
  AND v.user_code NOT IN (SELECT consigner_user_code FROM mp_analytics_core.fact_ptl_bookings WHERE demand_id IS NOT NULL AND consigner_user_code IS NOT NULL)
  AND v.user_code IN (SELECT consigner_user_code FROM mp_analytics_core.fact_consigner_demands_lead_source WHERE consigner_region IS NOT NULL)
  AND v.user_code NOT IN (SELECT consigner_user_code FROM mp_analytics_core.fact_consigner_demands_lead_source WHERE consigner_region = 'NCR' AND consigner_user_code IS NOT NULL)
  AND v.user_code NOT IN ('WE180649','WE5273773','WE6413979');
```

## # PTL Non-NCR Live Cx without Demand by Live Date

```sql
SELECT v.live_ts::date AS live_date, COUNT(*) AS consignors
FROM (SELECT user_code, MIN(timestamp 'epoch' + created/1000000 * interval '1 second') AS live_ts
   FROM mp_analytics_core.fact_experiment_user_allocation WHERE variant_id = 17 AND deleted = false GROUP BY 1) v
WHERE v.live_ts::date < (getdate() + interval '330 minutes')::date
  AND v.user_code NOT IN (SELECT consigner_user_code FROM mp_analytics_core.fact_ptl_bookings WHERE demand_id IS NOT NULL AND consigner_user_code IS NOT NULL)
  AND v.user_code IN (SELECT consigner_user_code FROM mp_analytics_core.fact_consigner_demands_lead_source WHERE consigner_region IS NOT NULL)
  AND v.user_code NOT IN (SELECT consigner_user_code FROM mp_analytics_core.fact_consigner_demands_lead_source WHERE consigner_region = 'NCR' AND consigner_user_code IS NOT NULL)
  AND v.user_code NOT IN ('WE180649','WE5273773','WE6413979')
  AND v.live_ts::date >= (getdate() + interval '330 minutes')::date - 30
GROUP BY 1;
```

## PTL Non-NCR Live Cx without Demand List

```sql
SELECT v.user_code, v.live_ts AS ptl_live_time_ist
FROM (SELECT user_code, MIN(timestamp 'epoch' + created/1000000 * interval '1 second') AS live_ts
   FROM mp_analytics_core.fact_experiment_user_allocation WHERE variant_id = 17 AND deleted = false GROUP BY 1) v
WHERE v.live_ts::date < (getdate() + interval '330 minutes')::date
  AND v.user_code NOT IN (SELECT consigner_user_code FROM mp_analytics_core.fact_ptl_bookings WHERE demand_id IS NOT NULL AND consigner_user_code IS NOT NULL)
  AND v.user_code IN (SELECT consigner_user_code FROM mp_analytics_core.fact_consigner_demands_lead_source WHERE consigner_region IS NOT NULL)
  AND v.user_code NOT IN (SELECT consigner_user_code FROM mp_analytics_core.fact_consigner_demands_lead_source WHERE consigner_region = 'NCR' AND consigner_user_code IS NOT NULL)
  AND v.user_code NOT IN ('WE180649','WE5273773','WE6413979')
ORDER BY 2;
```

## # PTL NCR Signups Live at Signup

```sql
SELECT COUNT(*) AS ncr_live_at_signup
FROM (SELECT user_code, MIN(timestamp 'epoch' + created/1000000 * interval '1 second') AS live_ts
   FROM mp_analytics_core.fact_experiment_user_allocation WHERE variant_id = 17 AND deleted = false GROUP BY 1) v
WHERE v.live_ts::date < (getdate() + interval '330 minutes')::date
  AND v.user_code IN (SELECT consigner_user_code FROM mp_analytics_core.fact_consigner_demands_lead_source WHERE consigner_region = 'NCR')
  AND (SELECT MIN(s.signup_time::timestamp) FROM mp_analytics_core.fact_leads s WHERE s.consigner_user_code = v.user_code) >= date_trunc('month', (getdate() + interval '330 minutes')::date)
  AND DATEDIFF(second, (SELECT MIN(s.signup_time::timestamp) FROM mp_analytics_core.fact_leads s WHERE s.consigner_user_code = v.user_code), v.live_ts) <= 300
  AND v.user_code NOT IN ('WE180649','WE5273773','WE6413979');
```

## PTL NCR Signups Not Live at Signup List

```sql
SELECT v.user_code, v.live_ts AS ptl_live_time_ist
FROM (SELECT user_code, MIN(timestamp 'epoch' + created/1000000 * interval '1 second') AS live_ts
   FROM mp_analytics_core.fact_experiment_user_allocation WHERE variant_id = 17 AND deleted = false GROUP BY 1) v
WHERE v.live_ts::date < (getdate() + interval '330 minutes')::date
  AND v.user_code IN (SELECT consigner_user_code FROM mp_analytics_core.fact_consigner_demands_lead_source WHERE consigner_region = 'NCR')
  AND (SELECT MIN(s.signup_time::timestamp) FROM mp_analytics_core.fact_leads s WHERE s.consigner_user_code = v.user_code) >= date_trunc('month', (getdate() + interval '330 minutes')::date)
  AND DATEDIFF(second, (SELECT MIN(s.signup_time::timestamp) FROM mp_analytics_core.fact_leads s WHERE s.consigner_user_code = v.user_code), v.live_ts) > 300
  AND v.user_code NOT IN ('WE180649','WE5273773','WE6413979')
ORDER BY 2 DESC;
```

## # PTL Non-NCR Live Cx without Demand

```sql
SELECT COUNT(*) AS bug_consignors
FROM (SELECT user_code, MIN(timestamp 'epoch' + created/1000000 * interval '1 second') AS live_ts
   FROM mp_analytics_core.fact_experiment_user_allocation WHERE variant_id = 17 AND deleted = false GROUP BY 1) v
WHERE v.live_ts::date < (getdate() + interval '330 minutes')::date
  AND v.user_code NOT IN (SELECT consigner_user_code FROM mp_analytics_core.fact_ptl_bookings WHERE demand_id IS NOT NULL AND consigner_user_code IS NOT NULL)
  AND v.user_code IN (SELECT consigner_user_code FROM mp_analytics_core.fact_consigner_demands_lead_source WHERE consigner_region IS NOT NULL)
  AND v.user_code NOT IN (SELECT consigner_user_code FROM mp_analytics_core.fact_consigner_demands_lead_source WHERE consigner_region = 'NCR' AND consigner_user_code IS NOT NULL)
  AND v.user_code NOT IN ('WE180649','WE5273773','WE6413979');
```

## # PTL NCR Signups Not Live at Signup

```sql
SELECT COUNT(*) AS ncr_not_live_at_signup
FROM (SELECT user_code, MIN(timestamp 'epoch' + created/1000000 * interval '1 second') AS live_ts
   FROM mp_analytics_core.fact_experiment_user_allocation WHERE variant_id = 17 AND deleted = false GROUP BY 1) v
WHERE v.live_ts::date < (getdate() + interval '330 minutes')::date
  AND v.user_code IN (SELECT consigner_user_code FROM mp_analytics_core.fact_consigner_demands_lead_source WHERE consigner_region = 'NCR')
  AND (SELECT MIN(s.signup_time::timestamp) FROM mp_analytics_core.fact_leads s WHERE s.consigner_user_code = v.user_code) >= date_trunc('month', (getdate() + interval '330 minutes')::date)
  AND DATEDIFF(second, (SELECT MIN(s.signup_time::timestamp) FROM mp_analytics_core.fact_leads s WHERE s.consigner_user_code = v.user_code), v.live_ts) > 300
  AND v.user_code NOT IN ('WE180649','WE5273773','WE6413979');
```

## PTL Live Allocation Data Freshness

```sql
SELECT to_char(max(timestamp 'epoch' + created/1000000 * interval '1 second'), 'DD Mon YYYY HH24:MI') AS latest_allocation_ist
FROM mp_analytics_core.fact_experiment_user_allocation
WHERE variant_id = 17;
```

## PTL On/Off Log by Consigner

```sql
-- Runs on Trino (data platform), not Redshift
SELECT user_code, old_variant_id, new_variant_id
FROM (SELECT user_code, variant_id AS old_variant_id,
        LEAD(variant_id) OVER (PARTITION BY user_code ORDER BY created) AS new_variant_id
      FROM (SELECT json_extract_scalar(payload, '$.userCode') AS user_code,
              CAST(json_extract_scalar(payload, '$.created') AS BIGINT) AS created,
              CAST(json_extract_scalar(payload, '$.flowTypeConfig.id') AS BIGINT) AS variant_id
            FROM data_platform.vasooli_user_flow_config_audit
            WHERE dpyear = 2026
              AND CAST(json_extract_scalar(payload, '$.flowTypeConfig.id') AS BIGINT) IN (17, 18)) t) u
WHERE new_variant_id IS NULL OR new_variant_id <> old_variant_id;
```

## # PTL Cx Accessing PTL while Not Live

```sql
SELECT DISTINCT user_code
FROM mp_analytics_core.fact_cx_events_l24m
WHERE screen_name LIKE 'ptl_%'
  AND event_platform IN ('android','ios','web','mweb')
  AND user_code IS NOT NULL AND user_code <> ''
  AND event_date >= current_date - 10 AND event_date < current_date;
```

## # PTL Price Search

```sql
SELECT price_check_time::date, COUNT(DISTINCT browsing_id)
FROM mp_analytics_core.fact_ptl_requirements
WHERE requirement_flag = 1
GROUP BY 1;
```

## # PTL Price Search Cx

```sql
SELECT price_check_time::date, COUNT(DISTINCT consigner_user_code)
FROM mp_analytics_core.fact_ptl_requirements
WHERE requirement_flag = 1
GROUP BY 1;
```

## # PTL Bookings

```sql
SELECT demand_time::date, COUNT(DISTINCT demand_id)
FROM mp_analytics_core.fact_ptl_bookings
WHERE placement_flag = 1
GROUP BY 1;
```

## # PTL Booking Cx

```sql
SELECT demand_time::date, COUNT(DISTINCT consigner_user_code)
FROM mp_analytics_core.fact_ptl_bookings
WHERE placement_flag = 1
GROUP BY 1;
```

## # PTL Trip Cx

```sql
SELECT demand_time::date, COUNT(DISTINCT consigner_user_code)
FROM mp_analytics_core.fact_ptl_bookings
WHERE trip_flag = 1
GROUP BY 1;
```

## % PTL Price Search to Booking

```sql
SELECT price_check_time::date,
  SUM(placement_flag) * 100.0 / NULLIF(SUM(requirement_flag), 0)
FROM mp_analytics_core.fact_ptl_requirements
WHERE requirement_flag = 1 AND channel <> 'BULK_UPLOAD'
GROUP BY 1;
```

## PTL Avg Trip Rating

```sql
SELECT AVG(rating::float)
FROM mp_analytics_core.fact_consigner_service_stats
WHERE business_type = 'PTL' AND rating > 0
  AND demand_id IN (SELECT demand_id FROM mp_analytics_core.fact_ptl_bookings WHERE trip_end_time IS NOT NULL AND trip_end_time::date >= '2026-05-01');
```

## # PTL Active Users (App)

```sql
SELECT event_date::date, COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE event_date::date <= CURRENT_DATE
GROUP BY 1;
```

## % PTL Active Users to Landed

```sql
-- numerator: landed on PTL home
SELECT COUNT(DISTINCT user_code) FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
-- denominator: app active users
SELECT COUNT(DISTINCT user_code) FROM mp_analytics_core.fact_cx_events_l12m;
```

## % PTL Landed to Price Search

```sql
-- denominator: landed users
SELECT event_date::date, COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%' AND event_date::date <= CURRENT_DATE
GROUP BY 1;
-- numerator: landed users with a price check
SELECT browsing_time::date, COUNT(DISTINCT consigner_user_code)
FROM mp_analytics_core.fact_ptl_browsing
GROUP BY 1;
```

## % PTL Landed (Tutorial View Cohort)

```sql
-- numerator: landed on PTL home
SELECT COUNT(DISTINCT user_code) FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
-- denominator: app active users
SELECT COUNT(DISTINCT user_code) FROM mp_analytics_core.fact_cx_events_l12m;
```

## # PTL Demand Cx

```sql
SELECT price_check_time::date,
       COUNT(DISTINCT consigner_user_code)
FROM mp_analytics_core.fact_ptl_requirements
WHERE demand_flag = 1
GROUP BY 1;
```

## % PTL Price Search to Demand

```sql
SELECT price_check_time::date,
       SUM(demand_flag) * 100.0 / NULLIF(COUNT(DISTINCT browsing_id), 0)
FROM mp_analytics_core.fact_ptl_requirements
WHERE requirement_flag = 1
GROUP BY 1;
```

## % PTL Demand to Booking

```sql
SELECT price_check_time::date,
       SUM(CASE WHEN demand_flag = 1 THEN placement_flag ELSE 0 END) * 100.0
     / NULLIF(SUM(CASE WHEN demand_flag = 1 THEN 1 ELSE 0 END), 0)
FROM mp_analytics_core.fact_ptl_requirements
GROUP BY 1;
```

## % PTL Booking to Trip

```sql
SELECT date_trunc('week', demand_time),
       SUM(trip_flag) * 100.0 / NULLIF(SUM(placement_flag), 0)
FROM mp_analytics_core.fact_ptl_bookings
WHERE demand_time < date_trunc('week', CURRENT_DATE) - 7
GROUP BY 1;
```

## % PTL Net Take Rate

```sql
-- simplified: base_price - supplyfare only, add fact_billings adjustments for the finance-matched figure
SELECT date_trunc('week', b.trip_end_time),
       (SUM(fc.base_price) - SUM(fc.supplyfare)) * 100.0 / NULLIF(SUM(fc.base_price), 0)
FROM mp_analytics_core.fact_ptl_bookings b JOIN mp_analytics_core.fact_consignments fc USING (consignment_id)
WHERE b.trip_flag = 1 AND b.consigner_user_code NOT IN ('WE180649','WE5273773','WE6413979')
GROUP BY 1;
```

## % PTL Bad Trip Ratings

```sql
SELECT date_trunc('week', a.trip_end_time),
       COUNT(DISTINCT CASE WHEN s.rating < 4 THEN a.demand_id END) * 100.0
     / NULLIF(COUNT(DISTINCT s.demand_id), 0)
FROM mp_analytics_core.fact_ptl_bookings a
LEFT JOIN mp_analytics_core.fact_consigner_service_stats s ON s.demand_id = a.demand_id AND s.business_type = 'PTL' AND s.rating > 0
WHERE a.trip_end_time >= '2026-05-01'
GROUP BY 1;
```

## % PTL Rating Adoption

```sql
SELECT date_trunc('week', a.trip_end_time),
       COUNT(DISTINCT s.demand_id) * 100.0 / NULLIF(COUNT(DISTINCT a.demand_id), 0)
FROM mp_analytics_core.fact_ptl_bookings a
LEFT JOIN mp_analytics_core.fact_consigner_service_stats s ON s.demand_id = a.demand_id AND s.business_type = 'PTL' AND s.rating > 0
WHERE a.trip_end_time >= '2026-05-01'
GROUP BY 1;
```

## PTL Median Fare

```sql
SELECT date_trunc('week', a.demand_time), MEDIAN(a.consigner_freight_fare)
FROM mp_analytics_core.as_trip_payments a JOIN mp_analytics_core.fact_ptl_bookings b ON b.demand_id = a.demand_id AND b.trip_flag = 1
WHERE a.ptl_flag = 1
GROUP BY 1;
```

## PTL Trips per Cx

```sql
SELECT date_trunc('week', demand_time),
       COUNT(DISTINCT demand_id) * 1.0 / NULLIF(COUNT(DISTINCT consigner_user_code), 0)
FROM mp_analytics_core.fact_ptl_bookings
WHERE trip_flag = 1 AND demand_time < date_trunc('week', CURRENT_DATE) - 7
GROUP BY 1;
```

## % PTL Repeat Trips

```sql
SELECT date_trunc('week', demand_time),
       COUNT(DISTINCT CASE WHEN ptl_trip_rank > 1 THEN demand_id END) * 100.0
     / NULLIF(COUNT(DISTINCT demand_id), 0)
FROM mp_analytics_core.fact_ptl_bookings
WHERE trip_flag = 1 AND demand_time < date_trunc('week', CURRENT_DATE) - 7
GROUP BY 1;
```

## # PTL New Cx (First Trip)

```sql
SELECT date_trunc('week', demand_time),
       COUNT(DISTINCT CASE WHEN ptl_trip_rank = 1 THEN consigner_user_code END)
FROM mp_analytics_core.fact_ptl_bookings
WHERE trip_flag = 1 AND demand_time < date_trunc('week', CURRENT_DATE) - 7
GROUP BY 1;
```

## # PTL Users Book Success (Funnel Step 16)

```sql
SELECT COUNT(*) FROM (
  SELECT user_code FROM mp_analytics_core.fact_cx_events_l12m
  WHERE screen_name ILIKE '%ptl_home_page%'
  INTERSECT
  SELECT user_code FROM mp_analytics_core.fact_cx_events_l12m
  WHERE event_name = 'v1_ptl_book_success'
);
```

## # PTL Users Lane Entered (Step 02)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name = 'ptl_pincode_input' OR (screen_name IN ('ptl_select_transporter','ptl_select_transporter_per_kg','ptl_service_type_input') AND event_name IN ('v1_ptl_submit','v1_ptl_rates','v1_ptl_estimate_rate')));
-- cumulative: also require home page
```

## % PTL Home to Lane Entered (Step 02)

```sql
-- numerator
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name = 'ptl_pincode_input' OR (screen_name IN ('ptl_select_transporter','ptl_select_transporter_per_kg','ptl_service_type_input') AND event_name IN ('v1_ptl_submit','v1_ptl_rates','v1_ptl_estimate_rate')));
-- cumulative: also require home page
-- denominator
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Users Price Check Requested (Step 03)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND ((screen_name IN ('ptl_select_transporter','ptl_select_transporter_per_kg','ptl_service_type_input') AND event_name = 'v1_ptl_submit' AND COALESCE(miscellaneous,'') NOT ILIKE '%tpt:%') OR event_name IN ('v1_ptl_rates','v1_ptl_estimate_rate'));
-- cumulative: also require home page + earlier funnel steps 02-02
```

## % PTL Home to Price Check Requested (Step 03)

```sql
-- numerator
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND ((screen_name IN ('ptl_select_transporter','ptl_select_transporter_per_kg','ptl_service_type_input') AND event_name = 'v1_ptl_submit' AND COALESCE(miscellaneous,'') NOT ILIKE '%tpt:%') OR event_name IN ('v1_ptl_rates','v1_ptl_estimate_rate'));
-- cumulative: also require home page + earlier funnel steps 02-02
-- denominator
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Users Rates Shown (Step 04)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (event_name IN ('v1_ptl_estimate_rate','v1_ptl_rates'));
-- cumulative: also require home page + earlier funnel steps 02-03
```

## # PTL Users Package Details (Step 05)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name = 'ptl_package_details_input' AND event_name = 'v1_ptl_package_details');
-- cumulative: also require home page + earlier funnel steps 02-04
```

## % PTL Home to Package Details (Step 05)

```sql
-- numerator
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name = 'ptl_package_details_input' AND event_name = 'v1_ptl_package_details');
-- cumulative: also require home page + earlier funnel steps 02-04
-- denominator
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Users Package Details Submitted (Step 06)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name = 'ptl_package_details_input' AND event_name = 'v1_ptl_submit');
-- cumulative: also require home page + earlier funnel steps 02-05
```

## % PTL Home to Package Details Submitted (Step 06)

```sql
-- numerator
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name = 'ptl_package_details_input' AND event_name = 'v1_ptl_submit');
-- cumulative: also require home page + earlier funnel steps 02-05
-- denominator
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Users Transporter Selected (Step 07)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name IN ('ptl_select_transporter','ptl_select_transporter_per_kg') AND event_name = 'v1_ptl_select_transporter');
-- cumulative: also require home page + earlier funnel steps 02-06
```

## % PTL Home to Transporter Selected (Step 07)

```sql
-- numerator
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name IN ('ptl_select_transporter','ptl_select_transporter_per_kg') AND event_name = 'v1_ptl_select_transporter');
-- cumulative: also require home page + earlier funnel steps 02-06
-- denominator
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Users Pickup Slot (Step 08)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND ((screen_name IN ('ptl_select_transporter','ptl_select_transporter_per_kg') AND event_name IN ('v1_ptl_pickup_slot','v1_ptl_pickup_slot_view','v1_ptl_slot_select')) OR (screen_name = 'ptl_select_transporter' AND event_name = 'v1_ptl_submit' AND miscellaneous ILIKE '%tpt:%'));
-- cumulative: also require home page + earlier funnel steps 02-07
```

## % PTL Home to Pickup Slot (Step 08)

```sql
-- numerator
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND ((screen_name IN ('ptl_select_transporter','ptl_select_transporter_per_kg') AND event_name IN ('v1_ptl_pickup_slot','v1_ptl_pickup_slot_view','v1_ptl_slot_select')) OR (screen_name = 'ptl_select_transporter' AND event_name = 'v1_ptl_submit' AND miscellaneous ILIKE '%tpt:%'));
-- cumulative: also require home page + earlier funnel steps 02-07
-- denominator
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Users Demand Created (Step 09)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND ((screen_name = 'ptl_select_transporter' AND event_name = 'v1_ptl_submit' AND miscellaneous ILIKE '%tpt:%') OR (screen_name IN ('ptl_select_transporter','ptl_pickup_address','ptl_preview') AND NULLIF(demand_id,'') IS NOT NULL));
-- cumulative: also require home page + earlier funnel steps 02-08
```

## % PTL Home to Demand Created (Step 09)

```sql
-- numerator: users who reached the step (plus all earlier steps 02-08)
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND ((screen_name = 'ptl_select_transporter' AND event_name = 'v1_ptl_submit' AND miscellaneous ILIKE '%tpt:%')
    OR (screen_name IN ('ptl_select_transporter','ptl_pickup_address','ptl_preview') AND NULLIF(demand_id,'') IS NOT NULL));
-- denominator: users who landed on home page
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Users Pickup Address (Step 10)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name = 'ptl_pickup_address' AND event_name = 'v1_ptl_pickup_detail');
-- cumulative: also require home page + earlier funnel steps 02-09
```

## % PTL Home to Pickup Address (Step 10)

```sql
-- numerator: users who reached the step (plus all earlier steps 02-09)
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name = 'ptl_pickup_address' AND event_name = 'v1_ptl_pickup_detail');
-- denominator: users who landed on home page
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Users Pickup Submitted (Step 11)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND ((screen_name = 'ptl_pickup_address' AND event_name = 'v1_ptl_pickup_submit')
    OR screen_name IN ('ptl_billing_gst','ptl_preview'));
-- cumulative: also require home page + earlier funnel steps 02-10
```

## % PTL Home to Pickup Submitted (Step 11)

```sql
-- numerator: users who reached the step (plus all earlier steps 02-10)
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND ((screen_name = 'ptl_pickup_address' AND event_name = 'v1_ptl_pickup_submit')
    OR screen_name IN ('ptl_billing_gst','ptl_preview'));
-- denominator: users who landed on home page
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Users Billing GST (Step 12)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name = 'ptl_billing_gst'
    OR (screen_name = 'ptl_preview' AND event_name = 'v1_ptl_booking_detail'));
-- cumulative: also require home page + earlier funnel steps 02-11
```

## % PTL Home to Billing GST (Step 12)

```sql
-- numerator: users who reached the step (plus all earlier steps 02-11)
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name = 'ptl_billing_gst'
    OR (screen_name = 'ptl_preview' AND event_name = 'v1_ptl_booking_detail'));
-- denominator: users who landed on home page
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Users Preview (Step 13)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name = 'ptl_preview' AND event_name = 'v1_ptl_booking_detail');
-- cumulative: also require home page + earlier funnel steps 02-12
```

## % PTL Home to Preview (Step 13)

```sql
-- numerator: users who reached the step (plus all earlier steps 02-12)
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (screen_name = 'ptl_preview' AND event_name = 'v1_ptl_booking_detail');
-- denominator: users who landed on home page
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Users Preview CTA (Step 14)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND ((screen_name = 'ptl_preview' AND event_name IN ('v1_ptl_preview_cta','v1_ptl_book','v1_view_insufficient_balance_modal'))
    OR event_name = 'v1_ptl_book_success');
-- cumulative: also require home page + earlier funnel steps 02-13
```

## % PTL Home to Preview CTA (Step 14)

```sql
-- numerator: users who reached the step (plus all earlier steps 02-13)
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND ((screen_name = 'ptl_preview' AND event_name IN ('v1_ptl_preview_cta','v1_ptl_book','v1_view_insufficient_balance_modal'))
    OR event_name = 'v1_ptl_book_success');
-- denominator: users who landed on home page
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Users Book Clicked (Step 15)

```sql
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND ((screen_name = 'ptl_preview' AND event_name = 'v1_ptl_book')
    OR event_name = 'v1_ptl_book_success');
-- cumulative: also require home page + earlier funnel steps 02-14
```

## % PTL Home to Book Clicked (Step 15)

```sql
-- numerator: users who reached the step (plus all earlier steps 02-14)
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND ((screen_name = 'ptl_preview' AND event_name = 'v1_ptl_book')
    OR event_name = 'v1_ptl_book_success');
-- denominator: users who landed on home page
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## % PTL Home to Book Success (Step 16)

```sql
-- numerator: users who reached the step (plus all earlier steps 02-15)
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name LIKE 'ptl%'
  AND (event_name = 'v1_ptl_book_success');
-- denominator: users who landed on home page
SELECT COUNT(DISTINCT user_code)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE '%ptl_home_page%';
```

## # PTL Landed Users

```sql
SELECT event_date::date, COUNT(DISTINCT CASE WHEN screen_name = 'ptl_home_page' THEN user_code END)
FROM mp_analytics_core.fact_cx_events_l12m
WHERE screen_name ILIKE 'ptl%'
GROUP BY 1;
```

## % PTL Landed to Rates Shown

```sql
SELECT d, SUM(CASE WHEN landed = 1 THEN rates_shown END) * 100.0 / NULLIF(SUM(landed), 0)
FROM (SELECT event_date::date d, user_code,
             MAX(CASE WHEN screen_name = 'ptl_home_page' THEN 1 ELSE 0 END) landed,
             MAX(CASE WHEN event_name IN ('v1_ptl_estimate_rate','v1_ptl_rates') THEN 1 ELSE 0 END) rates_shown
      FROM mp_analytics_core.fact_cx_events_l12m
      WHERE screen_name LIKE 'ptl%'
      GROUP BY 1, 2)
GROUP BY 1;
```
