# Playbook: business process optimization

Many "optimise the process" requests are best answered by understanding the process, finding the true constraint and changing how work flows, sometimes with analytics, often without a predictive model. This playbook keeps the senior-analyst habit of looking at the system before choosing a technique.

## Contents
1. When this applies
2. Reframe the request
3. Understand the process first
4. Formulation options
5. Data families
6. Traps specific to process optimization
7. Solution ladder notes
8. Evaluation and validation
9. Decision linkage and KPIs
10. Prediction vs intervention
11. Hand-offs
12. Questions to ask first

## 1. When this applies

"Optimise our process", "reduce turnaround time", "cut cost of operations", "speed up approvals", "streamline workflow", "improve throughput", "scheduling or routing", "reduce rework".

## 2. Reframe the request

- **What is the outcome?** Cycle time, throughput, cost, quality/rework, service level, utilisation: pick the primary one and the guardrails.
- **Where is the problem?** A "slow process" is usually slow *somewhere*: a queue, a hand-off, rework, approvals, waiting for customers, or a capacity limit.
- **Whose process and who can change it?** Optimisation needs an owner who can change how the work is done.
- **Is it a data science problem?** Often the answer is L0: process redesign, clearer rules, removed steps, better capacity planning.

## 3. Understand the process first

1. **Map the flow:** steps, hand-offs, decision points, rework loops, who does what, volumes and time per step.
2. **Measure the baseline:** cycle time, wait time vs touch time, throughput, queue lengths, error and rework rates, cost per case: by step and by case type.
3. **Find the constraint:** the step whose capacity limits overall throughput. Improving non-constraint steps does not improve the system `[Established]`.
4. **Understand variability:** arrival patterns, case mix, exceptions, seasonality. Averages hide queues.
5. **Find root causes** of delay and rework: reasons, categories, patterns by segment.

Evidence for these steps comes from process logs, time stamps and sampling; the analysis belongs to EDA and Statistics skills.

## 4. Formulation options

| Option | Use when |
|---|---|
| **Process redesign / policy change** (L0) | Waste, redundant steps, unclear ownership, poor hand-offs |
| **Descriptive and diagnostic analytics / process mining** | Event logs exist; find bottlenecks, rework loops, variants |
| **Rules and triage** (L1) | Route cases by simple criteria to the right path |
| **Prediction of delay/defect/exception** (L2-L3) | Early identification of cases likely to stall or fail lets someone act |
| **Queueing/simulation** | Test staffing and flow changes before committing |
| **Optimisation (scheduling, routing, allocation)** | Clear objective and constraints; needs predictive inputs (durations, demand) |
| **Automation** | See [ai-automation.md](ai-automation.md) |

## 5. Data families

Event logs with case ID, activity and timestamps; case attributes and type; resource/staff data; volumes and arrivals; error/rework records; costs; customer wait/response times; service-level definitions. Check that timestamps reflect the real work (not batch entry times) and that cases can be linked end to end.

## 6. Traps specific to process optimization

1. **Optimising a non-bottleneck.**
2. **Local optimisation** that shifts delay to another step.
3. **Averages instead of distributions:** the tail drives complaints.
4. **Goodhart effects:** targets (e.g. average handling time) gamed at the expense of quality.
5. **Dirty timestamps:** batch-entered or back-dated times distort cycle-time analysis.
6. **Survivorship:** analysing only completed cases hides stuck ones.
7. **Assuming stable demand** when arrivals are bursty or seasonal.
8. **Ignoring people and incentives:** the best design fails if it conflicts with how people are measured.
9. **No before/after measurement,** or before/after confounded by seasonality or mix changes.
10. **Building a model for a problem a rule would fix.**

## 7. Solution ladder notes

- **L0:** remove or merge steps, clarify ownership, change policies, add capacity at the constraint, fix upstream data quality. Often the highest-value answer.
- **L1:** triage rules, prioritisation by age/value, SLAs and alerts.
- **L2/L3:** delay or exception prediction; duration estimates for scheduling.
- **Optimisation/simulation:** when the decision is an allocation/schedule with constraints and the process is well understood.
- **L4:** only for specialised needs (complex scheduling at scale, unstructured document handling).
- Recommend the lowest rung that removes the constraint; add models where early identification enables a concrete action.

## 8. Evaluation and validation

- **Before/after with a counterfactual** where possible: pilot vs control teams, staggered rollout, or interrupted time series; adjust for seasonality and mix. Design -> Statistical Analysis & Experimentation.
- **Primary metric plus guardrails** (quality, rework, customer experience, staff load).
- **Distribution-level** results (percentiles, not only means).
- For predictive components: evaluate as for the corresponding problem type, at the action capacity.
- For simulation: validate against observed history before using it for what-ifs.

## 9. Decision linkage and KPIs

Cycle time and its distribution, throughput, backlog/queue length, rework rate, cost per case, utilisation, SLA attainment, customer effort. The Translation Chain should show which change (redesign, rule, model) moves which KPI via which constraint. Do not state expected savings without inputs and a pilot.

## 10. Prediction vs intervention

Process change is an intervention. Predicting which cases will be slow does nothing unless an action follows; measure the action's effect, not just the prediction's accuracy.

## 11. Hand-offs

Advanced EDA (event logs, bottlenecks, data quality); Statistical Analysis & Experimentation (pilot design, before/after, queueing); Machine Learning Engineer (delay/exception models); MLOps (workflow integration); Business Problem Solving & AI Consulting (value case and prioritisation); Agentic/GenAI skills if automation of unstructured steps is chosen.

## 12. Questions to ask first

1. What is the outcome metric, and what does the process look like today (volumes, time, where it waits)?
2. Where is the bottleneck, and who owns the process?
3. What data records the process (case IDs, timestamps, rework reasons)?
4. What can be changed (policy, staffing, system), and what cannot?
5. How will you know it worked: baseline, control, time frame?
