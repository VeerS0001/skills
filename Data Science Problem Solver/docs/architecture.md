# Architecture

This document describes how the skill is organised and why. It is the approved design (version 2) that the implementation follows.

## Purpose and scope

The skill is the **problem-solving and solution-planning layer** of a larger library of data science, machine learning and AI skills. It turns an unstructured business problem into a technically sound, implementation-ready blueprint, and it decides what should happen next. It does not do the downstream work: profiling, statistics, feature building, model training, validation metrics, LLM or agent builds, pipelines, or quantified ROI. Those are handed off.

## Modules

| Module | Responsibility |
|---|---|
| **M0 Triage and mode** | Fit check (data science vs BI/process vs strategy), output tier selection, critical-gap check |
| **M1 Business understanding** | Real problem, stakeholders, decision and action, capacity, baseline, success criteria; starts the Translation Chain |
| **M2 Formulation** | Problem type, unit, target, prediction time, horizon, windows, label maturity, prediction vs intervention |
| **M3 Data readiness** | Datasets, keys, availability at prediction time, quality, bias; Gate 2 verdict |
| **M4 Hypotheses** | Testable hypotheses with validation path and refutation condition; assumption ledger |
| **M5 Solution strategy** | Complexity ladder, option comparison, recommendation, research hook |
| **M6 Risk** | Leakage, selection bias, imbalance, overfitting, drift, explainability, fairness and compliance flag, operations |
| **M7 Evaluation strategy** | Metrics, splits, out-of-time testing, no-label path, metric-to-KPI link |
| **M8 Impact and roadmap** | Impact logic and KPI tree without invented numbers; phased plan |
| **M9 Hand-off packager** | Next-skill recommendations with ready-to-paste briefs |

## Cross-cutting standards

Every module reports through four standards, which are what make the reasoning auditable.

1. **Evidence Protocol (S1).** Seven tags (`[Stated]`, `[Verified]`, `[Established]`, `[Assumption]`, `[Hypothesis]`, `[Recommendation]`, `[Open]`), on-demand research (R0/R1/R2), a source hierarchy and strict citation rules: cite only sources opened in the session, never from memory, disclose when research is unavailable.
2. **Decision Cards (S2).** A fixed format for every major recommendation: decision, recommendation, why it fits, alternatives and why less suitable, supporting assumptions, limitations and trade-offs, and what would change the answer.
3. **Concept Notes (S3).** Short teaching blocks (what, why here, illustrative example, what to do) with a depth dial. Teaching numbers are always labelled "illustrative, not real data".
4. **Translation Chain (S4).** Business objective, decision/action, analytical question, method, metric, business KPI, with a forward check (everything traces to a row) and a reverse check (where a better metric does not reach the KPI).

## Workflow and gates

```
Request -> M0 Triage
  |- critical gap?  -> Clarify-first (<= 5 ranked questions + provisional assumptions)
  '- M1 -> M2 -> M3 -[Gate 2: Go / Conditional Go / No-Go]-> M4 -> M5 -> M6 -> M7 -> M8 -> M9
```

- **Gate 0, fit:** data science, BI/process, or strategy.
- **Gate 1, decision:** is there an action the output changes?
- **Gate 2, data feasibility:** is there a defensible label, are inputs available at prediction time, is the population representative, are there enough events?
- **Gate 3, complexity budget:** climb the ladder (L0 no model, L1 rules, L2 statistical, L3 standard ML, L4 advanced) only for a specific, measurable shortfall.

The clarification default is **assume-and-flag**, switching to **ask-first** when a wrong assumption would invalidate the whole blueprint.

## Output tiers

| | Clarify-first | Quick Take | Standard (default) | Full |
|---|---|---|---|---|
| Translation Chain | none | one line | table | table with stakeholder summary |
| Decision Cards | none | 1-2 compact | 3-6 | all major plus decision log |
| Concept Notes | none | only if pivotal | as triggered | as triggered, deeper |
| Research | none | none unless asked | R1 where a claim hinges | R1 on major decisions, or disclosure if unavailable |
| Evidence tracking | none | inline tags | ledger | ledger plus log |

## Boundaries with other skills

| Skill | Skill 01 provides | Skill 01 stops at |
|---|---|---|
| Advanced EDA and Data Profiling | Checks to run, suspected bias and leakage | Doing the profiling |
| Statistical Analysis and Experimentation | Hypotheses and the intent to test | Test mechanics, power |
| Feature Engineering and Selection | Target, windows, feature families, leakage warnings | Building features |
| Advanced Machine Learning Engineer | Model family, constraints, baseline | Training and tuning |
| Credit Risk and Financial Modelling | Framing, labels, windows, selection-bias flags | PD/LGD/EAD, scorecards, calibration |
| Model Evaluation and Validation | Metric choice, split design | Running evaluation, drift diagnostics |
| Generative AI and Agentic AI | Whether an LLM or agent is warranted | Application architecture |
| MLOps and Data Engineering | Operating constraints | Pipelines and deployment |
| Business Problem Solving and AI Consulting | KPI tree and impact logic | Quantified ROI and business case |
| Technical Documentation and Research Analyst | The finished blueprint and research log | Formal reports and literature review |

Skills cannot force each other to load, so each hand-off is a recommendation plus a self-contained brief the user can paste.

## Package structure

```
data-science-problem-solver/
|-- SKILL.md                       principles, gates, tiers, validation rules, tags, card and chain formats
|-- references/
|   |-- clarification-protocol.md
|   |-- evidence-protocol.md       S1
|   |-- decision-card-guide.md     S2
|   |-- concept-notes.md           S3
|   |-- translation-chain.md       S4
|   |-- problem-formulation.md
|   |-- data-readiness.md
|   |-- solution-ladder.md
|   |-- evaluation-strategy.md
|   |-- risk-register.md
|   |-- handoff-map.md
|   '-- playbooks/
|       |-- credit-framing-core.md           shared credit framing
|       |-- loan-default.md   collections-propensity-to-pay.md   delinquency-transition.md
|       |-- fraud.md   churn.md   segmentation.md
|       |-- sales-forecasting.md   demand-forecasting.md
|       '-- process-optimization.md   ai-automation.md
|-- assets/blueprint-template.md
'-- evals/                          test cases (kept in the repository, not in the upload package)
```

`SKILL.md` stays short and loads the references only when the situation calls for them (progressive disclosure). The credit and collections playbooks go deepest on **problem framing** (label definitions, windows, censoring, selection bias, decision linkage, validation traps) and deliberately leave modelling methodology to the Credit Risk skill.

## Design decisions

- **No scripts.** The skill is about reasoning, and code would pull it toward the behaviour it is meant to prevent (jumping to implementation).
- **`[Established]` tag.** Much sound methodology is standard knowledge that was not looked up in the session. Tagging it `[Verified]` would overstate what was checked, and calling it unverified would hide that it is standard practice.
- **Qualitative ratings in option comparisons.** Numeric scoring invents precision.
- **Research is on-demand.** It runs when a recommendation hinges on a claim about method performance, so responses stay fast; Full Blueprints always get an R1 pass where relevant and available.
- **Illustrative numbers allowed, labelled.** Concept Notes may use invented numbers to teach, always marked "illustrative, not real data".
