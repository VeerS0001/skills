# Playbook: predicting loan defaults

Read [credit-framing-core.md](credit-framing-core.md) first. This playbook applies it to default prediction. Stop at framing; modelling methodology goes to the Credit Risk & Financial Modelling skill.

## Contents
1. When this applies
2. Reframe the request
3. Variants
4. Target definition decisions
5. Population and selection bias
6. Data families
7. Traps specific to default prediction
8. Solution ladder notes
9. Evaluation and validation
10. Decision linkage and KPIs
11. Prediction vs intervention
12. Fairness and compliance
13. Hand-offs
14. Questions to ask first
15. Illustrative Quick Take

## 1. When this applies

"Predict who will default", "build a PD model", "score applicants", "identify risky loans", "reduce losses", "improve approvals". If the request is about *current delinquent accounts* (collections), use the collections playbook; if about movement between delinquency states, use the delinquency-transition playbook.

## 2. Reframe the request

"Predict defaults" is not yet a problem. Establish:
- **Which decision?** Approve/decline, pricing, limit, monitoring, or provisioning. Each implies a different target, window and metric.
- **Which stage?** Application (no repayment history) vs existing accounts (behavioural).
- **What improvement?** Fewer losses at the same volume, more volume at the same losses, or better pricing.
- **What is the baseline?** Existing policy rules or scorecard.

## 3. Variants

| Variant | Information | Notes |
|---|---|---|
| Application PD | Application + point-in-time bureau data | Most exposed to selection bias; population = TTD |
| Behavioural PD | Repayment and usage history | Rich signal; feedback from past actions |
| Early-warning | Recent behaviour and external signals | Target is an early distress state, with a rate-vs-lead-time trade-off |
| Portfolio-level loss forecasting | Aggregated | Different problem: forecasting; macro scenarios; hand off |

## 4. Target definition decisions

Each is a Decision Card candidate.

1. **Default definition** (DPD threshold, charge-off, composite). Choose deliberately; state the alternatives and why. A lower DPD threshold gives more events (helpful when positives are few) but more cures and a different business meaning.
2. **"Ever" vs "at"** the end of the window.
3. **Performance window** (e.g. months after booking) and **observation point**. Illustrative sentence: "For each booked loan, at origination, predict whether it reaches 90+ DPD at any point within 12 months on book, using data available at application." Mark all parameters `[Assumption]` until confirmed.
4. **Matured-only labelling** and handling of recent vintages.
5. **Competing outcomes** (prepayment, closure): censored, non-default, or separate state.
6. **Indeterminates**: include, exclude or relabel.
7. **Unit:** loan vs customer (multiple loans per customer).

## 5. Population and selection bias

- State training population (booked) vs scoring population (TTD). The gap is the main structural weakness of application models.
- Past cut-offs removed whole risk bands from the data; the model cannot learn what it never observed `[Established]`.
- Overrides and cherry-picking introduce hidden drivers.
- Mitigation menu: reject inference methods (Credit Risk skill), exploration slice (only if business and compliance permit), restricting the scope of claims to the observed range, using bureau outcomes for declined applicants where legally and practically available.
- Be explicit that performance on approved accounts overstates performance on TTD.

## 6. Data families (not engineered features)

Application data; bureau data (**point-in-time**); account/product attributes; (for behavioural) payment history, utilisation, limit changes, delinquency history; alternative data where consented; macro/segment context. For each: available at decision time in production? permitted for this use? stable over time?

## 7. Traps specific to default prediction

1. Features recorded after booking used for an application model (leakage).
2. Bureau attributes refreshed after the as-of date.
3. Training only on one vintage or economic regime.
4. Recent loans labelled "good" because the window has not elapsed.
5. Random split with correlated rows (same customer, overlapping vintages).
6. Prepayment treated as "good" without noticing it removes high-risk accounts' future.
7. Reporting AUC-type discrimination alone when probabilities feed pricing or provisioning.
8. Excluding indeterminates silently, sharpening apparent performance.
9. Using a proxy default definition that differs from the one finance or regulation uses.
10. Evaluating only on approved accounts.

## 8. Solution ladder notes

- **L0/L1:** policy rules; bureau-score cut-offs; judgemental scorecard. Always the baseline.
- **L2:** interpretable statistical models are the standard in many lending contexts for explainability and governance `[Established]`.
- **L3:** gradient-boosted trees can add predictive power; whether the lift justifies the explainability and governance cost is empirical and depends on the setting `[Hypothesis]`. If this choice is pivotal, use an R1 lookup rather than asserting.
- **L4:** rarely warranted for tabular application data; consider only for unstructured data.
- Recommend a path: L1/L2 baseline first; L3 as a candidate that must show a material, out-of-time gain; explainability requirements decide.

## 9. Evaluation and validation

- **Out-of-time / out-of-vintage** holdouts with grouping by customer.
- **Discrimination** (e.g. rank-ordering measures) **and calibration** when probabilities are used.
- **Operating-point views:** bad rate at fixed approval rate, or approval rate at fixed bad rate; both versus baseline.
- **Stability** across vintages and over time; **segment** views (thin-file, product, channel).
- Recent-period check; and acknowledge the TTD gap.
- Execution -> Model Evaluation & Validation skill.

## 10. Decision linkage and KPIs

| Decision | KPI examples |
|---|---|
| Approval cut-off | Bad rate at target volume; approval rate at target loss |
| Pricing/limits | Risk-adjusted return (needs LGD/EAD and pricing inputs -> Credit Risk skill) |
| Early actions | Cure/prevented-default rate among flagged accounts |

Do not state expected loss reductions; say what is needed to estimate them (baseline loss rate, volumes, LGD/EAD, expected change from a backtest or pilot).

## 11. Prediction vs intervention

Mostly prediction. But pricing and limit decisions change borrower behaviour and selection (adverse selection, moral hazard), so a model's accuracy under the old policy may not hold under the new one `[Hypothesis]`. Treat large policy changes as requiring monitoring and, where possible, controlled rollout.

## 12. Fairness and compliance

Adverse-action and reason-code needs; protected attributes and proxies; fair-lending style obligations; alternative-data consent; model governance and independent validation. Flag and confirm with compliance; see the core file.

## 13. Hand-offs

Credit Risk & Financial Modelling (PD methods, reject inference, calibration); Advanced EDA (population and vintage profiling); Model Evaluation (stability, calibration); Statistical Analysis (any experiment); MLOps (monitoring).

## 14. Questions to ask first

1. Application or behavioural; which decision does the score feed?
2. Default definition and window currently used?
3. Past policy and overrides; was there a cut-off?
4. History length; matured events; economic conditions covered?
5. Baseline scorecard/rules and explainability requirements?

## 15. Illustrative Quick Take (excerpt; all parameters are assumptions)

> **Reframe:** the real decision is the approval cut-off for new applicants, so this is an application-stage PD problem scored on through-the-door applicants but trainable only on booked loans.
> **Formulation `[Assumption]`:** unit = booked loan; event = 90+ DPD at any point within 12 months on book; as-of = application date; population = booked loans from matured vintages.
> **Biggest risk:** selection bias; the model never saw outcomes for the previously declined band, so claims must be limited to the observed range.
> **Approach `[Recommendation]`:** L1/L2 baseline first; test whether a tree-based model gives a material out-of-vintage gain.
> **Next step:** confirm default definition and past cut-offs; then hand framing to the Credit Risk skill.
