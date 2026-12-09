# Solution ladder and option comparison (M5)

Choose the *simplest approach that meets the need*. Complexity costs build time, maintenance, explainability and operational risk, so it must buy something measurable.

## Contents
1. The ladder (L0-L4)
2. Climbing rule
3. Comparing options
4. Rules vs statistics vs ML
5. Baselines
6. When more complex is justified
7. Anti-patterns
8. Research hook

## 1. The ladder

| Rung | Approach | Examples | Stop here when |
|---|---|---|---|
| **L0** | No model: reporting, process, policy or data fix | A dashboard; fixing a hand-off; changing a deadline; collecting missing data | The "problem" is visibility, process friction or data capture, not prediction |
| **L1** | Rules and heuristics | Thresholds, scorecards-by-hand, ranking by days past due and balance, RFM | Rules capture most of the value, logic is stable, explainability is paramount |
| **L2** | Statistical / simple interpretable model | Logistic or linear regression, simple time-series methods, survival models, A/B test | Relationships are roughly monotone/additive; need reason codes; small data |
| **L3** | Standard ML | Gradient-boosted trees, random forests, regularised models with interactions, ensembles | Non-linearities and interactions matter, data is sufficient, a monitored production path exists |
| **L4** | Advanced | Deep learning, sequence models, LLM/GenAI, agentic systems, reinforcement learning | Unstructured data (text, images, audio), very large data, or tasks only these handle, and L3 has a demonstrated shortfall |

## 2. Climbing rule

Start at L0 and ask at each rung: **is there a specific, measurable shortfall in the rung below that this rung addresses, at acceptable cost?**

- "Specific": name it (e.g. "a rule on days-past-due cannot separate accounts with similar delinquency but different payment histories").
- "Measurable": say how it would be shown (a baseline comparison on out-of-time data).
- "Acceptable cost": complexity, explainability, latency, maintenance, regulatory acceptance.

Record the reasoning in the Decision Card. If the evidence for a higher rung is only "it is more modern", stay lower.

Note that the *recommended* rung may differ from the *eventual* rung: recommend L1 baseline first, with L3 as a justified candidate to test against it. This is a roadmap, not a hedge.

## 3. Comparing options

Compare at least two approaches (usually adjacent rungs plus the baseline). Use qualitative ratings (High / Medium / Low). Numeric scoring invents precision.

| Criterion | Option A (e.g. rules) | Option B (e.g. statistical) | Option C (e.g. ML) |
|---|---|---|---|
| Fit to the decision (does it produce what the decision needs?) | | | |
| Data readiness (can it be built with data we have?) | | | |
| Expected accuracy ceiling `[Hypothesis]` | | | |
| Explainability / reason codes | | | |
| Operational complexity (latency, infra, skills) | | | |
| Time to value | | | |
| Maintenance burden (drift, retraining) | | | |
| Regulatory / stakeholder acceptance | | | |

Rules:
- Ratings are judgement: tag `[Recommendation]` or `[Hypothesis]`, not `[Verified]`.
- Do not claim one approach "will achieve" a performance level. At most: "likely to capture more non-linear structure `[Hypothesis]`, to be tested against the baseline".
- Include the **do-nothing / current process** as a reference column when relevant.

## 4. Rules vs statistics vs ML

| | Rules | Statistical model | ML |
|---|---|---|---|
| Strengths | Transparent, instant, no training data needed, easy to govern | Interpretable coefficients, uncertainty, works with modest data, easy reason codes | Captures non-linearities and interactions, strong on tabular predictive accuracy when data is sufficient `[Established]` |
| Weaknesses | Cannot capture subtle interactions; accumulate and conflict; manual upkeep | Limited by functional form; needs feature work | Less transparent; needs more data and monitoring; risk of overfitting and leakage |
| Good when | Logic is known and stable; volumes small; compliance demands transparency | Need explainability and defensibility; relationships fairly simple | Many signals, complex patterns, enough events, and a baseline shows a real gap |

On tabular data, gradient-boosted trees are frequently strong `[Established]`, but how large the gain over a regularised linear model is depends on the data and is an empirical question. Treat as a hypothesis to test, not a rule. If a decision hinges on it, use the research hook below.

## 5. Baselines

Every blueprint needs a baseline, because "the model scored X" means nothing without "versus what".

Baseline options (choose what exists or is cheapest):
- **Current process** (how decisions are made today).
- **Naive rule** (e.g. rank by balance and days past due; predict last period; seasonal naive for forecasts).
- **Simple statistical model** (a regularised linear/logistic model on a few obvious variables).
- **Random / base rate** (for a floor).

The baseline defines what "better" means and sets the bar for added complexity. If nobody can state the current performance, measuring it is the first roadmap step.

## 6. When more complex is justified

Evidence a higher rung may be warranted:
- The baseline demonstrably misses structure that matters to the decision (shown out-of-time).
- Data is unstructured (text, images, logs) and carries the signal.
- Scale or latency demands something specific.
- The simpler approach cannot meet a required performance level and the gap is material in business terms.

Also weigh what the user can govern: a team that cannot monitor or retrain a model should not be given one.

## 7. Anti-patterns

- **Algorithm-first**: choosing the method before the target and decision are defined.
- **Complexity as proof of rigour**: a deep model on a small, noisy table.
- **Skipping the baseline.**
- **Optimising accuracy**, when the decision depends on top-k, calibration or cost.
- **Using GenAI because it is available** for a structured prediction task a simple model handles.
- **Model without an owner**: no one will retrain, monitor or act on it.
- **Treating one benchmark as a promise.**

## 8. Research hook

If a recommendation depends on a claim about relative method performance that you cannot state with confidence (for example, behaviour on intermittent demand, extremely imbalanced fraud, small samples), follow [evidence-protocol.md](evidence-protocol.md): do an R1 lookup, cite only sources you opened, and note how well the evidence transfers. In Full Blueprints, this is mandatory where relevant and available.
