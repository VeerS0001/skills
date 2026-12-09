# Credit framing core (shared by the credit and collections playbooks)

Read this first for any problem involving lending, delinquency, defaults, collections or repayment behaviour. It covers **problem framing**: definitions, windows, censoring, selection bias, decision linkage and validation traps. It deliberately stops before modelling methodology (scorecard construction, PD/LGD/EAD estimation, calibration techniques, regulatory capital, IFRS 9 / CECL), which belongs to the Credit Risk & Financial Modelling skill.

Definitions below are common conventions marked `[Established]`. Institutions differ; always confirm the user's own definitions and treat yours as `[Assumption]`.

## Contents
1. Scoring contexts along the lifecycle
2. Populations
3. Delinquency and default definitions
4. Windows and the timeline
5. Label maturity, censoring and competing outcomes
6. Vintages and cohorts
7. Selection bias
8. Data traps
9. Decision linkage
10. Validation traps
11. Fairness and compliance flags
12. Questions to ask first
13. What to hand to the Credit Risk skill

## 1. Scoring contexts along the lifecycle

| Context | Decision | Information available | Typical target |
|---|---|---|---|
| **Application** | Approve / decline / price / set limit | Application and bureau data at the application date | Default within a performance window after booking |
| **Behavioural / account management** | Limit changes, retention, early actions | Repayment and usage history to date | Default or delinquency within a horizon |
| **Early warning** | Flag deteriorating accounts before they miss payments | Recent behaviour and external signals | Roll to a defined delinquency state within a horizon |
| **Collections** | Whom to contact, how, when, with what offer | Delinquency status, contact history, behaviour | Cure/payment within a horizon (see collections playbook) |
| **Recovery (post-default)** | Strategy for defaulted balances | Default date info, collateral, history | Amount or probability recovered |

Say which context the problem is in. The same word ("risk score") means different units, windows and information in each.

## 2. Populations

| Population | Meaning | Why it matters |
|---|---|---|
| **Through-the-door (TTD)** | Everyone who applied | The population an application model will actually score |
| **Approved** | Passed the decision | Smaller; shaped by past policy |
| **Booked** | Approved *and* took the loan | Where outcomes exist; further shaped by customer choice |
| **Active** | Currently open accounts | Needed for behavioural models; excludes closed/churned |
| **In delinquency** | Past due at the as-of date | The collections population |

Outcomes exist only for booked accounts. Anything that must hold for TTD is therefore an extrapolation (see selection bias). Always state which population the model is trained on and which it will score.

## 3. Delinquency and default definitions

**Days past due (DPD):** days since the oldest unpaid due amount fell due. Details vary: grace periods, minimum-amount materiality thresholds, how partial payments are allocated, treatment of due-date changes, calendar vs business days. These conventions change who is "delinquent" `[Established]`; confirm them.

**Delinquency buckets:** typically bands of DPD (e.g. current, 1-29, 30-59, 60-89, 90+), but band edges differ by institution and product. Do not assume.

**Default definitions** vary and must be chosen deliberately; they change the target, the base rate and the model:

| Definition | Notes |
|---|---|
| 90+ DPD (or similar) | A common operational definition `[Established]`; prudential frameworks commonly combine a 90 DPD criterion with an "unlikely to pay" criterion `[Established]` |
| 60 or 30 DPD | Earlier signal, more events, but more cures; a different business question |
| Charge-off / write-off | Late, policy-driven, depends on accounting practice |
| Bankruptcy / legal / insolvency | Event-based, rare |
| Restructured / forbearance | Often treated as a distress signal; handling affects labels |
| Composite | Any of the above |

**"Ever" vs "at" the end:** "ever reached 90+ DPD within 12 months" vs "is 90+ DPD at month 12". They give different base rates and different cure behaviour. State which.

**Cure:** returning to a defined better state (e.g. current). Define the state and how long it must persist; early cures that re-roll (re-delinquency) inflate success measures.

Write the definition into the Decision Card and the ledger. If the user has not defined it, it is `[Assumption]` and often a Clarify-first trigger.

## 4. Windows and the timeline

```
  history ------------------ as-of / decision date ---------------------> outcome
  |<--- observation window --->|T|<------------ performance window --------------->|
   inputs from here (as recorded    label from here; only for accounts whose full
   at that time)                    window has elapsed
```

| Window | Question |
|---|---|
| **Observation window** | How much history may inputs use? (application: none or bureau history; behavioural: last N months) |
| **Performance / outcome window** | How long after the as-of date do we watch for the event? |
| **Seasoning** | How long after booking before defaults emerge? Early-life behaviour differs from mature behaviour |

Choosing the performance window is a trade-off, not a number to copy:
- **Shorter:** more mature data and faster feedback, but misses late defaults and under-represents slow-burn risk.
- **Longer:** captures more of the loss, but data is older, reflects older policy and takes longer to mature.
- Inspect, when data exists, how the cumulative default rate by months-on-book flattens `[Hypothesis]`: windows are typically chosen where it stabilises enough for the decision.

For application models, as-of = application date (information as at that date, including **point-in-time bureau data**). For behavioural/collections models, as-of = snapshot date (statement, month-end, or day).

## 5. Label maturity, censoring and competing outcomes

- **Right-censoring:** accounts with less elapsed time than the window have incomplete outcomes. Labelling them "good" biases the recent cohorts' default rate downwards. Options: restrict to matured accounts; use time-to-event methods; evaluate recent cohorts with early indicators and say so. (See Concept Note 2.)
- **Competing outcomes:** prepayment, closure, transfer, sale of the portfolio, death/fraud reclassification. Accounts that leave the book cannot default later. Decide: treat as censored, as non-default, or as a separate state; each choice biases results differently and should be an explicit decision `[Recommendation]`.
- **Indeterminates:** accounts in an ambiguous state (e.g. 30-60 DPD, never clearly good or bad). Excluding them sharpens the target but removes the middle of the population; define the policy and its impact.
- **Re-ageing, rescheduling, modifications:** these reset DPD without resolving distress. Treating the reset as a cure creates labels that look good.

## 6. Vintages and cohorts

A **vintage** is a cohort of accounts originated in the same period. Vintage analysis tracks cumulative default or loss by months on book across cohorts `[Established]`.

Why it matters for framing:
- Cohorts differ in policy, marketing, mix and the economy they met; pooling hides this.
- Out-of-time validation should hold out **later vintages**, not random accounts.
- A model trained mostly on one economic regime may not transfer; state which regimes the data covers.

## 7. Selection bias

| Where | Mechanism | Consequence |
|---|---|---|
| **Application models** | Only approved and booked accounts have outcomes | The model is trained on a truncated population and scored on everyone; behaviour near and below the old cut-off is extrapolated |
| **Overrides** | Underwriters accepted some below-cut-off applicants, declined others above | Hidden variables drive both approval and outcome |
| **Collections** | Contacts, offers and channels were not randomly assigned | The apparent effect of contact is confounded by who was chosen |
| **Early-warning** | Only accounts that stayed open are observed | Survivorship |
| **Behavioural** | Limit changes and actions reshape the data the next model sees | Feedback loops |

Mitigation menu (framing level): name the gap; compare training and scoring populations; consider reject-inference approaches or a controlled exploration slice where legally and commercially feasible; for treatment questions use randomised holdouts. Method detail -> Credit Risk skill (reject inference) and Statistics skill (experiments).

## 8. Data traps

- **Point-in-time:** bureau attributes and balances must be as seen at the as-of date, not as later refreshed or restated.
- **Payment posting lags:** a payment made before the snapshot may post after it; the snapshot then shows delinquency that the true state did not. Conversely, late-posted data can leak.
- **Restated balances / back-dated corrections.**
- **Customer vs account level:** customers with several accounts; contagion across accounts; level of the target.
- **Definition changes** over time (DPD calculation, bucket edges, charge-off policy) and **system migrations**.
- **Portfolio acquisitions/sales** and product changes that make history non-comparable.
- **Closed-account histories** dropped from "current" tables (survivorship).
- **Manual or discretionary fields** (notes, overrides, flags) populated after events.

## 9. Decision linkage

Say where the output is used and what changes:

| Use | Metric the decision cares about | Notes |
|---|---|---|
| Approval cut-off | Bad rate at a given approval rate, or approval rate at a given bad rate | Capacity here is *volume* |
| Risk-based pricing / limits | Calibrated probabilities and loss estimates | Needs calibration, LGD/EAD -> Credit Risk skill |
| Early actions | Precision at the number of accounts the team can act on | Action effectiveness matters |
| Collections prioritisation | Incremental recovery at contact capacity | See collections playbook |
| Provisioning / capital | Calibrated, stable estimates under regulation | Out of scope here; hand off |

Always connect to the KPI and name where the metric-to-KPI chain can break (see [translation-chain.md](../translation-chain.md)).

## 10. Validation traps

- Random splits across time or across rows of the same account.
- Evaluating only on approved accounts and claiming performance for TTD.
- Ignoring vintage effects: performance averaged over cohorts hides deterioration.
- Not checking **calibration** when probabilities feed pricing or provisioning.
- Using a window whose label has not matured for recent data.
- Training in a benign period, testing in a benign period, deploying into stress.
- Ignoring **stability** (score and input distributions across vintages).
- Reporting a headline discrimination figure with no baseline or segment breakdown.

Plan: out-of-time/out-of-vintage validation with grouping, stability and segment views, and calibration where needed. Execution -> Model Evaluation & Validation skill.

## 11. Fairness and compliance flags

Lightweight, not legal advice; requirements depend on jurisdiction, product and regulator, and need confirmation from compliance/legal:
- Protected attributes and proxies (location, name, device, education, certain bureau or behavioural fields) and disparate impact.
- Adverse-action / reason-code or explanation obligations for credit decisions.
- Fair-treatment and conduct rules for collections (contact times and frequency, channels, treatment of vulnerable customers, dispute handling).
- Data protection and consent, particularly alternative data.
- Model governance expectations (documentation, independent validation).

Carry the flags into the risk section and the roadmap as checkpoints.

## 12. Questions to ask first (credit)

1. Which scoring context (application, behavioural, early warning, collections, recovery)?
2. What is the **default / delinquency / cure definition** in use, and how are DPD and buckets calculated?
3. What is the **decision and capacity** the score feeds?
4. What was the **past policy** (cut-offs, overrides, treatment rules) that shaped the data?
5. How much **history and how many matured events** exist, and across which economic conditions?
6. What is the **current approach** (rules, scorecard) and its measured performance?
7. What are the **explainability/regulatory** requirements?

## 13. What to hand to the Credit Risk skill

PD/LGD/EAD modelling, scorecard development and binning, calibration, reject-inference methods, delinquency-transition modelling methodology, expected-loss and provisioning frameworks, regulatory and capital topics. Provide: the framing (target, windows, population), the selection-bias flags, the decision linkage, and the validation plan.
