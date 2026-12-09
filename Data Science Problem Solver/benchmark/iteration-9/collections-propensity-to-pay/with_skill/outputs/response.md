## Executive summary

You want agents to call the right people first. That is a ranking problem under limited capacity (40 agents), and it is only partly a prediction problem. Many delinquent customers pay without a call, and a plain "propensity to pay" model ranks exactly those people highest. My recommendation is a rule-based baseline first, then a propensity ranking judged at your daily call capacity, plus a small randomised no-contact holdout so you can later measure what calling actually changes. The main risk is call-outcome fields leaking the answer into the model. The next step is to confirm your definition of "paid" and your daily call capacity (below).

Tags used: `[Stated]` you told me, `[Assumption]` taken as true for now, `[Established]` standard practice, not looked up here, `[Hypothesis]` to be tested, `[Recommendation]` my judgement, `[Open]` unknown.

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| Recover more from delinquent accounts per agent-hour | Which accounts each agent works first today | Which accounts are likely to cure within the horizon, and later, for whom does a call change that? | Rule baseline, then propensity ranking; holdout-based uplift later | Cure rate in the top-k (k = daily call capacity), versus baseline | Recovered amount per agent-hour, cure rate, roll rate to worse buckets |

Reverse check: a better ranking does not raise recoveries if agents cannot reach the people at the top (connect rates, contact rules) or if those people would have paid anyway.

## 1. Problem and objective

- `[Stated]` About 40 agents, accounts delinquent from day 1, two years of account snapshots, payment history and call logs with outcomes.
- The real decision is "whom to work first today". Channel, timing and offer are separate decisions, and I'd keep them out of version 1.
- `[Assumption]` Early-stage delinquency (roughly the first 1 to 30 days past due), one product. Behaviour and best actions differ sharply by stage, so late-stage and pre-legal accounts need their own model or rules.
- Baseline today: `[Open]` I don't know how lists are built (days past due and balance? agent judgement?) or how well that works. Measure its spread (by week, product, agent) before judging any model against it.
- Success: higher recovery per agent-hour at the same or lower complaint rate.

## 2. Formulation

DECISION: target definition
RECOMMENDATION: unit = account on each snapshot day (or at each delinquency stage entry); event = the account returns to current (or pays at least the overdue amount) within N days, with N matched to your calling cadence (start with 14 days)  `[Assumption]`
WHY IT FITS: cure is a clear status tied to recovery; "any payment" would count token payments that change nothing.
ALTERNATIVES & WHY LESS SUITABLE: any payment -> inflated by token payments; promise-to-pay kept -> exists only for people who answered the phone, so it is a biased subset; amount recovered -> a later two-part model (probability x amount) once the first is trusted.
SUPPORTING ASSUMPTIONS: payment reversals and bounced payments are removed; posting lags are handled; customers with several accounts are decided on explicitly `[Assumption]`.
LIMITATIONS & TRADE-OFFS: cure within 14 days may re-roll later, so require it to persist; recent snapshots are not yet mature (their outcome window is incomplete), so exclude them from training rather than label them "did not pay".
WOULD CHANGE IF: your business cares more about dollars than accounts (switch to expected recovered amount), or your cure rules differ (e.g. grace periods, partial-payment allocation).

All features use only data recorded before the snapshot date.

## 3. Data readiness (provisional verdict: Conditional Go)

Provisional because I have not seen your data; it rests only on what you described.

- Needed: account snapshots (days past due, balance, amount due), payment history (timing, amount, method, reversals), contact history with timestamps (attempts, channel, outcome), account attributes, and bureau data only if it is point-in-time and permitted.
- Gaps that decide whether this is a full Go: (a) were calls assigned by agent choice, rules or random? (b) is there any group that was not contacted at all? (c) do call outcomes carry timestamps, and are they written before or after the payment? (d) did the delinquency definition or system change during the two years?

## 4. Hypotheses to test

1. `[Hypothesis]` A meaningful share of accounts cure with no contact. Test: cure rate among comparable accounts that were not called. Refuted if there are almost none, which would make a plain propensity model far more useful.
2. `[Hypothesis]` Payment behaviour in the last few cycles (late-by-how-much, partial payments) predicts cure better than balance or days past due alone. Test: compare against the rule baseline at capacity.

## 5. Approaches compared

| Approach | Fit | Data readiness | Explainability | Operational complexity | Time to value |
|---|---|---|---|---|---|
| Rule ranking (days past due, balance, oldest/largest first) | Fair; ignores behaviour | Ready | High | Low | Immediate |
| Simple interpretable model (logistic-style) | Good first model | Mostly ready | High | Low | Short |
| Tree-based model | Possibly better; `[Hypothesis]` that it beats the simple model at capacity | Ready if features are clean | Medium | Medium | Medium |
| Uplift (who changes because of a call) | Best match to the actual decision | **Not ready**: needs randomised or clean treatment data | Medium | High | Later |

DECISION: solution approach
RECOMMENDATION: start with the rule baseline, add a simple propensity model, test a tree-based model against it, and run a randomised holdout in parallel; go to uplift only once holdout data exists  `[Recommendation]`
WHY IT FITS: you have outcomes but probably no clean comparison of called versus not-called accounts, and uplift modelling is unjustified without one.
ALTERNATIVES & WHY LESS SUITABLE: jump to a complex model -> no baseline, harder to explain to collectors and compliance; rules only -> leaves behavioural signal unused; uplift now -> confounded by who agents chose to call.
SUPPORTING ASSUMPTIONS: some self-cure exists `[Hypothesis]`; a holdout is commercially and legally acceptable `[Open]`.
LIMITATIONS & TRADE-OFFS: a propensity model alone may send calls to people who would pay anyway; the holdout costs a little short-term recovery.
WOULD CHANGE IF: the old call assignment was effectively random (uplift becomes possible sooner), or self-cure is negligible (propensity ranking is then nearly enough).

## 6. Evaluation and validation

DECISION: validation design and metric
RECOMMENDATION: judge by cure rate and recovered amount in the top-k accounts, where k is what your 40 agents can actually work in a day, against the baseline rule; split by time, grouped by account  `[Recommendation]`
WHY IT FITS: only the top slice gets calls, so ranking in the rest of the list does not matter, and an overall AUC would hide that.
ALTERNATIVES & WHY LESS SUITABLE: AUC or accuracy over all accounts -> dominated by easy accounts outside the call slice; random split -> the model learns from the future.
SUPPORTING ASSUMPTIONS: capacity is stated as accounts worked per day, accounting for agents who reach no one `[Open]`.
LIMITATIONS & TRADE-OFFS: top-k figures are noisy for a small k; report them over rolling periods.
WOULD CHANGE IF: probabilities will drive settlement offers (then calibration matters as well), or capacity varies a lot by day.

Rules that apply here:
- **Time-aware split.** Train on earlier snapshot dates, test on later ones, with a gap at least as long as the outcome horizon. Test across month-end and pay-day effects.
- **Group by account.** All rows of one account go on the same side of the split; otherwise the model is rewarded for remembering accounts.
- **Overlapping rows.** Consecutive daily rows of one account share their history and outcome window, so the effective sample size is closer to the number of accounts (or episodes) than rows. Judge model differences against that.
- **Cost of errors.** A false alarm is a call spent on someone who needed none (agent time, annoyance); a miss is a payer left uncalled for a day. I don't know your relative costs `[Open]`; they set the threshold and should come from you.
- **Measuring the effect.** Record the baseline cure rate and its week-to-week spread, then compare model-ranked lists against baseline lists with a randomised holdout, rather than a before/after comparison that seasonality can distort. Holdout design goes to a statistics specialist.
- Segment views by stage, product, region; guardrails on complaints and contact frequency.

## 7. Risks specific to this problem

- **Call-outcome leakage:** dispositions, promise-to-pay notes and "reached customer" flags are recorded after outreach. Keep only contact history that predates the snapshot date.
- **Self-cure and confounded contact:** agents probably called the easiest or the most urgent accounts, so contacted-versus-not comparisons mislead. This is the reason for the holdout.
- **Feedback loop:** once the model sets who is called, the next model trains on that model's own choices.
- **Fairness and conduct (flag only, not legal advice):** contact hours, frequency and channel rules, vulnerable customers and hardship, disputes, and proxies for protected characteristics in features (location, device). Requirements depend on your jurisdiction; confirm with compliance and keep checkpoints in the plan.

## 8. Impact logic and roadmap

The value of a call is roughly the increase in payment probability caused by the call, times the amount recovered, minus contact cost. I can't give you numbers; they have to come from your baseline and the holdout.

1. **Frame and audit** (exit: confirmed definitions, capacity, stage, baseline measured with its spread, self-cure estimated from any uncontacted accounts).
2. **Baseline and first model** (exit: ranking beats the rule at capacity on later periods, with account-grouped validation).
3. **Pilot with holdout** (exit: measured incremental cure and recovery per contact, with complaint guardrails).
4. **Decide on uplift and strategy optimisation**, then monitoring (score stability, drift).

## Assumption ledger

| Item | Status | How to confirm |
|---|---|---|
| Early-stage, one product | `[Assumption]` | You tell me the stage and products |
| "Pay" = cure within 14 days | `[Assumption]` | Confirm definition and cadence |
| Capacity = accounts worked per day | `[Open]` | Calls per agent per day, connect rate |
| Self-cure exists | `[Hypothesis]` | Uncontacted comparison group |
| Past call assignment was non-random | `[Assumption]` | Ask the collections managers how lists were built |

Research status: none needed; this is standard methodology.

## Next steps

I'd start with a proper data-profiling pass on contact data (posting lags, self-cure rate by group), then a holdout design with a statistics specialist. Brief for the holdout: "Design a randomised no-contact or alternative-strategy holdout for early-stage delinquent accounts, with daily capacity X, outcome = incremental cure within N days, complaint guardrails, and compliance sign-off."

One question that would change the most: what is your daily call capacity, as accounts actually worked? Reply with that (or "go with defaults") and I'll tighten the plan.
