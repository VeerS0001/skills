## Executive summary

You said you want to forecast daily sales per SKU per store to set replenishment orders. My main point: you are ordering against what customers *want*, not what you *recorded*, and the two differ whenever a shelf was empty. Last year's sales history will understate demand on exactly the SKUs that ran out, and a model trained on it will order less of them next time. I recommend forecasting demand as a range (not one number), starting with simple seasonal baselines, and judging success by stock-outs and waste, not forecast error alone. The next step is checking whether you have stock and availability history to correct the sales figures.

Tag legend: `[Stated]` you told me, `[Assumption]` taken as true for now, `[Hypothesis]` to be tested, `[Established]` standard practice, not looked up here, `[Recommendation]` my judgement, `[Open]` unknown.

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| Fewer empty shelves and less waste | Order quantity per SKU per store each cycle | What demand distribution will we face over lead time plus review period? | Baselines, then quantile (range) forecasts by item class | Bias, quantile accuracy, simulated stock-out and waste | Service level, stock-outs, waste or markdown cost |

## Problem understanding

**The stated request is forecast sales; the real problem is an order quantity.** `[Stated]` daily, SKU by store, last year's history. The best order is rarely the average forecast: it sits at a point in the demand range set by the cost of running short versus the cost of excess `[Established]`. That needs a range, not a single number.

**I don't know yet:** lead time, review cycle, shelf life, today's ordering method, and whether stock-out history exists. I'm assuming a typical grocery mix of fast movers, slow movers with many zero-sale days, perishables, and promoted items `[Assumption]`.

## Formulation and data readiness

DECISION: What to forecast
RECOMMENDATION: Demand (sales plus estimated lost sales on stock-out days), as quantiles, over a horizon of at least lead time plus review period `[Recommendation]`
WHY IT FITS: Orders are placed ahead of delivery, so a forecast shorter than that cannot support the decision; a range lets planners set safety stock.
ALTERNATIVES & WHY LESS SUITABLE: Raw sales forecast -> blind to empty shelves, can lock in shortages. Single point forecast -> cannot set safety stock. Weekly or store-total forecast -> more accurate, but orders are placed per SKU per store.
SUPPORTING ASSUMPTIONS: Orders are per SKU per store `[Assumption]`; lead time is known `[Open]`.
LIMITATIONS & TRADE-OFFS: Lost-sales estimates are modelled, not observed.
WOULD CHANGE IF: No availability history exists (then forecast sales, flag it as a floor, and start capturing stock-outs), or if ordering is really done at depot or category level.

**Concept note: censored demand.** On a day the shelf is empty by noon, sales show what was sold, not what was wanted. Illustrative, not real data: if a SKU sells 20 units on days with stock but 6 on a day it ran out at 10am, a model reading "6" learns that demand fell, then orders less, and the shortage repeats. What to do: flag stock-out days and exclude or adjust them.

**Data readiness verdict (provisional, resting only on what you told me): Conditional Go.** Needed:
- Daily sales by SKU and store.
- **Stock-out and on-hand history, deliveries and orders.** This is the key gap.
- Price, promotion history and, crucially, the *plans* known at order time.
- Calendar, holidays, local events, store openings and closures.
- Product attributes, shelf life, substitutes.

**One year of history is thin.** It shows each season, holiday and promotion once, so yearly patterns cannot be separated from what was unusual about that year `[Established]`. A one-off event (a closure, a competitor opening, a supply problem) can be mistaken for seasonality. Pool related SKUs and stores to borrow strength, and use category-level patterns for items with little history. New SKUs have no history and need a rule or an analogue item.

## Approaches compared

| Option | Fit | Data need | Explainability | Operational effort | Time to value |
|---|---|---|---|---|---|
| Current method / seasonal naive (same weekday, recent weeks) | Baseline | Low | High | Low | Fast |
| Statistical forecasts with calendar and promotion effects; intermittent-demand methods for slow movers | Good for most items | Medium | High | Medium | Medium |
| Global ML model across all SKUs and stores, quantile output | Strong if drivers matter and history suffices | High | Lower | High | Slowest |

DECISION: Solution approach
RECOMMENDATION: Start with baselines, then statistical probabilistic forecasts by item class (fast, slow or intermittent, new); test ML on top only where it beats them in a backtest `[Recommendation]`
WHY IT FITS: A simple method is often hard to beat at SKU-store-day level, and planners need to understand orders. Slow movers with many zero days need methods built for that pattern; ordinary smoothing produces a smeared forecast that never matches what actually sells `[Established]`.
ALTERNATIVES & WHY LESS SUITABLE: ML for everything first -> one year of data is thin and the gain is unproven `[Hypothesis]`. Deep sequence models -> not justified at this stage.
SUPPORTING ASSUMPTIONS: Enough stores and SKUs to pool information `[Assumption]`.
LIMITATIONS & TRADE-OFFS: Separate methods by item class means more to maintain.
WOULD CHANGE IF: Backtests show ML consistently better at order level, or the SKU range is too small to need segmentation.

## Validation and risks

DECISION: Validation design and metric
RECOMMENDATION: Rolling-origin backtests (fit up to a date, forecast the order horizon, move forward), at SKU-store level, plus a simulation of the ordering policy on the forecasts `[Recommendation]`
WHY IT FITS: It mimics real use. A random split lets the model see the future. Accuracy at total level can hide failure at the level where orders are placed.
ALTERNATIVES & WHY LESS SUITABLE: Random train/test split -> leaks the future. Percentage error alone -> explodes on zero-sale days and says nothing about stock-outs.
SUPPORTING ASSUMPTIONS: At least a few usable backtest origins exist in one year `[Open]`; that is a real limit, so holiday periods will be judged on very few cases.
LIMITATIONS & TRADE-OFFS: Where stock ran out in the history, "actual" demand is itself estimated, so results are evidence, not proof.
WOULD CHANGE IF: More history becomes available (add holiday-by-holiday checks).

Metrics: bias (consistent over- or under-forecasting), a scale-aware error, a quantile score, and whether your 90th-percentile forecast is exceeded about one day in ten `[Established]`. For slow movers, use measures built for many zeros. Report by item class, promoted versus not, and store. Then simulate: stock-out rate, service level against target, inventory held, waste.

**Specific risks**
- **Stock-outs:** see above; the biggest trap.
- **Information at order time:** do not use features you won't have yet, such as actual weather, or last week's sales for a day two weeks out.
- **Promotions:** their effect mixes into baseline demand; cannibalisation and halo effects are easy to miss.
- **Structural breaks** in the single year; **new SKUs**; **supplier caps** that look like low demand.
- **Prediction versus intervention:** forecasts assume your planned prices and promotions. "What if we change price" needs experiments, not a better forecast.

## Impact and measurement

Impact logic: better demand ranges lead to better order quantities, which lead to fewer stock-outs and less waste. I won't give savings figures. A business case needs: today's service level and waste and how much they vary week to week, the cost of a lost sale versus a spoiled unit, ordering capacity (minimum order sizes, delivery slots), and the effect measured in a pilot (some stores or categories on the new method, others on the old, compared over the same weeks). Better forecast error does not guarantee better KPIs if minimum order sizes or delivery slots are the real constraint.

## Roadmap

1. **Phase 1:** confirm stock-out history; build baselines and the current-method comparison. Exit: a measured baseline for service level and waste.
2. **Phase 2:** statistical probabilistic forecasts by item class, backtested and policy-simulated.
3. **Phase 3:** pilot in a subset of stores, compared with a control. Add ML only if Phase 2 leaves a gap.

## Ledger and hand-off

| Assumption / open | How to confirm |
|---|---|
| Lead time, review period, shelf life | Ask supply chain |
| Stock-out history exists | Check inventory systems |
| Today's ordering method and its accuracy | Planner interview, past orders |
| One year is representative | Look for one-off events in that year |

**Next step:** a proper data-profiling pass on stock-outs, zero-sale days and breaks in last year's data. Ready-to-paste brief: "Profile one year of daily SKU-store sales: flag stock-out and zero-sale patterns, intermittent items, store openings/closures, promotion periods and structural breaks. Do not impute yet."

**One question that would change the answer most:** do you have, for each SKU and store, a record of days when it was out of stock or on-hand stock levels?
