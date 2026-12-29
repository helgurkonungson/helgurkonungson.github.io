---
layout: page
title: "Write the stop rule before the pilot"
permalink: /notes/pilot-stop-rule/
description: "A one-page charter for a data pilot with thresholds agreed in advance, and a small Python check of whether the pilot is long enough to answer at all."
---

*Oleg Tsarkov · December 2026*

Few pilots fail. They get extended, "refined" and presented as promising. The reason is usually simple: on day one nobody wrote down what failure would look like, and by week eight nobody wants to.

## The charter

```yaml
question: Should planners get a demand forecast before they place the order?
decision_owner: head of supply     # a person with the right to say no
user: 6 planners, one product group
baseline: stockouts and excess stock for the last 12 weeks, measured before the start
hypothesis: fewer stockouts without more excess stock
method: half of the products with the forecast, half without
thresholds:                        # invented numbers, agree your own
  scale: stockouts fall by 20% or more
  stop: stockouts fall by less than 5%
  between: one more round, with a written reason
guardrail: excess stock grows by no more than 3%
decision_date: 2027-03-15
```

If `decision_owner` is empty, do not start. The rest can be repaired along the way, this cannot.

`between` is where pilots go to live forever, so allow it once.

## Can the pilot answer at all?

Do this before the kick-off. A rough check for a share, such as "orders with an error":

```python
from math import ceil

def per_group(p_old, p_new):
    """Cases per group, 80% power, 5% two-sided."""
    z = 1.96 + 0.84
    var = p_old * (1 - p_old) + p_new * (1 - p_new)
    return ceil(z ** 2 * var / (p_old - p_new) ** 2)

print(per_group(0.10, 0.08))   # 10% of orders with an error down to 8%
print(per_group(0.10, 0.05))   # down to 5%
```

```
3207
432
```

If the team handles 400 orders a month, the first question takes more than a year. Better to hear it now than in the final presentation. You can then pick a bigger effect to look for, a more frequent event, or admit that the pilot will show whether people use the thing and nothing about money.

## On the decision date

Three lines are enough: what was measured, which threshold it hit, what we do. A stop needs one more: what would have to change for the question to come back. Otherwise the same idea returns in a year with a new name.

"Inconclusive" is not a stop, by the way, and not a success either. It means the design was too weak for the question.

## Limits

The formula assumes independent cases and equal groups. Orders from the same customer are not independent, so real numbers will be larger. More on baselines and guardrails is in [the article on Proof of Value](https://playanalytic.ru/en/articles/proof-of-value-analytics/).

---

[All notes](/notes/)
