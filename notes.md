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
- [Guild members pay more. The guild may have nothing to do with it](/notes/guild-self-selection/) (simulation in Python)

**Queries and definitions**

- [Four queries for a payment funnel](/notes/payment-funnel-queries/) (SQL)
- [D7 retention without immature cohorts](/notes/retention-definition/) (SQL)
- [Sources and sinks: three queries for a game economy](/notes/sources-and-sinks/) (SQL)

**Data you can rely on**

- [A green pipeline proves nothing: checks for volume, keys and totals](/notes/pipeline-checks/) (SQL and a contract template)
- [Grain: the join that doubled revenue](/notes/grain-fan-out/) (SQL)
- [A revenue bridge between BI and the ledger](/notes/revenue-bridge/) (template)

**Deciding where to invest**

- [An evidence sheet instead of a maturity score](/notes/evidence-sheet/) (template)
- [API or your own GPU: break-even and a test set](/notes/llm-api-or-local/) (Python)
- [Hours saved by AI, after someone checks the answers](/notes/ai-savings-net-of-review/) (Python)
- [Write the stop rule before the pilot](/notes/pilot-stop-rule/) (template and Python)

**Working together**

- [A request form that saves analysts from guessing](/notes/analytics-request-form/) (template and SQL)
- [A mandate for a data leader, on one page](/notes/data-leader-mandate/) (template)

There is also the [methodology of the analytics ROI calculator](/), with sources and weak points.

*Oleg Tsarkov, founder of [PlayAnalytic](https://playanalytic.ru/en/). Found a mistake? [t.me/OlegTsarkovv](https://t.me/OlegTsarkovv).*
