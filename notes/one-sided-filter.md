---
layout: page
title: "A filter in one group: how a 0% effect becomes +62%"
permalink: /notes/one-sided-filter/
description: "A 30-line simulation of a CRM control group where the email service filters only the test group. The true effect is zero, the report shows +62%."
---

*Oleg Tsarkov · December 2026*

In a retail project the first report on CRM campaigns said +77% to purchase conversion. Recalculated by the original random split, it was +4.8%. The split was random and the formula was right. The email service had dropped 52% of the test group (no consent, dead contacts, unsubscribes) and only 18% of the control group, because nobody sends anything to a control group and so nobody cleans it properly.

The full story is in [the article on CRM control groups](https://playanalytic.ru/en/articles/crm-control-group/). This note answers a narrower question: can a filter alone really do that much? You can check it in a minute.

## The simulation

The numbers below are made up, except the two drop-out shares, which are close to the project. 40% of customers are active and buy with probability 20%; the rest buy with probability 2%. The service keeps most active customers in both groups, but cuts inactive ones hard in the test group only.

```python
import random
random.seed(42)

def simulate(n=200_000, true_uplift=0.0):
    rows = []
    for _ in range(n):
        active = random.random() < 0.4            # 40% of the base is active
        group = random.choice(["test", "control"])
        p_kept = {"test":    0.85 if active else 0.23,
                  "control": 0.90 if active else 0.77}[group]
        kept = random.random() < p_kept
        p_buy = 0.20 if active else 0.02
        if group == "test" and kept:
            p_buy *= 1 + true_uplift
        rows.append((group, kept, random.random() < p_buy))
    return rows

def rate(rows, group, only_kept):
    x = [b for g, k, b in rows if g == group and (k or not only_kept)]
    return sum(x) / len(x)

for true in (0.0, 0.05):
    r = simulate(true_uplift=true)
    naive = rate(r, "test", True) / rate(r, "control", False) - 1
    itt = rate(r, "test", False) / rate(r, "control", False) - 1
    print(f"true {true:+.0%}  kept-vs-all {naive:+.1%}  original split {itt:+.1%}")
```

Output:

| True effect | "Kept" test customers vs all control | Original split |
|---|---|---|
| 0% | **+62.3%** | +1.6% |
| +5% | **+68.8%** | +3.8% |

## What to notice

**The big number does not depend on the campaign.** With no effect at all the report shows +62%. It measures who survived the filter.

**A significance test will not save you.** With 200,000 rows that +62% is as significant as you like. The difference is real, it just has nothing to do with messages.

**The honest number is noisy.** With a true effect of zero the original split gave +1.6% on this seed. That is ordinary sampling noise, and it is the reason to report an interval. In the retail project the revenue interval included zero, so a repeat test was planned instead of a rollout.

**The honest number is also diluted.** For a true +5% we got +3.8%, partly noise, partly because the test group contains people who never received anything. The error goes in the cautious direction.

## The one query to run first

```sql
SELECT grp,
       COUNT(*)                                   AS assigned,
       AVG(CASE WHEN passed_filter THEN 1.0 ELSE 0 END) AS kept_share
FROM crm_test_assignment
GROUP BY grp;
```

If `kept_share` differs between groups by more than a couple of percentage points, do not compare the kept customers. Compare everyone as assigned, or apply the same filter to both groups before the split.

## Limits

The simulation has two customer types; real bases are smoother, and the size of the distortion depends on how strongly the filter correlates with buying. Do not use +62% as a correction factor for your own report. Recalculate instead. How we set this up in projects is described on the [CRM incrementality](https://playanalytic.ru/en/services/crm-incrementality/) page.

---

[All notes](/notes/)
