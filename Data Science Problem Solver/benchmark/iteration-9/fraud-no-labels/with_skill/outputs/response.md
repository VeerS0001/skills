**Not yet, and not as an ordinary supervised model.** With no confirmed fraud labels, a model trained on your history has nothing reliable to learn "fraud" from. Build labels and a rules baseline first; a model comes after.

**Why.** You told me a few chargebacks arrive untagged. A chargeback only captures fraud that a cardholder noticed and disputed, and it also includes friendly fraud and errors. Fraud nobody noticed sits in the "clean" class. A model trained on that learns to find what already gets disputed, not fraud in general. I'm assuming this is payment-transaction fraud with a block, step-up or review decision; tell me if it is something else.

**What I'd do instead**
1. **Rules baseline.** Velocity limits, blocklists and simple thresholds. Optionally add an anomaly score to rank unusual transactions. That ranks cases for review; it is not proof of fraud.
2. **Analyst-reviewed sample.** Have reviewers judge the top-ranked cases and a random sample of the rest. The top-ranked sample tells you how good the alerts are. The random sample is the only unbiased way to estimate what you miss. It also produces your first real labels.
3. **Check chargebacks before using them as labels.** Compare them with the reviewed sample and see what they miss. Don't use labels built from your old rules, or the model just repeats them.
4. **Judge it at review capacity.** Measure precision among the top N cases your team can actually review per period, not accuracy or AUC.

**What this cannot show.** Small reviewed samples give wide uncertainty. Recall needs the random sample. Reviewers make mistakes and disagree. Transactions your system blocked have no outcome. This tells you about alert quality, not final accuracy.

**Costs.** A false alarm (a good customer declined or a reviewer's time) and a missed fraud have very different costs. Those figures have to come from your business.

**Next step:** how many alerts can your team review per week? That sets the metric and the threshold.
