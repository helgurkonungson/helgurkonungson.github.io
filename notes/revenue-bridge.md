---
layout: page
title: "A revenue bridge between BI and the ledger"
permalink: /notes/revenue-bridge/
description: "How to explain why sales, BI and accounting show different revenue: a bridge with a worked example, variance categories and a metric card."
---

*Oleg Tsarkov · December 2026*

Sales, BI and accounting bring three revenue figures to one meeting. The usual reaction is to find out who is wrong. Usually nobody is: they count different events on different dates. The task is to write down the path from one number to another, and to see what is left unexplained.

## The bridge

An invented month, in thousands:

| Step | Amount | Category | Who confirms |
|---|---|---|---|
| Successful payments in BI | 1,000 | | product |
| Payments on the 1st that belong to the previous day by local time | -12 | timing | data team |
| Refunds processed in the month | -35 | method | finance |
| Tax included in payments | -159 | method | finance |
| Prepaid for next month | -40 | timing | finance |
| Orders missing in BI (no store specified) | +9 | missing records | data team |
| **Explained total** | **763** | | |
| **Ledger** | **766** | | |
| **Unexplained** | **3** | open | owner and date |

The last row is the most useful one. An unexplained 3 with an owner is healthy. A bridge that closes to zero because someone typed "other adjustments" is the thing to be afraid of.

## Rules that keep it honest

- **Compare lines, not totals.** By day, legal entity, channel, transaction type. Opposite errors cancel out beautifully in a total.
- **Every difference gets a category:** timing, method, missing records, duplicates, manual adjustment, transformation defect. The first two are agreements, the rest are bugs.
- **Do not fix the BI total by hand.** Fix the record or the rule. A silent overwrite will be back next month.
- **Label the state.** "Preliminary, refreshed at 07:00" and "closed" prevent half of the arguments.

In one retail company with an online store the discrepancy came from orders marked with the wrong channel, sales without a store and documents edited in closed periods. After a cleanup the online share in most segments turned out to be 20-30%, higher than the reports had shown. Decisions about the channel had been made on the understated number.

## The card behind each number

```yaml
metric: net revenue
used_for: weekly plan vs actual, commercial director
formula: successful payments - refunds - tax
row_is: one payment event
date_is: payment date, company time zone
excluded: internal test accounts, prepaid periods not yet started
source: mart_payments
meaning_approved_by: finance          # not the analyst
changes: reason, approval, effective date, what happens to history
```

Start with the five or so metrics that people actually argue about on Mondays. If a department needs a different revenue, give it a different name. One name with two formulas is what starts the argument.

## Limits

The categories above cover the cases I have met in retail and online services. Recognition rules depend on your accounting policy, so the bridge has to be approved by the finance team, not by a data person with a template. More detail: [one set of numbers for management reporting](https://playanalytic.ru/en/articles/unified-management-reporting/) and [reporting reconciled with accounting](https://playanalytic.ru/en/services/unified-reporting/).

---

[All notes](/notes/)
