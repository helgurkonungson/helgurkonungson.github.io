---
layout: page
title: "Notes"
permalink: /notes/
description: "Working notes on measurement: control groups, experiments, discounts, payment funnels, data checks, metric definitions. With code, templates and limits."
---

Working notes I keep reusing in analytics projects. Each one is a piece of method with code or a template you can copy, plus a section on where it breaks. The stories behind them are in longer articles, linked from each note.

**Measuring effects**

- [A filter in one group: how a 0% effect becomes +62%](/notes/one-sided-filter/) (simulation in Python)
- [An experiment registry that closes its own tests](/notes/experiment-registry/) (YAML and SQL)
- [Discounts on products with a ceiling](/notes/discount-ceiling/) (break-even formula and a small model)
- [Feature value: ask for the break-even point first](/notes/feature-break-even/) (Python)

**Queries and definitions**

- [Four queries for a payment funnel](/notes/payment-funnel-queries/) (SQL)
- [D7 retention without immature cohorts](/notes/retention-definition/) (SQL)

**Data you can rely on**

- [A green pipeline proves nothing: checks for volume, keys and totals](/notes/pipeline-checks/) (SQL and a contract template)
- [Grain: the join that doubled revenue](/notes/grain-fan-out/) (SQL)
- [A revenue bridge between BI and the ledger](/notes/revenue-bridge/) (template)

**Deciding where to invest**

- [An evidence sheet instead of a maturity score](/notes/evidence-sheet/) (template)
- [API or your own GPU: break-even and a test set](/notes/llm-api-or-local/) (Python)

There is also the [methodology of the analytics ROI calculator](/), with sources and weak points.

*Oleg Tsarkov, founder of [PlayAnalytic](https://playanalytic.ru/en/). Found a mistake? [t.me/OlegTsarkovv](https://t.me/OlegTsarkovv).*
