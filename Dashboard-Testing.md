# Dashboard Testing & Validation

## Objective

Validate authentication monitoring, global time filtering, and suspicious login correlation in a simulated SOC lab.

## Global Time Range Test

  Metric                      Last 30 days   Last 7 days
  ------------------------- -------------- -------------
  Total Failed Logins                   46            10
  Total Successful Logins            1,125           493
  Failed Login Rate                  3.93%         1.99%
  Suspicious Logins Count                3             2

**Result:** The four KPI values changed when the global time range was adjusted. The failed login trend also updated. Values represent the observed test snapshots, not permanent totals.

## Failure Rate Validation

-   Last 30 days: 46 / (46 + 1125) × 100 = 3.93%.
-   Last 7 days: 10 / (10 + 493) × 100 = 1.99%.
-   Result: Both displayed percentages agree with the observed counts.

## Automated Event Correlation

The detection searches for Event ID 4624 preceded by at least five Event ID 4625 events within five minutes, grouped by target account, source network address, and host.

The 30-day test displayed three suspicious login matches. These are investigation indicators, not confirmed compromises.

## Evidence

-   Screenshots/01-SOC-Dashboard-Overview.png
-   Screenshots/02-Global-Time-Range-Testing.png
-   Screenshots/03-Automated-Event-Correlation.png
-   Screenshots/04-Failed-Login-Trend.png

## Validation Scope and Limitations

-   Global time filtering was observed for the four KPIs and trend chart. Independent verification of all remaining panels across both time ranges is not documented.
-   The source contains two correlation searches with different equality-operator spellings. Verify their consistency before production use.
-   Negative test cases, missing-field behavior, and production-scale performance have not been independently validated.
-   The JSON source preserves dashboard configuration, not the underlying event logs.

## Conclusion

The observed KPI and trend tests demonstrate functional time filtering and accurate failure-rate calculations in the lab. Additional testing is required before production deployment.
