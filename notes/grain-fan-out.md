---
layout: page
title: "Grain: the join that doubled revenue"
permalink: /notes/grain-fan-out/
description: "A five-row SQL example of join fan-out, how to detect it, and what to write down about grain, keys and history before building a data mart."
---

*Oleg Tsarkov · December 2026*

Arguments about warehouse architecture tend to be about tools. Broken reports tend to come from one sentence nobody wrote down: *what does one row of this table mean?*

## Five rows are enough

```sql
CREATE TABLE orders (order_id INT, customer_id INT, amount INT);
INSERT INTO orders VALUES (1, 10, 100), (2, 11, 50);

CREATE TABLE order_lines (order_id INT, sku TEXT);
INSERT INTO order_lines VALUES (1, 'A'), (1, 'B'), (2, 'A');

SELECT SUM(o.amount) AS revenue
FROM orders o
JOIN order_lines l ON l.order_id = o.order_id;
-- 250, while real revenue is 150
```

Order 1 has two lines, so its amount was counted twice. The query is valid, it runs fast, and the error grows with the average basket, so it even looks like a trend.

Two fixes, depending on the question. For revenue by order, aggregate lines before joining. For revenue by product, you need an amount at line level, and then someone has to decide how an order-level discount is spread over lines. That second decision belongs to finance, not to the person writing SQL.

## A test worth adding to every join

```sql
SELECT (SELECT COUNT(*) FROM orders) AS before_join,
       COUNT(*)                      AS after_join
FROM orders o
JOIN order_lines l ON l.order_id = o.order_id;
```

If the grain is supposed to stay the same and `after_join` is larger, stop.

## What to write down before building a mart

```yaml
table: mart_orders
one_row_is: one order in its latest known state
key: order_id
amount_is: paid amount after discounts, before refunds, with tax
date_is: payment date, UTC
history: status changes kept in order_status_history
late_changes: refunds arrive up to 60 days later, the mart is rebuilt for 60 days
identity: customer_id from CRM; web users are matched by verified email only
owner: finance
```

Two lines need a decision early, because they are expensive to add later.

**History.** If you overwrite a customer's segment, you can never again answer which segment they were in when they signed the contract. Keep dated changes for the attributes people will ask about.

**Identity.** Two systems know the same person under different IDs. Say which evidence is enough for a merge, and leave the rest unmerged. A wrong merge is harder to notice than a missing one.

## Layers, briefly

Keep the raw copy of the source, the integrated entities and the marts for reports distinguishable. They can live in one database; a small team does not need three platforms. What you need is an answer to "is this column what the source sent, or what we decided it means?"

Then build one thin slice to a real decision before loading everything else. In a project with marketplace, ERP, order and CRM data, revenue and cost marts matched the accounting system within 0.2%. That is a result of one project, not a tolerance to copy.

## Limits

A toy example hides performance, slowly changing keys and many-to-many relations. For the wider picture, see [DWH architecture](https://playanalytic.ru/en/articles/dwh-architecture/) or [how we build data platforms](https://playanalytic.ru/en/services/data-platform/).

---

[All notes](/notes/)
