# Forecasting intermittent spare-parts demand: evidence and blueprint

Tags: `[Stated]` you told me; `[Verified: source]` I read it in this session; `[Established]` standard practice, not looked up today; `[Assumption]`; `[Hypothesis]` (to test); `[Recommendation]` my judgement; `[Open]` unknown.

## Executive summary

**Answer.** For about 8,000 spare parts with mostly zero weeks, use simple, intermittent-specific statistical methods as the workhorse: a bias-corrected Croston variant (SBA), or TSB where parts may go obsolete, with simple exponential smoothing as a baseline. Convert the forecast into a distribution of demand over the replenishment lead time, and set stock from the service target. Judge every method by service level versus inventory investment, not by MAPE or RMSE. Treat temporal aggregation, forecast combinations and gradient-boosted global models as challengers to test, not defaults. `[Recommendation]`

**How strong is the evidence?** Moderate for "simple methods plus stock-based evaluation is sound". Weak for "which specific method wins": in the studies I could read, the differences between Croston-family methods and exponential smoothing were small and varied by dataset. Thin for "machine learning beats these on spare parts": the best-known large competition was retail with prices and calendars, and at the lowest (product-store) level its winner beat Croston by under 5%. Much of the classic literature (Babai et al. 2014, the TSB and SBA papers, two reviews) I could only see as abstracts or not at all, so it is not used as evidence below.

**Main risk.** Stock-outs recorded as zero demand, and part-number supersession splitting history, can make a good method look bad or a bad one look good. **Next step:** a data profile of stock-out flags, lead times and demand pattern per part.

## Translation Chain

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| Right stock on the right parts | Reorder point / order-up-to level per part, each review | Distribution of demand over lead time + review period | Intermittent methods by segment, distribution on top | Service vs investment curve, bias, pinball loss | Fill rate / downtime from stock-outs, inventory value, write-offs |

Reverse check: a lower forecast error does not guarantee higher service. Stock is set by the upper tail and by lot sizes and supplier rules, so improving the mean forecast can leave the KPI unchanged.

## 1. Problem understanding and business objective

The request is "which method"; the real decision is a **stock level per part** against the cost of a stock-out (downtime, expediting) versus holding and obsolescence cost. A single "best forecast" is not the product. `[Established]`

You told me: about 8,000 parts, intermittent and lumpy, mostly zero-demand weeks `[Stated]`. I am assuming: replenishment lead times of weeks to months, parts differ greatly in criticality and value, and demand history is recorded weekly `[Assumption]`. Unknown: today's method and service level, lead times, review period, cost of a stock-out `[Open]`. Without these, the baseline is unmeasured, so measuring it is step one.

Capacity matters: 8,000 parts cannot be reviewed by hand, so the system needs an exception queue sized to planner time `[Assumption]`. Cost asymmetry: a miss on a critical part (line down) usually costs far more than extra stock on a cheap one; a false alarm is excess stock and eventual write-off. Set service targets by criticality class, not one global number `[Recommendation]`.

## 2. Analytical formulation (Decision Card 1)

- **Unit:** part (or part-location). **Prediction time:** each review date. **Horizon:** lead time plus review period, at least `[Established]`. A weekly forecast for a 12-week lead time is not what you need; the **lead-time demand total** is.
- **Output:** a demand distribution (quantiles), not one number `[Established]`.
- **"Demand":** sales plus unfilled requests. Zero sales while out of stock are not zero demand `[Established]`.
- **Prediction vs intervention:** this is prediction conditional on current practice. Effects of maintenance schedules or pricing need separate causal work.

```
DECISION: What to forecast
RECOMMENDATION: Lead-time-plus-review-period demand distribution per part  [Recommendation]
WHY IT FITS: Stock levels are set from the upper tail of this quantity
ALTERNATIVES: weekly point forecast -> cannot set safety stock; monthly totals -> fine if lead time is ~a month, else mismatched
SUPPORTING ASSUMPTIONS: lead times known per part [Open]
LIMITATIONS: needs a distribution assumption or bootstrap
WOULD CHANGE IF: replenishment is one-for-one with fixed stock rules (then a demand-rate estimate may be enough)
```

## 3. Required data and quality; Gate 2

Need per part and week: demand quantity **and** requests unfilled; on-hand and stock-out flags; lead times and order history; part master (cost, criticality, creation and supersession dates, repairable or not); customer or order identifiers to spot one-off bulk orders; installed-base or equipment-population data if it exists.

Quality traps specific to this problem: (a) stock-out periods recorded as zero; (b) supersession and part-number changes cutting histories; (c) bulk or project orders that look like demand spikes; (d) parts that were deleted from the master data, so only survivors are visible (selection bias that understates obsolescence); (e) returns and warranty swaps.

**Gate 2 (provisional, no data seen): Conditional Go.** The method can start with demand history alone; closing the stock-out and lead-time gaps decides whether results are trustworthy.

## 4. Hypotheses

| Hypothesis | Test | Refuted if |
|---|---|---|
| H1: Croston-family methods give better service-for-stock than a moving average or SES on your sparse parts | Rolling-origin backtest with inventory simulation | Tradeoff curves overlap |
| H2: Aggregating to lead-time buckets helps the sparsest parts | Same backtest, aggregated vs not | No gain |
| H3: A global model using installed-base or driver features beats per-part methods on parts with such drivers | Out-of-time, by segment | No gain over SBA/TSB |
| H4: Obsolescing parts are over-stocked by Croston-type methods | Check forecasts after demand stops | Forecasts decay as fast as TSB's |

## 5. Evidence: what I opened and what it says

Settings differ from yours in important ways; I state them.

**Spare-parts stock-control comparison** `[Verified: Syntetos, Babai & Gardner manuscript]`. More than 7,000 series from two datasets: weekly costume-jewellery retail and monthly electronics spare parts (lead time three months). Methods were judged by trade-off curves of inventory investment against service and backorders; the authors deliberately did not use accuracy measures. SES, Croston and SBA (with a negative binomial demand distribution) did well. A bootstrapping method gave small gains on the jewellery data at high service targets but, on the electronics spare parts, produced more backorders than every parametric method at all investment levels. The authors judge it questionable whether bootstrapping is worth its added complexity. In the electronics data Croston gave better service than SBA because it is biased high, which also raises stock; achieved service fell short of the 95% and 99% targets (SES at a 99% target achieved 95%). Caveats: a revised manuscript dated February 2014, I did not confirm the published venue; one spare-parts dataset; the bootstrapping implementation is one specific licensed algorithm, and the authors say results cannot be extrapolated to the commercial product.

**Optimisation and model selection** `[Verified: Kourentzes submitted version]`. 3,000 automotive spare-parts series, 24 months each, last five points held out. Fitting Croston, SBA and TSB by squared or absolute error gave worse service-versus-stock trade-offs than two rate-based fitting objectives the paper proposes. Per-series model selection did not substantially beat using one method, and the item classification scheme did not show clear differences. Single methods (Croston, SBA, TSB, SES) differed only in the third decimal of MASE (0.845 to 0.852 at one step ahead). Caveat: inter-demand intervals in this dataset run 1.04 to 2 periods, so it is far less sparse than "mostly zero weeks"; transfer to your data is uncertain.

**M5 competition** `[Verified: M5 results paper, PDF copy without journal header]`. 42,840 hierarchical Walmart unit-sales series (30,490 at product-store level), daily, with prices and calendar events; many series intermittent. Top submissions were LightGBM-based. 415 of the teams (7.5%) beat the best of the 24 organiser benchmarks. The winner improved on Croston by 45.6% on average (WRMSSE) but by under 5% at product-store level, the sparsest. The paper reports Croston beating seasonal naive by 13% to 27% at the three lowest levels. The authors attribute much of the ML gain to seasonality, explanatory variables and cross-learning. Transfer: retail with prices and promotions, a revenue-weighted metric that favours fast movers; spare parts rarely have those drivers.

**Combinations and aggregation** `[Verified: Li et al. arXiv preprint, as summarised by the fetch tool, not read directly]`. 5,000 monthly RAF series (2,729 intermittent, 2,271 lumpy). The best single method on point accuracy was ADIDA (temporal aggregation) and, on the M5 bottom level, IMAPA (also aggregation based); feature-weighted combinations did better still. The authors state that inventory performance was not comprehensively evaluated. Supports testing aggregation and combinations, not adopting them.

**Neural renewal models** `[Verified: Türkmen et al. arXiv preprint, as summarised]`. Compared only against Croston variants on 1,046 monthly automotive series, not against SBA or TSB. Research-stage for your purposes.

**Error measures** `[Verified: Prestwich et al. arXiv, as summarised]`. Simulation-only. Argues that most standard measures can rank forecasters wrongly on intermittent series and that percentage measures break on zeros. Supports not using MAPE; its proposed fix needs the true underlying mean, which real data lacks.

**Abstract-level only** (not full text): Babai, Syntetos and Teunter (2014) tests TSB on military and automotive datasets and studies smoothing constants; Syntetos and Boylan (2001) corrects an error in Croston's derivation and proposes an approximately unbiased modification; Pinçe, Turrini and Meissner (2021) reviews spare-parts forecasting with a quantitative analysis of when methods are preferred. Read the last one first.

**Weak or missing evidence.** I found no study I could read comparing gradient boosting or deep models with SBA/TSB on spare parts judged by stock outcomes. Published results shortlist methods; your own backtest decides.

## 6. Solution options compared

| | Planner rules / min-max (today?) | SES / moving average | SBA, TSB, optimised Croston + distribution | Aggregation, combinations | Global ML with drivers |
|---|---|---|---|---|---|
| Fit to the decision | Medium | Low-Medium | High | High | Medium (needs distributions) |
| Data readiness | High | High | High | High | Low-Medium |
| Explainability | High | High | High | Medium | Low |
| Operational complexity | Low | Low | Low | Medium | High |
| Time to value | High | High | High | Medium | Low |
| Maintenance | Low | Low | Low | Medium | High |

Ratings are judgement `[Recommendation]`.

## 7. Recommended methodology (Decision Card 2)

```
DECISION: Forecasting approach
RECOMMENDATION: Segment parts; run SBA/TSB/optimised-Croston with SES as baseline; build lead-time demand distributions; test challengers  [Recommendation]
WHY IT FITS: Intermittent-specific methods match mostly-zero data; spare-parts studies I read found simple methods hard to beat on stock outcomes [Verified: manuscript, Kourentzes]
ALTERNATIVES: ETS/ARIMA on raw zeros -> forecasts smeared and reactive [Established]; bootstrapping -> more complex, no gain on the spare-parts data I read; per-part model selection -> not supported in Kourentzes; deep/global ML -> no spare-parts stock evidence found
SUPPORTING ASSUMPTIONS: history long enough to estimate (often short [Open])
LIMITATIONS: Croston-family has weak theoretical footing; SBA can still be biased when intermittency is mild [Verified: Kourentzes text, as reported from earlier work]; distribution assumption can miss the tail (achieved service below target in one dataset)
WOULD CHANGE IF: backtest shows aggregation or ML wins on stock outcomes; parts have strong drivers (installed base); history under ~a few demand events
```

**Segments** (set cut-offs from your data, do not borrow thresholds):
1. **Dead or near-dead parts:** no model; obsolescence review and stop-buy rules.
2. **Very sparse, critical parts:** forecasting adds little; use a criticality rule (hold n units) with periodic review, or estimate demand from a group of similar parts or from installed base `[Recommendation]`.
3. **Intermittent and lumpy parts (most of your 8,000):** SBA, TSB, Croston, SES, with parameters fitted by a rate-based or inventory-based loss, not MAE `[Verified: Kourentzes]`. Prefer TSB where parts decay, since it keeps updating in zero periods (as Kourentzes describes it).
4. **Smoother fast movers:** standard exponential smoothing or ETS.

**Distribution step:** compound Poisson or negative binomial over lead time, variance from past errors over the same horizon; check calibration against achieved service `[Verified: manuscript used negative binomial]`.

## 8. Features and target strategy

Target: units demanded (including unfilled requests) summed over lead time plus review period. Feature families (only for challengers): demand history counts and intervals, part attributes, installed-base size and age, maintenance calendar, supersession flags. Leakage guards: any "lag" must be older than the horizon; installed-base data must be as-of the forecast date; exclude post-hoc order corrections; compute per-part statistics only on history up to the origin.

## 9. Evaluation and validation (Decision Cards 3 and 4)

```
DECISION: Validation design
RECOMMENDATION: Rolling-origin backtest at your replenishment horizon, with a gap equal to lead time between fit and test, run through an inventory simulation  [Recommendation]
WHY IT FITS: Parts have many correlated origins; time-aware splits avoid learning the future
ALTERNATIVES: random split -> leaks future; one holdout -> too noisy for sparse series
SUPPORTING ASSUMPTIONS: stock-out history lets you correct demand [Open]
LIMITATIONS: short histories limit origins; simulated service ignores supplier behaviour
WOULD CHANGE IF: replenishment rules differ by part group (simulate each)
```

Group by part: all origins of one part are correlated, so the effective sample is closer to the number of parts than to the number of rows; compare methods on part-level results and by segment (class, criticality, lead time). Judge differences against that spread, since the studies above found method differences that were small.

```
DECISION: Primary metric
RECOMMENDATION: Service-vs-inventory-investment trade-off curve (achieved service, backorders, stock value), plus bias and pinball loss on quantiles  [Recommendation]
WHY IT FITS: Decision is a stock level; the spare-parts manuscript bypassed accuracy measures for this reason [Verified: manuscript]
ALTERNATIVES: MAPE -> undefined or exploding on zeros; RMSE alone -> rewards near-zero forecasts; MASE -> usable as a secondary view but can still favour zero forecasts [Verified: Kourentzes text, as reported from earlier work]
SUPPORTING ASSUMPTIONS: service targets by class [Open]
LIMITATIONS: needs cost parameters; curves are harder to summarise
WOULD CHANGE IF: no stock policy exists yet (then use pinball loss and bias first)
```

Also check quantile calibration (does the 90th percentile get exceeded about 10% of the time) and achieved versus target service per segment `[Established]`.

## 10. Risks

- **Stock-outs as zero demand** can teach any model that demand is lower than it is `[Hypothesis]`. Mitigate with unfilled-request data or flags.
- **Selection bias:** parts deleted from master data hide obsolescence.
- **Leakage:** future-dated supersession or installed-base fields.
- **Overfitting** of per-part parameters on a handful of demand events.
- **Target-versus-achieved service gap** seen in one dataset: monitor achieved service and recalibrate.
- **Drift:** fleet age, product changes; monitor demand-rate shifts.
- **Operations:** a model nobody monitors or trusts; planner overrides. Judgemental adjustments should be logged and measured.
- **Fairness and compliance:** not a people-decision problem; no flag.

## 11. Expected business impact

KPI tree: better stock-level settings lead to fewer stock-outs on critical parts and less excess and write-off. I give no savings figure. To size it you need: current service level and its spread, stock value and write-off history, cost of a stock-out by class, holding cost, planner capacity, and the effect measured in a pilot. Measure the effect with a backtest first, then a live pilot where comparable part groups, stratified by class, are randomly assigned to old or new policy for a few replenishment cycles `[Recommendation]`.

## 12. Roadmap

1. **Baseline and data (entry: data access).** Measure current service and stock; profile zeros, stock-outs, supersession. *Exit:* demand and unfilled requests reconciled; Gate 2 upgraded.
2. **Segment and core methods.** Fit SES, SBA, TSB, Croston per segment; build distributions; backtest with inventory simulation. *Exit:* core method per segment beats current policy on the trade-off curve, or the finding that it does not.
3. **Challengers.** Aggregation, combinations, then global ML where drivers exist. *Exit:* a challenger replaces a core method only with a consistent gain on stock outcomes across parts.
4. **Pilot and rollout.** Randomised pilot; exception queue; monitoring of achieved service and bias. *Exit:* pilot KPI result; owner for retraining.

## 13. Decision log and research log

| Decision | Choice | Reason |
|---|---|---|
| Output | Lead-time distribution | Stock decision |
| Core methods | SBA/TSB/Croston/SES | Spare-parts stock evidence, simple |
| Bootstrap | Deprioritised | No gain on spare-parts data read |
| ML | Challenger only | No spare-parts stock evidence found |
| Metric | Service vs stock | Accuracy measures mislead on zeros |

| Decision | Claim to settle | Source opened | What it says | Transfer | Effect |
|---|---|---|---|---|---|
| Approach | Do simple methods hold up on stock outcomes? | Manuscript; Kourentzes | Yes in the datasets read; small differences | One electronics set; milder intermittency in the other | Simple core |
| Approach | Does ML beat them? | M5 paper; Li et al. | Big gains at aggregate levels, under 5% at product-store; no stock evaluation | Retail with drivers | Challenger |
| Metric | Which metric? | Kourentzes; Prestwich; manuscript | MSE/MAE mislead; stock curves preferred | Good | Stock-based |
| Not needed | Temporal validation | none | Standard practice `[Established]` | | |

**Research status:** several key papers were blocked or abstract-only (listed above); where I used preprints or manuscripts I say so. Treat all published results as a shortlist.

## Assumption and evidence ledger

| Item | Status | How to confirm |
|---|---|---|
| Lead times weeks to months | Assumption | Supplier data |
| Stock-outs recorded as zero | Hypothesis | Compare stock flags with zero weeks |
| Service targets by criticality | Open | Ask operations |
| Drivers (installed base) exist | Open | Ask engineering |

## Hand-off briefs

**EDA / data profiling:** profile 8,000 parts: share of zero weeks, inter-demand intervals, demand-size variability, stock-out overlap with zeros, supersession chains, bulk orders. Deliver a go/no-go on the demand definition.

**Statistical analysis:** fit lead-time demand distributions (negative binomial, compound Poisson) per segment; check calibration and tail. Out of scope: model deployment.

**Model evaluation:** build the rolling-origin inventory simulation and trade-off curves; grouped by part; segment views.

**ML engineer (later):** only if challengers justify; global GBM with installed-base features, quantile loss, compared with SBA/TSB.

**MLOps:** weekly batch, exception queue, monitoring of achieved service and bias.

## Sources opened

- Syntetos, Babai & Gardner, "Forecasting Intermittent Inventory Demands: Simple Parametric Methods vs. Bootstrapping" (revised manuscript, 18 Feb 2014): https://www.bauer.uh.edu/gardner/docs/pdf/Forecasting%20intermittent%20demand%20R2%20(JBR)%203.pdf (full text, extracted locally)
- Kourentzes, "On Intermittent Demand Model Optimisation and Selection" (submitted version; record lists it as Int. J. Production Economics 156, 180-190): https://eprints.lancs.ac.uk/id/eprint/69640/1/Kourentzes_2013_Intermittent_Optimisation.pdf (full text, extracted locally)
- Makridakis, Spiliotis & Assimakopoulos, "The M5 Accuracy competition: Results, findings and conclusions": https://statmodeling.stat.columbia.edu/wp-content/uploads/2021/10/M5_accuracy_competition.pdf (full text, extracted locally)
- Li, Kang, Petropoulos & Li, "Feature-based intermittent demand forecast combinations: accuracy and inventory implications" (arXiv 2204.08283; a search listing shows another version with a different title): https://ar5iv.labs.arxiv.org/html/2204.08283 (read through the fetch summary)
- Türkmen, Wang & Januschowski, "Intermittent Demand Forecasting with Deep Renewal Processes": https://ar5iv.labs.arxiv.org/html/1911.10416 (summary)
- Prestwich, Rossi, Tarim & Hnich, "Mean-Based Error Measures for Intermittent Demand Forecasting": https://ar5iv.arxiv.org/html/1310.5663 (summary)
- Abstract or record pages only: Babai, Syntetos & Teunter, "Intermittent demand forecasting: An empirical study on accuracy and the risk of obsolescence": https://econpapers.repec.org/RePEc:eee:proeco:v:157:y:2014:i:c:p:212-219 ; Syntetos & Boylan, "On the bias of intermittent demand estimates": https://eprints.lancs.ac.uk/id/eprint/73104 ; Pinçe, Turrini & Meissner, "Intermittent demand forecasting for spare parts: A Critical review": https://ideas.repec.org/a/eee/jomega/v105y2021ics0305048321001225.html

If you paste any of this into a formal document, check the figures against the published versions, and rest the document on your own validation on your own data and on the governance trade-offs (explainability, monitoring, stability).

**Next step for you:** what is your current service level and how is it measured today?
