# FO Exp and Services

Category: FO Exp and Services — 11 metric(s).

## Balance Payment TAT (post valid POD upload)

```sql
-- Identical to Balance Payment TAT (post Trip End), except the reference time is:
--   finl_time = GREATEST(unloading_done_time, pod_collection_entry_time)
-- bal_time_diff = DATEDIFF(minute, finl_time, bal_pay_time)
-- Buckets: <=120 / <=360 / <=720 / <=1440 / >1440 minutes over the same 'balance_paid' denominator.
```

## Advance Payment TAT

```sql
SELECT date_trunc('month', unloading_done_time)::date AS month,
       COUNT(DISTINCT code) AS total_trips,
       COUNT(CASE WHEN time_dispose IS NOT NULL THEN code END) AS advance_paid,
       ROUND(COUNT(DISTINCT CASE WHEN adv_time_diff <= 60   THEN code END)*100.0/NULLIF(advance_paid,0),2) AS lt1hr_pct,
       ROUND(COUNT(DISTINCT CASE WHEN adv_time_diff <= 360  THEN code END)*100.0/NULLIF(advance_paid,0),2) AS lt6hr_pct,
       ROUND(COUNT(DISTINCT CASE WHEN adv_time_diff <= 1440 THEN code END)*100.0/NULLIF(advance_paid,0),2) AS lt24hr_pct
FROM (
  -- trip_start_time = COALESCE(otp_entry_time, in_transit_time)
  -- adv_time_diff  = DATEDIFF(minute, trip_start_time, adv_pay_time)
  SELECT ... FROM mp_analytics_critical.fact_consignments_full c
  LEFT JOIN mp_analytics_ops.fact_operator_consignment_transaction x
         ON split_part(c.consignment_code,'-',2) = x.consignment_id
        AND x.type='ADVANCE' AND x.status='SUCCESS' AND x.category='DEBIT'
  WHERE c.consignment_state = 'TRIP_END')
GROUP BY 1;
```

## FO Tickets per Trip

```sql
WITH a AS (
  SELECT date_trunc('day', t.a_created::timestamp) AS date_trip,
         COUNT(DISTINCT t.ticket_code) AS tickets
  FROM mp_analytics_core.fact_operator_tickets t GROUP BY 1),
trips AS (
  SELECT date_trunc('day', c.consignment_time) AS date_trip,
         COUNT(DISTINCT c.consignment_code) AS trips_done
  FROM mp_analytics_critical.fact_consignments_full c
  LEFT JOIN mp_analytics_core.mp_demand_details d ON d.demand_id = c.demand_id
  WHERE c.consignment_state != 'CANCELLED'
    AND metadata_plt != 'true' AND customer_type != 'ENTERPRISE' AND customer_flag = 'WE_Customer'
    AND (consigner_freight_fare > 1000 OR consigner_freight_fare IS NULL)
  GROUP BY 1)
SELECT date_trunc('month', trips.date_trip) AS month,
       SUM(tickets) * 1.0 / NULLIF(SUM(trips_done), 0) AS tickets_per_trip
FROM trips LEFT JOIN a ON a.date_trip = trips.date_trip
GROUP BY 1;
```

## % In TAT Resolution (FO)

```sql
WITH tat_calc AS (
  SELECT t.ticket_code, t.a_created::timestamp AS a_created, t.issue_identified, t.status,
         CASE WHEN t.status IN ('RESOLVED','CLOSED') THEN t.resolved_dur
              WHEN t.status IN ('ACTIVE','HOLD')     THEN t.open_from END AS resolved_duration,
         CASE WHEN t.issue_identified = 'Operator Backout' THEN 1
              WHEN t.issue_identified = 'No Response from Customer' THEN 2
              WHEN t.issue_identified IN ('Delay in Bilti','Loading Charge','Unloading Charge',
                   'Loading Detention','Unloading Detention','Extra Distance') THEN 3
              WHEN t.issue_identified = 'Delay in POD' THEN 6
              WHEN t.issue_identified IN ('Advance Payment','Balance Payment') THEN 12
              WHEN t.issue_identified IN ('Delay in Loading','Delay in Unloading') THEN 24
              WHEN t.issue_identified IN ('Advance UTR Not Generated','Balance UTR Not Generated') THEN 72
              WHEN t.issue_identified = 'Damage / Shortage Issue' THEN 168
              /* ...full lookup in card 31305... */ END AS tat
  FROM mp_analytics_core.fact_operator_tickets t WHERE t.a_created::timestamp >= '2024-04-01')
SELECT date_trunc('month', a_created) AS month_,
       COUNT(DISTINCT CASE WHEN resolved_duration <= tat THEN ticket_code END) * 1.0
     / NULLIF(COUNT(DISTINCT ticket_code), 0) AS in_tat_pct
FROM tat_calc GROUP BY 1;
```

## Overall FO Queries per Trip

```sql
-- trips: fact_consignments (state != 'CANCELLED', non-PTL, non-Enterprise, WE_Customer, fare>1000)
-- tickets: COUNT(DISTINCT ticket_code) FROM mp_analytics_core.fact_operator_tickets
-- calls:   COUNT(DISTINCT call_id) FROM cc_acd_raw JOIN cc_crm_raw (product='Marketplace', c_type='Customer')
-- chats:   COUNT(DISTINCT sessionid) FROM mp_analytics_sandbox.tesseract_help_chat_session
-- rm:      COUNT(DISTINCT call_id) FROM analytics.mp_rm_call_details_raw WHERE system_disposition='CONNECTED'
SELECT month,
       total_tickets * 1.0 / NULLIF(total_trips,0) AS tickets_per_trip,
       total_calls   * 1.0 / NULLIF(total_trips,0) AS calls_per_trip,
       total_chats   * 1.0 / NULLIF(total_trips,0) AS chats_per_trip,
       rm_total_calls * 1.0 / NULLIF(total_trips,0) AS rm_calls_per_trip
FROM base_agg LEFT JOIN rm_calls_agg USING (month);
```

## % Chats Converted to Ticket

```sql
SELECT date_trunc('month', chat_created) AS chat_created,
       COUNT(DISTINCT sessionid) AS unique_chat_sessions,
       COUNT(DISTINCT CASE WHEN ticket_chat_chck = 'ticket_created_in_chat' THEN sessionid END) * 1.0
     / NULLIF(COUNT(DISTINCT sessionid), 0) AS chats_converted_to_ticket_pct
FROM (
  SELECT cs.sessionid, cs.created_ts + interval '5h30m' AS chat_created,
         CASE WHEN datediff(min, cs.created_ts + interval '5h30m', tms.ticket_creation) >= 0
              THEN 'ticket_created_in_chat'
              WHEN datediff(min, cs.created_ts + interval '5h30m', tms.ticket_creation) < 0
              THEN 'ticket_created_before_chat' END AS ticket_chat_chck
  FROM mp_analytics_sandbox.tesseract_help_chat_session cs
  LEFT JOIN (SELECT DISTINCT ticket_code, created + interval '5h30m' AS ticket_creation
             FROM trucking.dpdtms_ticket) tms ON tms.ticket_code = cs.ticketid)
GROUP BY 1;
```

## Chat CSAT

```sql
WITH cf AS (
  SELECT sessionid, feedbackcategory FROM (
    SELECT sessionid, feedbackcategory,
           row_number() OVER (PARTITION BY sessionid ORDER BY updated DESC, id DESC) AS rn
    FROM mp_analytics_sandbox.tesseract_help_chat_feedback WHERE deleted = false)
  WHERE rn = 1)
SELECT date_trunc('month', cs.created_ts + interval '5h30m') AS chat_created,
       COUNT(DISTINCT CASE WHEN cf.feedbackcategory = 'SATISFIED' THEN cs.sessionid END) * 1.0
     / NULLIF(COUNT(DISTINCT CASE WHEN cf.feedbackcategory IS NOT NULL THEN cs.sessionid END), 0)
         AS chat_csat
FROM mp_analytics_sandbox.tesseract_help_chat_session cs
LEFT JOIN cf ON cf.sessionid = cs.sessionid
GROUP BY 1;
```

## FO Ticket Feedback Rate & CSAT

```sql
SELECT date_trunc('month', a_created::date) AS ticket_creation,
       COUNT(DISTINCT ticket_code) AS total_tickets,
       COUNT(DISTINCT CASE WHEN len(ticket_feedback) > 3 THEN ticket_code END) AS feedback_received,
       feedback_received * 1.0 / NULLIF(total_tickets, 0) AS "%feedback",
       COUNT(DISTINCT CASE WHEN ticket_feedback = 'NOT_SATISFIED' THEN ticket_code END) * 1.0
         / NULLIF(feedback_received, 0) AS "%feedback_-",
       COUNT(DISTINCT CASE WHEN ticket_feedback_reason ILIKE '%DELAY_IN_RESOLUTION%' THEN ticket_code END) * 1.0
         / NULLIF(total_tickets, 0) AS "delay_in_resolution%"
FROM mp_analytics_core.fact_operator_tickets
GROUP BY 1;
```

## % Replacement Rate

```sql
SELECT DATE(consignment_time),
       100.0 * (SUM(is_post_fo) - SUM(is_post_fo_and_expired)) / NULLIF(SUM(is_post_fo), 0)
FROM operator_backout_flags  -- see '% Operator Backout'
GROUP BY 1;
```

## % Operator Advance Payment

```sql
SELECT trip_end_time::date,
       COUNT(DISTINCT CASE WHEN adv_minutes <= 360 THEN consignment_code END) * 100.0
     / NULLIF(COUNT(DISTINCT consignment_code), 0)
FROM ftl_trip_advance_times  -- DATEDIFF(minute, COALESCE(otp_entry_time, in_transit_time), advance pay_time)
GROUP BY 1;
```

## % Operator Balance Payment

```sql
SELECT trip_end_time::date,
       COUNT(DISTINCT CASE WHEN bal_minutes <= 360 THEN consignment_code END) * 100.0
     / NULLIF(COUNT(*), 0)
FROM ftl_trip_balance_times  -- non-damage trips, POD verified, POD uploaded 7am-8pm
GROUP BY 1;
```
