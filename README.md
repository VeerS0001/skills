# Data Science Problem Solver

A practical Claude Skill that helps turn business problems into clear, data-driven solution plans.

## What is this skill?

The **Data Science Problem Solver** helps Claude think through a problem before jumping into code or choosing a machine learning model.

You can describe a business challenge in everyday language. The skill helps clarify what needs to be solved, what data may be needed, which approaches could work, and how success should be measured.

Its main principle is simple:

> Understand the problem first. Choose the solution second. Start building only when the approach is clear.

## What can it help with?

Use this skill to plan work such as:

- Loan default and credit risk prediction
- Propensity-to-pay and collections analysis
- Delinquency and bucket-transition problems
- Customer segmentation
- Fraud detection
- Customer churn prediction
- Sales and demand forecasting
- Business process improvement
- Identifying useful opportunities for AI and automation

These are examples, not a requirement to use machine learning for every problem. Sometimes a report, a process change, or a simple set of business rules is the better answer.

## How does it work?

The skill guides Claude through a practical workflow:

1. **Understand the business need** — What is happening, who is affected, and what decision needs to improve?
2. **Define the problem** — Is this a prediction, classification, forecasting, segmentation, optimization, or another type of problem?
3. **Check the data** — What information is available? Is it reliable and suitable for the question?
4. **Explore possible explanations** — What assumptions and hypotheses should be checked?
5. **Compare solution options** — Consider process changes, rules, statistical methods, and machine learning before choosing an approach.
6. **Check risks** — Look for data leakage, bias, poor labels, overfitting, and practical limitations.
7. **Plan evaluation** — Decide how the solution should be tested and which measures matter.
8. **Connect to business impact** — Explain how the proposed work could improve a real decision or business measure.
9. **Plan the next steps** — Create a practical roadmap and identify which specialist skill may be useful next.

## What makes it useful?

- **It does not assume that ML is always needed.** It considers simpler solutions first.
- **It asks focused questions.** When details are missing, it identifies what matters and can state provisional assumptions.
- **It explains its recommendations.** It compares options and describes trade-offs.
- **It separates facts from assumptions.** It should not present an untested idea as a proven result.
- **It considers real-world constraints.** This includes the actions people can take, available capacity, data limitations, and operational needs.
- **It keeps business goals in view.** Technical metrics should connect to the decision the business wants to improve.

## Typical outputs

Depending on the size of the request, Claude can provide:

- A short assessment and recommended next step
- A structured solution blueprint
- A list of data requirements and quality checks
- A comparison of possible approaches
- A validation and evaluation plan
- Risks, assumptions, and open questions
- A step-by-step implementation roadmap
- A hand-off brief for a more specialized skill

For larger projects, the blueprint can connect the following:

**Business objective → Decision or action → Analytical question → Method → Metric → Business KPI**

The skill adapts the level of detail to the request. A small question should not automatically produce a long project report.

## Installation in Claude

1. Download the Claude Skill ZIP from the project's release or distribution files.
2. In Claude, open **Customize → Skills**.
3. Choose the option to create or upload a skill.
4. Upload the Skill ZIP.
5. Enable the skill.
6. Start a new conversation and try one of the example prompts below.

Claude's interface may change. Follow the current upload instructions shown in your Claude account if the menu labels differ.

## Example prompts

Try asking Claude:

- "Our loan defaults are increasing. Help me understand how to approach this problem."
- "We have customer payment history. What useful business problems could this data help us solve?"
- "Should we use machine learning or a rule-based approach to prioritize collection visits?"
- "How should we design a delinquency prediction problem when each account has multiple monthly records?"
- "We want to detect possible fraud, but we do not have complete fraud labels. How can we evaluate the approach?"
- "Review this proposed ML project plan and point out weak assumptions and risks."

You can provide relevant context, business constraints, and data descriptions to get a more useful plan. Do not share confidential customer information, passwords, API keys, or other sensitive company data.

## How this skill fits with the wider skill library

This is the problem-framing and planning skill. It helps decide what should be done and which specialist capability may be needed.

Other planned skills cover more focused work, such as:

- Exploratory Data Analysis and data profiling
- Statistics and experimentation
- Feature engineering
- Machine learning development
- Credit risk modelling
- Model evaluation and validation
- Generative AI and LLM engineering
- Agentic AI systems
- MLOps and data engineering
- Business and AI consulting
- Technical documentation and research

The skill can prepare a hand-off brief for these tasks. It does not automatically activate another skill; the relevant skill may need to be enabled or selected separately.

## Project structure

The skill package is organized around a core instruction file and supporting material:

```text
data-science-problem-solver/
├── SKILL.md
├── references/
│   ├── clarification and evidence guidance
│   ├── problem formulation and data readiness
│   ├── solution and evaluation guidance
│   ├── risk and hand-off guidance
│   └── playbooks/
└── assets/
    └── blueprint-template.md
```

The exact set of supporting files may evolve as the skill is improved.

## Responsible use

This skill supports analysis and planning; it does not guarantee that a proposed solution will work.

- Verify recommendations against the actual data and business context.
- Validate models using data and methods appropriate to the problem.
- Treat illustrative examples as examples, not measured results.
- Check privacy, fairness, regulatory, and company-policy requirements before using sensitive data or deploying a solution.
- Do not treat an AI-generated plan as a substitute for expert review in high-impact decisions.

## Current status

Skill 01 is the first skill in a planned collection of 12. The skill has been tested using a set of example scenarios. Test results and known limitations should be reviewed in the project's testing documentation before relying on it in a real project.

## Feedback and contributions

Suggestions, corrections, and practical examples are welcome. Please avoid including confidential, personal, or proprietary data in issues or pull requests.

---

**Built for practical data science: start with the business problem, make careful technical choices, and measure what matters.**
