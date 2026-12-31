# FO Journey

Category: FO Journey — 4 metric(s).

## % Bid FO

```sql
SELECT
  COUNT(DISTINCT CASE WHEN count_of_loads_bid_submit > 0 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS pct_bid_fo
FROM fact_operators_mp_events
WHERE landed_on_mp = 1
  AND event_date >= '2025-12-01';
```

## % Trip FO

```sql
SELECT
  COUNT(DISTINCT CASE WHEN total_trips_loads > 0 THEN operator_code END) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS pct_trip_fo
FROM fact_operators_mp_events
WHERE landed_on_mp = 1;
```

## Trip per FO

```sql
SELECT
  SUM(CASE WHEN total_trips_loads > 0 THEN total_trips_loads END) * 1.0
  / NULLIF(COUNT(DISTINCT CASE WHEN total_trips_loads > 0 THEN operator_code END), 0) AS trips_per_fo
FROM fact_operators_mp_events;
```

## Bid Per FO

```sql
SELECT
  COUNT(DISTINCT demand_id || operator_code) * 1.0
  / NULLIF(COUNT(DISTINCT operator_code), 0) AS bid_per_fo
FROM mp_analytics_core.fact_operator_bidding
WHERE vehicle_submitted_time IS NOT NULL
  AND DATE(bid_time) BETWEEN :start_date AND :end_date
```
