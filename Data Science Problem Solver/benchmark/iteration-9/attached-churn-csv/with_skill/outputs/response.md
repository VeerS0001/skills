**Executive summary.** Your file is good for a first look but not yet for a churn model: it has 60 customers, one row each, and no "as of" date, so it cannot show what a customer looked like *before* they left. My recommendation is to start with a simple retention rule and a diagnosis of why people cancel, collect a proper monthly history in parallel, and only then build a risk model. The main risk is leakage: some columns are filled in by the cancellation itself. The next step is to decide what action a churn flag will trigger.

Tags: `[Stated]` you told me, `[Verified]` seen in customers.csv, `[Established]` standard practice (not looked up here), `[Assumption]`, `[Hypothesis]`, `[Recommendation]`, `[Open]`.

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| Fewer subscribers leaving, profitably | Whom to offer a retention action, and what | Who is likely to cancel in the next N days, and who would stay *because* of an offer? | Rule baseline, then risk model, then a randomised test | Lift among the top customers the team can actually contact; incremental retention from the test | Monthly churn rate, retained revenue, cost per saved customer |

## What I saw in the file (light read only, not profiling)

- `[Verified]` customers.csv: 60 rows, unique `customer_id`, so grain is one row per customer. `churned` = 1 for 23 rows; every churned row has a `cancel_date` (2024-01-10 to 2024-12-06) and a `cancellation_reason`. Signups run from 2021-01 to 2024-12.
- `[Verified]` There is no snapshot date, and `tenure_months` does not reconcile with `signup_date` and `cancel_date` for most rows I checked (so I do not know what it measures).
- `[Verified]` `cancel_date` and `cancellation_reason` exist only for churners. They are the outcome, not predictors.
- `[Verified]` `support_tickets_90d` and `last_login_days_ago` have no date attached, so for churners I cannot tell whether they were measured before or after the cancellation.
- `[Verified]` Some customers signed up in late 2024 and have a cancel date in 2024, so the file mixes people with very different time at risk.

Gate 2 data verdict (provisional, based on this one file): **Conditional Go for diagnosis, No-Go for a prediction model yet.** Sixty rows is too few to train and honestly test a model, and a single snapshot cannot support a before-the-event view. Real profiling of the file belongs to a data-profiling pass.

## Assumptions I'm making
`[Stated]` it is a subscription business, so churn is contractual (a cancellation is observed). `[Assumption]` the action is a retention offer or outreach by a limited team, and churn here means voluntary cancellation. `[Open]` what action follows a flag, how much lead time it needs, and how many customers the team can contact per month. Those answers change the metric and threshold, so please give me one if you can.

## DECISION CARD 1: Target definition
- **RECOMMENDATION:** One row per customer per month-end. Label = 1 if the customer cancels within the next 30 days (or whatever lead time your action needs), excluding customers already cancelled and those still in onboarding. `[Recommendation]`
- **WHY IT FITS:** The current file has only "ever churned", which mixes customers observed for very different lengths of time. A dated snapshot with a fixed horizon is what a flag can act on. `[Established]`
- **ALTERNATIVES:** "Churned yes/no" as in the file -> ignores time at risk and encourages leakage. Time-to-cancel (survival) model -> fits well when timing varies, but needs the same history; a good second step.
- **SUPPORTING ASSUMPTIONS:** Cancellation is the only churn event; billing failures are not mixed in (`[Open]`: are there involuntary cancellations?).
- **LIMITATIONS:** Needs a monthly history you may not have stored.
- **WOULD CHANGE IF:** The action needs a longer lead time (longer horizon), or most churn is involuntary (separate target).

## DECISION CARD 2: Solution approach
| Option | Fit | Data ready | Explainable | Effort |
|---|---|---|---|---|
| Rules (e.g. no login for a set period, ticket spikes, renewal date approaching) | Good start | Yes | High | Low |
| Logistic or survival model | Good for drivers | After history exists | High | Medium |
| Tree-based model | Only if many behaviour signals | No | Medium | Higher |
| Uplift model | Chooses who to offer | Needs test data | Medium | Highest |

- **RECOMMENDATION:** Rules plus cancellation-reason diagnosis now; logistic or survival model once monthly history exists; tree models only if they beat the simpler ones out-of-time. `[Recommendation]`
- **ALTERNATIVES & WHY LESS SUITABLE:** Gradient boosting now -> 60 rows and no history; it would memorise.
- **LIMITATIONS:** Rules miss subtle patterns.
- **WOULD CHANGE IF:** A larger history shows a clear gap between rules and models.

## DECISION CARD 3: Validation design
- **RECOMMENDATION:** Train on earlier months, test on later ones, with a gap at least as long as the horizon. Keep every row of one customer on the same side. Judge by lift among the top N customers the team can contact, and compare against the rule baseline. `[Established]`
- **WHY IT FITS:** The same customer appears in many monthly rows. A random split lets the model learn from the future and from the same customer. Effective sample size is closer to the number of customers than rows. Accuracy is misleading when most customers stay.
- **ALTERNATIVES:** Random split -> leaks; AUC alone -> ignores capacity.
- **WOULD CHANGE IF:** Capacity is unlimited (then a ranking measure matters less).

## Key hypotheses (to test, not assumed)
- `[Hypothesis]` Falling login frequency precedes cancellation. Test: compare the trend in the months before cancel against the same months for stayers. Refuted if there is no difference in the lead window.
- `[Hypothesis]` Rising support tickets precede cancellation. Same test.
- `[Hypothesis]` Cancel reasons like price versus service quality need different actions; check whether reasons cluster by plan.

## Risks specific to this file
1. **Leakage:** `cancel_date`, `cancellation_reason` and probably `tenure_months` and the 90-day counts are recorded at or after the exit. Use only values known before the as-of date.
2. **Right-censoring:** recent signups haven't had time to cancel.
3. **Prediction versus intervention:** a high-risk customer is not necessarily someone an offer will change. Some would leave anyway, some would stay anyway. Measure incremental retention with a randomised holdout before claiming impact.
4. **Cost of errors:** a false alarm costs an offer or a contact; a miss costs lost revenue. Which is worse depends on offer cost versus customer value (`[Open]`).
5. **Compliance:** if offers or prices vary by predicted risk, check consumer-protection and data-protection rules with compliance.

## Impact logic and roadmap
Impact comes from flagged customers x chance an action changes their mind x value kept - offer cost. To estimate it you need: current churn rate and how much it varies month to month, customer value by plan, offer cost, team capacity, and the measured effect from a holdout. I am not giving figures because none are available.

1. **Now:** fix churn and tenure definitions; check what `tenure_months` means; analyse cancellation reasons.
2. **Next:** snapshot monthly history (logins, tickets, billing, plan changes); start a small randomised retention test.
3. **Then:** build and compare rules, logistic or survival, and a tree model out-of-time.

## Assumption ledger
Contractual churn (confirm with the cancellation process); voluntary only (confirm with billing data); lead time and capacity (ask the retention team).

## Next step
A data-profiling pass on customers.csv would check definitions properly, then a feature-engineering and modelling pass once history exists. Brief to paste: "Subscription churn, one row per customer, 60 rows; I need cohort retention by signup month, a check of what tenure_months measures, and a leakage review of every column against cancellation timing."

One question to move forward: what will the team do for a flagged customer, and how far ahead of cancellation does that action need to happen?
