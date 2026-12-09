**Short answer:** I can't give you an ROI figure, and any number I gave would be invented. I haven't seen your portfolio, your costs or how collections performs today, and the real return depends on one thing nobody can know yet: how many of your delinquent customers would pay *because* of a contact, versus paying anyway. What I can do is show how an AI collections system would work, what would make it pay off, and the inputs and pilot needed to calculate the ROI properly. Tags used below: `[Stated]` you told me, `[Assumption]` taken as true for now, `[Established]` standard practice from general knowledge (not looked up here), `[Recommendation]` my judgement, `[Open]` unknown.

**Executive summary.** "AI for collections" most often means a model that ranks overdue accounts so a limited team calls the right ones first. That is worth piloting, but the payoff depends on whether contact changes behaviour, which only a test can show. Recommended path: measure today's performance, add a ranking on top of the current rules, and run a small no-contact holdout before committing budget. Main risk: the model ranks people most likely to pay, who are often the ones who would have paid without a call. Next step: gather the business-case inputs listed below.

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| Recover more at lower cost | Whom to contact first, by which channel | Who is likely to cure, and for whom does contact change the outcome? | Rules baseline, then propensity ranking; holdout test | Cure rate in the top slice the team can actually work | Recovery per agent-hour, cost-to-collect |

*Reverse check:* a better ranking does not raise recoveries if agent capacity or contact rules are the bottleneck.

## How it would actually work
I'm assuming (`[Assumption]`) early-stage delinquency, one product, and "AI" means a scoring model, not a chatbot (voice or chat bots are a separate decision; tell me if that's what you meant).

1. **Each morning**, a job takes every account that is 1-30 days past due and builds features using only information available before that moment: payment history and timing, balance and amount due, product attributes, prior contact attempts, app or web activity.
2. **Score** each account on its chance of curing (returning to current) within, say, 14 days `[Assumption]`.
3. **Prioritise:** the top slice matching the day's call capacity goes to agents. Low-risk accounts get a cheap nudge such as an SMS or payment link. Accounts that look hard get an earlier or different treatment.
4. **Feedback:** outcomes are recorded and the model is monitored and retrained.

**Where the value comes from, and where it doesn't.** Many delinquent customers pay without being contacted (self-cure). A model that predicts who will pay puts them at the top of the list, so capacity gets spent on people who needed no call. Value sits with customers whose outcome changes because of contact. Estimating that takes a randomised holdout: a small group deliberately not contacted, or contacted by the existing method, compared with the rest `[Established]`. Check with compliance and the business that holdouts are acceptable.

## Decision cards

```
DECISION: Target definition
RECOMMENDATION: Cure = back to current and staying current for a set period, within 14 days of list-building   [Assumption]
WHY IT FITS: Closer to recovery than "any payment"; the persistence rule stops token payments that re-roll from counting.
ALTERNATIVES: any payment -> includes token payments; promise-to-pay kept -> only people who engaged; amount recovered -> better later, needs cost data
SUPPORTING ASSUMPTIONS: your DPD and cure definitions match standard practice [Open]
LIMITATIONS: recent cycles may not have matured; bounced payments must be excluded
WOULD CHANGE IF: your objective is cash recovered net of cost, not account cure
```

```
DECISION: Solution approach
RECOMMENDATION: Rules baseline -> simple interpretable propensity model -> tree-based model only if it beats the simple one at capacity; uplift (incremental-effect) modelling only after clean holdout data exists   [Recommendation]
WHY IT FITS: Collections is capacity-limited and conduct-regulated; explainability and speed to value matter.
ALTERNATIVES: rules only -> may already capture most of the gain [Hypothesis]; full uplift/optimisation now -> no valid treatment data yet; chatbot -> different problem
SUPPORTING ASSUMPTIONS: contact history is stored with timestamps
LIMITATIONS: propensity alone cannot show incremental effect
WOULD CHANGE IF: today's rules already perform well, or the holdout shows contact adds little
```

```
DECISION: Validation design
RECOMMENDATION: Train on earlier dates, test on later ones with a gap at least as long as the 14-day horizon; keep every row of one account or delinquency episode on the same side of the split; judge results among the top N accounts, where N is daily capacity; then the randomised holdout for incremental effect   [Established]
WHY IT FITS: The same account appears on many days with overlapping outcome windows, so a random split measures memory of accounts. Effective sample size is closer to the number of accounts than rows.
ALTERNATIVES: random split -> leaks the future; AUC over all accounts -> ignores that only the top slice gets worked
SUPPORTING ASSUMPTIONS: enough history across seasons (month-end, salary cycles)
LIMITATIONS: history reflects past collector choices; the model's own prioritisation changes future data
WOULD CHANGE IF: no untreated comparison cases exist (then the holdout is the first thing to build)
```

## Main risks
- **Leakage:** call outcomes or promise-to-pay notes recorded after outreach must not be features.
- **Confounded history:** collectors chose whom to call, so "contacted accounts paid more" proves little.
- **Cost of errors:** a false alarm wastes a call and can annoy a customer; a miss loses recovery. I don't know your relative costs `[Open]`.
- **Fairness and conduct** (not legal advice; confirm with compliance): contact hours and frequency, vulnerable or hardship customers, disputes, data protection, and whether prioritisation or offers disadvantage protected groups or their proxies.

## What a business case needs (none of this is available to me yet)
- Baseline performance today (cure rate, recovery, cost-to-collect) and how much it varies month to month
- Build and running costs: data work, model, integration, monitoring, vendor fees
- Capacity to act: agents, calls per day, channels, contact rules
- Cost of errors: wasted contacts, complaints, disputes, missed recoveries
- Incremental effect of contact, measured in a pilot or holdout, not assumed

ROI is then incremental recoveries minus costs, compared with a fixed-rules alternative. Fixes like better reminder timing or easier payment links may capture part of the gain cheaply.

## Roadmap
1. **Measure the baseline** and self-cure in existing data (exit: agreed definitions and baseline with its spread).
2. **Rules + propensity ranking**, evaluated out-of-time at capacity.
3. **Live pilot** with a no-contact or current-method holdout (exit: incremental effect with a confidence range, complaints within guardrails).
4. **Decide** on scaling or on channel and offer optimisation.

**Facts vs open points:** I'm assuming early-stage, one product, a 14-day cure window and a fixed daily capacity. I don't know your baseline, costs or contact history.

**Next step:** the investment decision belongs to the Business Problem Solving & AI Consulting skill, and the holdout design to the Statistical Analysis & Experimentation skill. Brief for the first: "Lending company assessing an AI collections-prioritisation pilot. Build a business case from baseline cure rate and recovery, costs, agent capacity, error costs and a holdout-measured incremental effect."

One question: roughly how many accounts can your team contact per day, and how many are overdue at any time?
