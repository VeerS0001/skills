# Playbook: delinquency bucket transitions

Read [credit-framing-core.md](credit-framing-core.md) first. This playbook covers predicting how accounts move between delinquency states (roll rates, cures, migrations to default). Modelling methodology for transition and multi-state models goes to the Credit Risk & Financial Modelling skill; this playbook sets up the problem correctly.

## Contents
1. When this applies
2. Reframe the request
3. State space
4. Formulation options
5. Label and timeline design
6. The Markov question
7. Data families
8. Traps specific to transitions
9. Solution ladder notes
10. Evaluation and validation
11. Decision linkage and KPIs
12. Fairness and compliance
13. Hand-offs
14. Questions to ask first
15. Illustrative worked example

## 1. When this applies

"Predict bucket transitions", "roll rates", "migration matrix", "will this account roll to 60+", "forecast delinquency", "how many accounts will be 90+ next quarter", "cure rates by bucket".

## 2. Reframe the request

Two very different needs hide behind the same words:

| Need | Level | Output |
|---|---|---|
| **Portfolio view**: how many accounts and how much balance will be in each bucket in future periods (planning, provisioning inputs, capacity) | Aggregate | Forecast of bucket counts/balances and aggregate roll/cure rates |
| **Account view**: which accounts will worsen or cure (early action, collections prioritisation) | Account | Probabilities of next state per account |

They need different formulations, metrics and data. Ask which; many projects need both, with the account-level model feeding the portfolio view.

## 3. State space

Define explicitly:
- **States:** e.g. current, bucket 1, bucket 2, ..., 90+ (band edges per the user's DPD convention; do not assume).
- **Absorbing or terminal states:** charge-off/default, paid-off, closed, sold. Decide which are absorbing and how an account that leaves is handled (competing outcomes).
- **Observation timing:** daily, month-end snapshot, statement date. A snapshot timing change alters the matrix.
- **Special statuses:** hardship, modification, re-aged accounts; legal/dispute holds.

## 4. Formulation options

| Option | What | Good when | Watch-outs |
|---|---|---|---|
| **A. Portfolio transition matrix (roll-rate) projection** | Estimate the share moving from state i to j per period; project forward | Planning/aggregate forecasts; simple | Assumes stable matrix and Markov behaviour; ignores account heterogeneity and macro shifts |
| **B. Account-level next-state classification** | Multiclass/ordinal model of the state at t+h | Prioritisation; early action | Imbalanced worse transitions; correlated rows |
| **C. Binary targets from the matrix** | "Roll forward (worsen)" or "cure" within horizon | Focused decisions; fewer classes, more events | Loses detail; define carefully |
| **D. Hazard / multi-state / competing-risks (time-to-event)** | Model transition intensities over time | Censoring, variable horizons, multiple end-states | More complex; methodology -> Credit Risk skill |
| **E. Aggregate time-series forecast of bucket balances** | Forecast portfolio totals with macro/seasonal drivers | Top-down planning | Cannot say which accounts |

Typical recommendation: **A as the baseline**, **B or C for account-level action**, **D** when censoring and multiple end-states are central, **E** for top-down checks. Record the choice in a Decision Card with alternatives.

## 5. Label and timeline design

Write a precise sentence, e.g.: "For each account and each month-end snapshot t where the account is in state i (unit: account-snapshot, as-of: t), the target is the state at the next month-end snapshot t+1, using only information recorded on or before t, for accounts not already in an absorbing state." Mark conventions `[Assumption]`.

Points to settle:
- **Horizon:** one period ahead (simple) or multiple periods (error compounds; the path matters).
- **Population:** which starting states are modelled (all, or only 1-29 and 30-59, etc.).
- **Handling accounts that leave:** paid-off or closed accounts have no t+1 state.
- **End-of-data censoring:** the last snapshot has no successor; exclude or flag.
- **Skipped states:** an account may jump from current to 60 DPD if payments or snapshots are missed; check your convention and snapshot gaps.
- **Cure persistence:** defining "cure" as a single month back to current inflates cure and misses re-rolls; define persistence `[Recommendation]`.
- **Point-in-time:** the state at t must be the state as known at t, not as later corrected.

## 6. The Markov question

A matrix approach assumes the next state depends only on the current state (and a stable matrix). In credit this is often too strong `[Hypothesis]`:
- **History matters:** time already spent in a bucket, prior rolls and cures, payment behaviour.
- **Time-inhomogeneity:** seasonality, pay cycles, macro conditions, policy changes and relief programmes shift the matrix.
- **Heterogeneity:** products, vintages and segments have different matrices.

Plan: estimate matrices by **segment and period** at least; add history variables in account-level models; test stability across periods; state clearly when the matrix assumption is a simplification.

## 7. Data families

Monthly (or daily) account snapshots with state, balances, due amounts; payment history and timing; account attributes and vintage; contact and treatment history; hardship/modification flags; bureau/external signals (point-in-time); macro and calendar variables. Verify that snapshots are **point-in-time and complete** (including accounts that later closed).

## 8. Traps specific to transitions

1. **Snapshot timing leakage:** the state at t reflects payments posted after the nominal date, or t+1 information leaks into features.
2. **Survivorship:** panel built only from accounts present at the end.
3. **Overlapping windows and repeated rows:** each account contributes many correlated rows; random splits leak; effective sample size is smaller.
4. **Re-ageing/modifications** mistaken for cures.
5. **Definition drift:** bucket edges, DPD calculation or snapshot date changed.
6. **Rare worst transitions** (e.g. early bucket to default) dominate loss but have few events; accuracy hides them.
7. **Pooling across regimes:** a matrix averaged over benign and stressed periods describes neither.
8. **Absorbing-state mishandling:** treating paid-off as "current" or dropping it silently.
9. **Compounding error** when chaining one-step predictions to multi-step.
10. **Treatment confounding:** collections actions affect transitions; observed roll rates reflect past strategy, not the "natural" process.

## 9. Solution ladder notes

- **L0/L1:** a segmented roll-rate table and simple rules (e.g. trigger actions at specific buckets); often enough for monitoring.
- **L2:** statistical models for transitions (e.g. multinomial/ordinal or hazard-style) with a few interpretable drivers.
- **L3:** tree-based multiclass models if data and event counts allow; test against the matrix baseline out-of-time `[Hypothesis]`.
- **L4:** rarely warranted; sequence models only with long, rich behavioural histories and a clear gap in L3.
- Recommend a baseline of segmented roll rates; add account-level models only where an account-level action exists. Always state the baseline's limit: it assumes a stable transition matrix with next-state-depends-only-on-current-state (Markov) behaviour, so a policy change, seasonality or a regime shift in the training window breaks it. Say whether the question is portfolio level (how many accounts will be in each bucket) or account level (which account will roll), because the baseline answers only the first.

## 10. Evaluation and validation

- **Time-aware splits** by snapshot date, with a gap at least as long as the outcome horizon; hold out later months/vintages.
- **Group by account:** all snapshots of one account on the same side of the split, or the same account appears in training and test (account leakage) and scores measure memory, not skill.
- **Correlated, overlapping snapshots:** consecutive snapshots share history and outcome windows, so the effective sample size is closer to the number of accounts than rows; compare models against that. Compute features as of each snapshot date only.
- **Account-level:** per-transition precision/recall or calibration, log loss for multiclass probabilities, performance on the worst transitions specifically, comparison to the matrix baseline.
- **Portfolio-level:** backtest predicted vs actual bucket counts/balances and roll rates across several rolling origins; error by horizon; bias (systematic over/under-prediction).
- **Stability** across periods and segments; **stress/regime** checks.
- Execution -> Model Evaluation & Validation; transition methodology -> Credit Risk skill.

## 11. Decision linkage and KPIs

| Use | KPI/metric |
|---|---|
| Collections capacity planning | Forecast accuracy of accounts entering each bucket (workload) |
| Early intervention | Share of accounts that would have rolled that are flagged early (at capacity) |
| Provisioning/planning inputs | Calibrated, stable roll and cure rates (methodology and regulation -> Credit Risk skill) |
| Strategy review | Roll rate and cure rate by bucket and segment over time |

Do not state expected improvements; state what must be measured.

## 12. Fairness and compliance

If account-level predictions drive treatment (who gets early outreach or relief), apply the credit-core flags: disparate impact, conduct rules, explainability, vulnerable customers. Aggregate forecasting carries lower individual impact but may feed regulated reporting; confirm governance needs.

## 13. Hand-offs

Credit Risk & Financial Modelling (multi-state/hazard methods, provisioning use); Advanced EDA (snapshot completeness, definition drift, matrices by period); Feature Engineering (behavioural features, time-in-bucket); Machine Learning Engineer (account-level models); Model Evaluation (rolling backtests, stability); Statistical Analysis (strategy tests); MLOps (monthly refresh).

## 14. Questions to ask first

1. Portfolio-level planning or account-level action (or both)?
2. How are DPD, buckets, and snapshot dates defined? Any changes over the history?
3. Which states are absorbing, and how are paid-off/closed/charge-off accounts handled?
4. What horizon matters (next month, next quarter)?
5. What strategy and relief programmes affected past transitions?

## 15. Illustrative worked example (illustrative, not real data)

Three states for a tiny portfolio of 100 accounts currently in "Bucket 1" at month-end t (numbers are invented to show the arithmetic):

| From Bucket 1 at t | Count at t+1 | Share |
|---|---|---|
| Current (cured) | 60 | 60% |
| Bucket 1 (stayed) | 15 | 15% |
| Bucket 2 (rolled) | 25 | 25% |

The 25% is this period's **roll rate** from Bucket 1 to Bucket 2. Questions the blueprint must answer before using it: is the same rate seen in the previous months and by product (stability)? Did a payment holiday or collections push in month t distort it (treatment effect)? Were any of the 100 accounts paid off or closed (competing outcomes)? Is a single-month cure counted as a cure or watched for a re-roll? These are framing decisions, not modelling ones.
