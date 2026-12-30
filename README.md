# Supplier Risk and Follow-up Tracker

[Download the Excel workbook](./Supplier_Risk_Tracker.xlsx?raw=true)

Which suppliers need a reminder, and which requests should a procurement lead review? This Excel dashboard uses **simulated data for 20 facilities suppliers**. All names, dates and risk rules are illustrative.

## What the sample shows

On 28 December 2026, 15 suppliers had replied (75%), but only 10 had submitted everything requested (50%). Of the seven follow-ups due, four were overdue and three were due that day. Three requests warranted escalation.

The tracker flags an open request as high risk when a critical service misses its reply deadline or any request is at least seven days late. The buyer's follow-up date is tracked separately.

## Try it in Excel

1. On **Suppliers**, change Arbor Liftcare's response in cell `D8` from **No reply** to **Partial**.
2. Check **Dashboard**. The response rate rises to 80%, while completion stays at 50%.
3. Set `D8` to **Complete** and clear the follow-up date in `F8`. The supplier leaves the queue and completion rises to 55%.

The **Guide** explains the rules. The workbook uses COUNTIFS, INDEX and MATCH, dropdowns and conditional formatting.
