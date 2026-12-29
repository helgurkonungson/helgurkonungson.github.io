---
layout: page
title: "Feature value: ask for the break-even point first"
permalink: /notes/feature-break-even/
description: "Instead of forecasting how much a feature will bring, calculate what must be true for it to pay off. A small Python example and a one-page charter."
---

*Oleg Tsarkov · December 2026*

"We need a value estimate or the task won't make the sprint." A week later there is a number, the task is taken, and nobody ever compares the number with reality. I have been on both sides of this.

The cost of a feature is usually known much better than its effect. So turn the question around: what share of people must change their behaviour for this to pay off? Then ask whether anyone in the room believes that share.

## Example: subscription auto-renewal

The idea looks like a certain win. But people who already renew on the day of expiry bring nothing new: a charge replaces a click. Only two groups count, those who renew after a gap and those who do not renew at all.

```python
def monthly_uplift(renew_after_gap, avg_gap_days, day_price,
                   lapsed, avg_payment, adoption, keep_rate):
    closes_gap = renew_after_gap * adoption * avg_gap_days * day_price
    saved      = lapsed * adoption * keep_rate * avg_payment
    return closes_gap + saved

def breakeven_adoption(cost, months, **k):
    full = monthly_uplift(adoption=1.0, **k)
    return cost / (full * months)

case = dict(renew_after_gap=3000, avg_gap_days=6, day_price=0.3,
            lapsed=5000, avg_payment=9, keep_rate=0.5)
print(breakeven_adoption(cost=40_000, months=12, **case))   # 0.12
```

All inputs here are invented. The output says: the feature pays back in a year if about 12% of these two groups switch auto-renewal on and half of the "saved" ones survive failed charges and cancellations. That is a claim a product manager can argue with. "Plus 330 thousand a year" is not.

## When the range is absurdly wide

In one estimate of personalisation the optimistic and pessimistic ends were about 25 times apart. In another, for web push, the sign itself depended on which past cohort future users would resemble. The average of such a range is meaningless. The useful output is the list of assumptions, and the cheapest test that kills the worst of them.

Before modelling, look for something similar that already runs. We once had to value a guaranteed prize in a wheel of fortune, and in another game the mechanic already existed: 5-8% of participants made 100+ spins with it, 2-3% without. Events also differed in prizes, so it is not a clean effect, but it beats a guess.

## A charter that prevents moving the goalposts

| Field | Fill in before anyone sees a result |
|---|---|
| Decision | What will we do differently if it works? |
| Owner | One person who can say "stop" |
| Would do it anyway | Which users are excluded from the uplift |
| Baseline | Today's number and how it was measured |
| Break-even | The share or effect at which it pays off |
| Guardrails | What must not get worse |
| Evidence | Events needed, how long logs are kept, who compares and when |

The last row is there for a reason. A team once planned a one-year cohort analysis and discovered that the logs were kept for 30 days.

## Limits

Break-even says what must be true, not what will be true. It also ignores maintenance unless you add it to the cost, and you should. Longer examples are in the articles on [feature value](https://playanalytic.ru/en/articles/feature-value-before-development/) and [Proof of Value](https://playanalytic.ru/en/articles/proof-of-value-analytics/).

---

[All notes](/notes/)
