---
layout: page
title: "An evidence sheet instead of a maturity score"
permalink: /notes/evidence-sheet/
description: "How to assess analytics or AI readiness without inventing a score: statement, evidence, confidence, next action. A template and ten questions."
---

*Oleg Tsarkov · December 2026*

"Metric maturity: 2.5 out of 5." Try to do something useful with that sentence. Compare it with this one: "The active customer formula is documented in BI, but web and mobile use different events and nobody approves changes." The second tells you what to do on Monday and whom to call.

## The sheet

```yaml
- area: metrics
  statement: Web and mobile count active customers by different events
  evidence: [BI model, web tracking plan, two interviews]
  confidence: high              # high = seen in artefacts, low = only told
  decision_affected: monthly marketing budget
  if_nothing_changes: channels are compared on different bases
  next_step: agree one event, name an owner
  owner: head of marketing
- area: source systems
  statement: Nobody could show when CRM data was last restored from backup
  evidence: [one interview]
  confidence: low
  decision_affected: unknown
  next_step: ask IT for the last restore log
  owner: head of IT
```

Two rules make it work. Missing documentation proves a documentation gap, not wrong data, so write it that way. And do not average the areas: a good BI score hides a hole in access rights very well.

The areas I go through: business alignment, metrics, sources, architecture, data quality, reporting and access, methods, people and delivery, governance. For each, take one important number and walk it from the report back to the source. One ordinary month and one month when something went wrong.

## The same for one AI process

A company is not "ready for AI" as a whole. A process may be. Ten questions, answered by the process owner, an analyst and someone from security in one room:

1. Can you describe the process step by step?
2. Who says what a good result is?
3. What does an error cost?
4. Can the data be reached without someone's personal spreadsheet?
5. Do the numbers match across systems?
6. Do you know where the gaps and duplicates are?
7. Which fields may be sent to a model?
8. Who owns each source?
9. What does the process cost now, in hours or money?
10. Which result means "continue", and which means "stop"?

Eight or more clear answers: try a pilot. Five to seven: sort out data and rules first. Fewer: the process needs work, with or without AI. The cut-offs are our working convention, not a standard. Weak spots are almost always in 5 to 8.

## Who carries it out

A sheet with no owner becomes a PDF. If the open items cross finance, product and IT and nobody has the authority to order them, you have found the actual problem, and it is not technical. Some companies solve it with a permanent data leader, some with a [temporary one](https://playanalytic.ru/en/articles/interim-cdo-guide/), some by simply giving the head of analytics the right to say no.

## Limits

The sheet depends on access. If you only read documents and never see how people prepare the weekly report, you are assessing the documents. More on both topics: [the analytics maturity audit](https://playanalytic.ru/en/articles/analytics-maturity-audit/) and [the AI readiness checklist](https://playanalytic.ru/en/articles/ai-readiness-checklist/).

---

[All notes](/notes/)
