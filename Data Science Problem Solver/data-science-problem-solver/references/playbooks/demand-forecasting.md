# Playbook: demand forecasting

Demand is what customers would buy if the product were available. Recorded sales equal demand only when stock and capacity never bind. Read [sales-forecasting.md](sales-forecasting.md) for general forecasting framing; this playbook covers what is specific to demand and to the inventory/capacity decisions it supports.

## Contents
1. When this applies
2. Reframe the request
3. Define the forecast
4. Formulation options
5. Data families
6. Traps specific to demand forecasting
7. Solution ladder notes
8. Evaluation and validation
9. Decision linkage and KPIs
10. Prediction vs intervention
11. Hand-offs
12. Questions to ask first

## 1. When this applies

"Forecast demand", "inventory planning", "replenishment", "stock-outs and overstock", "capacity planning", "how many units should we order", "staffing for demand", "SKU-level forecasts".

## 2. Reframe the request

The decision is usually a **quantity to order, produce or staff**, set against costs of **shortage** (lost sales, service failure) and **excess** (holding cost, spoilage, markdown). A single "best" number is rarely the right answer: the right quantity depends on the **distribution** of demand and the relative costs. That is the classic stock-decision logic `[Established]`: choose the stock level at a quantile of the demand distribution determined by the cost of being short vs the cost of having extra.

Ask: lead time, review period, service-level target, shelf life, minimum order sizes, substitution behaviour, and who sets stock (planner, system).

## 3. Define the forecast

| Element | Decide |
|---|---|
| **Horizon** | At least the **replenishment lead time plus review period**; forecasts shorter than that cannot support the decision |
| **Granularity** | SKU x location x day/week; where aggregation helps accuracy but loses actionability |
| **Hierarchy** | Item, category, store, region, with coherent roll-ups |
| **Output** | Point estimates *and* uncertainty (quantiles or distribution) |
| **Demand type** | Smooth, seasonal, intermittent/lumpy, new product |
| **What is "demand"** | Sales plus estimated lost sales during stock-outs |

## 4. Formulation options

| Option | Note |
|---|---|
| Baselines: naive, seasonal naive, moving average | Always first |
| Statistical methods for smooth and seasonal series | Explainable; strong on stable items |
| Intermittent-demand methods | For slow movers with many zero periods; ordinary methods and error metrics mislead there |
| Regression/ML global models with price, promotion, calendar, weather | For many related items; test vs baseline |
| **Probabilistic/quantile forecasts** | Needed for safety stock and service-level decisions |
| Censored-demand estimation | To adjust for stock-outs |
| Joint forecast + inventory optimisation | A later stage; policy design beyond this skill |

## 5. Data families

Sales/transactions by item-location-time; **inventory and availability history** (stock-out flags, on-hand, in-transit); orders and lead times; promotions, price, markdowns; calendar and events; product attributes and lifecycle; substitution/cannibalisation relationships; external drivers (weather, local events); returns; supplier constraints.

## 6. Traps specific to demand forecasting

1. **Sales mistaken for demand:** periods with zero stock show zero sales; training on them teaches the model that demand was zero, then stocks less, creating a self-reinforcing shortage `[Hypothesis]`.
2. **Point forecast used where a distribution is needed:** the average cannot set safety stock.
3. **Horizon shorter than lead time.**
4. **Inappropriate methods and metrics for intermittent items.** Say both parts explicitly whenever intermittent or lumpy demand appears. *Methods:* ordinary exponential smoothing and moving averages are built for demand that occurs every period; on mostly-zero series they produce a smeared, non-zero forecast that is never the demand that actually occurs and that reacts badly to each rare spike, which is why specialised intermittent-demand methods exist (the Croston family and its variants, aggregation approaches, or probabilistic methods). *Metrics:* percentage errors are undefined or explode on zeros, and plain RMSE rewards forecasting near zero; use scale-free measures built for intermittent series and, above all, judge by the service level or stock outcome the forecast feeds. Tag these as `[Established]` unless you opened a source for them.
5. **Promotion effects** mixed with baseline demand; **cannibalisation and halo** ignored.
6. **Lag features that will not exist at the forecast horizon** (using last week's sales to forecast a week that is two weeks ahead without respecting the lag).
7. **Future-unknown covariates** (actual weather, post-hoc promotion data).
8. **Aggregation mismatch:** good accuracy at total level, poor at the SKU-location level where orders are placed.
9. **New products and discontinuations** (cold start, end of life).
10. **Supply-side constraints** (vendor caps) not distinguished from demand.
11. **Evaluating forecast accuracy** without evaluating the decision it supports (stock-outs, waste).

## 7. Solution ladder notes

- **L0/L1:** better data (capturing stock-outs), simple seasonal baselines, planner rules, minimum/maximum levels.
- **L2:** statistical forecasting with calendar and promotion effects; explainable to planners; intermittent-demand methods for slow movers.
- **L3:** global ML across items where promotions and attributes matter; compare against L2 out-of-time `[Hypothesis]`.
- **L4:** deep/sequence models only with large scale and measured gain.
- Recommend: baselines and an interpretable probabilistic method by item class (fast, slow, new), evaluated on inventory outcomes.

## 8. Evaluation and validation

- **Rolling-origin backtests** at the **decision granularity** and lead-time horizon.
- **Metrics:** bias, scale-aware error, intermittent-appropriate measures for slow movers, quantile/probabilistic scores for distribution forecasts.
- **Decision-level evaluation:** simulate the inventory policy on the forecasts: stock-out rate, service level achieved vs target, inventory held, waste/markdowns.
- **Calibration of quantiles:** do 90th percentile forecasts exceed actuals about 90% of the time `[Established]`.
- **Segmented view:** fast/slow/new, promoted/not, by location.
- **Baseline comparison** and planner overrides.
- Execution -> Model Evaluation & Validation; experiment design for policy change -> Statistical Analysis.

## 9. Decision linkage and KPIs

Service level or fill rate; stock-out frequency; inventory days/holding cost; waste or markdown cost; forecast bias; order accuracy. State what must be measured for value (baseline service level and inventory, cost of shortage and excess); never state expected savings without inputs.

## 10. Prediction vs intervention

A demand forecast assumes the commercial plan. If the question is "how much would demand change with a promotion or price move", that needs causal/elasticity methods and experiments. Forecasts that include planned actions are conditional on those plans; say so.

## 11. Hand-offs

Advanced EDA (stock-out patterns, intermittency, breaks); Statistical Analysis (probabilistic forecasting, price/promotion effects); Feature Engineering (horizon-safe lags, calendar, promotions); Machine Learning Engineer (global/quantile models); Model Evaluation (rolling backtests, decision-level evaluation); MLOps (daily/weekly pipelines); Business Problem Solving (inventory value case).

## 12. Questions to ask first

1. What quantity is being decided (order, production, staffing), what is the lead time and review cycle?
2. What do stock-outs and excess cost, and what service level is targeted?
3. Is stock-out/availability history recorded, so lost sales can be considered?
4. What is the item mix (fast, slow, intermittent, new) and the planning granularity?
5. What drivers (promotions, price, events) are known ahead of time?
