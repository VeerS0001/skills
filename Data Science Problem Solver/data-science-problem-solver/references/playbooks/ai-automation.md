# Playbook: identifying opportunities for AI automation

Use when someone asks where or whether to apply AI/automation. The aim is to separate tasks that are good automation candidates from those that are not, choose the *right kind* of automation (not necessarily AI), design the human role, and define how success is judged, without sliding into investment or ROI work (Business Problem Solving & AI Consulting) or application design (Generative AI and Agentic AI skills).

## Contents
1. When this applies
2. Reframe the request
3. Decompose the work into tasks
4. Screen each task
5. Choose the type of automation
6. Human-in-the-loop design
7. Data families
8. Traps specific to AI automation
9. Evaluation and validation
10. Decision linkage and KPIs
11. Risks, fairness and compliance
12. Hand-offs
13. Questions to ask first

## 1. When this applies

"Where can we use AI?", "automate this workflow", "can ChatGPT/an LLM do this job?", "reduce manual work", "AI for document processing / support / underwriting / reporting", "identify automation opportunities".

## 2. Reframe the request

- **Which work, specifically?** "Use AI in operations" is not a task. Name the process and the people doing it.
- **What is the goal?** Cost, speed, quality, consistency, capacity, employee experience. This decides what counts as success.
- **Is automation the right lever?** Sometimes the answer is to eliminate the task, fix the upstream process, or simplify the rules (see [process-optimization.md](process-optimization.md)). Automating a broken process makes it faster and still broken.
- **Strategy or specific task?** A portfolio of opportunities with business cases -> Business Problem Solving & AI Consulting; analysis of a specific task -> here.

## 3. Decompose the work into tasks

Break the job into steps and classify each: information gathering, extraction, classification/routing, judgement/decision, drafting/communication, action in systems, exception handling, approval. Automation usually applies to *tasks*, not whole jobs.

## 4. Screen each task

Rate each criterion qualitatively (High/Medium/Low) and tag as `[Assumption]` until confirmed:

| Criterion | Why it matters |
|---|---|
| **Volume and frequency** | Low volume rarely pays back build and maintenance effort |
| **Repeatability and rule clarity** | Clear rules favour simple automation |
| **Input variability** (structured, semi-structured, free text) | Variability pushes towards ML/LLM approaches and raises error risk |
| **Data availability** (examples, history, ground truth) | Needed to build and test |
| **Cost and risk of errors** | High-stakes errors need review and guardrails |
| **Exception rate** | Many exceptions erode the benefit |
| **Regulatory/ethical sensitivity** | May forbid or constrain automated decisions |
| **Explainability needs** | Auditability may limit options |
| **Process stability** | Frequently changing processes break automation |
| **Value if automated** | Time, quality, capacity (quantification -> Consulting skill) |

A good first candidate is high-volume, repeatable, with clear success criteria, tolerable error cost and available data.

## 5. Choose the type of automation

Climb the ladder (see [solution-ladder.md](../solution-ladder.md)):

| Approach | Fits |
|---|---|
| **Eliminate or simplify the task** (L0) | The task exists because of a legacy process |
| **Workflow/rules automation (RPA, scripts, integration)** (L1) | Structured inputs, stable rules |
| **Classical ML** (L2-L3) | Classification, scoring, extraction with labelled data |
| **LLM-based** (L4) | Unstructured text, summarisation, drafting, flexible extraction; needs evaluation and guardrails (Generative AI skill) |
| **Agentic** (L4) | Multi-step, tool-using work with branching decisions (Agentic AI skill) |

Do not use an LLM for a task that a rule or a small model handles reliably and cheaply; do not use rules where inputs vary too much. LLM suitability depends on tolerance for errors, the need for factual accuracy, and the ability to check outputs `[Established]`.

## 6. Human-in-the-loop design

Decide per task: **fully automated**, **automate with review by exception** (e.g. low-confidence cases routed to people), **assist** (the person decides, the system drafts), or **not automated**. Define: confidence thresholds, the review queue and its capacity, escalation paths, how feedback improves the system, and who is accountable for outcomes. Capacity and threshold choices follow the same cost/capacity logic as other decision problems.

## 7. Data families

Examples of the task done correctly (inputs and outcomes); logs of the current process; edge cases and exceptions; policy documents and rules; quality-review records; volume and timing data. For LLM options: documents or knowledge sources, with access rights and sensitivity considered.

## 8. Traps specific to AI automation

1. **AI for its own sake:** no clear problem or metric.
2. **Automating a broken process.**
3. **Evaluating on easy or cherry-picked samples:** real inputs include messy and rare cases.
4. **Underestimating exceptions:** the 20% hard cases may consume most of the effort.
5. **Confusing demo quality with production quality.**
6. **No ground truth or reviewer standard:** nobody can say what "correct" means.
7. **Ignoring error cost asymmetry.**
8. **Hallucination risk** for LLM tasks needing factual accuracy.
9. **Hidden maintenance burden:** process changes, model drift, prompt/knowledge updates.
10. **Overlooking people:** adoption, job redesign, accountability.
11. **Sensitive data exposure** in third-party AI services (confirm policy).

## 9. Evaluation and validation

- **Task-level quality** against a gold standard from experienced humans on **representative samples**, including hard cases; measure agreement among humans too, since that bounds attainable accuracy.
- **Straight-through rate** (share handled without review) vs **error rate** among automated cases; the trade-off curve as thresholds move.
- **Cost-weighted outcomes**, using error costs from the business.
- **Exception and escalation volume** against reviewer capacity.
- **Pilot** with shadow mode or limited rollout and a control; measure time saved, quality and satisfaction (design -> Statistical Analysis & Experimentation).
- For LLM components: evaluation design -> Generative AI & LLM Engineer.

## 10. Decision linkage and KPIs

Handling time, cost per case, throughput, quality/error rate, straight-through rate, rework, customer or employee satisfaction, risk incidents. State how each ties to the business objective in the Translation Chain; quantification of benefit requires inputs the user must supply.

## 11. Risks, fairness and compliance

Errors and accountability for automated decisions; bias in decisions affecting people; transparency obligations; data protection, confidentiality and vendor terms; auditability; regulatory limits on fully automated decision-making in some domains (confirm with compliance; jurisdiction-dependent).

## 12. Hand-offs

Business Problem Solving & AI Consulting (prioritisation, ROI, portfolio); Generative AI & LLM Engineer (LLM/RAG application and evaluation); Agentic AI Systems Architect (agents, tools, guardrails, human-in-the-loop); Machine Learning Engineer (classical models); Statistical Analysis & Experimentation (pilots); MLOps (deployment, monitoring); Advanced EDA (process and data audit).

## 13. Questions to ask first

1. Which specific task or process, who performs it today, and how often?
2. What does a correct outcome look like, and who decides?
3. What does an error cost, and what is the tolerance for it?
4. What examples and history exist, and how variable are the inputs?
5. Are there regulatory, confidentiality or approval constraints on automating this?
