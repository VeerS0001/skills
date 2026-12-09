# Playbook: sales forecasting

Sales and demand are related but not the same. If the decision is about stocking, replenishment or capacity against what customers *want*, read [demand-forecasting.md](demand-forecasting.md) too: recorded sales understate demand when stock runs out.

## Contents
1. When this applies
2. Reframe the request
3. Define the forecast
4. Formulation options
5. Data families
6. Traps specific to sales forecasting
7. Solution ladder notes
8. Evaluation and validation
9. Decision linkage and KPIs
10. Prediction vs intervention
11. Hand-offs
12. Questions to ask first

## 1. When this applies

"Forecast sales", "predict next quarter's revenue", "sales projections", "budget forecast", "target setting", "how much will we sell".

## 2. Reframe the request

- **What decision uses the forecast?** Budgeting, target setting, staffing, cash planning, procurement, investor guidance. Each wants a different granularity, horizon and accuracy.
- **Forecast or target?** A forecast is an unbiased estimate of what will happen; a target is what the business wants. Mixing them corrupts both.
- **Who owns it and how is it used?** If sales teams adjust forecasts, measure whether adjustments help.
- **Is there an existing method?** Spreadsheet, judgemental, moving average: the baseline.

## 3. Define the forecast

| Element | Decide |
|---|---|
| **Quantity** | Revenue, units, orders, margin (revenue = units x price: separate drivers can help) |
| **Granularity** | Total, region, product, store, customer; and the time grain (day, week, month) |
| **Hierarchy** | Do forecasts at different levels need to add up consistently? |
| **Horizon** | How far ahead, aligned to the decision's lead time |
| **Frequency** | How often it is refreshed |
| **Point or probabilistic** | A single number or a range (ranges are more useful for risk-aware planning) |
| **As-of date and information** | What is known when the forecast is made (planned promotions, price changes, pipeline) |

## 4. Formulation options

| Option | Note |
|---|---|
| Naive / seasonal naive / moving average | Essential baselines `[Established]` |
| Statistical time-series methods (exponential smoothing, ARIMA-family, with calendar effects) | Strong on stable series with trend/seasonality |
| Regression with drivers (price, promotion, marketing, macro, calendar) | When drivers are known in advance and matter |
| Machine-learning global models across many series | Many related series; benefits from shared structure; empirical check vs baselines |
| Bottom-up / top-down / reconciled hierarchical forecasts | Consistency across levels |
| Pipeline-based (CRM funnel) forecasting | B2B with lumpy deals; probabilities and stage conversion |

If the recommendation hinges on a comparative claim (e.g. which family performs better for your series type), use the research hook; otherwise treat as hypothesis to test in a backtest.

## 5. Data families

History of the target at the chosen grain; calendar/holiday; price and promotion history **and plans**; marketing spend; product lifecycle (launch, end of life); channel/region attributes; macro indicators; pipeline/funnel data; returns and adjustments; external events. Check data completeness, restatements, and whether history reflects structural breaks (new product lines, M&A, pandemic).

## 6. Traps specific to sales forecasting

1. **Sales mistaken for demand** when stock-outs or capacity limits suppress sales.
2. **Future-unknown drivers used:** features known only after the fact (actual weather, actual promotion results) rather than plans or forecasts.
3. **Random splits** instead of rolling-origin backtests.
4. **Structural breaks** ignored (new channels, price changes, a pandemic).
5. **Metric misuse:** percentage errors explode for small values; aggregate accuracy hides item-level failure.
6. **Forecast = target** conflation.
7. **Too fine a granularity** for the data (noise) or too coarse for the decision.
8. **New products** with no history (cold start).
9. **Revisions and restatements** in history not handled.
10. **Ignoring bias:** a consistently over- or under-forecasting model can have good error metrics.
11. **Judgemental overrides** not tracked.

## 7. Solution ladder notes

- **L0/L1:** seasonal naive or moving average and judgemental adjustments; often hard to beat at higher aggregation levels, so establish them first.
- **L2:** statistical time-series with calendar and driver effects; explainable.
- **L3:** global ML models where many related series exist and drivers matter; test against the baselines out-of-time `[Hypothesis]`.
- **L4:** deep/sequence models rarely justified unless huge scale and demonstrated gain.
- Recommend: baselines and an interpretable model first; add complexity only where backtests show consistent gains at the decision's granularity.

## 8. Evaluation and validation

- **Rolling-origin backtests** that mimic real forecasting (fit with data up to a date, forecast the horizon, move forward), across several origins and seasons.
- **Horizon-specific** accuracy (errors grow with horizon).
- **Metrics:** scale-aware or scale-free errors appropriate to the series (avoid percentage error on near-zero values), bias, and probabilistic scores if ranges are used; evaluate at the **level the decision uses**.
- **Baseline comparison:** seasonal naive and the current method; also whether judgemental adjustments help.
- **Segment/hierarchy view** and **stability** around events (promotions, holidays).
- Execution -> Model Evaluation & Validation.

## 9. Decision linkage and KPIs

Forecast bias and error at the planning level; plan-vs-actual variance; downstream effects (stock, staffing cost, cash); forecast value-added vs naive. State the value logic; do not claim expected savings without inputs.

## 10. Prediction vs intervention

Forecasts assume the business keeps behaving as it did, or as planned. If the question is "what happens if we change price or run a promotion", that is a causal/what-if question requiring experiments or models designed for it, not just a better forecast.

## 11. Hand-offs

Advanced EDA (series quality, breaks, seasonality); Statistical Analysis (time-series methods, uncertainty, causal impact of promotions); Feature Engineering (calendar, lag and driver features, with horizon-aware leakage control); Machine Learning Engineer (global models); Model Evaluation (backtesting); MLOps (refresh pipelines); Business Problem Solving (value case).

## 12. Questions to ask first

1. What decision uses the forecast, at what granularity and horizon?
2. Revenue, units, or something else; and do stock-outs affect the history?
3. Which drivers are known in advance (planned promotions, prices)?
4. What is the current method and how accurate is it, measured how?
5. How much history, and what structural changes occurred?
