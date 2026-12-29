---
layout: page
title: "A mandate for a data leader, on one page"
permalink: /notes/data-leader-mandate/
description: "A template of decision rights for a head of data or an interim CDO, a decision log, and a quick test of whether the role has any real authority."
---

*Oleg Tsarkov · December 2026*

A job title does not settle who has the last word on the revenue formula. A page like this does. It works for a permanent head of data as well as a temporary one, and it takes one uncomfortable meeting to fill in.

## Decision rights

```yaml
sponsor: CEO                 # settles conflicts between functions
decides_alone:
  - order of work in the data backlog
  - modelling standards and release rules for reports
  - spending within the approved budget
decides_with_others:
  - definition of revenue: finance has the last word
  - product metrics: product has the last word
  - access to personal data: security has the last word
only_advises:
  - accounting policy
  - choice of the ERP
out_of_scope:
  - daily IT support
escalation: sponsor answers within 3 working days
review: every quarter, and on the last day of the contract
```

The middle block is the useful one. "Together" with no last word means nobody.

## A test with three situations

Read these aloud to the sponsor and ask who decides. Do not help.

1. Finance and marketing show different revenue on the same slide.
2. Sales wants a report by Friday, and it would push back work on failing data loads.
3. A department buys its own BI tool with its own money.

If the answer to all three is "well, you would talk to them", the role is an adviser. That can be fine. It should then be paid, planned and judged as an adviser.

## A decision log

```
date        2026-12-10
decision    revenue in all reports is net of refunds
decided by  CFO
instead of  gross revenue with refunds in a separate line
because     the budget is approved in net figures
revisit if  refunds go above 5% of sales
```

Six lines. A successor gets more from forty such records than from a strategy deck, because they show what was rejected and why. Start on the first day, not in the handover month.

## Limits

The page does not create authority, it only shows whether there is any. In a small company the same person may appear on both sides of the table, and then a page like this is too much. When a temporary leader makes sense in the first place is a separate question, covered in [the guide to interim CDOs](https://playanalytic.ru/en/articles/interim-cdo-guide/).

---

[All notes](/notes/)
