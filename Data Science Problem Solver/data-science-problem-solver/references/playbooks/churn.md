# Playbook: customer churn

## Contents
1. When this applies
2. Reframe the request
3. Define churn
4. Formulation options
5. Prediction vs intervention
6. Data families
7. Traps specific to churn
8. Solution ladder notes
9. Evaluation and validation
10. Decision linkage and KPIs
11. Fairness and compliance
12. Hand-offs
13. Questions to ask first

## 1. When this applies

"Predict churn", "who will leave", "reduce attrition", "retention model", "win-back", "customer lifetime", "why are customers leaving".

## 2. Reframe the request

- **What does the business want?** Fewer customers leaving *profitably*, not a list of likely leavers. The decision is usually "whom to offer something and what".
- **Whom do we care about?** Value-weighted: losing a low-value customer may be acceptable.
- **Why do they leave?** Diagnosis (drivers) and prediction are different tasks; diagnosis may reveal fixable service or product issues (an L0 answer).
- **Can anyone act in time?** A prediction made too late to act on has no value; the **lead time** matters.

## 3. Define churn

| Setting | Definition approach |
|---|---|
| **Contractual** (subscriptions, loans, accounts) | The cancellation or non-renewal event is observed |
| **Non-contractual** (retail, apps) | Churn is *inferred* from inactivity; the inactivity threshold is a modelling choice |
| **Voluntary vs involuntary** | Customer chose to leave vs payment failure or forced closure; different drivers and actions |
| **Partial churn** | Reduced usage/downgrade rather than full exit |

For each, write: unit (customer-period), as-of date, horizon (churn within the next N days/months), inactivity rule (non-contractual), exclusions (already churned, new customers still in onboarding), and the **minimum lead time** needed to act. Mark choices `[Assumption]`; the definition drives the base rate and the project.

## 4. Formulation options

| Option | When | Note |
|---|---|---|
| Binary classification (churn within horizon) | Fixed horizon, simple action | Needs a defined as-of and horizon |
| Survival / time-to-event | Variable timing, censoring (customers still active) | Handles censoring; gives hazard over time |
| Customer value x churn risk | Prioritising effort | Needs value estimates from the business |
| Uplift / treatment-effect | Choosing whom to offer retention incentives | See below |
| Diagnostic analysis | "Why are customers leaving?" | May suggest L0 fixes |

## 5. Prediction vs intervention

A churn-risk model ranks customers by likelihood of leaving, but the retention action is valuable only for customers who would **stay because of it** (persuadables). High-risk customers may be: lost regardless (lost causes), annoyed by contact (do-not-disturb), or would have stayed (sure things). Offers to the wrong groups waste money or accelerate churn (Concept Note 7).

Plan: use churn-risk ranking as the first step and a baseline; measure incremental retention with a randomised control group before claiming impact; consider uplift methods once treatment-control data exists (design -> Statistical Analysis; methods -> Machine Learning Engineer). Verdict: "prediction first, intervention testing required".

## 6. Data families

Subscription/account attributes and tenure; usage and engagement trajectories; transactions and value; billing and payment events; service interactions and complaints; product and plan changes; competitor/market context; survey or sentiment data where available; prior offers and responses.

## 7. Traps specific to churn

1. **Leakage via the exit process:** cancellation requests, closure flags, final-bill fields, "retention call" tags recorded close to or after the decision. Distinguish a legitimate early signal (known before the as-of date with enough lead time) from the event itself.
2. **Insufficient lead time:** the model flags customers one day before they leave.
3. **Survivorship:** analysing only current customers.
4. **Inactivity-threshold artefacts:** a different threshold changes who counts as churned.
5. **Right-censoring:** recent customers have not had time to churn.
6. **Confusing correlation with cause:** drivers of churn are not necessarily levers.
7. **Past offers confound the data:** customers who received offers differ from those who did not.
8. **Random split** on time-dependent behaviour.
9. **Evaluating accuracy** on an imbalanced outcome.
10. **Ignoring value:** retaining unprofitable customers.

## 8. Solution ladder notes

- **L0/L1:** engagement-drop rules, tenure/renewal-date triggers, service-failure alerts, simple scorecards. Often a useful baseline.
- **L2:** survival or logistic-style models with interpretable drivers; useful for diagnosis.
- **L3:** tree-based models for prediction when many behavioural signals exist; empirical check against L1/L2 out-of-time.
- **Uplift:** only with valid treatment-control data.
- **L4:** sequence/deep models rarely justified unless rich event streams and a demonstrated gap.

## 9. Evaluation and validation

- **Out-of-time** with the as-of/horizon respected; group by customer.
- **Top-k/lift at the retention programme's capacity** (offers affordable, agents available).
- **Calibration** if risk feeds value-at-risk calculations.
- **Incremental effect** via randomised control for any retention action.
- **Segment views** (plan, tenure, region, value tier) and stability over time.
- Baseline comparison against the rule-based triggers.

## 10. Decision linkage and KPIs

Retention rate, churn rate by segment, net revenue retention, incremental retention from the programme, cost per saved customer, offer cost vs customer value, time-to-act. Say what is needed to estimate value (customer value, offer costs, baseline retention) and do not state expected results.

## 11. Fairness and compliance

If offers or service levels vary by predicted risk or value, check disparate treatment, consumer-protection rules on pricing and offers, and data-protection constraints on behavioural data. Confirm with legal/compliance.

## 12. Hand-offs

Advanced EDA (cohort retention, definition checks); Statistical Analysis & Experimentation (control groups, incrementality); Feature Engineering (engagement trajectories, leakage control); Machine Learning Engineer (survival/uplift/classification); Model Evaluation (lift at capacity, stability); Business Problem Solving & AI Consulting (value and ROI case); MLOps (scoring cadence).

## 13. Questions to ask first

1. What action will follow a churn flag (offer, outreach, product change), and how much lead time does it need?
2. How is churn defined (contractual, inactivity rule, voluntary vs involuntary)?
3. Which customers matter most (value tiers)?
4. What retention actions were used before, and is there any untreated comparison group?
5. What data covers the period before departure, and how far back?
