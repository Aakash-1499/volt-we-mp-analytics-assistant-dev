# Consigner Exp and Services

Category: Consigner Exp and Services — 13 metric(s).

## % Pickup Ontime

```sql
SELECT date_trunc('month', s.unloading_done_time) AS trip_completion_time,
       COUNT(DISTINCT CASE WHEN s.gtl_delay = 'ontime' THEN s.demand_id END) * 1.0
     / NULLIF(COUNT(DISTINCT s.demand_id), 0) AS pickup_ontime_pct
FROM mp_analytics_core.fact_consigner_service_stats s
WHERE s.business_type = 'FTL' AND s.unloading_done_time IS NOT NULL
GROUP BY 1;
```

## % Delivery Ontime (In TAT)

```sql
SELECT date_trunc('month', s.unloading_done_time) AS trip_completion_time,
       COUNT(DISTINCT CASE WHEN s.sys_trnst_dly = 'in_tat' THEN s.demand_id END) * 1.0
     / NULLIF(COUNT(DISTINCT s.demand_id), 0) AS delivery_ontime_pct
FROM mp_analytics_core.fact_consigner_service_stats s
WHERE s.unloading_done_time IS NOT NULL
GROUP BY 1;
```

## % Critical Delays

```sql
SELECT date_trunc('month', s.unloading_done_time) AS trip_completion_time,
       COUNT(DISTINCT CASE WHEN s.sys_trnst_dly = 'over_20%_TAT' THEN s.demand_id END) * 1.0
     / NULLIF(COUNT(DISTINCT s.demand_id), 0) AS critical_delays_pct
FROM mp_analytics_core.fact_consigner_service_stats s
WHERE s.unloading_done_time IS NOT NULL
GROUP BY 1;
```

## % Damage Trips

```sql
SELECT date_trunc('month', s.unloading_done_time) AS trip_completion_time,
       COUNT(DISTINCT CASE WHEN s.type NOT IN ('nan','NO_DAMAGE','None','') THEN s.demand_id END) * 1.0
     / NULLIF(COUNT(DISTINCT s.demand_id), 0) AS damage_trips_pct
FROM mp_analytics_core.fact_consigner_service_stats s
WHERE s.unloading_done_time IS NOT NULL
GROUP BY 1;
```

## Trip NPS

```sql
SELECT date_trunc('month', unloading_done_time) AS trip_completion_time,
       COUNT(DISTINCT CASE WHEN rating = 5 THEN demand_id END) * 1.0
         / NULLIF(COUNT(DISTINCT CASE WHEN rating > 0 THEN demand_id END), 0)
     - COUNT(DISTINCT CASE WHEN rating IN (1,2,3) THEN demand_id END) * 1.0
         / NULLIF(COUNT(DISTINCT CASE WHEN rating > 0 THEN demand_id END), 0) AS nps
FROM mp_analytics_core.fact_consigner_service_stats
WHERE unloading_done_time IS NOT NULL
GROUP BY 1;
```

## % Bad Rated Trips

```sql
-- NPS-family definition (rating 1-3):
SELECT date_trunc('month', unloading_done_time) AS trip_completion_time,
       COUNT(DISTINCT CASE WHEN rating IN (1,2,3) THEN demand_id END) * 1.0
     / NULLIF(COUNT(DISTINCT demand_id), 0) AS bad_rated_trips_pct
FROM mp_analytics_core.fact_consigner_service_stats
WHERE unloading_done_time IS NOT NULL
GROUP BY 1;

-- Service-Overview definition swaps the numerator to: rating IN (1,2)
```

## % Rated Trips

```sql
SELECT date_trunc('month', unloading_done_time) AS trip_completion_time,
       COUNT(DISTINCT CASE WHEN rating > 0 THEN demand_id END) * 1.0
     / NULLIF(COUNT(DISTINCT demand_id), 0) AS rated_trips_pct
FROM mp_analytics_core.fact_consigner_service_stats
WHERE unloading_done_time IS NOT NULL
GROUP BY 1;
```

## Cx Tickets per Trip

```sql
WITH trips AS (
  SELECT date_trunc('month', unloading_done_time) AS timeline, COUNT(DISTINCT code) AS trips
  FROM mp_analytics_core.fact_consigner_service_stats
  WHERE unloading_done_time IS NOT NULL GROUP BY 1),
tickets AS (
  SELECT date_trunc('month', ticket_created_time) AS timeline,
         COUNT(DISTINCT ticket_code) AS tickets,
         COUNT(DISTINCT CASE WHEN source = 'APP'  THEN ticket_code END) AS app_tickets,
         COUNT(DISTINCT CASE WHEN source = 'ODIN' THEN ticket_code END) AS odin_tickets
  FROM mp_analytics_core.fact_cx_tickets GROUP BY 1)
SELECT t.timeline,
       k.tickets * 1.0 / NULLIF(t.trips, 0) AS tickets_per_trip,
       k.app_tickets  * 1.0 / NULLIF(k.tickets, 0) AS app_tickets_pct,
       k.odin_tickets * 1.0 / NULLIF(k.tickets, 0) AS odin_tickets_pct
FROM trips t LEFT JOIN tickets k ON k.timeline = t.timeline;
```

## % Escalation Raised in Trips

```sql
SELECT date_trunc('month', s.unloading_done_time) AS trip_completion_time,
       COUNT(DISTINCT CASE WHEN tk.ticket_code IS NOT NULL THEN s.demand_id END) * 1.0
     / NULLIF(COUNT(DISTINCT s.demand_id), 0) AS escalation_raised_pct
FROM mp_analytics_core.fact_consigner_service_stats s
LEFT JOIN mp_analytics_core.fact_cx_tickets tk ON tk.demand_id = s.demand_id
WHERE s.unloading_done_time IS NOT NULL
GROUP BY 1;
```

## % In TAT Resolution (Cx)

```sql
SELECT date_trunc('month', ticket_created_time) AS ticket_created_time,
       COUNT(DISTINCT CASE WHEN tat_resolve_cat = 1 THEN ticket_code END) * 1.0
     / NULLIF(COUNT(DISTINCT ticket_code), 0) AS in_tat_resolution_pct,
       COUNT(DISTINCT CASE WHEN tat_resolve_cat = 1 AND source = 'APP' THEN ticket_code END) * 1.0
     / NULLIF(COUNT(DISTINCT CASE WHEN source = 'APP' THEN ticket_code END), 0) AS app_in_tat_pct
FROM mp_analytics_core.fact_cx_tickets
GROUP BY 1;
```

## App Tickets CSAT

```sql
SELECT date_trunc('month', ticket_created_time) AS ticket_created_time,
       COUNT(DISTINCT CASE WHEN source='APP' AND ticket_feedback='GOOD' THEN ticket_code END) * 1.0
     / NULLIF(COUNT(DISTINCT CASE WHEN source='APP' AND ticket_feedback IN ('GOOD','BAD') THEN ticket_code END), 0)
         AS good_feedback_on_app_tkts_pct,
       COUNT(DISTINCT CASE WHEN source='APP' AND ticket_feedback IN ('GOOD','BAD') THEN ticket_code END) * 1.0
     / NULLIF(COUNT(DISTINCT CASE WHEN source='APP' THEN ticket_code END), 0) AS feedback_coverage_pct
FROM mp_analytics_core.fact_cx_tickets
GROUP BY 1;
```

## % Operator Backout (Post-Acceptance, FO-induced)

```sql
WITH cons AS (
  SELECT fc.demand_id, fc.consignment_code, fc.consignment_time, fc.gtl_time AS acceptance,
         CASE WHEN strpos(upper(COALESCE(fcc.cancelled_by,'')),'SYSTEM') > 0 THEN 'Consigner'
              WHEN strpos(upper(COALESCE(fcc.cancel_remarks,'')),'RETRY_BETTER_PRICE') > 0 THEN 'Consigner'
              ELSE fcc.induced_party END AS induced_party,
         fcc.cancel_time
  FROM mp_analytics_critical.fact_consignments_full fc
  LEFT JOIN mp_analytics_core.fact_consignment_cancellations fcc ON fcc.consignment_code = fc.consignment_code),
scope AS (SELECT demand_id, status FROM mp_analytics_core.mp_demand_details
          WHERE metadata_plt != 'true' AND customer_type != 'ENTERPRISE' AND customer_flag = 'WE_Customer'
            AND (consigner_freight_fare > 1000 OR consigner_freight_fare IS NULL))
SELECT date_trunc('week', DATE(c.consignment_time)) AS timeline,
       COUNT(DISTINCT CASE WHEN c.acceptance IS NOT NULL AND c.cancel_time > c.acceptance
                            AND c.induced_party = 'Operator' THEN c.demand_id END) * 1.0
     / NULLIF(COUNT(DISTINCT CASE WHEN c.acceptance IS NOT NULL THEN c.demand_id END), 0) AS post_acceptance_fo_ind_pct
FROM cons c JOIN scope s ON s.demand_id = c.demand_id
GROUP BY 1;
```

## % POD Total Coverage

```sql
SELECT created_ts::date,
       100.0 * SUM(CASE WHEN ai_covered OR engine_release THEN 1 ELSE 0 END) / COUNT(*)
FROM mp_analytics_ops.wfms_consignment_pod_status  -- flags parsed from metadata JSON
WHERE deleted = false
GROUP BY 1;
```
