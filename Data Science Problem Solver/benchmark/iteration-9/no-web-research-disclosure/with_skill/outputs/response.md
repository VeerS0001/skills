# Graph neural network vs gradient boosting for transaction fraud: Full Blueprint

**Research status:** no live research performed in this session. I had no web access, so I cannot give you opened, checked sources. Everything about method performance below is `[Established]` (standard practice from general knowledge, not looked up today), `[Hypothesis]` or `[Recommendation]`. Tags: `[Stated]` you told me, `[Assumption]` taken as true for now, `[Open]` unknown, `[Established]` standard methodology, not checked today.

## Executive summary

I can't tell you from published evidence that a graph neural network (GNN) beats gradient boosting for your case, and nobody can without your data. The published results I could point to come from other datasets, labels and fraud types, so they only help shortlist methods. My recommendation is to build a tuned gradient-boosting model on your transaction data, add graph-derived features to it (shared devices, cards, merchants, counterparties), and only then test a GNN against that strengthened baseline on later-period data. A GNN is justified only if relationships between entities carry fraud signal that those features miss, and that gap is measured, not assumed. The main risks are weak or delayed fraud labels, and a latency or operations cost that a GNN adds. Next step: confirm the fraud type, decision and capacity (questions in section 2), then run a data-readiness pass.

## Translation Chain

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| Reduce fraud loss without declining good customers | Block, step up authentication, or send to review | Does a graph model rank fraud better than a tabular model at the number of alerts we can work? | Rules baseline, gradient boosting (with graph features), GNN as a challenger | Precision and recall at review capacity; cost-weighted loss | Fraud loss rate, false-decline rate, review precision |

*Chain breaks to watch:* better ranking does not cut losses if review capacity is the bottleneck; a model trained on old confirmed fraud may only learn what the old process caught; a GNN that cannot meet the latency budget never reaches the decision.

## 1. Problem Understanding

- Stated request: "Is a GNN better than gradient boosting for transaction fraud?" `[Stated]`
- Underlying problem: the real question is whether *relationships between entities* (accounts, cards, devices, merchants) hold signal that transaction-level features do not. That is a testable question about your data, not a general ranking of algorithms.
- I'm assuming card or payment transaction fraud, with a score used at or shortly after the transaction. `[Assumption]`
- I don't know yet: fraud type (card-not-present, account takeover, mule accounts, merchant fraud), transaction volume, fraud base rate, whether you score in real time or in batch. `[Open]`

## 2. Business Objective

- Decision to improve: which transactions to block, step up or send to review. `[Assumption]`
- Capacity and cost: how many alerts per day reviewers can work, and what a false alarm costs versus a missed fraud. These set the metric and threshold, and I need them from you. `[Open]` Default if unknown: a fixed daily review capacity, with costs to be supplied by finance or fraud operations.
- Baseline: your current rules or model and how it performs today (alert precision, fraud caught, false-decline rate). `[Open]` If nobody has measured it, measuring it is step one.
- Success criteria: set by the business, for example "more fraud caught at the same review load", not "a higher AUC".

## 3. Analytical Problem Formulation

- Problem type: supervised ranking and classification of transactions on a rare event.
- Target (provisional): a transaction is fraud if it is confirmed as fraud (chargeback or investigation outcome) within a fixed maturity window after the transaction. The label means "fraud that was detected and confirmed", not "all fraud". `[Assumption]`
- Prediction time: at authorisation (or the batch run time). Only information known then may be used.
- Prediction vs intervention: mostly prediction feeding a block or review action. Blocking changes fraudster behaviour and your future data. If the question becomes "which action deters fraud" (for example step-up authentication), that needs a controlled test.

```
DECISION: Problem type and target
RECOMMENDATION: Rank transactions by confirmed-fraud risk within a fixed maturity window   [Recommendation]
WHY IT FITS: The action (review, step-up, block) works from a ranked list under a capacity limit.
ALTERNATIVES & WHY LESS SUITABLE:
  - Anomaly detection only -> useful with no labels or for novel attacks; weak as the main model if you have confirmed labels
  - Node or account-level fraud classification -> fits ring or mule detection, but changes the unit of analysis; only if that is the decision
SUPPORTING ASSUMPTIONS: Confirmed labels exist at usable volume [Open]; maturity window is known [Open]
LIMITATIONS & TRADE-OFFS: The label reflects what the old process found; unnoticed fraud is counted as clean; blocked transactions have no outcome
WOULD CHANGE IF: Labels are too few or too late (move to rules plus anomaly detection plus a review programme to create labels); the decision is about accounts, not transactions
```

## 4. Required Data

| Dataset | Grain | Keys | Timestamps | Availability at prediction time |
|---|---|---|---|---|
| Transactions | One per transaction | transaction, account, card, merchant | event time, posting time | Yes, but check which fields are set after authorisation |
| Fraud labels | One per confirmed case | transaction or account | report date, confirmation date | No: arrives days to months later |
| Entity attributes and links | Account to device, card, address, IP, merchant, counterparty | entity ids | first seen, last seen | Only links that existed before the as-of time |
| Current rules and decisions | One per decision | transaction | decision time | Yes; also gives the baseline |

You have not shared any data, so I have not looked at any. These are the things I would need to inspect.

## 5. Data Quality Considerations

- **Label delay and maturity:** recent transactions have immature labels. Treating them as final makes the latest period look cleaner than it is.
- **Selection:** only investigated or disputed cases are labelled; transactions blocked by the old system have no observed outcome.
- **Graph data quality:** shared-attribute links can be noisy (shared public IPs, corporate cards, one device used by a family), which creates false connections and very large hub nodes.
- **Timeliness of links:** a graph built on the full history includes edges that did not yet exist at prediction time.
- **Gate 2 (data feasibility), provisional:** **Conditional Go**. It rests on assumptions, not on data I have seen. It becomes Go if there are enough confirmed fraud events (events, not rows), the labels have a known maturity window, and entity links are stored with timestamps. If not, collect data first.

## 6. Key Hypotheses

| # | Hypothesis | How to test | What would refute it |
|---|---|---|---|
| H1 | Fraud clusters around shared devices, cards or counterparties, beyond what each transaction shows alone `[Hypothesis]` | Compare fraud rate among entities linked to known fraud versus unlinked, using only links known at the time | Linked entities show no higher fraud rate |
| H2 | Graph-derived features added to gradient boosting capture most of that signal `[Hypothesis]` | Gradient boosting with and without graph features, on later-period data | Large remaining gap that only a learned graph model closes |
| H3 | A GNN adds value on top of H2 at review capacity, within the latency budget `[Hypothesis]` | GNN challenger vs the best gradient-boosting model, same split, same capacity | No gain, or a gain that disappears out-of-time |
| H4 | Fraud patterns shift enough that a graph model's advantage decays faster than a simpler one `[Hypothesis]` | Compare performance over successive later periods | Stable advantage across periods |

## 7. Possible Solution Approaches

Start with rules, then a statistical or tree model, then a graph model only if a lower step has a measured shortfall.

| Criterion | Rules (current) | Gradient boosting, transaction features | Gradient boosting plus graph features | GNN |
|---|---|---|---|---|
| Fit to the decision | Medium | High | High | High if relational signal is strong `[Hypothesis]` |
| Data readiness | High | High | Medium (needs linked entity data) | Low to Medium (needs graph pipeline) |
| Explainability and reason codes | High | Medium (feature attributions) | Medium | Low |
| Operational complexity and latency | Low | Low to Medium | Medium | High (graph lookups at scoring time) |
| Time to value | Immediate | Weeks | Longer | Longest |
| Maintenance and drift burden | Manual upkeep | Medium | Medium | High |

Ratings are judgement `[Recommendation]`, not measured results. Gradient-boosted trees are commonly a strong choice on tabular fraud data `[Established]`; graph methods are commonly proposed where relational structure matters `[Established]`. How the two compare for *your* data is an empirical question that I cannot answer from memory.

## 8. Recommended Methodology

1. Keep the rules as the baseline and as part of the final system. Hybrid (rules plus model score plus review queue) is the commonest setup `[Established]`.
2. Build gradient boosting on transaction, account, device and velocity features, with features computed only from data up to the as-of time.
3. Add graph-derived features (number of accounts per device, shared-counterparty counts, exposure to known-fraud neighbours using only past confirmed labels).
4. Run a GNN as a challenger only if step 3 leaves a measured gap or the fraud type is explicitly network-shaped (rings, mule accounts).

```
DECISION: Modelling approach
RECOMMENDATION: Gradient boosting with graph features as the primary candidate; GNN as a challenger gated by a measured gap   [Recommendation]
WHY IT FITS: Cheapest path that tests whether relationships matter; respects latency and explainability; the GNN has to earn its added complexity
ALTERNATIVES & WHY LESS SUITABLE:
  - GNN first -> highest cost and lowest explainability before knowing if graph signal exists
  - Gradient boosting on transaction features only -> may miss ring or shared-entity patterns (H1 tests this)
  - Rules only -> slow to adapt to subtle or interacting patterns; keep as baseline
SUPPORTING ASSUMPTIONS: Enough confirmed fraud events [Open]; entity links stored with timestamps [Open]
LIMITATIONS & TRADE-OFFS: Hand-built graph features capture only the relationships you thought of
WOULD CHANGE IF: H1 is strongly supported and H2 shows a remaining gap (promote the GNN); links are unavailable or too noisy (drop the graph track); latency rules out graph lookups (use batch graph features refreshed periodically)
```

## 9. Feature and Target Strategy

- Target: confirmed fraud within the maturity window; transactions inside the window are excluded from training and evaluation, or evaluated separately.
- Feature families: transaction details; account tenure and history; device, IP, location and session behaviour; velocity aggregates; merchant and counterparty; graph-derived (degree, shared entities, neighbour fraud exposure).
- Leakage guards:
  - Exclude chargeback codes, investigation notes and account-closure flags.
  - Compute velocity and graph features strictly as of the transaction time. A graph built on all data lets a transaction see edges and fraud labels from its own future.
  - For a GNN, message passing must not use neighbours' labels that were confirmed after the as-of time.
  - Keep features computed the same way in batch training and real-time serving (training/serving skew).

## 10. Evaluation and Validation Strategy

- **Primary metric:** precision and recall at the number of alerts your team can review per period, plus cost-weighted loss using business-supplied costs. ROC AUC only as a ranking summary. Accuracy is meaningless at a very low fraud rate.
- **Split:** train on earlier periods, test on later ones, with a gap at least as long as the label-maturity window. Keep a final later-period holdout untouched. Group by account and card so one account is not on both sides. Many rows per account carry less independent information than the row count suggests, so judge differences between models against the number of accounts and fraud events, not rows.
- **Fair comparison:** same split, same features where relevant, same capacity, and a tuned gradient-boosting baseline. A GNN beating an untuned baseline shows nothing.
- **Segments and time:** results by channel, merchant type, geography, tenure, and across successive periods to see decay.
- **No-label or weak-label path:** have analysts review a sample of top-ranked cases (alert quality) and a random sample of the rest (the only unbiased estimate of what was missed). Check proxy labels (chargebacks, closures, rule hits) against that sample before relying on them; a proxy built from the old rules teaches the model to repeat them.
- **What this evaluation cannot show:** small reviewed samples give wide uncertainty; recall cannot be measured without the random sample; reviewers can be wrong or inconsistent; blocked transactions have no outcome; unnoticed fraud counts as clean. Results measure alert quality, not final accuracy.
- **Online evidence:** a shadow run, then a champion/challenger or holdout pilot, because blocking changes behaviour and offline scores will not capture that.

```
DECISION: Validation design
RECOMMENDATION: Later-period holdout with a maturity gap, grouped by account, judged on precision/recall at review capacity and cost-weighted loss   [Recommendation]
WHY IT FITS: Mirrors how the model will be used (future data, limited reviewers) and avoids memory of past accounts
ALTERNATIVES & WHY LESS SUITABLE:
  - Random split -> lets the model learn from the future; overstates performance
  - AUC or accuracy alone -> not tied to capacity or cost
  - Offline-only comparison -> blind to behaviour change after blocking
SUPPORTING ASSUMPTIONS: Review capacity and error costs can be supplied [Open]
LIMITATIONS & TRADE-OFFS: Gap length costs recent training data; small fraud counts make differences between models noisy
WOULD CHANGE IF: Fraud events are too few for a stable holdout (use rolling-origin evaluation and report uncertainty); costs cannot be supplied (compare at several capacities)
```

## 11. Potential Risks and Limitations

| # | Risk | How it arises here | Mitigation |
|---|---|---|---|
| 1 | Future leakage through the graph | Edges or neighbour fraud labels dated after the transaction | Build graphs as-of the transaction time; audit link timestamps |
| 2 | Label bias | Model learns what the old process caught | Random review sample; label-maturity handling |
| 3 | Noisy or hub links | Shared public IPs, corporate cards, family devices | Cap or down-weight hub nodes; review link quality |
| 4 | Adversarial adaptation | Fraudsters change behaviour, including how they share devices | Monitor performance by period; keep rules for fast response |
| 5 | Capacity | More alerts than reviewers lowers effective recall | Set threshold from capacity |
| 6 | Latency and training/serving skew | Graph lookups at scoring time | Decide batch vs real-time graph features early |
| 7 | Explainability | GNNs are hard to explain to reviewers and in disputes | Reason codes from the gradient-boosting model; use GNN scores as an input, not the sole basis |
| 8 | A GNN win that doesn't transfer | Gains measured on a weak baseline or a lucky split | Tuned baseline; successive later periods |

- Fairness, compliance and privacy flag (confirm with compliance; depends on jurisdiction): who gets flagged or declined and by what proxies (location, device, counterparties); explanation requirements for customer disputes; data protection for device and location data; guilt-by-association effects when a customer is linked to a fraud-connected entity.

## 12. Expected Business Impact

- Mechanism: more fraud caught per reviewed alert, fewer good customers declined, lower loss.
- KPI tree: fraud loss rate <- detection at capacity, time to detect; customer friction <- false-decline rate, complaints; efficiency <- review precision.
- To estimate impact you need: current fraud rate and loss, current rule performance and its variation, volume, review capacity, cost per false alarm and per missed fraud, build and run cost of the graph pipeline, and the incremental effect from a shadow or holdout pilot. I have not given figures because none of these were provided.

## 13. Step-by-Step Implementation Roadmap

| Phase | Objective | Key activities | Exit criteria |
|---|---|---|---|
| 1 | Confirm definitions and data | Fraud type, decision, label maturity, capacity, costs; profile the data and link timestamps | Target agreed; Gate 2 verdict upgraded or No-Go |
| 2 | Baseline | Measure current rules out-of-time at capacity | Baseline numbers documented |
| 3 | Gradient boosting | Transaction features, then graph-derived features (H1, H2) | Clear comparison on later-period data |
| 4 | GNN challenger | Only if H1 holds and a gap remains | Gain over the best baseline at capacity, across periods, within latency |
| 5 | Shadow and pilot | Shadow run, then holdout; reviewed samples | Gain confirmed online |
| 6 | Deploy and monitor | Drift, attack adaptation, alert volume | Monitoring owner named |

## Decision log

| # | Decision | Recommendation | Key assumption | Status |
|---|---|---|---|---|
| 1 | Target | Confirmed fraud in maturity window | Labels exist, maturity known | Proposed |
| 2 | Approach | Gradient boosting plus graph features; GNN as gated challenger | Links timestamped | Proposed |
| 3 | Validation | Later-period, grouped, at capacity | Capacity and costs supplied | Needs data |

## What I could not do: the evidence you asked for

You asked for the evidence. Here is what I can and cannot give you.

- **Not done:** no lookup of published comparisons between GNNs and gradient boosting, so no research log and no verified sources. I am not naming papers or quoting results from memory, because I cannot check them and a wrong citation is worse than none.
- **What exists, in general terms:** there are published studies that compare graph-based and tree-based models on transaction fraud, and some benchmark datasets used for it. Results depend heavily on the dataset, label definition, baseline tuning and split, and benchmark datasets are not your fraud population. Search for peer-reviewed studies on transaction-fraud graph methods with a tuned tree-based baseline and a time-based split, and read the setting before comparing it to yours.
- **How to use it:** published results only shortlist methods. The decision rests on your own out-of-time validation and on the governance trade-offs (explainability, monitoring, stability, latency). If you paste any of this into a model-risk or board paper, check every claim against the published sources first and base it on your own validation.

## Assumption and Evidence Ledger

| # | Item | Tag | Status | How to confirm |
|---|---|---|---|---|
| A1 | Card or payment transaction fraud, decision at authorisation or batch | `[Assumption]` | Open | Confirm fraud type and latency |
| A2 | Confirmed labels exist at usable volume, with a known maturity window | `[Open]` | Open | Count fraud events and label lag |
| A3 | Entity links are stored with timestamps | `[Open]` | Open | Inspect source tables |
| A4 | Review capacity and error costs can be supplied | `[Open]` | Open | Fraud operations and finance |
| A5 | Gradient boosting is strong on tabular fraud data | `[Established]` | Not looked up | Test against rules and a simple baseline |
| A6 | A GNN adds value over graph-feature gradient boosting | `[Hypothesis]` | Untested | H3 |

## Hand-off briefs

```
HAND-OFF BRIEF -> Advanced EDA & Data Profiling
CONTEXT: Considering a GNN vs gradient boosting for transaction fraud; decision is block, step-up or review under limited reviewer capacity.
WHAT WE DECIDED: Unit = transaction; target = confirmed fraud within a maturity window; features only as of authorisation time.
KEY FACTS: No data inspected yet. Fraud type, volume and base rate unknown [Open].
ASSUMPTIONS: Entity links (device, card, counterparty) have first-seen timestamps [Open].
RISKS TO WATCH: Label maturity by month; fields set after authorisation; hub nodes; link timestamps; population drift.
THE ASK: Profile transactions, labels and links: grain, duplicates, fraud events by month, label lag, link coverage and timestamps, suspected leakage columns.
DELIVERABLE EXPECTED: Data-quality and leakage report with a go/no-go on the target definition and on building a graph.
OUT OF SCOPE: Modelling; business case.
```

```
HAND-OFF BRIEF -> Feature Engineering & Selection
CONTEXT: Same problem; baseline is a tuned gradient-boosting model, with a GNN as a gated challenger.
WHAT WE DECIDED: Features as of transaction time; families = transaction, account history, device/session, velocity, merchant/counterparty, graph-derived.
KEY FACTS: Capacity and costs pending [Open].
ASSUMPTIONS: Graph built from past edges only; neighbour fraud exposure uses only labels confirmed before the as-of time.
RISKS TO WATCH: Future edges and labels in graph features; batch vs real-time skew.
THE ASK: Design as-of-safe velocity and graph features with leakage guards.
DELIVERABLE EXPECTED: Feature spec and leakage checklist.
OUT OF SCOPE: Model training; GNN architecture.
```

```
HAND-OFF BRIEF -> Model Evaluation & Validation
CONTEXT: Compare rules, gradient boosting, gradient boosting with graph features, and a GNN.
WHAT WE DECIDED: Later-period holdout with a maturity gap, grouped by account; primary metric = precision and recall at review capacity plus cost-weighted loss.
KEY FACTS: Review capacity and error costs to be supplied [Open].
ASSUMPTIONS: Reviewed top-ranked and random samples will be available.
RISKS TO WATCH: Wide uncertainty from few fraud events; blocked transactions with no outcome.
THE ASK: Specify the evaluation protocol, capacity-based comparison and uncertainty reporting.
DELIVERABLE EXPECTED: Evaluation plan and comparison template.
OUT OF SCOPE: Building the models.
```

If a recommended specialist skill is not installed, I can continue at that depth here, though it goes beyond planning, so you choose.

**One question that would sharpen this most:** which fraud type and decision is this for (card payments scored in real time, account takeover, mule accounts or merchant fraud), and what is your daily review capacity?
