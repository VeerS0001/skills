# Problem formulation (M2)

Turn a business problem into a precise analytical problem: what is predicted, for whom, as of when, over what horizon, judged how.

## Contents
1. Choosing the problem type
2. Anatomy of a target definition
3. The timeline
4. Prediction vs intervention
5. Common mis-formulations
6. Formulation checklist

## 1. Choosing the problem type

Start from **how the output will be used**, not from the data.

| Output the decision needs | Typical formulation | Notes |
|---|---|---|
| A yes/no call or probability of an event | Binary classification (probability estimation) | Define the event and window precisely; ask whether probability or just a ranking is needed |
| One of several categories | Multiclass / multilabel classification | Check whether categories are ordered (ordinal) or states in a process (multi-state) |
| A quantity (amount, count, duration) | Regression / count model | Check skew, zeros (hurdle/zero-inflated), censoring |
| Time until an event, with incomplete follow-up | Survival / time-to-event | Handles censoring that naive classification mishandles; competing risks when several end-states exist |
| A ranked list to work through under limited capacity | Ranking / propensity scoring | Evaluate at capacity, not overall |
| Values over future time | Forecasting (time series, hierarchical, probabilistic) | Horizon must match the decision's lead time |
| Groups for differentiated treatment | Clustering / segmentation | Only worth doing if segments get different actions |
| Rare unusual cases, often without labels | Anomaly detection | Evaluation needs analyst review or proxy labels |
| Best allocation or schedule under constraints | Optimisation / prescriptive | Often needs a predictive model as an input, but the output is a plan |
| "What happens if we act / who changes if treated" | Causal inference / uplift / experimentation | Predictive models alone cannot answer this |
| Text, documents, conversation | NLP / LLM-based | Route to Generative AI skills for design |
| None - a rule, report or process change is enough | No model | A valid, often best answer |

Decision aid, in order:
1. Does the decision depend on *understanding what changes if we act*? -> causal/uplift/experiment.
2. Is the output a plan under constraints? -> optimisation, possibly with a predictive input.
3. Is there a known outcome label (even delayed)? -> supervised; else unsupervised/anomaly/proxy.
4. Is time central (trend, seasonality, time-to-event)? -> forecasting or survival.
5. Would a simple rule or report do? -> do that first.

## 2. Anatomy of a target definition

Every supervised target needs all of these written down. Missing one is the usual root cause of a project that "works in the notebook and fails in production".

| Element | Question to answer | Example (illustrative) |
|---|---|---|
| **Unit of analysis** | One row is what? | A loan; an account-month; a customer-week |
| **Event definition** | What exactly counts as the event? | "90+ days past due at any point" vs "charge-off" |
| **Prediction time (as-of date)** | At what moment is the prediction made? | Application date; statement date; day of the month |
| **Observation window** | What history may be used as inputs? | The 6 months before the as-of date |
| **Outcome (performance) window / horizon** | How long after the as-of date do we watch for the event? | The 12 months after origination |
| **Label maturity** | By when is the label final? | A 12-month window needs 12 months of elapsed time |
| **Population / exclusions** | Who is eligible to be scored and labelled? | Exclude accounts already in default at the as-of date |
| **Censoring and competing outcomes** | What if the unit leaves or is incomplete? | Prepaid early; closed; still too young |

Write the target as a single sentence that contains all of the above, e.g.: "For each active account on its statement date (unit, as-of), predict whether it will reach 90+ DPD within the following 6 months (event, horizon), among accounts not already delinquent (population), using only information available on the statement date (observation), labelled only for statement dates at least 6 months old (maturity)."

## 3. The timeline

Draw it. Most leakage and window errors become obvious on a timeline.

```
 past ----------------------------- as-of date ---------------------------- future
 |<------ observation window ------>|T|<-------- outcome window / horizon -------->|
        features computed from here   ^   label computed from here
                                  prediction is made
```

Rules:
- Features may use only information that existed **at or before** the as-of date, *as it was recorded then* (not as later corrected).
- The label uses only information **after** the as-of date.
- A row is labelled only if its full outcome window has elapsed (otherwise it is censored: handle it explicitly).
- If the data is refreshed or restated later, check that what you have is a **point-in-time** snapshot, not the latest state.

## 4. Prediction vs intervention

Ask: "Will anyone *act* on this prediction, and does the action change the outcome?"

- **Prediction** answers "who is likely to have outcome Y". Right when the action is allocation of fixed attention to risk (underwriting, monitoring) or when the action does not alter the outcome being predicted.
- **Intervention** answers "for whom does action A change outcome Y". Right when you are choosing *whom to treat* (retention offers, collection contacts, discounts).

Why it matters: a model of "likely to churn" ranks highly the customers who are leaving and also those who are doomed or would stay anyway; spending on them can be wasted. The valuable customers to treat are the *persuadables*. Likewise "likely to pay" includes people who would pay without contact.

If the decision is "whom to treat", plan for: a randomised or well-designed holdout to measure incremental effect (Statistical Analysis skill), and consider uplift/causal methods (flag to the ML Engineer skill). If historical treatment was not random, say so: the observed relationship between treatment and outcome is confounded by who was selected.

Document the verdict in the formulation: "Prediction problem", "Intervention problem", or "Prediction as a first step, intervention testing as the second".

## 5. Common mis-formulations

| Mis-formulation | Why it fails | Better framing |
|---|---|---|
| Predicting "churn" when the need is retention ROI | Ranks by risk, not by treatability | Uplift/treatment-effect or experiment |
| Binary classification of a continuous quantity at an arbitrary cut-off | Throws away information; the cut-off moves with policy | Model the quantity; apply the policy threshold afterwards |
| Forecasting sales when the decision is stocking | Sales are censored by stock-outs; demand is what is needed | Demand estimation with censoring awareness |
| Predicting an outcome that is not actionable | Nobody can do anything | Re-select the target around the decision |
| Clustering with no action attached | Segments that nobody treats differently | Start from the action; define segments by response or need |
| Treating all unlabelled as negative | Unlabelled includes "not yet known" | Proper label maturity; positive-unlabelled thinking |
| Random split for time-dependent outcomes | Leaks the future into training | Out-of-time validation |
| Target uses information from after the as-of date | Leakage | Rebuild target and features from the timeline |
| Including already-affected units in the population | Trivial predictions (already delinquent, already churned) | Exclusion criteria at the as-of date |
| Using a proxy label without checking it matches the aim | Optimises the proxy (Goodhart) | Validate proxy against the real outcome on a sample |

## 6. Formulation checklist

- [ ] The decision and action are named
- [ ] Problem type chosen from how the output is used, with alternatives considered
- [ ] Unit, event, as-of date, observation window, outcome window, maturity, population written as one sentence
- [ ] Timeline drawn; no feature crosses the as-of date
- [ ] Censoring and competing outcomes addressed
- [ ] Prediction vs intervention verdict stated
- [ ] Target validated as a proxy for what the business wants
- [ ] The label is obtainable (now or soon) with enough positive events to be useful
