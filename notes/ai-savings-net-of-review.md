---
layout: page
title: "Hours saved by AI, after someone checks the answers"
permalink: /notes/ai-savings-net-of-review/
description: "A small Python model of what an AI pilot saves once review time, corrections and missed errors are counted. When the honest answer is zero or less."
---

*Oleg Tsarkov · December 2026*

The usual slide says: 1,000 requests a month, 6 minutes each, the model does it in seconds, so we save 100 hours. The slide forgets the person who reads every answer, and the evening spent undoing the wrong one that slipped through.

## The model

```python
def net_hours(cases, manual_min, review_min, error_rate, fix_min,
              caught, miss_cost_min, upkeep_hours):
    """Hours saved per month. Negative means the pilot costs time."""
    before = cases * manual_min
    review = cases * review_min
    wrong = cases * error_rate
    fixes = wrong * caught * fix_min
    missed = wrong * (1 - caught) * miss_cost_min
    return (before - review - fixes - missed) / 60 - upkeep_hours

# invented inputs: replace all of them
base = dict(cases=1000, manual_min=6, review_min=1.5, error_rate=0.10,
            fix_min=6, caught=0.9, miss_cost_min=60, upkeep_hours=10)

print(round(net_hours(**base), 1))
print(round(net_hours(**{**base, "review_min": 4}), 1))
print(round(net_hours(**{**base, "caught": 0.5}), 1))
```

```
46.0
4.3
10.0
```

With these made-up inputs, 100 hours on the slide turn into fewer than half. If a check takes 4 minutes instead of 1.5, about 4 hours are left. If tired people miss half of the errors, 10. A little worse on either, and the pilot costs time.

## Which input to measure first

`review_min`. Do it with a stopwatch before building anything. Give an employee ready answers, some of them wrong, and see how long an honest check takes. If you have to open the same three systems to check an answer as to write it, there is little to save.

`caught` comes from the same exercise. Mix in known errors and count how many are found. It usually drops when almost everything is right, because people stop reading.

## What this changes in the design

- Show the source next to the answer. That lowers `review_min`.
- Let the model refuse. An empty answer is cheaper than a confident wrong one.
- Send simple and difficult cases down different paths. The average hides the fact that the easy half may work already.

## Limits

Hours are not money until something else gets done in them or somebody is not hired. The model also leaves out what is hard to count: faster replies, calmer evenings, and trust lost after one bad letter to a customer. API costs are not included, see [the break-even note](/notes/llm-api-or-local/). Stages and typical costs of a pilot are in [the article on AI implementation](https://playanalytic.ru/en/articles/ai-implementation-in-business/).

---

[All notes](/notes/)
