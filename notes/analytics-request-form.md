---
layout: page
title: "A request form that saves analysts from guessing"
permalink: /notes/analytics-request-form/
description: "Five fields for a request to an analyst, a definition of done by type of work, and a SQL query that shows where requests really wait."
---

*Oleg Tsarkov · December 2026*

"Can you pull sales by region?" An hour later: "No, without returns." The next day: "And why does it not match finance?"

The analyst did three jobs and the requester got one. It is worse with an external team, because they cannot hear the conversation behind the request.

## Five fields

```yaml
decision: whether to close the Friday delivery slot
who_decides: head of logistics
needed_by: 2027-01-20, the budget meeting
good_enough: a rough split by region, plus or minus 5% is fine
already_known: finance has a figure for November, it looks too high
```

There is no field for "which columns do you want". That is the analyst's job once the decision is clear, and quite often the answer turns out to be a sentence instead of a table.

`good_enough` saves the most time. People rarely need the precision that analysts assume.

No decision in the first field? The request may still be fine, somebody is curious. Put it at the bottom of the list and be honest about it.

## What "done" means

| Type of work | Done when |
|---|---|
| A question | A written answer, its limits, and what to do next |
| A report | The formula is written down, the report has an owner, one month matches the source |
| A broken number | The cause is found and a check will catch it next time |
| A new data source | Loads run, failures raise an alert, somebody else can restart them |

## Where requests wait

If you keep the history of statuses, one query settles the argument about slow analysts.

```sql
WITH steps AS (
  SELECT request_id, status, changed_at,
         LEAD(changed_at) OVER (PARTITION BY request_id
                                ORDER BY changed_at) AS next_at
  FROM request_status_history
)
SELECT status,
       COUNT(*) AS times,
       AVG(EXTRACT(EPOCH FROM (next_at - changed_at)) / 86400) AS avg_days
FROM steps
WHERE next_at IS NOT NULL
GROUP BY status
ORDER BY avg_days DESC;
```

Look at "waiting for an answer from the requester" and "waiting for access" before you hire anyone. If they are at the top, one more analyst will wait together with the others.

## Limits

The form is for work that takes more than an hour. For a quick question it is an insult. The query ignores requests that are still stuck in their current status, so check those separately, they are often the worst ones. How the same rules look in a contract with an external team is described in [the article on analytics subscriptions](https://playanalytic.ru/en/articles/analytics-subscription-model/).

---

[All notes](/notes/)
