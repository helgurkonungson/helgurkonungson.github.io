---
layout: page
title: "D7 retention without immature cohorts"
permalink: /notes/retention-definition/
description: "Three questions that change a retention number, a SQL query that hides cohorts that are too young, and a weekly table for F2P games."
---

*Oleg Tsarkov · December 2026*

"D7 is down" is not always a drop in retention. Sometimes the last few cohorts simply have not lived for seven days yet, and the chart draws them anyway.

## Three questions before the query

1. **What counts as a return?** App opened, session started, match finished. In a game with long loading times these are three different numbers.
2. **Which day is day 7?** Calendar days, 24-hour periods from install, or the player's local days. An install at 23:50 gets a "day 1" ten minutes later if you use calendar days.
3. **Day 7 exactly, or any time within 7 days?** Both are called D7 in the wild.

Write the answers next to the metric. When you change one, mark the break on the chart instead of joining two definitions into one line.

## The query

Calendar days, exact day 7, return means a finished match. Cohorts that are too young return `NULL`, not a small number.

```sql
WITH cohort AS (
  SELECT player_id, source, CAST(installed_at AS DATE) AS d0
  FROM installs
), returned AS (
  SELECT DISTINCT player_id, CAST(finished_at AS DATE) AS d
  FROM matches
)
SELECT c.d0, c.source,
       COUNT(*) AS players,
       CASE WHEN c.d0 + 7 < CURRENT_DATE
            THEN COUNT(r.player_id) * 1.0 / COUNT(*) END AS d7
FROM cohort c
LEFT JOIN returned r
  ON r.player_id = c.player_id AND r.d = c.d0 + 7
GROUP BY c.d0, c.source
ORDER BY c.d0, c.source;
```

Keep `players` in the output. A 40% retention in a cohort of 30 people is an anecdote.

## The same trap in money

ARPDAU can rise because fewer non-paying players show up. LTV "to date" and projected LTV are different things, and the second one is a forecast with a horizon that should be written down. For revenue, decide on gross or net, refunds and currency before comparing two sources.

| Weekly question | Measure | Typical false alarm |
|---|---|---|
| Do new players reach the first good moment? | Core onboarding completion | The tutorial's final event moved in a release |
| Do they come back? | D1, D7, D30 by cohort | Immature cohorts, a new traffic source |
| Is the economy healthy? | Inflow, sinks, median and top balances | The average grows because accounts get older |
| Do groups help? | Repeat group actions | Engaged players join guilds more often anyway |
| Who pays? | Payer conversion, ARPPU | A few large payers in one week |

The guild row deserves a warning. In one MMORPG project guild members spent more and paid more often. It does not follow that guilds make people pay, so we proposed an experiment rather than a guild campaign. And if you test social features, randomise groups or servers, not individuals, since friends will leak across.

## Limits

This is a starting set for F2P games, not a standard. A game played once a week needs a weekly return window. Longer reading: [F2P metrics](https://playanalytic.ru/en/articles/game-analytics-metrics/) and [game economy and community](https://playanalytic.ru/en/articles/online-game-economy-community/).

---

[All notes](/notes/)
