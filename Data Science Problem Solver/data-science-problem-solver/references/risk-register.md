# Risk register (M6)

Identify what can go wrong *before* implementation. Tailor each risk to the problem at hand: a generic list of risks is a checklist, not an assessment. For every risk that applies, state how it arises *here*, how it would show up, and what mitigates it.

## Contents
1. How to use this register
2. Risk catalogue
3. Fairness, compliance and privacy flag
4. Operational and adoption risks
5. Output format

## 1. How to use this register

1. Walk each category below and keep only risks that plausibly apply.
2. Make each specific: name the field, process or population involved.
3. Rate qualitatively: likelihood (L/M/H) and impact (L/M/H). Do not invent probabilities.
4. Attach a mitigation and an owner skill or team.
5. Put at least one problem-specific leakage or bias risk in every blueprint (Standard and Full).
6. Tag claims honestly: a risk you infer is a `[Hypothesis]` until checked.

## 2. Risk catalogue

### Data leakage
Information from outside the prediction-time world enters training.

| Type | How it arises | Warning signs | Mitigation |
|---|---|---|---|
| **Target leakage** | A feature is a consequence or proxy of the outcome (e.g. "collections call outcome" used to predict repayment; "account closed" used to predict churn) | Suspiciously high performance; a single dominant feature that is recorded late | Timeline audit; point-in-time features; remove post-as-of fields |
| **Temporal leakage** | Future data influences training or validation (random split on time-dependent data; features aggregated over a window that crosses the as-of date) | Large gap between random-split and out-of-time performance | Out-of-time validation; strict as-of cut-offs |
| **Train/test contamination** | The same entity or near-duplicate appears on both sides; preprocessing fitted on all data | Optimistic results that collapse in production | Group splits; fit transformations on training only |
| **Label leakage via process** | A field is populated *because* of the outcome (e.g. a "reason for default" code) | Field populated only for positives | Check availability at prediction time per field |
| **Tuning leakage** | Repeated peeking at the test set while choosing features/models | Test performance improves with each look | Untouched final test; limited experiments |

### Selection and sampling bias
- **Approved-only / reject inference gap:** the model sees only those previously approved, but will score everyone applying.
- **Contacted-only / treated-only:** outcomes of untreated units are unknown; apparent effectiveness is inflated by who was chosen.
- **Survivorship:** only units that persisted are in the data.
- **Non-response / investigation bias:** labels exist only where someone looked.
- **Unrepresentative period:** training in an unusual economic or seasonal regime.
Mitigations: state the population gap; use reweighting, reject-inference approaches, randomised holdouts, scope restriction, or broader data; evaluate on the scoring population when possible.

### Label problems
- Immature labels (outcome window not elapsed) bias towards "good".
- Noisy or delayed labels (chargebacks, adjudications).
- Definition drift (the event was defined differently over time).
- Proxy mismatch (the target is not what the business wants; Goodhart effects once optimised).
Mitigations: label maturity rules; label audits on samples; stable definitions; validate proxies.

### Class imbalance
Rare events make accuracy meaningless and some metrics unstable.
Mitigations: metrics suited to imbalance (precision/recall at capacity, calibration); stratified sampling in validation; sampling/weighting choices evaluated carefully (they distort probabilities, so recalibrate if probabilities are used); ensure enough positive events per segment.

### Overfitting and instability
- Too few positive events for the model complexity.
- Many candidate variables, high-cardinality fields.
- Results differ widely across windows (instability).
Mitigations: simpler models; regularisation; fewer features; rolling validation; stability checks; confidence intervals.

### Non-stationarity, drift and feedback loops
- Customer behaviour, policy, product mix and economy change.
- Model-driven actions change the data the next model sees (e.g. who gets approved or contacted).
- Fraudsters adapt.
Mitigations: monitoring plan (hand-off to MLOps and Model Evaluation); retraining triggers; champion-challenger; keep a random exploration/holdout slice where feasible; log decisions and outcomes.

### Explainability and trust
- Need for reason codes, audit trails, or stakeholder understanding.
- Black-box resistance from operators.
Mitigations: choose the rung with required transparency; post-hoc explanation where appropriate (a ML Engineer skill topic); involve operators early.

### Scalability and performance
- Latency, volume, cost to serve, data refresh frequency.
Mitigations: state operating constraints up front (batch vs real time) and hand off to MLOps.

## 3. Fairness, compliance and privacy flag

Lightweight, not legal advice. Raise this whenever outputs affect decisions about people (credit, collections, pricing, hiring, fraud flags, eligibility).

Check and flag:
- **Protected attributes** and their **proxies** (location, name, device, school, certain behaviours) may create disparate impact even if not used directly.
- **Outcome disparities** across groups: plan a fairness assessment (what to compare, across which groups, with whom to review).
- **Explanation requirements**: adverse-action or reason-code obligations may apply to credit-type decisions.
- **Conduct and contact rules** for collections and marketing (contact times, frequency, channel, vulnerable customers).
- **Privacy and data protection**: personal data, consent, purpose limitation, retention, cross-border transfer.
- **Model governance**: documentation, validation independence, approval processes common in regulated settings.

How to write it: name the concern, say requirements depend on jurisdiction and product and need confirmation from compliance/legal, and carry the item into the roadmap as a checkpoint. Do not assert specific legal requirements unless the user has stated them or you have verified a source (see [evidence-protocol.md](evidence-protocol.md)).

## 4. Operational and adoption risks

| Risk | Example | Mitigation |
|---|---|---|
| No owner for the model | Nobody retrains or monitors | Name owner and process in the roadmap |
| Output not actionable | Score produced but no workflow consumes it | Define the consumer and the action first (M1) |
| Low adoption | Operators override or ignore | Early involvement; explanations; pilot with feedback |
| Data not available in production | Training field absent at scoring time | Point-in-time check; confirm production feeds |
| Capacity mismatch | More alerts than reviewers | Size thresholds to capacity |
| Pilot cannot show impact | KPI lags months behind | Choose leading indicators; plan a long enough read |
| Scope creep | Extra models and features | Traceability check against the Translation Chain |

## 5. Output format

Present the risks as a concise table, most important first. Aim for 5-10 risks, tailored.

| # | Risk | How it arises here | Likelihood / Impact | Mitigation | Owner (skill/team) |
|---|---|---|---|---|---|
| 1 | Target leakage via post-contact fields | "Promise-to-pay" flag recorded after outreach | M / H | Build features only from data before the as-of date; audit each field | Feature Engineering |

Close the section with **limitations identified before implementation**: what this blueprint cannot tell you yet and which data or tests would close the gap.
