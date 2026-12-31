# 23_fact_cx_trip_expenses

mp_analytics_core.fact_cx_trip_expenses

**Owner:** Aniket

**Grain:** one demand x expense_name row (366,161 rows / 321,146 distinct demand_id; unique_flag numbers the rows within a demand, so unique_flag=1 gives one row per demand). Span 2019-05-03 -> 2026-09-06

**Short description:** Consigner-side trip billing and expense ledger. One row per demand per expense head, carrying the freight build-up (freight, discount, GST, insurance, receivable freight) alongside the expenses charged on that trip (CANCELLATION, DELAY_CHARGE etc. - 17 heads), how much of each was reversed and by whom (Cx / system / manual), and the amount actually collected at D0 / D7 / D15 / D30 relative to the due date. Filter unique_flag=1 before aggregating the freight columns, otherwise freight values repeat across expense rows of the same demand.

Columns (Description pulled from Glossary via VLOOKUP)

| # | Column | Description (from Glossary) | Sample value | ⚠ Standardization | use_flag |
| --- | --- | --- | --- | --- | --- |
| 1 | consigner_user_code | Unique identifier of a consigner (CX / customer). WheelsEye internal code, typically starts with 'WE'.<br>It depicts the Unique code assigned to the consigner | WE4846141 | — | USE |
| 2 | demand_id | Unique identifier of a demand created by a consigner. | 4913081 | — | USE |
| 3 | demand_time | Exact timestamp when the demand was created. | 2026-09-06 12:55:11 | — | USE |
| 4 | trip_end_time | Timestamp when the trip officially ended. | 2026-09-07 09:08:59 | — | USE |
| 5 | due_date | Due date by which the consigner must pay the billed amount. | 2026-09-06 18:30:00 | — | USE |
| 6 | demand_payment_mode | Payment mode / credit term code agreed for the demand (29 distinct values, e.g. A4, W1). | A4 | — | USE |
| 7 | discount | Discount given on the freight, stored as a negative amount. | -200 | — | USE |
| 8 | gst | GST charged on the freight for this demand. | 0 | — | USE |
| 9 | insurance | Indicates if cargo insurance was opted for the PTL shipment (stored as a string boolean: true/false). | 0 | — | USE |
| 10 | freight | Base freight amount for the demand (₹). | 4120 | — | USE |
| 11 | freight_diff | Difference between the originally quoted freight and the finally agreed / revised freight. | 0 | — | USE |
| 12 | freight_settled | Freight amount settled via adjustment or write-off rather than actual collection. | 0 | — | USE |
| 13 | receivable_freight | Net freight receivable from the consigner = freight + discount + gst + insurance. | 3920 | — | USE |
| 14 | total_pay | Total net payable / receivable position on the demand after freight and expenses are netted off. | -4116 | — | USE |
| 15 | freight_paid_d0 | Freight collected on or before the due date (D0). | -3920 | — | USE |
| 16 | freight_paid_d7 | Freight collected up to 7 days after the due date (cumulative). | -3920 | — | USE |
| 17 | freight_paid_d15 | Freight collected up to 15 days after the due date (cumulative). | -3920 | — | USE |
| 18 | freight_paid_d30 | Freight collected up to 30 days after the due date (cumulative). | -3920 | — | USE |
| 19 | freight_paid | Total freight collected against the demand till date, across all ageing buckets. | -3920 | — | USE |
| 20 | expense_name | Type of expense head charged on the trip (17 distinct, e.g. CANCELLATION, DELAY_CHARGE). | CANCELLATION | — | USE |
| 21 | added_expense | Expense amount charged to the consigner under this expense head. | 1000 | — | USE |
| 22 | reveres_expense | Total expense amount reversed / waived under this head, stored negative. (Column name is misspelt in the table - it means "reverse".) | -1000 | — | USE |
| 23 | settled_expense | Expense amount settled via adjustment rather than actual collection. | 0 | — | USE |
| 24 | reveres_expense_by_cx | Portion of the expense reversal done on the consigner request. | -1000 | — | USE |
| 25 | reveres_expense_by_system | Portion of the expense reversal done automatically by the system. | -38 | — | USE |
| 26 | reveres_expense_by_manual | Portion of the expense reversal done manually by an ops / finance user. | 0 | — | USE |
| 27 | expense_paid_d0 | Expense amount collected on or before the due date (D0). | 0 | — | USE |
| 28 | expense_paid_d7 | Expense amount collected up to 7 days after the due date (cumulative). | 0 | — | USE |
| 29 | expense_paid_d15 | Expense amount collected up to 15 days after the due date (cumulative). | 0 | — | USE |
| 30 | expense_paid_d30 | Expense amount collected up to 30 days after the due date (cumulative). | 0 | — | USE |
| 31 | expense_paid | Total expense amount collected against this expense head till date. | 0 | — | USE |
| 32 | addressed_expense | 1 if the expense has been addressed; 0 otherwise. | 1 | — | USE |
| 33 | unique_flag | <TO VERIFY — internal flag in fact_payment_summary, possibly to dedupe demand_id rows during multi-trip scenarios> | 1 | — | USE |


