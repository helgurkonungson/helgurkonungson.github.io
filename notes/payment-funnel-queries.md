---
layout: page
title: "Four queries for a payment funnel"
permalink: /notes/payment-funnel-queries/
description: "SQL to find why people leave the payment window, what a new method order does to saved cards, and whether a drop is seasonal."
---

*Oleg Tsarkov · December 2026*

A product team was sure its "pay from balance" window scared people away and wanted to redesign it. We split those who closed the window by one attribute, the money on their balance. 90.7% did not have enough for the purchase. The redesign could have helped 9.3% at best.

That split takes one query. Here it is, with three more I now run before anyone touches a checkout. Table names are illustrative, the syntax is PostgreSQL.

## 1. Why they left

```sql
SELECT CASE WHEN balance = 0     THEN 'empty balance'
            WHEN balance < price THEN 'some money, not enough'
            ELSE 'had enough, left anyway' END AS reason,
       COUNT(*) AS sessions,
       ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 1) AS pct,
       ROUND(100.0 * AVG(CASE WHEN paid_before THEN 1 ELSE 0 END), 1) AS payers_pct
FROM payment_window
WHERE NOT completed
GROUP BY 1
ORDER BY sessions DESC;
```

Without an internal balance, replace the reason with the provider's decline code. The point is the same: "abandoned" is several different problems, and each needs its own fix.

## 2. Is the funnel itself broken

```sql
SELECT event_date,
       COUNT(*) AS clicks,
       ROUND(100.0 * AVG(CASE WHEN product_id IS NULL THEN 1 ELSE 0 END), 1) AS no_product_pct
FROM pay_click
GROUP BY event_date
ORDER BY event_date;
```

In that same project the click event sometimes arrived without a product, so returning users were undercounted and the first estimate had to be redone. Count success when money is credited on the server, not when a "thank you" page opens.

## 3. Both sides of a new method order

```sql
SELECT DATE_TRUNC('month', paid_at) AS month,
       SUM(CASE WHEN method = 'fast_bank' THEN amount ELSE 0 END) / SUM(amount) AS fast_share,
       COUNT(DISTINCT CASE WHEN card_saved THEN payer_id END) * 1.0
         / COUNT(DISTINCT payer_id) AS saved_card_share
FROM payments
GROUP BY 1
ORDER BY 1;
```

One service moved the cheapest method to the top. Its share of volume rose from 57.1% to 60.4% and fees went down. New saved cards fell 2.6 times. Fee savings are visible next month; the lost one-click purchases show up much later, in somebody else's report.

## 4. Season or damage

```sql
SELECT EXTRACT(YEAR FROM paid_at)  AS y,
       EXTRACT(MONTH FROM paid_at) AS m,
       COUNT(*) AS payments,
       COUNT(*) * 1.0 / FIRST_VALUE(COUNT(*)) OVER (
         PARTITION BY EXTRACT(YEAR FROM paid_at)
         ORDER BY EXTRACT(MONTH FROM paid_at)) AS vs_first_month
FROM payments
WHERE EXTRACT(MONTH FROM paid_at) BETWEEN 3 AND 5   -- your months
GROUP BY 1, 2
ORDER BY 1, 2;
```

After that change transactions dropped and the new order was blamed. A year earlier they had dropped in the same months too, by about 20% and 34%. At least part of it was the calendar.

## Limits

These queries tell you where to look. They do not prove that a change caused anything. In another case an embedded card form, obviously more convenient, lowered the share of paying users, and only an A/B test split by account showed it. All four stories are in [the article on payments](https://playanalytic.ru/en/articles/where-payments-lose-money/); testing a change before release is what our [pre-launch check](https://playanalytic.ru/en/services/pre-launch-check/) covers.

---

[All notes](/notes/)
