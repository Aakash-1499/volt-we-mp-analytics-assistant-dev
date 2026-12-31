# New User

Category: New User — 2 metric(s).

## % Signup success

```sql
SELECT event_date::date AS period,
       COUNT(DISTINCT CASE WHEN (screen_name = 'sign_up_expected_trip_count' AND event_name = 'v1_success_bottomsheet') OR (screen_name = 'sign_up_success_page' AND event_name = 'v1_screen_view') THEN user_code END) * 100.0
       / NULLIF(COUNT(DISTINCT CASE WHEN (screen_name = 'sign_up_basic_details' AND event_name = 'v1_basic_details') OR (screen_name = 'sign_up_personal_info' AND event_name = 'v1_screen_view') THEN user_code END), 0) AS pct_signup_start_to_success
FROM mp_analytics_core.fact_cx_events_l3m
WHERE event_action = 'view'
  AND event_date::date < CURRENT_DATE
  AND screen_name IN ('sign_up_basic_details','sign_up_personal_info','sign_up_expected_trip_count','sign_up_success_page')
GROUP BY 1
ORDER BY 1 DESC
```

## % Signup to Activation 7d

```sql
SELECT signup_date,
       COUNT(CASE WHEN DATEDIFF(day, signup_date, acq_date) BETWEEN 0 AND 6 THEN 1 END) * 1.0 / COUNT(*)
FROM (SELECT consigner_user_code, MIN(signup_date) signup_date,
             MAX(CASE WHEN trip_rank = 1 THEN latest_acq_time END)::date acq_date
      FROM fact_consigner_demands_lead_source WHERE cx_segment = 'New' GROUP BY 1)
WHERE signup_date <= CURRENT_DATE - 7
GROUP BY 1;
```
