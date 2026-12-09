## Executive summary

You want agents to call the right people first, which is a ranking decision under limited call capacity, not only a "who will pay" prediction. My recommendation is to build a payment-propensity ranking as a first step, judged against your current call-list rule at the number of calls your 40 agents can actually make, and to run a small randomised no-contact holdout alongside it. Many delinquent customers pay without a call, so a pure propensity list can fill agent time with people who needed no call. The main risk is leakage from your call-log outcomes (dispositions and promises recorded after a call). The next step is to confirm what counts as "paid" and your daily call capacity.

Tags used: `[Stated]` you told me, `[Assumption]` taken as true until confirmed, `[Hypothesis]` to be tested, `[Established]` standard practice (not looked up here), `[Recommendation]` my judgement, `[Open]` unknown. I have seen none of your data, so everything below is a plan, and the feasibility verdict is provisional.

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| Recover more from delinquent accounts with fixed agent time | Which accounts each agent calls first today | Who is likely to cure, and later, whose cure is changed by a call? | Rule baseline, then propensity ranking, then uplift only if clean test data exists | Cure rate in the top-N list (N = daily call capacity), then incremental cure per call | Recovered amount per agent-hour; roll rate to worse buckets |

Reverse check: a better ranking raises recoveries only if agents can reach the top accounts and a call changes the outcome. If the contact rate or the agent time is the bottleneck, a better score will not move the KPI.

## 1. What is really being asked

`[Stated]` About 40 agents, delinquency from day 1, two years of account snapshots, payment history and call logs with outcomes. The decision is whom to call first, so this is a capacity-limited ranking problem. Channel, timing, offers and escalation are separate decisions; I'd leave them for later stages.

## 2. Formulation

`[Assumption]` (all to confirm):
- **Unit:** account on each day it appears on the call list (or each delinquency episode at defined days past due).
- **Prediction time:** when the day's list is built, using only data recorded before then.
- **Event ("paid"):** the account returns to current (or pays at least the overdue amount) within a horizon matched to your call cadence, say 14 days, and stays there for a set period so that quick re-delinquencies are not counted as successes. Any payment, however small, is too weak a definition.
- **Exclusions:** reversed or bounced payments do not count; accounts in dispute, hardship or legal hold follow separate rules.
- **Stages:** early delinquency (day 1 to about 30) and later stages behave differently, so I'd model or at least evaluate them separately.

DECISION: Target definition
RECOMMENDATION: Cure (return to current, persisted) within a fixed horizon, per account-day `[Recommendation]`
WHY IT FITS: It is close to what recovery depends on and is observable from payment history without relying on call notes.
ALTERNATIVES & WHY LESS SUITABLE: any payment -> token payments do not change the account's state; promise-to-pay kept -> only exists for people who picked up and engaged; amount recovered -> a later two-part model (probability x amount) once the cure model works; recovery net of cost -> the true objective but needs cost data you may not have yet.
SUPPORTING ASSUMPTIONS: horizon and persistence rule chosen with you `[Assumption]`; payment posting dates are reliable `[Open]`.
LIMITATIONS & TRADE-OFFS: a short horizon favours fast payers; recent days have incomplete outcomes (right-censoring), so the latest weeks cannot be used for training or testing.
WOULD CHANGE IF: your business cares mainly about balance size (then a recovered-amount target) or settlement of long-delinquent debt.

## 3. Prediction versus intervention

`[Hypothesis]` A meaningful share of early-stage accounts cure with no call. They will top a pure propensity list, and agents would call people who needed no call. Also, past call lists were chosen by people, so "contacted accounts paid more" is confounded by who was chosen.

To test: look for accounts that were delinquent but not called in comparable circumstances (e.g. below the old call threshold). If none exist, that is itself a finding, and the clean way to get evidence is a small randomised holdout, designed with compliance and the business, since not contacting some customers has conduct implications.

## 4. Data and feasibility (provisional)

Families `[Stated]`: account snapshots, payment history, call logs. For each, check that it was recorded before the prediction time and will exist at list-building time.
- **Call-log traps:** outcome, disposition and promise fields are written after the call, so they leak the label if used as inputs. Only call history before the prediction time (attempts, recency, channel) is usable.
- **Payment traps:** posting lags (a payment made before the snapshot but posted after it), reversals, and customers with several accounts.
- **Snapshots:** use values as they stood on each date, not later restated balances.
- **Fairness/conduct flag:** features that proxy protected attributes, contact-hour and frequency rules, vulnerable-customer treatment. Requirements depend on your jurisdiction; confirm with compliance.

**Gate 2 (provisional): Conditional Go.** The data families are the right ones. The gaps to close: a confirmed cure definition, evidence that untreated comparison accounts exist, and clean timestamps on payments and calls.

## 5. Hypotheses

1. `[Hypothesis]` Payment behaviour in the first days (first missed payment, history of late-but-paid) predicts cure better than balance or days past due alone. Refuted if a rule on days past due and balance matches it at capacity.
2. `[Hypothesis]` A large share of the top-ranked accounts cure without contact. Refuted if untreated comparable accounts cure at a clearly lower rate.
3. `[Hypothesis]` Rankings differ by delinquency stage, so one pooled model underperforms stage-specific ones. Refuted if stage splits do not improve the top-N result.

## 6. Options compared

| Option | Fit to decision | Data readiness | Explainability | Operations | Time to value |
|---|---|---|---|---|---|
| Rule: oldest and largest first (current) | Baseline | Ready | High | Simple | Immediate |
| Simple model (regularised logistic) on payment behaviour | Good for ranking | Ready | High | Simple | Short |
| Tree-based model | Possibly better at capacity | Needs more feature work | Medium | Moderate | Medium |
| Uplift/response model | Best fit to the real decision | Not ready (needs treatment/control data) | Lower | Higher | Later |

DECISION: Solution approach
RECOMMENDATION: Rule baseline, then a simple propensity model, then a tree-based model only if it beats the simple one at capacity out-of-time; start the holdout in parallel; uplift only once clean test data exists `[Recommendation]`
WHY IT FITS: Fixed agent capacity makes top-N quality what matters, and the holdout supplies the missing evidence on what a call changes.
ALTERNATIVES & WHY LESS SUITABLE: tree-based first -> adds complexity before a simple model's shortfall is known; uplift now -> historic contact was not random, so effects would be confounded; fixing reminders and payment links instead of calling -> worth considering as a no-model option for likely self-curers.
SUPPORTING ASSUMPTIONS: capacity is the binding constraint `[Assumption]`; a holdout is acceptable to compliance `[Open]`.
LIMITATIONS & TRADE-OFFS: propensity alone may rank self-curers high; the first model's strategy will shape the next model's data (feedback loop).
WOULD CHANGE IF: the current rule already performs about as well as the models at capacity (then keep the rule and spend effort on the holdout and treatment design); or call outcomes turn out well recorded and a randomised history exists (then go to uplift sooner).

## 7. Evaluation

DECISION: Validation design
RECOMMENDATION: Train on earlier dates, test on later ones with a gap at least as long as the outcome horizon, with all rows of one account (or episode) on the same side; judge at the daily capacity `[Recommendation]`
WHY IT FITS: Daily rows from one account overlap in history and outcome window, so a random split would measure memory of accounts. Effective sample size is closer to the number of accounts than the number of rows.
ALTERNATIVES & WHY LESS SUITABLE: random split -> leaks the future and the account; AUC over all accounts -> rewards ranking the tail, which no agent will call.
SUPPORTING ASSUMPTIONS: two years covers a range of seasons and month-end effects `[Assumption]`.
LIMITATIONS & TRADE-OFFS: a gap plus censoring removes the most recent data from the test; differences between models should be judged against the account count, not the row count.
WOULD CHANGE IF: probabilities feed offer or settlement amounts (then add calibration checks).

- **Primary metric:** cure rate (and recovered amount) in the top-N list against the rule baseline; N is your real daily capacity, so I need that figure from you. Add rolling windows for stability, and segment views by stage and product.
- **Cost of errors:** calling someone who would have paid anyway wastes an agent slot (and may annoy them); missing someone who needed a call loses recovery. Which hurts more depends on your recovery value per call and your complaint tolerance `[Open]`.
- **Incremental effect:** randomised holdout; measure incremental cure and recovery per call, net of cost, against the baseline and its natural week-to-week variation.
- **Guardrails:** complaints, contact frequency, dispute rates, vulnerable-customer handling.

## 8. Main risks

Label leakage from post-call fields; self-cure inflating the top of the list; confounded contact history; posting lags; recent-cycle censoring; the feedback loop; conduct limits (frequency, hours, vulnerable customers); proxies for protected attributes; stale definitions after system or DPD-calculation changes.

## 9. Impact logic (no numbers claimed)

Better list -> more incremental cures per agent-hour -> more recovered, fewer roll-forwards. To estimate impact you need: today's cure rate by stage and its spread, calls per agent per day, recovery value per cure, cost per call and per complaint, and the incremental effect from the holdout. I have not estimated a gain; any figure would be invented.

## 10. Roadmap

1. **Define and baseline:** confirm cure, horizon, capacity, stage and exclusions; measure the current rule at capacity. Exit: agreed definitions and a baseline number.
2. **Data audit:** call-log timestamps, posting lags, untreated comparison groups, self-cure rate by group. Exit: Gate 2 upgraded or gaps listed.
3. **Propensity models** against the baseline at capacity, out-of-time and grouped by account. Exit: beats baseline with stability across periods, or the rule stays.
4. **Holdout pilot** with compliance sign-off. Exit: an incremental effect estimate with its uncertainty.
5. **Decide:** uplift or treatment optimisation if the pilot supports it; deploy a daily list with monitoring and fairness checks.

## Assumption ledger

| Assumption | Confirm by |
|---|---|
| Cure within about 14 days, persisted | Your business and collections leads |
| Capacity is the binding constraint | Calls per agent per day, contact rate |
| Untreated comparison accounts exist | Data audit |
| Payment and call timestamps are clean | Data audit |
| Holdout is permissible | Compliance |

## Next steps and hand-offs

Specialist skills are optional; I can also go deeper here. Two briefs, if you use them:
- **Data profiling pass:** "Profile account snapshots, payments and call logs for a collections model: payment posting lags, reversals, multi-account customers, post-call fields, share of delinquent accounts never called, self-cure rate by days past due."
- **Experiment design:** "Design a randomised no-contact or alternate-strategy holdout for early-stage delinquent accounts under a fixed daily call capacity: sample size, duration, guardrails (complaints, contact frequency), and a plan to estimate incremental cure."

Before you reuse any of this in a formal document, check my method points against your own validation on your own data.

**One question that would sharpen everything:** roughly how many accounts can your team actually call per day, and how many accounts are on the list at that point?
