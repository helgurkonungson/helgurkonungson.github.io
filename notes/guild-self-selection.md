---
layout: page
title: "Guild members pay more. The guild may have nothing to do with it"
permalink: /notes/guild-self-selection/
description: "A short Python simulation of self-selection: a feature with zero effect whose users still look much better than everyone else, and what to compare instead."
---

*Oleg Tsarkov · December 2026*

Guild members spend more than solo players. So let's push everyone into guilds.

You can swap "guild" for "mobile app", "loyalty programme" or "webinar". The comparison is always the same, and so is the hole in it: people chose to join.

## A guild that does nothing

In this simulation the guild has no effect on spending at all. Players differ in one hidden thing, how much they care about the game. It drives both joining and paying.

```python
import random
random.seed(7)

players = []
for _ in range(100_000):
    interest = random.random()                    # we never see this
    before = max(0, random.gauss(20 * interest, 5))
    joined = random.random() < 0.1 + 0.6 * interest
    after = max(0, random.gauss(20 * interest, 5))  # the guild adds nothing
    players.append((joined, before, after))

def mean(xs):
    return sum(xs) / len(xs)

g = [p for p in players if p[0]]
s = [p for p in players if not p[0]]

naive = mean([p[2] for p in g]) / mean([p[2] for p in s]) - 1
print(f"members vs solo, after: {naive:+.0%}")

change_g = mean([p[2] - p[1] for p in g])
change_s = mean([p[2] - p[1] for p in s])
print(f"extra change among members: {change_g - change_s:+.2f}")
```

Output:

```
members vs solo, after: +44%
extra change among members: -0.03
```

The first line is what ends up on the slide. The second compares how each group changed since before joining, and there the "effect" is gone.

## So always compare the change?

It is better than comparing levels, but it is not a cure. Here interest is constant. In life people often join a guild in the week they get hooked, so their spending was about to grow anyway. Then the before and after comparison flatters the guild too.

What I would look at, roughly in this order:

1. The same people before joining. If they already paid more, say so on the slide.
2. Non-members with a similar history: same age of account, same level, same spending last month.
3. A test. Randomise the invitation, not the membership, and compare everyone invited with everyone not invited, whether they joined or not.

The third point has a trap in games. Invited players talk to those who were not invited. Where you can, split by server or by group instead of by person.

## Limits

One hidden factor and a normal distribution are far too neat, and real spending is mostly zeros with a few very large numbers. The size of the gap in this toy means nothing. Its existence does. We met this question in a real MMORPG project; what we could and could not claim there is described in [the article on game economy and community](https://playanalytic.ru/en/articles/online-game-economy-community/).

---

[All notes](/notes/)
