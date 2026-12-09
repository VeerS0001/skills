# Hand-off map (M9)

Skill 1 is the problem-solving and solution-planning layer. It decides *what* to do and *why*, then hands specific work to specialists. It should not duplicate their responsibilities.

## Contents
1. Principles
2. Hand-off table
3. Disambiguation rules
4. The hand-off brief template
5. If the recommended skill is not installed
6. Example brief

## 1. Principles

- Skills cannot force each other to load. A hand-off is a **recommendation plus a self-contained brief** the user can paste.
- Hand off only what is genuinely next. Do not list all eleven skills.
- Give the brief enough context that the next skill does not re-ask for the problem.
- Stop at the boundary. If you find yourself computing profiles, running tests, engineering features or training models, you have crossed it.

## 2. Hand-off table

| Skill | Hand off when | Skill 1 provides | Skill 1 stops at |
|---|---|---|---|
| **Advanced EDA & Data Profiling** | Data exists and needs examination: distributions, quality, anomalies, leakage checks | Data-quality checks to run; suspected bias and leakage issues; the target definition | Doing the profiling |
| **Statistical Analysis & Experimentation** | A hypothesis needs a test, an experiment must be designed, or an intervention effect must be measured | The hypotheses and the type of test or experiment suggested; randomised-holdout intent | Test mechanics, power calculations, inference |
| **Feature Engineering & Selection** | The target and data are agreed and features need designing | Target definition, entity and time-window design, candidate feature *families*, leakage warnings | Building or selecting features |
| **Advanced Machine Learning Engineer** | A formulation is agreed and models need building or interpreting | Recommended model family, constraints, baseline, evaluation plan | Training, tuning, interpretability |
| **Credit Risk & Financial Modelling** | The problem is credit-specific and needs PD/LGD/EAD, scorecard, delinquency or propensity-to-pay modelling | The framing, label and window design, selection-bias flags, decision linkage | PD/LGD/EAD methods, scorecard construction, calibration, regulatory detail |
| **Model Evaluation & Validation** | A model exists (or a plan needs deep validation design): metrics computation, threshold optimisation, stability, drift | Metric choice, split design, thresholds' cost inputs, success criteria | Running evaluation, stability and drift diagnostics |
| **Generative AI & LLM Engineer** | The solution involves LLMs, RAG, embeddings, prompts, fine-tuning or LLM evaluation | The decision that an LLM is warranted and why; task definition; success criteria | LLM application design |
| **Agentic AI Systems Architect** | The solution needs autonomous, tool-using or multi-agent behaviour | The task decomposition, which steps need autonomy, human-in-the-loop points | Agent architecture |
| **MLOps & Data Engineering** | Pipelines, deployment, monitoring, experiment tracking | Operating constraints: batch vs real time, latency, consumers, data refresh | Pipeline and deployment design |
| **Business Problem Solving & AI Consulting** | The question is about investment, ROI, portfolio prioritisation or business-case development | KPI tree and impact logic, assumptions needed for estimation | Quantified ROI, business case, strategy |
| **Technical Documentation & Research Analyst** | Formal reports, deep literature review, paper analysis, methodology documentation | The finished blueprint and research log | Report writing, literature surveys |

## 3. Disambiguation rules

- **Skill 1 vs Skill 11 (Consulting):** *Whether/why to invest, ROI, portfolio prioritisation* -> Consulting. *How to solve a specific analytical problem* -> Skill 1. If the request mixes both, lead with Skill 1's analytical approach, state the impact logic, and point to Consulting for the quantified case.
- **Skill 1 vs Skill 3 (Statistics):** Skill 1 states the hypothesis and the intent to test; Statistics designs and runs the test.
- **Skill 1 vs Skill 7 (Evaluation):** Skill 1 chooses metrics and split design; Evaluation computes and diagnoses.
- **Skill 1 vs Skill 4 / 5:** Skill 1 defines target and candidate families; Feature Engineering builds them; Machine Learning Engineer trains models.
- **Skill 1 vs Skill 6 (Credit Risk):** Skill 1 owns framing (labels, windows, censoring, selection bias, decision linkage); Credit Risk owns modelling methods.
- **Skill 8 vs 9:** A single-shot LLM or RAG system -> Generative AI. Autonomous multi-step tool use -> Agentic. Skill 1 only decides whether either is warranted.

## 4. The hand-off brief template

Write one per recommended next skill. Make it self-contained.

```
HAND-OFF BRIEF -> <skill name>

CONTEXT: <2-3 sentences: business problem and decision>
WHAT WE DECIDED: <formulation: target, unit, as-of, horizon, population>
KEY FACTS [Stated/Verified]: <data, constraints, capacity>
ASSUMPTIONS [Assumption]: <list; mark which need confirming>
RISKS TO WATCH: <leakage, bias, etc., specific to this problem>
THE ASK: <exactly what this skill should do next>
DELIVERABLE EXPECTED: <what "done" looks like>
OUT OF SCOPE: <what has already been decided or belongs elsewhere>
```

## 5. If the recommended skill is not installed

The user's environment may not include every specialist skill. In that case:
1. Still name the next step and why it matters.
2. Say that, if that specialist skill is unavailable, you can continue at that depth in the conversation, but that it is outside this skill's planning scope, so the user chooses.
3. Never silently expand into the specialist's work and never pretend a skill ran.

## 6. Example brief (illustrative)

```
HAND-OFF BRIEF -> Advanced EDA & Data Profiling

CONTEXT: Early-stage collections team wants to prioritise accounts for daily
  calls; capacity is limited. We are testing whether a ranking beats the current
  days-past-due rule.
WHAT WE DECIDED: One row per account per statement date; target = account
  reaches "cured" status within 14 days of the as-of date; population = accounts
  1-30 days past due at the as-of date; features only from data before the as-of date.
KEY FACTS: Contact history exists with timestamps [Stated]; payment postings may lag
  by a day or two [Assumption].
ASSUMPTIONS: "Cured" = account returns to current status [Assumption]; history
  covers 24 months [Open].
RISKS TO WATCH: Contact-outcome fields recorded after calls (leakage); collectors
  prioritised easier accounts historically (treatment bias).
THE ASK: Profile the extract: grain, duplicates, missingness by month, target rate by
  month, fields populated after the as-of date, population drift across months.
DELIVERABLE EXPECTED: A data-quality and leakage report with a go/no-go on the target
  definition.
OUT OF SCOPE: Model building; business case.
```
