## Executive summary

Build a churn-risk model, but treat it as step one, not the finish line. A discount only pays off for customers who would stay *because* of it, and a churn model cannot tell you who those are. So the plan is: (1) a simple rules baseline and a risk model, scored monthly on a defined horizon, then (2) a randomised holdout on the discount offer to measure how many customers it actually saves. The main risks are a label that leaks the exit process and discounts wasted on people who were staying anyway. Your next step is to settle the churn definition and the lead time the retention team needs.

Tags used below: `[Stated]` you told me, `[Established]` standard practice (not looked up here), `[Assumption]` taken as true for now, `[Hypothesis]` to be tested, `[Recommendation]` my judgement, `[Open]` unknown. I have seen no data, so everything here is a plan, and the feasibility verdict is provisional.

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| Keep profitable customers | Whom to offer a discount, and how much | Who is likely to leave in the next N days, and does the offer change that? | Rules baseline, then churn-risk model, then randomised holdout | Lift at offer capacity; incremental retention | Retention rate, cost per saved customer, margin after discounts |

Reverse check: a better risk ranking does not raise retention if the offer goes to people who would stay anyway or leave regardless. That is why the holdout is in the plan.

## 1. Problem and objective

You asked for a churn model `[Stated]`, but the business goal is fewer *profitable* customers leaving per discount dollar spent. Churn risk is the input; the decision is who gets which offer.

- **Monthly contracts** `[Stated]` mean churn is an observed event (cancellation or port-out), so no inactivity rule is needed. Customers can leave any month, so there is no renewal date to anchor on. Voluntary churn and involuntary churn (non-payment disconnection) have different drivers and different actions; the discount only fits the voluntary kind. `[Established]`
- **Capacity and cost:** how many offers can you fund and deliver per month, and what does a discount to someone who would have stayed cost versus losing one who leaves? Those two answers set the threshold. `[Open]` Default: a fixed monthly offer budget, with each wasted discount cheaper than a lost customer.
- **Baseline today:** what do you do now (nothing, a save desk at cancellation, blanket promotions) and what is monthly churn, including how much it moves month to month? `[Open]`

## 2. Formulation

```
DECISION: Target definition and prediction setup
RECOMMENDATION: One row per customer per month-end. Target = voluntary cancellation within the next 30 days, with at least a few days of lead time between scoring and the earliest possible exit. Exclude customers in their first weeks and those already in a cancellation flow.   [Recommendation]
WHY IT FITS: A fixed horizon matches a monthly offer cycle; lead time makes the score actionable.
ALTERNATIVES & WHY LESS SUITABLE: Survival model (time-to-exit) -> useful for diagnosis and variable timing, heavier than a monthly offer needs. All-churn target -> mixes involuntary exits the discount cannot fix.
SUPPORTING ASSUMPTIONS: 30 days is workable for the team [Assumption]; voluntary vs involuntary is flagged in your systems [Open].
LIMITATIONS & TRADE-OFFS: A short horizon misses slow-burn leavers.
WOULD CHANGE IF: Offers need longer lead time (lengthen the horizon), or most churn is involuntary (fix billing first).
```

**Prediction vs intervention.** High-risk customers fall into four groups: would stay anyway, lost regardless, persuadable by the offer, and annoyed by being contacted. Only the persuadable group repays a discount. `[Established]` A risk model ranks all four together, so it will send discounts to some people who were staying.

## 3. Data and leakage

Needed, all as of the scoring date `[Recommendation]`: account and plan attributes, tenure, usage trends, billing and payment events, complaints and care contacts, network quality, handset and contract changes, past offers and responses.

The leakage traps most likely to bite you here:
- **Exit-process fields:** cancellation requests, port-out requests, final bills, "retention call" tags. These are recorded at or after the decision. Keep only signals known before the as-of date, with lead time.
- **Past offers confound the data:** customers who got discounts before were probably chosen by rule, so "got an offer, stayed" does not show the offer worked.
- **Recent customers** have not had time to churn, so labels for the latest months are incomplete.

**Data feasibility: Conditional Go (provisional, based on what a telecom normally holds, not on your data).** Gaps to close: a clean churn event date with a voluntary/involuntary flag, at least a year of monthly history, and a record of past offers.

## 4. Approaches compared

| Approach | Fit | Explainability | Effort | Notes |
|---|---|---|---|---|
| Rules (usage drop, billing shock, repeat complaints, plan change) | Good start | High | Low | Likely your real baseline to beat |
| Logistic or survival model | Good | High | Medium | Shows drivers; useful for diagnosis |
| Gradient-boosted trees | Good if many behavioural signals | Medium | Medium | Add only if it beats the above on later data |
| Uplift model | Best fit to the *real* question | Medium | High | Needs randomised offer data you do not have yet |

```
DECISION: Solution approach
RECOMMENDATION: Start with rules and a logistic-type model, test trees against them, then run a randomised offer test, and consider uplift only once that data exists.   [Recommendation]
WHY IT FITS: Three people can ship this in stages, and each step earns the next one.
ALTERNATIVES & WHY LESS SUITABLE: Deep sequence models -> little justification without a demonstrated gap. Uplift now -> no valid treated/untreated data.
SUPPORTING ASSUMPTIONS: Enough behavioural history exists [Open].
LIMITATIONS & TRADE-OFFS: A risk model alone cannot target persuadables.
WOULD CHANGE IF: Rules match the model out of time (stop at rules), or past offers were randomised (uplift sooner).
```

## 5. Validation and measurement

```
DECISION: Validation design and metric
RECOMMENDATION: Train on earlier months, test on later ones, with a gap at least as long as the horizon so training labels do not reach into the test period. Keep all rows of one customer on the same side of the split. Judge by lift or precision among the top N customers, where N is your monthly offer capacity, against the rules baseline.   [Recommendation]
WHY IT FITS: Monthly rows per customer overlap heavily, so a random split would flatter the model, and the effective sample is nearer the number of customers than rows. You can only fund N offers, so ranking at N is what matters.
ALTERNATIVES & WHY LESS SUITABLE: Accuracy or AUC alone -> churn is the rarer outcome and neither reflects capacity.
SUPPORTING ASSUMPTIONS: A fixed monthly capacity N [Assumption].
LIMITATIONS & TRADE-OFFS: Historical validation shows who leaves, not who is saved.
WOULD CHANGE IF: Risk feeds revenue-at-risk calculations (add calibration checks).
```

**Does the discount work?** Measure the monthly churn baseline and its spread first. Then, among customers the model flags, randomly hold back a control group that gets no offer. Compare retention, and margin after discount cost, between treated and control. That difference is your incremental retention; without it, impact claims are guesses. Test discount levels the same way.

## 6. Risks and compliance

- **Offer fatigue and gaming:** if customers learn that threatening to leave earns a discount, churn signals and margins both shift. Monitor.
- **Drift:** pricing changes, competitor promotions and network events shift behaviour; recheck stability monthly.
- **Fairness and compliance flag (not legal advice):** differing prices by predicted risk raises consumer-protection, discrimination and data-protection questions, particularly for behavioural or location data. Confirm with compliance.

## 7. Impact logic and roadmap

KPI tree: retention gain = customers flagged x share reachable x incremental save rate, minus offer cost on everyone treated. To estimate value you need customer margin, offer cost, baseline churn with its spread, and capacity. I have not estimated any results. A quantified business case belongs with a business-case specialist.

1. **Define and diagnose:** agree the churn definition, lead time and capacity; build cohort retention views; ship the rules baseline.
2. **Model:** build the risk model out of time and compare it with the rules.
3. **Test:** run the randomised holdout for one or two cycles.
4. **Decide:** scale, refine targeting (uplift) or stop, based on incremental margin.

Each phase exits on the previous phase's result, not a calendar date.

## Assumptions to confirm

Voluntary vs involuntary is distinguishable; a fixed monthly offer budget exists; past offers were not randomised; at least a year of history exists.

## Next step and hand-off

Next is data profiling of a churn extract, then the offer experiment design.

```
HAND-OFF BRIEF -> Advanced EDA & Data Profiling
CONTEXT: Telecom, monthly contracts; planning retention discounts for likely leavers; team of 3.
WHAT WE DECIDED: Customer-month rows; target = voluntary cancellation within 30 days of month-end; features as of that date only.
KEY FACTS: Contracts are monthly [Stated]. Churn flags, offer history and 12+ months of data [Open].
RISKS TO WATCH: Exit-process fields, recent-month label incompleteness, offers assigned non-randomly.
THE ASK: Profile a monthly churn extract: grain, duplicates, churn rate by month, voluntary vs involuntary share, fields populated near cancellation.
DELIVERABLE EXPECTED: A data-quality and leakage report, with a go/no-go on the target definition.
OUT OF SCOPE: Modelling and business case.

HAND-OFF BRIEF -> Statistical Analysis & Experimentation
CONTEXT: Same as above; the key unknown is whether discounts save customers.
THE ASK: Design a randomised holdout on offers to flagged customers, including control size and how to compare retention and margin.
OUT OF SCOPE: Building the churn model.
```

To tighten this, reply with how you define churn, how many offers you can make per month, and what you do today.
