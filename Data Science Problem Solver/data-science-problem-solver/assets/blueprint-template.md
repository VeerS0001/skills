# Blueprint template

Copy the structure below and delete what the chosen tier does not need. Tier guide at the bottom. Replace every `<...>`. Never fill a section with invented numbers or findings; use `[Open]` or `[Assumption]` instead.

Evidence tags: `[Stated]` `[Verified: source]` `[Established]` `[Assumption]` `[Hypothesis]` `[Recommendation]` `[Open]`

---

# <Project / problem title> - Data Science Blueprint

**Tier:** <Clarify-first | Quick Take | Standard | Full>   **Date:** <date>
**Research status:** <not needed | targeted lookups done on <decisions> | no live research performed in this session>

## Executive summary
<3-5 sentences, non-technical: what we are solving and why; the recommended direction; the main risk or dependency; what happens next.>

## Translation Chain

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| <...> | <who does what differently> | <...> | <...> | <...> | <...> |

*Chain breaks to watch (reverse check):* <capacity | adoption | action effectiveness | threshold policy | proxy gap | lag | dilution>

---

## 1. Problem Understanding
- Stated request: <...> `[Stated]`
- Underlying problem: <...>
- Stakeholders and consumers of the output: <...>
- Context and constraints: <...>

## 2. Business Objective
- Decision to improve: <...>
- Action that follows the output, and capacity to act: <...>
- Current process (baseline) and how it performs: <...> `[Open]` if unknown
- Success criteria (measurable, stakeholder-defined): <...>

## 3. Analytical Problem Formulation
- Problem type: <classification | regression | ranking | forecasting | survival | clustering | anomaly | optimisation | causal/uplift | no model>
- Target sentence: <unit, event, as-of date, observation window, horizon, maturity, population>
- Prediction vs intervention verdict: <...>
- Assumptions and constraints: <...>

**DECISION CARD: <problem type / target>**
```
DECISION:
RECOMMENDATION:                                   [tag]
WHY IT FITS:
ALTERNATIVES & WHY LESS SUITABLE:
SUPPORTING ASSUMPTIONS:
LIMITATIONS & TRADE-OFFS:
WOULD CHANGE IF:
```

## 4. Required Data
| Dataset | Grain | Keys | Timestamps | Source/owner | History | Availability at prediction time |
|---|---|---|---|---|---|---|
| <...> | | | | | | |

## 5. Data Quality Considerations
- Completeness / validity / consistency / uniqueness / timeliness / lineage: <specific concerns>
- Missingness and likely mechanism: <...> `[Hypothesis]`
- Bias and representativeness (selection, survivorship, treatment, label delay): <...>
- **Gate 2 verdict:** <Go | Conditional Go (gaps and owners) | No-Go / Collect Data First>

## 6. Key Hypotheses
| # | Hypothesis | Business reasoning | How to test | What would refute it |
|---|---|---|---|---|
| H1 | <...> `[Hypothesis]` | | | |

## 7. Possible Solution Approaches
| Criterion | <Option A> | <Option B> | <Option C> | Current process |
|---|---|---|---|---|
| Fit to decision | | | | |
| Data readiness | | | | |
| Explainability | | | | |
| Operational complexity | | | | |
| Time to value | | | | |
| Maintenance | | | | |

## 8. Recommended Methodology
<Recommendation and justification; the rung on the ladder and why a lower rung is or is not enough.>

**DECISION CARD: approach**
```
(as above)
```

## 9. Feature and Target Strategy
- Target definition detail and label maturity handling: <...>
- Candidate feature families (not engineered features): <...>
- Leakage guards (fields to exclude or time-box): <...>

## 10. Evaluation and Validation Strategy
- Primary metric and why it matches the decision: <...>
- Secondary metrics and segment/over-time views: <...>
- Split design (time, group, vintage), final holdout: <...>
- Baseline and the improvement worth acting on (stakeholder-defined): <...>
- Cost inputs needed for thresholds: <...>
- Online evaluation / experiment need: <...>

**DECISION CARD: validation design**
```
(as above)
```

## 11. Potential Risks and Limitations
| # | Risk | How it arises here | Likelihood / Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| 1 | <problem-specific leakage or bias risk> | | | | |

- Fairness / compliance / privacy flags (confirm with compliance): <...>
- Limitations identified before implementation: <...>

## 12. Expected Business Impact
- Mechanism of value: <...>
- KPI tree: <top KPI -> levers touched>
- What must be measured to estimate impact: <baseline, volumes, effect range from pilot, implementation and run cost>
- *(No expected figures unless the user provided the inputs. Illustrative arithmetic must be labelled "illustrative, not real data".)*

## 13. Step-by-Step Implementation Roadmap
| Phase | Objective | Key activities | Owner/skill | Exit criteria |
|---|---|---|---|---|
| 1 | <confirm definitions and data> | | | |
| 2 | <baseline> | | | |
| 3 | <model / solution build> | | | |
| 4 | <validation and pilot> | | | |
| 5 | <deployment and monitoring> | | | |

---

## Assumption and Evidence Ledger
| # | Item | Tag | Status | How to confirm |
|---|---|---|---|---|
| A1 | <...> | `[Assumption]` | Open | <...> |

## Sources
*(Only sources actually opened in this session. Format: title, link, what was checked.)*
- <none> / <...>

## Hand-off briefs
```
HAND-OFF BRIEF -> <skill name>
CONTEXT:
WHAT WE DECIDED:
KEY FACTS [Stated/Verified]:
ASSUMPTIONS [Assumption]:
RISKS TO WATCH:
THE ASK:
DELIVERABLE EXPECTED:
OUT OF SCOPE:
```

## Full Blueprint extras
**Decision log**

| # | Decision | Recommendation | Key assumption | Status (Proposed / Confirmed / Needs data / Superseded) |
|---|---|---|---|---|

**Research log**

| Decision | Claim to settle | Source(s) opened | What it actually says | Transfer to this problem | Effect on recommendation |
|---|---|---|---|---|---|

---

## Tier guide

| Tier | Include |
|---|---|
| **Clarify-first** | Restatement; up to 5 ranked questions with why-it-matters and defaults; provisional direction (unless the decision is unknown). No full blueprint. |
| **Quick Take** (~1 page) | Reframed problem; one-line Translation Chain; formulation sentence; preliminary approach with 1-2 compact Decision Cards; top risks; next step |
| **Standard** (default) | Executive summary; Translation Chain; the relevant sections of 1-13; 3-6 Decision Cards; ledger; hand-offs |
| **Full** | Everything: all 13 sections, all major Decision Cards, decision log, R1 research pass and research log (or disclosure if unavailable), hand-off briefs |
