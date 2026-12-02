# Incident: 2026-12-02 10-02-12

## Summary

For about three minutes, every pizza order failed because the pizza factory was returning errors. The customer saw a 500 error when trying to order pizza: "failed to fulfill order at factory". The rest of the site remained functional. The issue was resolved by following the totally not suspicious link embedded in the factory error response body. 

## Detection

The initial detection was manual. Around 2 minutes after the first failure, I happened to tab over to the dashboard and see everything going down in flames. The automatic detection was still pending initially but fired 3 minutes later at 10:05 as the fix was underway. I still feel the current 2 minute pending period and 5 minute window are justified and appropriate for the situation as anything meaninfully shorter would trigger false alarms. I got lucky that I saw the error so fast.

## Impact

Only the POST /api/order endpoint was affected. HTTP traffic, auth, CPU, and memory stayed normal. The rest of the service remained healthy during the incident. While the endpoint was down, 5 orders failed resulting in ~0.25BTC in lost revenue. Additionally, the failed orders were still saved in the database as orders that never got made, so now we have some clutter in there.

## Timeline

| Time (UTC) | Event |
| ---------- | ----- |
| 17:02:12 | First pizza factory failure ("chaos monkey"). `POST /api/order` begins returning 500 "Failed to fulfill order at factory". |
| 17:03:04 – 17:04:48 | Each subsequent diner order fails (~every 50 s). Pizza sales drop to 0. |
| ~17:03:30 | "Pizza failures high" alert enters Pending. |
| 17:04 | Incident noticed on the Grafana dashboard. Factory Logs and Error Logs reviewed; `reportUrl` found in the factory error response. |
| 17:05 | Followed the `reportUrl` link. Factory failures stop. |
| ~17:05 | "Pizza failures high" alert fires; email notification sent. |
| ~17:06 | First successful pizza order after resolution. |
| ~17:08:30 | "Pizza failures high" alert resolves. |
| 17:09:34 | Unrelated, expected failure: the traffic script's deliberate oversized order ("The oven is full"). Not part of the incident. |

## Root cause

Immediate trigger: the factory returned errors for pizza-creation requests because it was taken over by chaos monkeys.
Underlying conditions: Ordering depends on the factory synchronously, with no retry and no fallback, so a factory error means a failed customer order right away. The order is saved before the factory confirms it.
We ruled out our own service because CPU, memory and HTTP traffic stayed flat, and only factory calls failed.

## Resolution

I followed the reportUrl from the factory's error response. It appeared in Factory Logs (responseBody_reportUrl) and in the 500 response as followLinkToEndChaos. It was the correct move because the fault was on the vendor's side and they provided the reporting channel. No code change or redeploy was needed. We know it worked becuase pizza sales returned to normal and the monkeys stopped showing up.

## Prevention

We will add resiliance to a factory fail by adding a retry and a backoff to factory calls. Then if the factory is still down, we will queue orders instead of failing them so we don't lose them and record them incorrectly in the database. We will also give orders a status (pending, fulfilled, failed) so that failed orders don't look like real ones. We will also add a note to the runbook to check the factory logs for "reportUrl" in event of a failure.

## Action items

| Action item | Owner | Due | Status |
| ----------- | ----- | --- | ------ |
| Tighten the "Pizza failures high" alert for faster detection: shorten the window to `[2m]` and the pending period to 1m (or alert on failure ratio instead of raw count). | Sam Grigg | 2026-12-03 | Open |
| Set "Alert state if no data" to Normal on sparse or log-based rules (Error Logs, Pizza creation slow) to prevent false `DatasourceNoData` alerts. | Sam Grigg | 2026-12-02 | Done |
| Write a runbook entry: on factory errors, check Factory Logs for the `reportUrl` and follow the vendor's reporting process. | Sam Grigg | 2026-12-04 | Open |
| Add retry with exponential backoff to pizza factory calls so short-lived vendor failures don't immediately fail customer orders. | Sam Grigg | 2026-12-09 | Open |
| Add an order status (pending → fulfilled / failed) so orders rejected by the factory aren't stored as completed orders. | Sam Grigg | 2026-12-09 | Open |

![Grafana Screenshot](<Screenshot 2026-12-02 145218.png>)
