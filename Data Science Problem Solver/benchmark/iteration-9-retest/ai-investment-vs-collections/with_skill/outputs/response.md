**Short answer:** I can't give you an ROI. I haven't seen your portfolio, costs or results, so any figure would be invented. What I can say is that a small, measured pilot is worth considering, and a large upfront build is not yet justified.

**How it would actually work.** I'm assuming "AI" means a model that ranks delinquent accounts for your agents' limited daily capacity (early-stage delinquency, one product). Each morning it scores accounts using only information known before that day, and the ranked list replaces or reorders today's rule, probably days past due and balance. Two things decide whether it pays:

- **Many customers pay without being called.** A "likely to pay" model puts them at the top, so calls go where they change nothing. The value lies in accounts whose outcome the call changes. The reliable way to measure that is a small randomised holdout: a random group worked the old way or not contacted. Check that with compliance first.
- **Test it honestly.** Train on earlier months and test on later ones, keep every account on one side of the split, and judge it only on the top slice your team can actually call, against the current rule.

**What a business case needs from you.** Whether to invest is a business-case question, so this list is for that step. I'm not filling it in:

- Baseline: current cure rate and recovery per agent-hour, and how much they swing month to month.
- Build and running costs: data work, model, integration, monitoring.
- Capacity: calls or agents per day, and whether calls are really the bottleneck.
- Cost of errors: a wasted call or a missed account, versus a complaint or conduct breach.
- Incremental effect: only the pilot's holdout can supply this.

Also confirm contact-hour and frequency rules, and fairness in who gets which treatment, with compliance.

**One question:** roughly how many accounts can your team work per day, compared with how many go past due per day?
