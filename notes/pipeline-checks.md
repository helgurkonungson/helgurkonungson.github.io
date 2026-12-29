---
layout: page
title: "A green pipeline proves nothing: checks for volume, keys and totals"
permalink: /notes/pipeline-checks/
description: "SQL checks and a small data contract that catch missing days, half-empty days, duplicates and errors that cancel each other out."
---

*Oleg Tsarkov · December 2026*

A company sent a partner a monthly activity report. One month it had 30 days out of 31. After another failure all the days were there, but totals were 3-4% off the control table: part of the events inside the days had gone missing. The scheduler was green both times.

So a job status tells you the job finished. Below is what I would rather look at.

## Missing days and half-empty days

```sql
WITH days AS (
  SELECT CAST(d AS DATE) AS d
  FROM generate_series(DATE '2026-03-01', DATE '2026-03-31', INTERVAL '1 day') AS t(d)
), volume AS (
  SELECT event_date, COUNT(*) AS events
  FROM events
  GROUP BY event_date
), typical AS (
  SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY events) AS median_events
  FROM volume
)
SELECT days.d,
       COALESCE(v.events, 0) AS events,
       COALESCE(v.events, 0) / t.median_events AS vs_median
FROM days
CROSS JOIN typical t
LEFT JOIN volume v ON v.event_date = days.d
WHERE COALESCE(v.events, 0) < 0.8 * t.median_events
ORDER BY days.d;
```

The calendar on the left side of the join matters. Group the events table alone and a missing day is simply absent from the result, which is how it goes unnoticed. The 0.8 is a starting point; with strong weekly cycles compare with the same weekday. A 3-4% loss will slip under any such threshold, so reconcile with a control total from the source as well.

## Can a retry create duplicates

```sql
SELECT event_id, COUNT(*) AS copies
FROM events
GROUP BY event_id
HAVING COUNT(*) > 1;
```

Run the load twice on a test period and then run this. If rows come back, the first network timeout will do the same in production.

## Errors that cancel out

In one reconciliation with the books, adjustments added up to 15 times the final difference. Pluses and minuses had almost perfectly cancelled, and the total looked excellent.

```sql
SELECT SUM(bi_amount - ledger_amount)      AS net_difference,
       SUM(ABS(bi_amount - ledger_amount)) AS gross_difference
FROM reconciliation_lines;
```

A small net with a large gross means nobody should be relaxed yet.

## The contract

```yaml
dataset: events
grain: one row per event sent by the client
key: event_id
event_time: UTC
fresh_by: "07:00 UTC next day"
required: [event_id, player_id, event_name, event_time]
on_failure:
  missing key or currency: stop publication
  new unknown category: publish, send to review
owner: who to call when the source changes
used_by: [partner report, daily revenue mart]
```

`on_failure` is the section people skip. Without it every check is either ignored or stops everything. The owner of the data decides which is which; an engineer cannot know that a missing currency is a disaster and a new product category is not.

## When a number jumps anyway

Ask what changed on that date in the data: calculations, reference tables, manual documents, attribution rules, export settings. One "surge of organic users" I remember turned out to be a mistake in a budget document that double-counted accounts. If the jump is equally spread over all channels, suspect the counting. The other cases and a seven-question checklist are in [Data anomaly or data error?](https://playanalytic.ru/en/articles/data-errors-in-reports/), and recovery procedures are in [the article on ETL/ELT reliability](https://playanalytic.ru/en/articles/reliable-etl-elt-pipelines/).

---

[All notes](/notes/)
