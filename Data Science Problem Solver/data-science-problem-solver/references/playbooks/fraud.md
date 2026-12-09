# Playbook: fraud detection

## Contents
1. When this applies
2. Reframe the request
3. Formulation options
4. Labels: the central difficulty
5. Data families
6. Traps specific to fraud
7. Solution ladder notes
8. Evaluation and validation
9. Decision linkage and KPIs
10. Prediction vs intervention
11. Fairness and compliance
12. Hand-offs
13. Questions to ask first

## 1. When this applies

"Detect fraudulent transactions", "flag suspicious applications", "reduce chargebacks", "account takeover", "identify fraud rings", "improve our fraud model", or a claim such as "our fraud model is 99% accurate".

## 2. Reframe the request

- **Which fraud?** Transaction/payment fraud, application (identity) fraud, account takeover, first-party/friendly fraud, merchant fraud, internal fraud. Each has different data, labels and timing.
- **What decision and when?** Block in real time, step up authentication, send to manual review, or investigate after the fact. Real-time decisions impose latency limits and a very different cost of error.
- **What is the capacity?** Reviewers and investigation hours cap how many alerts can be worked.
- **What are the costs?** Fraud loss prevented vs the cost of false positives (declined good customers, friction, review effort). These costs usually differ greatly and must come from the business.

## 3. Formulation options

| Option | When | Note |
|---|---|---|
| Rules and thresholds | Known patterns; immediate response; transparency | Always the baseline; fast to adapt to new attacks |
| Supervised classification | Reasonable volume of confirmed labels | Rare event; imbalance; label delay |
| Anomaly / unsupervised | Few or no labels; novel patterns | Evaluation needs analyst review; many false alarms |
| Graph/network analysis | Rings, shared devices/identities | Needs relational data; hand to Feature Engineering/ML Engineer |
| Hybrid | Rules + model score + review queue | Commonest in practice `[Established]` |

## 4. Labels: the central difficulty

- **Delay:** confirmation (chargebacks, investigations) may arrive weeks or months later. The most recent period has immature labels; the model's training data lags reality.
- **Selection:** only investigated or disputed cases are labelled. Frauds that were never noticed are in the "legitimate" class. Cases blocked by the old system have **no observed outcome** (what would have happened is unknown).
- **Noise:** disputes include friendly fraud and errors; confirmed fraud may be misclassified.
- **Definition:** suspected vs confirmed vs loss-bearing fraud.
Implications: say what the label really measures (e.g. "fraud that was detected and confirmed"); note that a model trained on it learns to find what the old process found `[Hypothesis]`; plan label-maturity handling and, if possible, random sampling for review to get unbiased labels.

## 5. Data families

Transaction details; account/customer history and tenure; device, IP, location and session behaviour; velocity and aggregates over time windows; merchant/counterparty information; identity and application data; network links (shared attributes); external signals. For each: available at the **decision moment** and within the **latency budget**?

## 6. Traps specific to fraud

1. **Accuracy trap:** with a very low fraud rate, "99.x% accuracy" is achievable by flagging nothing (Concept Note 4). Demand the base rate, precision/recall and a baseline.
2. **Label leakage** from post-event signals (chargeback codes, investigation notes, account-closure flags).
3. **Random split** ignoring time: fraud patterns drift and adapt; evaluate out-of-time.
4. **Counterfactual blindness:** blocked transactions have no outcome; evaluating only on approved ones is biased.
5. **Adversarial adaptation:** fraudsters respond to the system; performance decays.
6. **Aggregates leaking the future** (velocity windows extending past the as-of time).
7. **Ignoring capacity:** more alerts than reviewers means the effective recall is lower.
8. **False-positive cost ignored:** declining good customers has direct and long-term costs.
9. **Evaluating on recent immature labels** as though final.
10. **Training/serving skew:** features computed differently in batch vs real time.

## 7. Solution ladder notes

- **L0/L1:** rules, velocity limits, blocklists, manual review thresholds. Strong baseline; rapid response.
- **L2:** simple interpretable models for review scoring where explainability matters.
- **L3:** tree-based supervised models are commonly used on tabular fraud data `[Established]`; confirm value against the rules baseline out-of-time.
- **Anomaly detection:** as a complement for novel patterns or the no-label start, not as proof of fraud.
- **L4:** graph or sequence methods where relational/behavioural structure carries signal and L3 has a measured gap.
- If a recommendation depends on comparative claims for extreme imbalance, use the research hook.

## 8. Evaluation and validation

- **Time-aware** validation with later periods held out; recency checks; account for label delay.
- **Metrics at capacity:** precision and recall at the number of alerts reviewers can handle; cost-weighted loss using business-supplied costs; precision-recall views rather than accuracy; ROC AUC only as a ranking summary.
- **Baseline:** current rules; performance of the combined system.
- **No-label path:** analyst-reviewed samples of top-ranked cases (alert quality) and random cases (the only unbiased estimate of what was missed); **precision at review capacity** (precision among the top N the team can review); proxy labels (chargebacks, closures, rule hits) validated against the reviewed sample before use; alert volume vs capacity (see [evaluation-strategy.md](../evaluation-strategy.md)).
- **Limits to state:** small reviewed samples mean wide uncertainty; recall needs the random sample; reviewer error and inconsistency; blocked cases have no outcome; unnoticed fraud counts as clean. Report alert quality, not final accuracy.
- **Segment view:** by channel, merchant type, geography, customer tenure.
- **Monitoring** for drift and attack adaptation; hand to Model Evaluation and MLOps.

## 9. Decision linkage and KPIs

Fraud loss rate, detection rate at fixed false-positive rate (or vice versa), review precision, alert volume vs capacity, customer-friction measures (false-decline rate, complaints), time to detect. Do not state expected improvements; specify what to measure and compare against the baseline.

## 10. Prediction vs intervention

Primarily prediction feeding a block/review action. Note that blocking changes behaviour and data (feedback). If the question is "what action deters fraud" (e.g. step-up authentication), it is an intervention problem and needs controlled testing.

## 11. Fairness and compliance

Disparate impact in who is flagged or declined; explainability for customer disputes; data protection for device/location data; regulatory expectations for transaction monitoring where relevant (confirm with compliance, jurisdiction-dependent).

## 12. Hand-offs

Advanced EDA (label maturity, base rate, drift); Feature Engineering (velocity, device and graph features, leakage control); Machine Learning Engineer (imbalanced and anomaly models); Model Evaluation (capacity-based metrics, drift); Statistical Analysis (sampling for unbiased labels, tests of step-up actions); MLOps (real-time serving, latency, monitoring).

## 13. Questions to ask first

1. Which fraud type and which decision (block, step-up, review) and at what latency?
2. How are labels obtained, how long do they take, and which cases are never labelled?
3. Review/investigation capacity and the cost of a false positive vs a missed fraud?
4. Current rules and system performance?
5. Fraud base rate and volume (events, not just rows)?
