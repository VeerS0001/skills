# Translation Chain (S4)

The Translation Chain connects the business objective to the analytical method and back to the eventual business decision. Its purpose is to stop two common failures: technical work that no decision depends on, and technical improvements that never reach the business outcome.

## The chain

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|

| Column | What goes in it | Test |
|---|---|---|
| **Business objective** | The outcome the business wants, in business words | Could an executive nod at it? |
| **Decision / action** | Who does what differently because of the output | Is there a named actor and an action? |
| **Analytical question** | The question data can answer to inform that decision | Can it be phrased as a target or estimand? |
| **Method** | The approach (rule, statistical, ML, experiment) | Is it the simplest rung that works? |
| **Metric** | How the method's quality is measured technically | Is it chosen for this decision, not by habit? |
| **Business KPI** | How the business will see the effect | Is it measurable in the business's systems? |

One row per distinct objective-decision pair. Most blueprints have 1-3 rows.

## Building it

1. Start from the **objective** (M1) and ask "what will someone *do* differently?" to fill the decision column.
2. Convert the decision into an **analytical question** (M2): who/what/when is being predicted, estimated or optimised.
3. Fill **method** only after the ladder (M5). Never first.
4. Pick the **metric** (M7) so it reflects the cost of errors and the action capacity.
5. Name the **KPI** (M8): what changes in business terms if the decision improves.
6. Read the row left to right as a sentence: "We want [objective]; so [actor] will [action]; which needs us to answer [question]; using [method]; judged by [metric]; and we will see it in [KPI]."

## Example rows (illustrative)

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| Recover more from early-stage delinquent accounts with the same team | Collections lead prioritises who is called first each day | Which accounts are most likely to be cured within N days if contacted (and which would cure anyway)? | Rule-based baseline, then supervised ranking; treatment effect checked by holdout | Ranking quality at daily capacity; incremental cure vs holdout | Cure rate and recovered amount per agent-hour |
| Reduce credit losses without cutting approvals | Credit policy sets an approval cut-off | What is the probability a new applicant reaches the default definition within the performance window? | Statistical/ML scoring model vs current rules | Discrimination and calibration out-of-time; bad rate at fixed approval rate | Portfolio loss rate at target volume |
| Keep stock available without overstocking | Planner sets reorder quantities | What is the distribution of demand over the replenishment lead time? | Baseline seasonal forecast, then probabilistic model | Bias and error scaled to volume; service-level hit rate | Fill rate and inventory holding cost |

## Check 1: forward (traceability)

Every method, feature family, metric and roadmap step later in the document must trace to a row. If it does not:
- **Cut it**, or
- **Justify it** as supporting infrastructure ("monitoring is needed to keep the KPI stable") and attach it to a row.

This is how scope creep and gold-plating are caught.

## Check 2: reverse (does a better metric reach the KPI?)

For each row, ask what stands between an improved metric and an improved KPI. Flag any of these:

| Break | Example |
|---|---|
| **Capacity** | A better ranking does not raise recoveries if agents cannot work more accounts; only the top-of-list quality matters |
| **Adoption** | Operators ignore scores they do not trust or understand |
| **Action effectiveness** | The model identifies who will pay, but the action does not change behaviour (prediction vs intervention) |
| **Threshold policy** | A well-ranked score with a poorly set cut-off still misallocates effort |
| **Proxy gap** | The target is a proxy (e.g. "payment within 7 days") for the real aim (recovery net of cost) |
| **Lag** | The KPI moves months after the decision; a short pilot cannot show it |
| **Dilution** | The affected population is a small share of the KPI's denominator |
| **Offsetting effects** | Gains in one segment cost another (e.g. more contact, more complaints) |

State which breaks apply and how the plan addresses them (measurement design, pilot, adoption plan).

## Stakeholder summary (the executive summary)

Three to five sentences, no jargon, covering: what we are solving and why; the recommended direction; the main risk or dependency; what happens next. Use the language of the business objective column. Example (illustrative):

> The goal is to recover more from early-stage delinquent accounts without adding agents. We recommend starting with a simple prioritisation rule as the benchmark, then testing whether a model-based ranking improves cures at the number of calls the team can make. The biggest risk is that calling does not change behaviour for accounts that would pay anyway, so we will test with a small control group. Next step: confirm the definition of a cure and extract the contact history.

## Impact logic without invented numbers (M8)

Express expected benefit as a **logic and a measurement plan**, not a figure:
- Mechanism: how the improved decision creates value (cost avoided, revenue gained, risk reduced, time saved).
- KPI tree: top KPI broken into the levers the solution touches.
- What must be measured to estimate the value: baseline level, affected volume, expected change range (to be estimated from a pilot), cost to implement and run.
- Optional illustrative arithmetic, clearly labelled "illustrative, not real data", to show how the estimate would be computed.

Never state expected savings, uplift or ROI figures unless the user provided the inputs. Quantified business cases belong to the Business Problem Solving & AI Consulting skill.
