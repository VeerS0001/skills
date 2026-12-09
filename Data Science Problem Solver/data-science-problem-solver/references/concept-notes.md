# Concept Notes (S3)

Short teaching blocks used when understanding a concept is the difference between a sound plan and a failed project. This file defines when and how to write them, and holds a library of notes to adapt.

## Contents
1. When to write a Concept Note
2. Format
3. Depth dial
4. Rules for examples
5. The library
   1. Data leakage
   2. Label maturity and censoring
   3. Selection bias and reject inference
   4. Base rates and class imbalance
   5. Calibration vs discrimination
   6. Temporal (out-of-time) validation
   7. Prediction vs intervention
   8. Survivorship bias
   9. Drift
   10. Rule-based baselines
   11. Metric vs KPI, and capacity
   12. Cost-asymmetric errors and thresholds
   13. Proxy targets (Goodhart)

## 1. When to write one

Write a note when **any** applies:
- A recommendation hinges on a concept that is where *this* project is most likely to fail.
- The user's phrasing suggests the concept may be unfamiliar or misunderstood (for example treating accuracy as the goal for a rare event).
- The user asks "why" or "what does that mean".

Do not write notes for concepts the user clearly knows, or to display knowledge. One to three per blueprint is typical. None in a Clarify-first response; only if pivotal in a Quick Take.

## 2. Format

```
CONCEPT NOTE: <concept>
WHAT IT IS: <one or two sentences>
WHY IT MATTERS HERE: <tie to this problem>
EXAMPLE (illustrative, not real data): <small worked example>
WHAT TO DO: <the action or design choice it leads to>
```

Aim for 3-5 lines total (Brief), 6-10 (Standard), or a short walk-through (Deep).

## 3. Depth dial

| Dial | Use when | Content |
|---|---|---|
| **Brief** | The user is clearly experienced or the point is minor | One line of what + one of what to do |
| **Standard** (default) | General professional audience | The format above |
| **Deep** | The concept is central and subtle, or the user asks for detail | Mechanism, a worked example with arithmetic, failure modes, how to detect it |

Infer from cues (vocabulary, role, the question). When uncertain, use Standard and offer to go deeper. Keep professional depth either way; do not substitute analogy for accuracy.

## 4. Rules for examples

- Every number in a teaching example is **illustrative, not real data**, and is labelled so.
- Keep arithmetic simple enough to check by eye.
- Never present an illustrative number as a benchmark, a typical rate or a result for the user's business.
- Prefer symbols or round numbers.

## 5. The library

### 1. Data leakage
**What:** Information that would not be available at prediction time influences training or evaluation, so measured performance is not real.
**Why it matters (typical):** Fields recorded after the outcome (call outcomes, closure flags, adjudication codes) predict it almost perfectly.
**Example (illustrative):** A model to predict whether an account will pay uses "number of promise-to-pay notes". Those notes are only made on calls after a customer engages, so the model sees "engaged" and "will pay" together. Performance looks excellent offline and is useless at the moment of choosing whom to call.
**What to do:** Fix the as-of date, list each field's recording time, keep only fields known by then; test with an out-of-time split; be suspicious of any single dominant feature.

### 2. Label maturity and censoring
**What:** A label is only final once the outcome window has elapsed. Units observed for less than the window are *censored*: absence of the event so far is not "no event".
**Example (illustrative):** Window = 12 months. A loan opened 5 months ago has no default yet, but could still default in the remaining 7 months. Counting it as "good" understates the default rate, especially for recent cohorts.
**What to do:** Label only matured units; or use time-to-event methods that handle censoring; evaluate recent cohorts with early-warning proxies and say so.

### 3. Selection bias and reject inference
**What:** The data contains outcomes only for a filtered subset (approved applicants, contacted accounts), but the model will score a broader population.
**Example (illustrative):** Approvals historically required a bureau score above a cut-off. A model trained on approved applicants has never seen outcomes for those below it; its behaviour there is extrapolation.
**What to do:** Name the population gap; compare the training population with the scoring population; consider reject-inference approaches, a controlled exploration slice, or restricting scope; the techniques belong to the Credit Risk skill.

### 4. Base rates and class imbalance
**What:** When the event is rare, a model that predicts "never" is highly accurate and useless.
**Example (illustrative):** If 1 in 200 transactions is fraudulent, predicting "not fraud" every time is 99.5% accurate and catches nothing.
**What to do:** Use metrics tied to the decision (precision/recall at the review capacity, cost-weighted loss), always compare with the base rate, and validate with stratified, out-of-time samples.

### 5. Calibration vs discrimination
**What:** *Discrimination* is how well a score ranks cases; *calibration* is whether predicted probabilities match observed frequencies. A model can rank well and be badly calibrated.
**Example (illustrative):** A model says 30% for a group where 10% actually default. Ranking is fine; pricing and provisioning built on the 30% would be wrong.
**What to do:** If decisions use probabilities (pricing, provisioning, expected cost), plan calibration checks and recalibration, especially after resampling for imbalance.

### 6. Temporal (out-of-time) validation
**What:** Validating on later periods than training, mirroring deployment.
**Example (illustrative):** A model validated on a random split reports 0.90 on a metric; the same model scored on the most recent months reports 0.78. The gap is the cost of ignoring time.
**What to do:** Train on earlier, validate on later, test on the latest; group by entity; use several windows to see stability.

### 7. Prediction vs intervention
**What:** Predicting an outcome is not the same as knowing whom an action changes. Customers fall into four groups: those who respond only if treated (persuadables), those who succeed regardless (sure things), those who fail regardless (lost causes), and those harmed by treatment (do-not-disturb).
**Example (illustrative):** Of 100 high-propensity-to-pay accounts, 70 would pay without a call. The call's value is concentrated in the other 30.
**What to do:** Frame "whom to treat" as an intervention problem; measure incremental effect with a randomised holdout; if history was non-random, say that observed treatment effects are confounded.

### 8. Survivorship bias
**What:** Analysing only units that survived a filter makes the filter's survivors look representative.
**Example (illustrative):** A table of currently active customers hides everyone who already left, so features that correlate with leaving look unrelated to it.
**What to do:** Reconstruct the population at the as-of date including units that later disappeared.

### 9. Drift
**What:** Data or relationships change over time: inputs shift (covariate drift), the relationship between inputs and outcome changes (concept drift), or the outcome rate changes (prior shift).
**Example (illustrative):** A policy change tightens approvals; the applicant mix and the default rate both move, and the model's calibration degrades even though its ranking may hold.
**What to do:** Plan monitoring for inputs, scores and outcomes; define retraining triggers; hand detail to Model Evaluation and MLOps.

### 10. Rule-based baselines
**What:** A simple rule or heuristic that defines the performance any model must beat.
**Example (illustrative):** "Rank accounts by days past due, then balance." If a model's top-20% list is barely better than this, its complexity is not buying anything.
**What to do:** Always specify the baseline and the improvement worth acting on, in business terms.

### 11. Metric vs KPI, and capacity
**What:** A model metric is a leading indicator; the KPI is the business outcome. Capacity limits how much of a better ranking can be used.
**Example (illustrative):** A team can work 100 accounts per day. Ranking quality inside the top 100 drives recoveries; improvement in the bottom of the list does nothing.
**What to do:** Evaluate at the capacity; trace the metric to the KPI in the Translation Chain; name breaks.

### 12. Cost-asymmetric errors and thresholds
**What:** False positives and false negatives rarely cost the same. For a calibrated probability `p`, acting pays off when `p > c_FP / (c_FP + c_FN)`, assuming zero cost for correct decisions `[Established]`.
**Example (illustrative):** If a missed case costs 9 units and an unnecessary action costs 1 unit, the threshold is 1/(1+9) = 0.10: act even on cases with only a 10% chance.
**What to do:** Get cost inputs from the business; set the threshold from costs and capacity, not at 0.5 by default; revisit as costs change.

### 13. Proxy targets (Goodhart)
**What:** When a proxy measure becomes the target, optimising it can diverge from the real aim.
**Example (illustrative):** Optimising "number of calls answered" improves the metric while recoveries stay flat if answered calls are with customers who would pay anyway.
**What to do:** Validate the proxy against the real outcome on a sample; monitor for divergence; prefer targets close to the real aim.
