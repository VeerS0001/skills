# Playbook: sales forecasting

Sales and demand are related but not the same. If the decision is about stocking, replenishment or capacity against what customers want, read demand-forecasting.md too: recorded sales can understate demand when stock runs out.

## 1. When this applies

"Forecast sales", "predict next quarter's revenue", "sales projections", "budget forecast", "target setting", "how much will we sell".

## 2. Reframe the request

- What decision uses the forecast: budgeting, targets, staffing, cash planning, procurement or investor guidance?
- A forecast estimates what is likely to happen; a target states what the business wants. Do not confuse them.
- Identify who owns and uses the forecast and how judgemental adjustments are made.
- Record the current forecasting method as the baseline.

## 3. Define the forecast

| Element | Decide |
|---|---|
| Quantity | Revenue, units, orders or margin |
| Granularity | Total, region, product, store, customer; daily, weekly or monthly |
| Hierarchy | Whether forecasts at different levels must add up |
| Horizon | Match the decision's lead time |
| Frequency | How often the forecast is refreshed |
| Output | Point estimate or probabilistic range |
| As-of information | What is known when the forecast is produced |

## 4. Formulation options

- Naive, seasonal-naive and moving-average baselines.
- Statistical time-series methods for stable trend and seasonality.
- Regression with drivers such as price, planned promotion, marketing and calendar effects.
- Global ML models across related product or location series.
- Hierarchical forecasts where totals must reconcile.
- Pipeline-based forecasts for lumpy B2B sales.

Treat claims about comparative performance as hypotheses to test through backtesting unless supported by relevant research.

## 5. Data families

Sales history at the chosen grain; calendar and holidays; price and promotion history and plans; marketing spend; product lifecycle; channel and region; macro indicators; CRM pipeline; returns; and external events. Check missing history, restatements and structural changes.

## 6. Common traps

1. Treating sales as demand when stock or capacity constrained sales.
2. Using future-unknown inputs such as actual weather or actual promotion outcomes.
3. Using random splits instead of rolling-origin backtests.
4. Ignoring structural breaks.
5. Using percentage errors near zero.
6. Confusing forecast with target.
7. Forecasting at a grain too fine or too coarse for the decision.
8. Ignoring new products and discontinued products.
9. Ignoring history revisions and restatements.
10. Ignoring persistent over- or under-forecasting bias.
11. Failing to track judgemental overrides.

## 7. Solution ladder

- **L0/L1:** seasonal-naive baseline, moving average and judgemental adjustments.
- **L2:** statistical time-series methods with calendar and driver effects.
- **L3:** global ML models when related series and known drivers justify them.
- **L4:** deep or sequence models only when scale and measured gains justify the complexity.

Start with baselines and an interpretable method. Add complexity only when backtests show consistent gains at the decision's granularity.

## 8. Evaluation and validation

Use rolling-origin backtests across multiple forecast origins and seasons. Evaluate by horizon and at the level the decision uses. Select scale-aware or scale-free metrics that suit the series, monitor bias, compare with seasonal-naive and the current method, and review stability by segment and hierarchy.

## 9. Decision linkage and KPIs

Track forecast bias and error at the planning level, plan-versus-actual variance and downstream effects on stock, staffing and cash. Do not claim savings without business inputs and a measurement plan.

## 10. Prediction vs intervention

A forecast assumes the current or planned business environment. If the question is how price changes or promotions alter demand, frame it as a causal or what-if problem, not simply a better forecast.

## 11. Hand-offs

Advanced EDA & Data Profiling; Statistical Analysis & Experimentation; Feature Engineering & Selection; Advanced Machine Learning Engineer; Model Evaluation & Validation; MLOps & Data Engineering; Business Problem Solving & AI Consulting.

## 12. Questions to ask first

1. What decision uses the forecast, at what granularity and horizon?
2. Are you forecasting revenue, units or another quantity?
3. Do stock-outs or capacity limits affect the history?
4. Which drivers are known in advance?
5. What is the current method and how is it measured?
