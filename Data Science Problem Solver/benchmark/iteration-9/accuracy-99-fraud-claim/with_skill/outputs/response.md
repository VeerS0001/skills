No, I can't sign off on that number. A model that flags nothing at all scores 99.7% accuracy when fraud is 0.3% of transactions: "everything is legitimate" is right 997 times out of 1,000 (illustrative, not real data) and catches zero fraud. So 99.7% says nothing about whether this model works. That doesn't mean the model is bad; it means this evidence can't show it is good.

**What I'm going on:** You told me the accuracy and the fraud rate. I'm assuming it is plain accuracy on a held-out test set. I haven't seen the model or the data.

**What I'd need to see before deployment (standard practice):**
- **Fraud-specific results:** precision (of flagged cases, how many are real fraud) and recall (of real fraud, how much was caught), compared with your current rules and with "flag nothing" as baselines.
- **Results at review capacity:** precision among the top N alerts your team can actually review per period, plus what a false alarm costs (declined good customer, review time) versus what a missed fraud costs. These two costs set the threshold.
- **A time-aware test:** the test set should come from a later period than the training data, not a random split, and recent labels should be treated cautiously because chargebacks can take weeks or months to arrive.
- **Leakage check:** no features recorded after the event, such as chargeback codes or investigation notes.

**What the test cannot show:** labels usually cover only fraud that was caught, so missed fraud looks "clean". The only unbiased estimate of what the model misses is analysts reviewing a random sample of cases it did not flag.

Next step: how many alerts can your team review per day? With that, ask your data scientist for precision and recall at that volume.
