# 24_fact_trip_payments

mp_analytics_core.fact_trip_payments

**Owner:** Aniket

**Grain:** one demand (364,763 rows, demand_id fully unique; 43,675 distinct consigners). Span 2019-05-03 -> 2026-09-07

**Short description:** Demand-level receivables and collection table for the consigner business. One row per demand carrying the trip milestone timestamps (GTL, loading, in-transit, unloading, trip end, POD, invoice), the billing terms (payment mode, payment plan, billing date, due date), the receivable build-up (freight fare, GST, payment mode fee, discount, delay amount, TDS, settlements) and the full recovery curve - how much was recovered within due date and then within 3/5/7/15/30/45/60/90/120/150/180/240 days. Also carries the NPA position (gross and net), DSO, credit cost, and the cost of recovery effort split across sales, central and legal teams. This is the table to use for DSO, NPA, ageing and collection-efficiency reporting.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | consigner_user_code | Unique identifier of a consigner (CX / customer). WheelsEye internal code, typically starts with 'WE'.<br>It depicts the Unique code assigned to the consigner | WE7554019 | — | USE |
| 2 | customer_type | Type of consigner: SME_HP / BROKER / TRANSPORTER / ENTERPRISE / SME | SME | — | USE |
| 3 | demand_time | Exact timestamp when the demand was created. | 2025-09-17 10:07:16 | — | USE |
| 4 | demand_id | Unique identifier of a demand created by a consigner. | 3702392 | — | USE |
| 5 | ptl_flag | Flag (0/1) marking whether the demand is a PTL (Part-Truck-Load) demand. | 1 | — | USE |
| 6 | consigner_freight_fare | Final freight fare quoted to the consigner (₹). | 1040.4 | — | USE |
| 7 | topay_flag | 1 if the demand is To-Pay (consignee pays at delivery); 0 if pre-paid. | 0 | — | USE |
| 8 | consignee_payment_mode | Payment mode used by the consignee (e.g., 'PAY_AT_LOADING', 'PAY_AT_UNLOADING'). | (blank) | — | USE |
| 9 | trip_rank | Rank of this demand within the consigner's trip history (1 = first trip, etc.). | 16 | — | USE |
| 10 | demand_payment_mode | Payment mode / credit term code agreed for the demand (29 distinct values, e.g. A4, W1). | W1 | — | USE |
| 11 | demand_payment_plan | Human-readable credit plan attached to the demand (20 distinct). | Trip End Invoicing With 7 days credit | — | USE |
| 12 | invoice_creation_time | Timestamp when the invoice for the demand was generated. | 2025-10-06 22:32:56 | — | USE |
| 13 | pod_received_time | Timestamp when the Proof of Delivery was received. | 2025-09-29 12:48:07 | — | USE |
| 14 | gtl_time | Timestamp when the vehicle started moving towards the loading point. | 2025-09-17 10:07:17 | — | USE |
| 15 | at_loading_time | Timestamp when the vehicle arrived at the loading point. | 2025-09-18 07:31:30 | — | USE |
| 16 | in_transit_time | Timestamp when the shipment moved to In-Transit. | 2025-09-18 07:31:31 | — | USE |
| 17 | at_unloading_time | Timestamp when the vehicle arrived at the unloading point. | 2025-09-27 13:30:18 | — | USE |
| 18 | trip_end_time | Timestamp when the trip officially ended. | 2025-09-27 13:30:19 | — | USE |
| 19 | billing_date | Date when billing was raised against the consigner. | 2025-10-03 18:30:00 | — | USE |
| 20 | due_date | Due date by which the consigner must pay the billed amount. | 2025-10-10 18:30:00 | — | USE |
| 21 | final_receivable_amount | Net amount actually receivable from the consigner after all adjustments (₹). | 0 | — | USE |
| 22 | net_freight_settled | Net freight amount settled through adjustment / write-off rather than collection. | 0 | — | USE |
| 23 | net_operational_settled | Net operational charges settled through adjustment / write-off. | -1273.24 | — | USE |
| 24 | receivable_before_settlement | Receivable amount before any settlements/discounts (₹). | 1273.24 | — | USE |
| 25 | gst_amount | GST amount levied on this demand (₹). | 0 | — | USE |
| 26 | payment_mode_fee | Fee charged based on the payment mode chosen (₹) ) against this demand. | 0 | — | USE |
| 27 | payment_discount | Discount based on the payment mode chosen (₹) against this demand. | -67.01 | — | USE |
| 28 | delay_amount | Late-payment fee accrued on this demand (₹). | 0 | — | USE |
| 29 | tds_amount | Tax Deducted at Source amount (₹). | 0 | — | USE |
| 30 | first_payment_time | Timestamp of the first payment received against the demand. | 2025-09-20 05:21:55 | — | USE |
| 31 | last_payment_time | Timestamp of the most recent payment received against the demand. | 2025-10-14 12:51:56 | — | USE |
| 32 | overall_received_amount | Total amount received from the consigner against this demand (₹). | 0 | — | USE |
| 33 | demand_pending_balance | Outstanding balance still pending on this demand (₹). | 0 | — | USE |
| 34 | recovered_within_due_date | Amount recovered on or before due date (₹) at this demand. | -1502.42 | — | USE |
| 35 | recovered_within_3_days | Cumulative amount recovered up to 3 days after the due date. | 0 | — | USE |
| 36 | recovered_within_5_days | Cumulative amount recovered up to 5 days after the due date. | 0 | — | USE |
| 37 | recovered_within_7_days | Amount recovered within 7 days of due date (₹) at this demand. | 0 | — | USE |
| 38 | recovered_within_15_days | Amount recovered within 15 days of due date (₹) at this demand. | 0 | — | USE |
| 39 | recovered_within_30_days | Amount recovered within 30 days of due date (₹) at this demand. | 0 | — | USE |
| 40 | recovered_within_45_days | Amount recovered within 45 days of due date (₹) at this demand. | 0 | — | USE |
| 41 | recovered_within_60_days | Amount recovered within 60 days of due date (₹) at this demand. | 0 | — | USE |
| 42 | recovered_within_90_days | Amount recovered within 90 days of due date (₹) at this demand. | 0 | — | USE |
| 43 | recovered_within_120_days | Amount recovered within 120 days of due date (₹) at this demand. | 0 | — | USE |
| 44 | recovered_within_150_days | Amount recovered within 150 days of due date (₹) at this demand. | 0 | — | USE |
| 45 | recovered_within_180_days | Amount recovered within 180 days of due date (₹) at this demand. | 0 | — | USE |
| 46 | recovered_within_240_days | Amount recovered within 240 days of due date (₹) at this demand. | 0 | — | USE |
| 47 | demand_gross_npa | Gross NPA (Non-Performing Asset) amount on this demand (₹) amount which is not received till due+90 days. | 1273.24 | — | USE |
| 48 | demand_net_npa | Net NPA amount which is not received till date | 1273.24 | — | USE |
| 49 | dso | Days Sales Outstanding for the demand - days taken to collect against the billed amount. | 2 | — | USE |
| 50 | credit_cost | Cost of the credit extended on the demand (interest / cost of capital for the outstanding period). | 0.662782 | — | USE |
| 51 | total_days_taken_for_payment | Total number of days between billing and the final payment on the demand. | -21 | — | USE |
| 52 | sales_days | Number of days the recovery of this demand sat with the sales team. | 0 | — | USE |
| 53 | sales_team_cost | Cost allocated to the sales team for this demand (₹). | 0 | — | USE |
| 54 | allocated_balance | Outstanding balance allocated to the recovery teams for follow-up. | 1273.24 | — | USE |
| 55 | central_days | Number of days the recovery of this demand sat with the central collections team. | 0 | — | USE |
| 56 | central_cost | Central / overhead cost allocated to this demand (₹). | 0 | — | USE |
| 57 | allocated_balance_legal | Outstanding balance allocated to the legal recovery track. | 1273.24 | — | USE |
| 58 | legal_days | Number of days the recovery of this demand sat with the legal team. | 0 | — | USE |
| 59 | legal_cost | Legal cost incurred on this demand (₹). | 0 | — | USE |
| 60 | days_since_due | Number of days the demand is past its due date (positive = overdue). | 331 | — | USE |
