---
layout: page
title: "Sources and sinks: three queries for a game economy"
permalink: /notes/sources-and-sinks/
description: "SQL to see where an in-game currency comes from, who holds it and who cannot afford the next step. Why an average balance is the wrong number to watch."
---

*Oleg Tsarkov · December 2026*

"The average balance is growing, we have inflation." Maybe. Or the player base got older, and older accounts always hold more. Before anyone adds an expensive hat to drain the currency, three queries help.

They assume one ledger table, `currency_ledger(account_id, ts, currency, reason, amount)`, where grants are positive and spending is negative. If your game stores only current balances, start by fixing that. You cannot rebuild the flows later.

## 1. Where it comes from and where it goes

```sql
SELECT reason,
       SUM(CASE WHEN amount > 0 THEN amount ELSE 0 END)  AS gained,
       SUM(CASE WHEN amount < 0 THEN -amount ELSE 0 END) AS spent,
       COUNT(DISTINCT account_id)                        AS players
FROM currency_ledger
WHERE currency = 'gold'
  AND ts >= DATE '2026-11-01' AND ts < DATE '2026-12-01'
GROUP BY reason
ORDER BY gained + spent DESC;
```

Keep each currency separate, even if players can convert one into another. And look at `players` next to the sums. A source that feeds two hundred accounts is a different problem from one that feeds everybody.

## 2. Who holds it

```sql
WITH balance AS (
  SELECT account_id, SUM(amount) AS gold
  FROM currency_ledger
  WHERE currency = 'gold'
  GROUP BY account_id
)
SELECT CASE WHEN a.level < 10 THEN '01-09'
            WHEN a.level < 30 THEN '10-29'
            ELSE '30+' END AS level_band,
       COUNT(*) AS players,
       AVG(b.gold) AS avg_gold,
       PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY b.gold) AS median_gold,
       PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY b.gold) AS p90_gold
FROM balance b
JOIN accounts a ON a.account_id = b.account_id
GROUP BY 1
ORDER BY 1;
```

If the average is far above the median, a few rich accounts are writing your report for you. The bands here are placeholders. Use the points where your game changes, not round numbers.

## 3. Who cannot take the next step

```sql
WITH balance AS (
  SELECT account_id, SUM(amount) AS gold
  FROM currency_ledger
  WHERE currency = 'gold'
  GROUP BY account_id
)
SELECT a.level,
       COUNT(*) AS players,
       AVG(CASE WHEN COALESCE(b.gold, 0) < c.upgrade_cost
                THEN 1.0 ELSE 0.0 END) AS cannot_afford
FROM accounts a
JOIN upgrade_costs c ON c.level = a.level
LEFT JOIN balance b ON b.account_id = a.account_id
WHERE a.last_seen >= DATE '2026-11-24'
GROUP BY a.level
ORDER BY a.level;
```

This is the one I would put on a dashboard. A rich economy and a poor level 12 can exist at the same time, and the average will never tell you.

The `LEFT JOIN` matters: a player who never touched the currency has no row in the ledger and would quietly drop out of the count.

## Reading the result

A high `cannot_afford` is a place to look, not a cause. People may be saving on purpose, or the upgrade may simply not be worth it. Check what they do right after failing: grind, buy, or leave.

And a new sink is not free. If it gives the player nothing, it feels like a tax.

## Limits

The queries show a snapshot. Run them by registration cohort if you want to say anything about a trend, otherwise the ageing of the base will look like a trend on its own. Syntax is PostgreSQL. The wider picture, with progression and guilds, is in [the article on game economy and community](https://playanalytic.ru/en/articles/online-game-economy-community/).

---

[All notes](/notes/)
