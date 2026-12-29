---
layout: page
title: "An experiment registry that closes its own tests"
permalink: /notes/experiment-registry/
description: "A YAML card for every A/B test and three SQL checks: overdue tests, uneven splits and revenue that depends on a few big payers."
---

*Oleg Tsarkov · December 2026*

At the end of 2024 an analyst was asked to sum up a test of a registration form. The test had been switched on in summer 2021. Nobody had switched it off, the ticket was still in the queue, and the analyst was not sure how many variants there were.

Nothing in statistics prevents this. A list does. Here is the minimum that would have caught it, along with two other failures from [nine stories about broken A/B tests](https://playanalytic.ru/en/articles/ab-test-mistakes/).

## The card

One file per test, in the same repository as the code. No card, no launch.

```yaml
id: reg-form-2026-02
question: Does showing all fields at once raise completed registrations?
owner: name of one person, not a team
split: 50/50 by account_id        # by account, not by session
primary_metric: completed registrations / started registrations
guardrails: [day-7 retention, support tickets]
start: 2026-02-02
planned_end: 2026-02-23           # from the sample size, not from the sprint
stop_if: completion drops by more than 3 p.p. for 3 days
decision_if_null: keep the old form, do not rerun
overlaps_with: []                 # promotions, mailings, other tests
delivery_checked_by: name, date   # both groups get exactly what was intended
```

Two fields look optional and are not. `decision_if_null` stops the ritual of rerunning a test until it says yes. `delivery_checked_by` exists because of a price test where players who bought an item for 1 day received it for 7, and those who bought it for 7 received it for 1.

## Check 1. Tests past their end date

```sql
SELECT id, owner, planned_end,
       CURRENT_DATE - planned_end AS days_overdue
FROM experiments
WHERE stopped_at IS NULL
  AND planned_end < CURRENT_DATE
ORDER BY days_overdue DESC;
```

Send it to the owners every Monday. That is the whole automation.

## Check 2. The split is what you ordered

```sql
SELECT experiment_id, variant,
       COUNT(DISTINCT account_id) AS accounts,
       COUNT(DISTINCT account_id) * 1.0
         / SUM(COUNT(DISTINCT account_id)) OVER (PARTITION BY experiment_id) AS share
FROM experiment_assignment
GROUP BY experiment_id, variant;
```

For a planned 50/50 on tens of thousands of accounts, a 52/48 split is already a reason to stop and look for the cause. Something is dropping people from one side.

## Check 3. How much revenue comes from five accounts

```sql
WITH revenue AS (
  SELECT variant, account_id, SUM(amount) AS amount
  FROM experiment_payments
  GROUP BY variant, account_id
), ranked AS (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY variant ORDER BY amount DESC) AS rn
  FROM revenue
)
SELECT variant,
       SUM(CASE WHEN rn <= 5 THEN amount ELSE 0 END) / SUM(amount) AS top5_share
FROM ranked
GROUP BY variant;
```

In one discount test between one and four players brought 30% of revenue in every group. With a share like that, compare the share of payers and treat the revenue difference as a story about four people. A second control group helps too: if two identical groups differ by as much as the test does, you are looking at noise.

## Limits

A registry does not make a test well designed, it only makes neglect visible. The thresholds above are working habits, not theory: for a formal check of the split use a chi-square test, and for duration a proper sample size calculation before the start. More on design is on the [A/B testing](https://playanalytic.ru/en/services/ab-testing/) page.

---

[All notes](/notes/)
