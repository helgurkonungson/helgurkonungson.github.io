---
layout: page
title: "API or your own GPU: break-even and a test set"
permalink: /notes/llm-api-or-local/
description: "A break-even formula for running a language model locally, a short test harness for n8n scenarios, and what took longer than planned in a real project."
---

*Oleg Tsarkov · December 2026*

We are helping a game company connect an assistant to internal data. Agreeing which data it may see turned out to be harder and slower than building the scenario itself. Then we tried to run an open model from the Qwen family on our own machine with a GPU, and that also took longer than planned: environment, model size, memory. It has not yet become a working process. I mention it because comparisons of API and local models rarely include this part.

## Break-even in requests

```python
def breakeven_requests(server_month, upkeep_hours, hour_cost,
                       api_cost_per_request):
    fixed = server_month + upkeep_hours * hour_cost
    return fixed / api_cost_per_request

# invented inputs: put in your own
print(breakeven_requests(server_month=900, upkeep_hours=20,
                         hour_cost=40, api_cost_per_request=0.01))
# 170000.0 requests a month
```

People tend to compare the API bill with the price of a GPU and forget `upkeep_hours`. In this made-up example it is almost half of the fixed cost.

The formula is only for cases where you have a choice. If data cannot leave the company under a contract or the law, volume does not matter. If fields can be removed or anonymised, it often turns out that the API is fine.

## A test set before the first real user

Take 30-50 past cases with known answers, including nasty ones. Run them after every change of instruction or model.

```python
import json

def check(answer, case):
    if answer is None:
        return "no answer"
    if case["label"] != answer.get("label"):
        return "wrong, confident" if answer.get("confidence", 0) > 0.8 else "wrong"
    return "ok"

def run(cases, ask):
    result = {}
    for c in cases:
        try:
            answer = json.loads(ask(c["text"]))
        except (ValueError, TypeError):
            answer = None
        verdict = check(answer, c)
        result[verdict] = result.get(verdict, 0) + 1
    return result
```

`ask` is whatever calls your model. Watch "wrong, confident" more closely than the overall accuracy: those are the answers a tired employee will approve. And run the same cases past a person who does the job now. "87% correct" says nothing until you know that people get 85, or 99.

## In an n8n scenario

1. Input: an email, a request, a schedule.
2. Data: only the fields the task needs. The type of request and the text, not the whole customer profile.
3. Model.
4. Check: format, ranges, banned topics, numbers compared with the warehouse.
5. A person confirms, a log keeps what was suggested.

Block 4 is the one that gets left out, because the demo works without it. Start with a person confirming every answer, move to samples later, and allow autonomous actions only for the types of task that have already proved themselves. Deploy it in the company's environment too: scenarios built in someone's personal account stop when that person leaves.

## Limits

Model prices and quality change every few months, so there are no price tables here on purpose. Self-reported confidence is a weak signal; use it to sort answers for review, not to skip review. Background reading: [local model or API](https://playanalytic.ru/en/articles/local-llm-vs-api/), [automation in n8n](https://playanalytic.ru/en/articles/ai-process-automation-n8n/) and [where to start with AI](https://playanalytic.ru/en/articles/ai-implementation-in-business/).

---

[All notes](/notes/)
