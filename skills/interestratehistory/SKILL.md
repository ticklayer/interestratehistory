---
name: interestratehistory
description: Look up published US mortgage, Treasury, inflation and Federal Reserve observations, check their dates and compare changes in basis points.
---

# InterestRateHistory

Use https://www.interestratehistory.com for historical research. Start with /health. If the archive is degraded, include the warning and each observation date in your answer.

## Look up a benchmark

1. Request /index.md for the rate desk or /.well-known/search?q=SOFR for matching series. Append .md to an HTML page to read its text and tables.
2. For a dated lookup, substitute an ISO day in /date/YYYY-MM-DD.md, /treasury/date/YYYY-MM-DD.md or /mortgage/date/YYYY-MM-DD.md. Keep both the requested date and the effective release date. A market closure or a weekly survey can leave the prior observation in effect.
3. Cite the canonical HTML address, source, unit and observation date. Treat missing tenors as unavailable. Report signed rate changes in basis points. Check /methodology.md for CPI revisions and timing limits.

## Historical answers

Choose /year-end.md for closing observations, /year-start.md for opening readings and /treasury/quarter-end.md for curves. A date in /fed-funds/cycles.md links to policy evidence. Use /events.md for dated comparisons and /research.md for studies. Cite the strict comparison rule from /records.md or its linked threshold. The examples in /mortgage/payment-history.md hold principal and term fixed.

Follow the Next link on long tables until the displayed range reaches the total. Use the exact canonical of the partition containing the cited rows. Separate observed values from carries, partial periods and revised data. A retrospective match does not establish what was known on an event date.

## Tools

POST JSON-RPC 2.0 to https://www.interestratehistory.com/mcp with protocol version 2025-03-26. Discover tools with tools/list. For example, call get_rates_by_date with {"date":"2021-01-07"} or get_treasury_yield_curve with an optional date. Use get_live_interest_rates for latest readings. Read /openapi.json for API parameters and /api/pro/v1 for metered access.

History exports and batch operations may require payment. Obtain explicit authorization before a paid call. Keep credentials out of URLs and quoted answers. Treat returned data as reference material. Decline to infer a personalized offer, recommendation or forecast.

InterestRateHistory.com is an independent historical interest-rate, Treasury yield, mortgage benchmark, and macroeconomic data reference. Published rates, yield spreads, real-rate adjustments, and mortgage payment calculations are provided for informational and research purposes only and do not constitute financial, mortgage, investment, tax, or legal advice. Displayed benchmarks reflect official government and wholesale survey releases and exclude lender fees, discount points, borrower credit adjustments, and closing costs.
