---
layout: page
title: "Discounts on products with a ceiling"
permalink: /notes/discount-ceiling/
description: "How much sales must grow for a discount to pay off, why saturated customers break the maths, and a small Python model to test a sale before launch."
---

*Oleg Tsarkov · December 2026*

A discount of `d` keeps revenue flat only if units grow by `1 / (1 - d) - 1`. For 20% that is +25%, for 50% it is +100%. Everybody knows this formula. What gets forgotten is that some customers cannot buy 25% more, whatever the price.

A booster that runs for a day is useful once a day. A subscription covers a month once. I call it a ceiling, and it is the first thing I look for when someone suggests a sale.

## The model

Split revenue by how close buyers are to the ceiling, give each segment an assumed demand uplift, multiply.

```python
def breakeven_uplift(d):
    return 1 / (1 - d) - 1

def revenue_change(segments, discount):
    """segments: list of (share_of_revenue, demand_uplift)"""
    return sum(s * (1 + u) for s, u in segments) * (1 - discount) - 1

#             fully covered  70%+ covered  30-70%        under 30%
saturated  = [(0.80, 0.00), (0.10, 0.10), (0.06, 0.50), (0.04, 0.80)]
middle     = [(0.55, 0.00), (0.20, 0.10), (0.15, 0.50), (0.10, 0.80)]
collection = [(0.30, 0.00), (0.20, 0.10), (0.25, 0.50), (0.25, 0.80)]
```

The uplifts are the assumptions we used for frequent players in an online shooter. The revenue shares here are illustrative, not the client's.

| Revenue mix, 20% discount | Change in revenue |
|---|---|
| Saturated: 80% from fully covered buyers | -14.2% |
| Middle: 55% | -6.0% |
| Collection items: 30% | +7.6% |

Same discount, same demand assumptions, opposite signs. The only thing that changed is how much of the money comes from people who already have all they need.

In the real calculation, over seven months of data and with more segments, a blanket 20% sale took about 3% off revenue from time-limited items, while weapons, which people collect, came out at about +6%. The sale was not launched. Details are in [the article on the 20% discount](https://playanalytic.ru/en/articles/discount-in-online-game/).

## How to measure the ceiling

For each buyer and product slot, take the share of active days covered by a paid item:

```sql
SELECT player_id, slot,
       COUNT(DISTINCT CASE WHEN has_paid_item THEN play_date END) * 1.0
         / COUNT(DISTINCT play_date) AS coverage
FROM player_slot_days
GROUP BY player_id, slot;
```

Outside games the same ratio works for plan limits, memberships and consumables with a known usage rate.

## The part the model does not see

It has no time in it, and discounts borrow from the future. In one game the losses in the days after a currency sale ate about half of the extra profit from the sale week. In another, a "buy one, get one" offer repeated three times in six months became the normal price: players waited for the next one, and over the year spending returned to where it had started. So after launch:

- compare a window that includes at least as many days after the promotion as the promotion lasted;
- look at the biggest buyers separately, they stock up the most;
- write the failure criterion down before the start.

Six more cases with outcomes are in [the article on discounts and bonuses](https://playanalytic.ru/en/articles/discounts-and-bonuses-in-games/).

## Limits

Uplifts are guesses until tested. I deliberately set them high: if a sale loses money even with generous assumptions, the decision is clear. If it wins only with generous assumptions, you have learned that you need a test, and nothing else.

---

[All notes](/notes/)
