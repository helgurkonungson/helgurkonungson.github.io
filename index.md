---
layout: page
title: "How much is an analytics function worth? An open methodology"
description: "How the PlayAnalytic analytics ROI calculator turns public research into a 12-month estimate, which studies it uses, and where those numbers are weak."
---

*Oleg Tsarkov · December 2026*

Most "ROI of analytics" numbers you see online have no visible method behind them. This page documents the method behind the [analytics ROI calculator](https://playanalytic.ru/en/services/analytics-roi-calculator/) I built for PlayAnalytic: what it counts, which public studies each coefficient comes from, and which of those studies I trust least. Inputs are processed in the browser and are not sent to our server.

The result is an indicative estimate, not a forecast or a promise. The point of publishing the method is that you can disagree with specific assumptions instead of with a black box.

<!-- ![Method overview](methodology.png) -->

## What the calculator asks

Kept deliberately short:

- annual revenue (for marketplaces and intermediaries: GMV and commission, because analytics grows turnover but the company keeps only its share);
- industry (sets typical margin, share of repeat revenue and inventory);
- markets served (Russia and CIS, Europe, USA, Asia);
- number of analysts on staff;
- marketing budget (optional);
- ten maturity questions, each answered No / Partly / Yes.

## The logic in five steps

1. **Nine areas, one range each.** For every area where analytics turns into money, a low and high coefficient is taken from public research (table below).
2. **Industry and market adjustments.** Industry margins and inventory shares come from Damodaran's sector data (January 2026). For companies working only in Russia and the CIS, effects from foreign studies are multiplied by 0.8. That factor is my assumption, not a measured value.
3. **What is already captured.** Maturity answers split the effect into two streams: what analytics already gives today ("Yes" = full effect, "Partly" = half) and what is still available.
4. **Dependencies.** Without a data warehouse, some areas deliver less and later; BI and churn models are not possible at all. Without data governance, AI automation is counted at 40% of its effect.
5. **Costs and horizon.** Only the next 12 months are counted, and the total effect is capped. The cost of the current function (a market-rate mid-level analyst with employer contributions, plus 20% for infrastructure) is subtracted. So is the cost of developing it, which the calculator shows in two ways:
   - *You hire your own analyst.* About 2.5 months to hire, then about 120 hours a month on tasks, one after another, starting with the most valuable. Costs are a market salary with contributions plus 20% for the workplace. One analyst does not build a data warehouse alone, so without one part of the effect is lower.
   - *The same actions done by an outside team*, at the "from" prices published on our site. Each improvement starts paying off after it is delivered plus 1.5 months of ramp-up, and it is suggested only if it returns at least 1.5 times its cost within the 12 months.

## Coefficients and their sources

| Area | Coefficient used | Source |
|---|---|---|
| Marketing and attribution | 15–20% of marketing spend can be reallocated | [McKinsey, Using marketing analytics to drive superior growth](https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/using-marketing-analytics-to-drive-superior-growth) |
| Data-driven decisions | 5–6% higher productivity | [Brynjolfsson, Hitt, Kim, 2011](https://papers.ssrn.com/abstract=1819486) |
| Experiments | about one third of experiments at Microsoft are positive | [Kohavi, Thomke, HBR 2017](https://hbr.org/2017/09/the-surprising-power-of-online-experiments) |
| Retention | +5% retention → more than +25% profit (financial services) | [Bain, Reichheld, Prescription for cutting costs](https://media.bain.com/Images/BB_Prescription_cutting_costs.pdf) |
| Personalisation | 10–15% revenue lift | [McKinsey, 2021](https://www.mckinsey.com/business-functions/marketing-and-sales/our-insights/the-value-of-getting-personalization-right-or-wrong-is-multiplying) |
| Pricing | +2–7 p.p. return on sales | [McKinsey, Pricing](https://www.mckinsey.com/capabilities/growth-marketing-and-sales/how-we-help-clients/pricing) |
| Reporting automation | ~10.5 h/week per analyst on data prep; about 45% of data scientists' time | [Alteryx 2025 via ITPro](https://www.itpro.com/business/data-and-insights/data-analyst-manual-tasks-ai-automation); [Anaconda 2020 via BigDATAwire](https://www.hpcwire.com/bigdatawire/2020/07/06/data-prep-still-dominates-data-scientists-time-survey-finds/) |
| AI automation | +14% productivity in customer support | [Brynjolfsson, Li, Raymond, NBER w31161](https://www.nber.org/papers/w31161) |
| AI readiness | predicts 60% of AI projects unsupported by AI-ready data will be abandoned through 2026 | [Gartner, 2025](https://www.gartner.com/en/newsroom/press-releases/2025-02-26-lack-of-ai-ready-data-puts-ai-projects-at-risk) |
| Demand forecasting | inventory −20–30%; we use 5–20% of the industry inventory share | [McKinsey, AI in distribution operations](https://www.mckinsey.com/industries/industrials-and-electronics/our-insights/distribution-blog/harnessing-the-power-of-ai-in-distribution-operations); [Damodaran](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/margin.html) |
| Fraud and anomalies | $4.61 total cost per $1 of direct fraud loss (US retail and e-commerce); 3.0 used for Russia; monitoring prevents 10–30% | [LexisNexis True Cost of Fraud 2025](https://risk.lexisnexis.com/about-us/press-room/press-release/20250402-tcof-ecommerce-and-retail) |
| Data quality | $12.9M average annual cost of poor data quality | [Gartner](https://www.gartner.com/en/data-analytics/topics/data-quality) |
| Analyst cost (Russia) | mid-level analyst salary by grade | [Habr Career](https://career.habr.com/professions/analitik-dannyh) |
| Time to hire | median 75 days to first fill for technical roles | [Ashby, Talent Trends Report 2026](https://www.ashbyhq.com/talent-trends-report/reports/recruiting-operations-benchmarks-talent-trends) |

## Where these numbers are weak

Publishing the method also means saying where it is fragile. My honest ranking, from most to least trustworthy:

- **Strongest:** the experiment share (Kohavi, based on Microsoft's own experiment logs) and the generative AI study (NBER w31161, a staggered rollout to about 5,000 support agents). Both come from real measurements, but each from one company.
- **Reasonable but correlational:** Brynjolfsson, Hitt and Kim compare firms that use data in decisions with those that don't. Better firms may simply also adopt data-driven practices. The 5–6% is an association, not a proven causal lift for your company.
- **Consultancy ranges:** the McKinsey figures on marketing, pricing, personalisation and inventory summarise client work. They are useful as an order of magnitude, but the sample is not random and the method is not fully published.
- **Vendor surveys:** Alteryx and Anaconda sell tools for data preparation. Their time-spent numbers are self-reported and point in a direction that suits them.
- **Old or narrow:** the Bain retention figure is decades old and comes from financial services. It is widely quoted far outside that context. I use it only for the share of repeat revenue, and with a discount.
- **Assumptions with no study behind them:** the 0.8 adjustment for Russia, "Partly = half", the 1.5-month ramp-up, 120 working hours a month, the 1.5x threshold and the cap. These are judgement calls, stated so you can replace them.

## What the estimate is for

The estimate answers one question: *is improving analytics worth a deeper look in this company, or not?* It is not a business case. A real one needs your data, a baseline and ideally a controlled test. In one retail project I worked on, the first estimate of CRM effect was +77%; a correct comparison by the original random split gave +4.8%. Public coefficients can be wrong in the same direction, which is why everything above is discounted and capped.

If you see a mistake in a source or think a coefficient is off, I'd genuinely like to know: [t.me/OlegTsarkovv](https://t.me/OlegTsarkovv).

---

*Oleg Tsarkov, founder of [PlayAnalytic](https://playanalytic.ru/en/). This page is a methodology note; it contains no offer and no guarantee of results.*

More working notes with code and templates: [control groups, experiments, payment funnels, data checks](/notes/).
