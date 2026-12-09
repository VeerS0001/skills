# Evaluation and validation strategy (M7)

Plan *how success will be judged*. This module decides metrics, splits and the link to the business outcome. It does not compute anything: running the evaluation, stability and drift diagnostics belong to the Model Evaluation & Validation skill; experiment mechanics belong to the Statistical Analysis & Experimentation skill.

## Contents
1. Principles
2. Metric selection by problem type
3. Metric-to-decision matching
4. Split and validation design
5. Thresholds and cost
6. Baseline comparison
7. Evaluating without labels
8. Online evaluation
9. Linking metrics to business outcomes
10. What to specify in the blueprint

## 1. Principles

1. The metric should reflect **the decision's cost of errors and the capacity to act**, not habit.
2. Evaluation must mimic **how the model will be used**: same population, same timing, same information.
3. **Never evaluate on data the model's development saw**, including through feature design or tuning choices.
4. Always report performance **against a baseline**.
5. A single headline number hides failure modes: plan **segment-level and over-time** views.

## 2. Metric selection by problem type

| Problem type | Candidate metrics | Watch-outs |
|---|---|---|
| Binary classification (rare event) | Precision-recall measures, recall at a precision level, **precision/recall at capacity (top-k)**, lift/gain, cost-weighted loss; ROC AUC for overall ranking | Accuracy is misleading with imbalance; ROC AUC can look good when precision is poor `[Established]` |
| Probability estimates used in decisions | Calibration (reliability plots, calibration error), proper scoring rules (log loss, Brier) | Good ranking does not imply good probabilities |
| Credit scoring | Discrimination (Gini/AUC, KS), calibration, stability over time, bad rate at fixed approval rate | Method details -> Credit Risk and Model Evaluation skills |
| Multiclass / ordinal | Per-class precision/recall, macro averages, confusion matrix, ordinal-aware error | Macro vs micro changes the story under imbalance |
| Regression | MAE, RMSE, error relative to scale; bias | MAPE explodes near zero; RMSE punishes outliers; pick by error cost |
| Forecasting | Scale-free errors, bias, weighted absolute percentage error, probabilistic scores (e.g. pinball/quantile loss) | Compare with seasonal naive; evaluate across the horizon |
| Survival / time-to-event | Concordance, time-dependent discrimination, calibration at horizons | Censoring must be handled in evaluation too |
| Ranking | Gain/lift curves, NDCG-style where relevant, precision at k | Only the top of the list may matter |
| Clustering / segmentation | Stability across samples/time, separation measures, **actionability and business meaning** | There is no ground truth; internal indices alone do not prove usefulness |
| Anomaly detection | Precision at k from analyst review, recall on known cases, alert volume vs capacity | Labels are scarce and biased towards what was previously caught |
| Uplift / causal | Uplift/Qini-type curves, treatment-vs-control incremental outcomes | Requires randomised or well-controlled data |

These are options, not mandates: choose by the decision.

## 3. Metric-to-decision matching

| Decision shape | Metric emphasis |
|---|---|
| Fixed capacity to act (agents, reviewers, budget) | Quality **at that capacity** (precision/recall/lift in the top slice) |
| Probability feeds a cost calculation or pricing | **Calibration** plus proper scoring |
| Accept/reject with a policy cut-off | Performance at the **operating point**, plus stability of the cut-off |
| Rank-ordering for strategy | Discrimination and monotonic bands |
| Costs of FP and FN very different | **Expected cost**, not accuracy |
| Planning on a quantity | Bias and scale-aware error at the **planning granularity** |

## 4. Split and validation design

Choose the split to match how the model is deployed.

| Situation | Design | Why |
|---|---|---|
| Time-dependent outcomes, scoring the future | **Temporal / out-of-time**: train on earlier periods, validate on later, final test on the most recent | Random splits let the model learn the future `[Established]` |
| Multiple rows per entity (account-months, customers) | **Group split** by entity (combine with temporal) | Prevents the same entity appearing on both sides |
| Cohort-based outcomes (vintages) | **Out-of-vintage**: hold out later cohorts | Cohorts differ in policy and environment |
| Forecasting | **Rolling-origin backtest** with horizons matching use | One cut-off is too noisy |
| Small data | Cross-validation within the training period, with time and group respected; keep a final untouched test | Avoid data-hungry holdouts |
| Intervention questions | **Randomised holdout / experiment** | Only way to estimate incremental effect cleanly |

Also plan:
- **Three-way** separation: train / validation (tuning) / test (final, touched once).
- A **recency check**: performance on the most recent period before go-live.
- **Out-of-population checks** if the scored population will differ (e.g. new product, new channel).
- Where label maturity limits recent data, say how recent cohorts will be evaluated (proxy early-warning labels, or wait).

## 5. Thresholds and cost

If decisions use a cut-off, define it from costs, not from convenience. For a **well-calibrated probability** `p` and zero cost for correct decisions, acting is worthwhile when `p > c_FP / (c_FP + c_FN)` `[Established]`, where `c_FP` is the cost of acting unnecessarily and `c_FN` the cost of missing a true case. Capacity constraints can bind first, in which case the threshold is whatever fills the capacity with the best-ranked cases.

State what costs are needed (they come from the business, not from you) and how thresholds will be reviewed over time. Do not invent cost figures.

## 6. Baseline comparison

Specify the baseline(s) (see [solution-ladder.md](solution-ladder.md)) and the **minimum improvement worth acting on**, which should be expressed in business terms and decided by the stakeholders. Where uncertainty matters, ask for confidence intervals or repeated windows so differences are not noise. Do not state a target value unless the user supplied one.

## 7. Evaluating without labels

When ground truth is missing or delayed (fraud, anomalies, segmentation):
- **Proxy labels** (a downstream outcome that correlates with the target), validated on a sample against the real outcome.
- **Analyst review** of a sample of top-ranked and random cases, to estimate precision at k and to find systematic misses.
- **Delayed labels**: plan the lag and evaluate retrospectively as labels mature; use early indicators in between.
- **Backtesting on known historical cases** (be aware of selection: known cases are those that were caught before).
- **Stability and consistency checks** (for segmentation): do segments persist across samples and time; do they differ on things the business cares about?
- **Alert volume vs capacity** as a hard constraint.
- **Precision at review capacity:** precision among the top N cases the team can actually review, with N set by capacity and the cost of a false alarm versus a miss.
- Be explicit that without ground truth, performance claims are **estimates with bias**, and say which direction. State the limits: small reviewed samples give wide uncertainty, recall needs a random reviewed sample, reviewers err, proxies measure something narrower than the target, and cases the old system blocked have no outcome.

## 8. Online evaluation

When the decision's effect matters (not just prediction quality), plan a **randomised holdout, A/B, or phased rollout** with a pre-defined primary outcome, a sufficient sample, and guardrail metrics. Shadow mode and champion-challenger setups test operational behaviour before exposure. Specify the intent; the design belongs to the Statistical Analysis & Experimentation skill.

## 9. Linking metrics to business outcomes

For each metric, say how it connects to the KPI and where it can break (see the reverse check in [translation-chain.md](translation-chain.md)): capacity, adoption, action effectiveness, threshold policy, proxy gap, lag. A technical metric is a *leading indicator* of the KPI, not the KPI.

## 10. What to specify in the blueprint

- Primary metric, with the reason it matches the decision (Decision Card)
- Secondary metrics and segment/over-time views
- Split design with the rationale (Decision Card)
- Baseline and the improvement worth acting on (stakeholder-defined)
- Cost inputs needed for thresholds
- Plan for label maturity and recent periods
- Online evaluation plan if the action's effect must be measured
- What would count as failure, and what would trigger a rethink
- Hand-off: detailed validation, stability and drift diagnostics -> Model Evaluation & Validation; experiment design -> Statistical Analysis & Experimentation
