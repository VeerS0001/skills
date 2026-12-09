## Executive summary

You asked for an AI model, but a 9-day average is a symptom, and I don't yet know where those days go. In most approval processes the time is spent waiting (for documents, hand-offs, a manual-review queue), not deciding, and waiting is usually fixed by changing the process or adding simple rules before any model. My recommendation is to first measure where the days go, then fix the biggest wait with process changes and straight-through rules for clean applications. After that, add a model that flags applications likely to stall, only if the diagnosis shows stalls can be spotted early and someone can act on the flag. The main risk is speeding up the wrong step, or approving faster at the cost of credit quality. Next step: pull a timestamped history of recent applications (see the data section).

Legend: `[Stated]` you told me, `[Assumption]` taken as true for now, `[Hypothesis]` to be tested, `[Established]` standard practice (not looked up here), `[Recommendation]` my judgement, `[Open]` unknown.

## How the request translates

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| Shorter approval time, fewer complaints | Redesign steps; auto-route clean cases; escalate cases likely to stall | Where does time go, and which cases will stall? | Process diagnosis, rules, then possibly a stall-prediction model | Time-to-decision distribution (median, 90th percentile), share of stalled cases caught early | Days to decision, complaints, approval quality |

Reverse check: a more accurate stall model does not shorten anything if the bottleneck is reviewer capacity or customers sending documents late.

## 1-2. Problem and objective

`[Stated]` Average 9 days; customers complain. `[Assumption]` "9 days" runs from application to decision (not to disbursement), and complaints come from the long tail and from silence, not the average. Averages hide this: a process can average 9 days while a quarter of customers wait three weeks. `[Open]` Who owns the process and can change it, and what is the target (for example "decision in 2 days")?

## 3. Formulation

If a model is built: unit = loan application; prediction time = at submission, refreshed at each stage; label = "decision took longer than the target", counting still-open applications (analysing only completed ones hides exactly the stuck cases, so only completed cases would make the process look faster than it is). Prediction versus intervention: knowing an application will stall changes nothing unless a person acts on it, so we measure the action's effect, not just the flag's accuracy.

```
DECISION: What the first AI/analytics deliverable should be
RECOMMENDATION: Process diagnosis plus triage rules first; stall-prediction model second, conditional   [Recommendation]
WHY IT FITS: Delay is a flow problem; a prediction that nobody can act on does not shorten it.
ALTERNATIVES & WHY LESS SUITABLE:
 - Automated approval/credit decision model -> changes credit risk, not only speed; needs credit-risk modelling and compliance sign-off, and is not the same project.
 - Document-reading automation (OCR/LLM) -> worthwhile only if document handling is the measured delay.
 - Stall-prediction model now -> premature without knowing the bottleneck.
SUPPORTING ASSUMPTIONS: Timestamps for each step exist [Assumption]; the delay is concentrated in a few steps [Hypothesis].
LIMITATIONS & TRADE-OFFS: Slower start than "build a model", but avoids building the wrong thing.
WOULD CHANGE IF: Diagnosis shows long waits that are predictable at submission and someone can act on them -> build the model sooner.
```

## 4-5. Data needed and feasibility

An event log per application: application ID, each step with start and end time, who handled it, loan type and amount, channel, documents requested and received, rework or "returned to customer" events, final decision, and complaint records. Check that timestamps reflect real work, not batch entry or back-dating. Include applications that are still open or withdrawn.

Data feasibility: **provisional Conditional Go**, resting only on your description; I have seen no data. It becomes Go if step-level timestamps exist and link end to end. If they don't, the first deliverable is collecting them.

## 6. Hypotheses (to test, not believed)

1. Most of the 9 days is waiting, not working (waiting for customer documents, queues between teams). Refuted if touch time is the larger share.
2. One step (manual underwriting or verification) is the bottleneck. Refuted if delay is spread evenly.
3. A large share of applications are clean and low risk and could skip manual review. Refuted if most need judgement.

## 7-8. Approaches compared

| Option | Fit | Data needed | Explainability | Complexity | Time to value |
|---|---|---|---|---|---|
| Process redesign (parallel checks, fewer hand-offs, clearer document checklist, capacity at the bottleneck) | High if waits dominate | Low | High | Low | Fastest |
| Straight-through rules for clean applications, queue priority by age | High | Low-medium | High | Low | Fast |
| Stall-prediction model | Conditional | Medium-high | Medium | Medium | Slower |
| Automated credit decision | Different problem | High | Regulated | High | Slow |

```
DECISION: How to measure whether it worked
RECOMMENDATION: Pilot against a control (one team, region or alternating weeks), judged on the distribution of days, not the mean   [Recommendation]
WHY IT FITS: A before/after comparison is confounded by season and application mix.
ALTERNATIVES & WHY LESS SUITABLE:
 - Before/after only -> mixes the change with seasonality and case mix.
 - Model accuracy alone -> says nothing about days saved.
SUPPORTING ASSUMPTIONS: Enough weekly volume to compare groups [Open].
LIMITATIONS & TRADE-OFFS: Needs a few weeks and some operational discipline.
WOULD CHANGE IF: A pilot is impossible -> use an interrupted time series, adjusted for mix.
```

For any model, validate by time (train on earlier applications, test on later ones), because the process itself changes.

## 9-10. Evaluation, with the numbers that matter

Primary metric: median and 90th-percentile days to decision. Guardrails: approval quality (later delinquency among fast-tracked cases), rework rate, reviewer workload, complaints. A false alarm sends a clean case for extra attention and wastes reviewer time; a miss lets a stalling customer wait and complain. `[Open]` What is the reviewer capacity per day? Flags only matter up to that number, so a model would be judged on precision among the top-N cases it flags, where N is that capacity.

## 11. Risks

- **Fairness and compliance:** this touches credit decisions about people. Fast-track rules and any model must be checked for protected attributes and their proxies (postcode, for example), and explanation requirements depend on jurisdiction, so confirm with compliance.
- **Speed versus quality:** faster approvals could let more bad loans through; monitor.
- **Goodhart effect:** if staff are scored on speed, quality may slip.
- **Leakage:** features such as "documents completed" or "officer assigned" may be recorded after the delay has started; use only what is known at prediction time.

## 12. Impact logic (no figures)

Days saved come from the bottleneck step, times volume. A business case needs: baseline and its spread by step, build and running costs, team capacity, the cost of errors and complaints, and the effect measured in the pilot.

## 13. Roadmap

1. Map the process and extract step timestamps; exit when you can show wait versus work time by step.
2. Fix the largest wait and add triage rules; run the pilot.
3. Only if predictable, actionable stalls remain, build the stall model.

## Assumptions to confirm

Timestamps exist per step; "9 days" is application to decision; the target is a distribution goal, not only the average.

## Next steps

A data-profiling pass on the event log (Advanced EDA skill), then pilot design (Statistical Analysis & Experimentation). Brief: "Loan application event log, ID, step, timestamps, outcome; find wait versus touch time by step and the 90th-percentile cases."

**One question that would change the plan most:** do you have timestamps for each step of the process, or only start and end dates?
