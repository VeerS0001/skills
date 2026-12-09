# Usage

## Installing

**Claude (claude.ai or the desktop app):** open Settings, go to Capabilities (Skills), choose to upload a skill, and select the upload package ZIP (`data-science-problem-solver.zip`). The ZIP contains a single folder, `data-science-problem-solver/`, with `SKILL.md` at its root.

**Claude Code:** copy the `data-science-problem-solver/` folder (without `evals/` if you prefer) into your skills directory, for example `~/.claude/skills/` for a personal install or `.claude/skills/` inside a project.

Menus and paths change between releases; if yours differ, check the current Anthropic documentation for installing skills.

## When it activates

The skill activates when you describe a business or data problem and ask how to approach, scope or solve it. It is meant to fire without you naming it. Typical triggers:

- "We want to predict which customers will churn. How should we approach this?"
- "Can we use ML for this?"
- "We have this data, what can we do with it?"
- "Here is our plan for a default model. What are we missing?"
- "Lay out the full approach for a propensity-to-pay model."

It does not activate for work that belongs to a specialist: writing model code, profiling a file, running a statistical test, computing validation metrics, building an LLM or agent application, designing pipelines, or building a quantified ROI case. If you ask for those, it should stay out of the way or hand off.

## Choosing the depth

The skill picks a tier from your message. You can ask for one explicitly.

| You say | You get |
|---|---|
| A thin request, for example "improve our collections" | **Clarify-first**: up to five ranked questions, each with a default, plus a provisional direction |
| "Quick question..." or a narrow question | **Quick Take**: about a page |
| A normally described problem | **Standard Blueprint** (default) |
| "Full blueprint", "formal scoping", a regulated or high-stakes problem | **Full Blueprint**, including a research pass when web tools are available |

If you reply "go with the defaults" to a Clarify-first response, the skill proceeds on the stated assumptions and lists them in its ledger.

## Reading the output

- **Evidence tags** show how much to trust each statement: `[Stated]` you said it, `[Verified]` checked against a source opened in the session, `[Established]` standard practice from general knowledge, `[Assumption]` taken as true for now, `[Hypothesis]` to be tested, `[Recommendation]` judgement with reasoning, `[Open]` unresolved.
- **Translation Chain** at the top links the business objective to the decision, method, metric and KPI. Anything later that does not trace to it should not be there.
- **Decision Cards** explain each major recommendation: why, alternatives and why they are weaker, assumptions, trade-offs, and what would change the answer.
- **Hand-off briefs** at the end are ready to paste into the next specialist skill. If that skill is not installed, the response says what the next step is and offers to continue.

## What it will not do

- It will not give expected savings, ROI, uplift or accuracy figures unless you supply the inputs; it explains what must be measured.
- It will not cite a paper it did not open. If web tools are unavailable it says "no live research performed" and tags external claims accordingly.
- It will not describe data it has not seen. If you attach a file it does a light feasibility read and recommends proper profiling.

## Example prompts

Standard Blueprint:

> We're a consumer lender with a collections team of about 40 agents. Accounts go delinquent from day 1. We want a propensity-to-pay model so agents call the right people first. We have 2 years of account snapshots, payment history, and call logs with outcomes. Please lay out the full approach.

Quick Take:

> Quick question: to predict how many days a customer will take to pay an invoice, should I use classification or regression?

Challenge an existing plan:

> Our data scientist says the fraud model hit 99.7% accuracy on the test set so we're ready to deploy. Fraud is about 0.3% of transactions. Can you sign off on this?

Full Blueprint with research:

> We have intermittent, lumpy demand for about 8,000 spare parts, mostly zero-demand weeks. What forecasting approaches are evidence-based for this, and which should we use? We need a full blueprint.

More prompts, with the expected behaviour and the assertions used to check them, are in `data-science-problem-solver/evals/`.
