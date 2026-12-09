# Playbook: collections and propensity to pay

Read [credit-framing-core.md](credit-framing-core.md) first. This playbook covers the problem of identifying customers likely to make payments and deciding whom and how to contact. The central insight: **propensity to pay is a prediction; deciding whom to contact is an intervention.** Treating them as the same is the most common and costly mistake.

## Contents
1. When this applies
2. Reframe the request
3. Define "pay", the unit and the horizon
4. Prediction vs intervention (the core issue)
5. Capacity and decision linkage
6. Population and stages
7. Data families
8. Traps specific to collections
9. Solution ladder notes
10. Evaluation and validation
11. KPIs
12. Fairness, conduct and compliance
13. Hand-offs
14. Questions to ask first
15. Illustrative Quick Take

## 1. When this applies

"Who is likely to pay", "propensity to pay model", "prioritise collections calls", "optimise collections strategy", "which customers will cure", "improve recovery", "channel/time-of-day optimisation".

## 2. Reframe the request

Ask what decision improves: **whom to contact first, through which channel, at what time, with what message or offer, when to escalate, how much to settle for.** These are different problems:

| Decision | Problem type |
|---|---|
| Whom to work first (capacity-limited) | Ranking; ideally by *incremental* benefit |
| Which channel/time | Treatment selection; response modelling or experimentation |
| Which offer/settlement | Optimisation with trade-offs (amount vs likelihood) |
| When to escalate/legal | Risk and cost-benefit, with conduct constraints |
| How many agents needed | Forecasting/capacity planning |

"Propensity to pay" is an input to some of these, not the answer.

## 3. Define "pay", the unit and the horizon

Make each explicit; each is a Decision Card candidate.

**What counts as "pay"?** Options and their consequences:

| Definition | Note |
|---|---|
| Any payment | Easy; includes token payments that do not change the state |
| Payment of at least the overdue/minimum amount | Closer to cure |
| Cure (returns to current / below a DPD threshold) | Clear status; define persistence to avoid re-rolls |
| Promise-to-pay kept | Depends on a recorded promise; subject to selection (only people who engaged) |
| Amount recovered | A regression/two-part problem (probability x amount) |
| Recovery net of cost | The business objective; needs cost data |

Watch for **payment reversals** (bounced or returned payments), **posting lags** and **multi-account customers**, which change whether a "payment" counts.

**Unit:** account-day (daily prioritisation), account-cycle (per delinquency episode), or account-stage entry. Rows from the same episode are correlated; plan grouped splits.

**As-of and horizon:** as-of = the moment the list is made (e.g. start of day, at delinquency entry). Horizon = the window in which payment/cure is counted (e.g. within N days, or by the end of the cycle). Choose it to match the contact cadence and the decision's lead time. Mark parameters `[Assumption]` until confirmed.

## 4. Prediction vs intervention (the core issue)

Many delinquent customers **pay without being contacted** (self-cure). A model of "probability to pay" will rank them highest, so contacting the top of the list spends capacity on people who needed no contact. The value of contact lies with those whose outcome *changes* because of it. (See Concept Note 7.)

Plan accordingly:
1. **Measure self-cure:** the share who pay without contact in a comparable group. This needs untreated comparison cases; if none exist, that is itself a finding `[Open]`.
2. **Treatment assignment bias:** historically, collectors chose whom to call. If they favoured easy cases, contact looks more effective than it is; if they chased the hardest ones, it looks less effective. Observational comparisons are confounded.
3. **Get clean evidence:** a **randomised holdout** (some accounts deliberately not contacted, or contacted by a different strategy) is the reliable way to estimate incremental effect `[Established]`. Design belongs to the Statistical Analysis & Experimentation skill; check conduct and commercial acceptability of holdouts with compliance and the business.
4. **Then choose the model type:** *propensity model* (ranking by likelihood to pay) as the first step and baseline; *response/uplift modelling* (ranking by incremental effect) as the second, once clean treatment data exists. Method -> Machine Learning Engineer skill.
5. Verdict to state in the blueprint: "Prediction as a first step; intervention testing required before claiming collections lift."

## 5. Capacity and decision linkage

Quality should be judged **at the capacity to act** (calls, agents, budget): ranking inside the top slice matters; the rest of the list does not. Also:
- Cost of contact (agent time, channel cost) and cost of annoyance/complaints.
- Contact rules limit frequency, hours and channels `[confirm with compliance]`.
- Expected value of a contact is approximately *incremental probability of payment x amount recovered - cost of contact*; the inputs must come from the business or an experiment `[Established]` (formula idea only; do not fabricate inputs).
- Segment by **stage** (early vs late delinquency, pre-delinquency reminders), as behaviour and optimal actions differ.

## 6. Population and stages

State the stage: pre-delinquent reminders, early (e.g. first missed payment), mid, late, pre-legal. Exclude accounts under dispute, hardship arrangements or legal holds if those follow different rules. Decide how to treat customers with several accounts.

## 7. Data families

Delinquency status and history; balance and amounts due; payment history and patterns (timing, amount, method); account/product attributes; **contact history** (attempts, channels, times, outcomes, promises, with timestamps); customer interaction data (app/web, service); bureau/external data (point-in-time); macro context. For each: recorded before the as-of date? permitted? available in production at list-building time?

## 8. Traps specific to collections

1. **Post-contact fields as features** (call outcomes, promise-to-pay notes, dispositions recorded after outreach) leak the label.
2. **Treating contact as causal** because contacted accounts paid more.
3. **Self-cure ignored:** high-propensity accounts get the capacity.
4. **Overlapping horizons:** the same account appears on consecutive days with overlapping outcome windows; correlated rows overstate sample size.
5. **Label counts partial or token payments** as success.
6. **Reversed/bounced payments** counted as payments.
7. **Posting lag:** payments made earlier appear after the as-of date, or the reverse.
8. **Evaluating over all accounts** rather than the top capacity slice.
9. **Adaptive strategies change the data:** the next model trains on the effect of the last model's prioritisation (feedback loop).
10. **Ignoring conduct constraints** in the plan (frequency limits, vulnerable customers).
11. **Right-censoring** of recent cycles.

## 9. Solution ladder notes

- **L0/L1:** the current rules (days past due, balance); plus a prioritisation rule such as "oldest, largest first". The baseline. Also consider L0 fixes: reminder timing, payment-link convenience, easier channels.
- **L2:** simple interpretable model for propensity; useful for explainability and quick wins.
- **L3:** tree-based propensity; empirical question whether it beats L1/L2 at capacity out-of-time `[Hypothesis]`.
- **Uplift/causal methods:** appropriate once randomised or otherwise valid treatment-control data exists; not justified before.
- **L4 / optimisation:** contact-strategy optimisation (channel, timing, offers) as a later stage, with experimentation.
- Recommend: baseline rule + propensity ranking evaluated at capacity, plus a designed holdout to measure incremental effect.

## 10. Evaluation and validation

- **At capacity:** precision/recall or cure rate within the top-k (k = daily capacity); gain/lift vs the baseline rule.
- **Out-of-time** with grouping by account/episode; rolling windows to see stability; seasonality (month-end, salary cycles).
- **Incremental evaluation:** randomised holdout; outcome = incremental cure/recovery per contact and net of cost.
- **Calibration** if probabilities feed offer/settlement decisions.
- **Segment views** by stage, product, region.
- **Guardrails:** complaints, contact frequency, vulnerable-customer handling.
- Execution -> Model Evaluation & Validation; experiment design -> Statistical Analysis & Experimentation.

## 11. KPIs

Cure rate; recovered amount; recovery per agent-hour or per contact; cost-to-collect; roll rates to worse buckets; contact rate; complaint and dispute rates. Say which is primary and which are guardrails; do not state expected improvements.

## 12. Fairness, conduct and compliance

Contact-hour, frequency and channel rules; treatment of vulnerable customers and hardship; dispute handling; consent and data protection; disparate impact in prioritisation and offers (who gets better settlements?); explainability of treatment differences; documentation. Requirements depend on jurisdiction; confirm with compliance and carry checkpoints into the roadmap.

## 13. Hand-offs

Advanced EDA (contact data, posting lags, self-cure rate by group); Statistical Analysis & Experimentation (holdout design, incremental effect, power); Feature Engineering (payment-behaviour and contact features); Machine Learning Engineer (propensity and uplift models); Credit Risk skill (delinquency framing and strategy specifics); Model Evaluation (capacity-based evaluation, stability); MLOps (daily list generation, monitoring).

## 14. Questions to ask first

1. What decision should improve (whom first, channel, timing, offer), and what is the **daily capacity**?
2. How is "pay" or "cure" defined, and over what horizon?
3. Which delinquency stage and product?
4. How were accounts historically chosen for contact? Is there any untreated comparison group?
5. What is the current prioritisation approach and its measured results?

## 15. Illustrative Quick Take (excerpt; parameters are assumptions)

> **Reframe:** the stated goal is "propensity to pay", but the decision is who to call first with limited agent capacity. That is partly an intervention question: some customers will pay without a call.
> **Formulation `[Assumption]`:** unit = account on each statement day among accounts 1-30 days past due; event = returns to current within 14 days; features only from before the as-of date.
> **Approach `[Recommendation]`:** rule-based baseline first; propensity ranking evaluated at the daily call capacity; a small randomised no-contact holdout to estimate incremental effect before any claim of lift.
> **Key risks:** post-contact fields leaking the label; self-cure inflating the apparent value of the top of the list.
> **Next step:** confirm "cure" and capacity; hand the holdout design to the Statistical Analysis skill.
