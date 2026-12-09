# Clarification protocol

How to decide whether to ask questions, which ones, and how to keep moving.

## Default: assume-and-flag

Proceed on explicit, tagged assumptions and invite correction. This respects the user's time and keeps momentum. A good senior data scientist rarely stops a conversation to interrogate; they say "I'm assuming X and Y - tell me if that's wrong" and keep going.

## Switch to ask-first when a wrong assumption would invalidate the whole blueprint

Ask-first triggers (any one is enough):

| Trigger | Why a wrong guess is fatal |
|---|---|
| The **decision or action** the output feeds is unknown | Everything (target, metric, threshold, KPI) derives from it |
| The **unit of analysis or label definition** is unknown and several plausible definitions would lead to different projects | Wrong target = wrong project (e.g. "default" = 30 DPD ever vs 90 DPD at 12 months) |
| The request could be **prediction or intervention** and the answer changes the whole design | Prediction models answer "who will", not "who will change if we act" |
| **Regulated or high-stakes domain** with unknown jurisdiction or product type | Constraints on features, explanations, contact rules differ materially |
| The message is **too thin to formulate anything** ("improve our collections", "use AI for sales") | There is no problem statement to blueprint |

If none applies, assume-and-flag.

## How to ask

- **Maximum 5 questions**, ranked by how much each answer would change the recommendation. Fewer is better.
- Only ask what **changes the recommendation**. Do not ask about tools, libraries, or preferred algorithms. Do not ask what you can reasonably infer. Do not ask what the user cannot be expected to know (offer a default instead).
- For each question give: the question, **why it matters** (one line), and the **default you will assume** if they cannot answer.
- Group related items into one question rather than splitting.
- Prefer questions answerable in a sentence. Offer choices where it helps ("Is 'default' 90+ days past due, charge-off, or something else?").

## Clarify-first response shape

1. One or two sentences restating what you understood (so they can correct you).
2. The ranked questions with why-it-matters and defaults.
3. **Provisional direction** (2-4 lines): what you would likely recommend if the defaults hold. Skip this only when the ask-first trigger is "decision unknown", since there is nothing to recommend yet.
4. A note that you will produce the full blueprint once answered, or immediately if they say "go with the defaults".

Do not produce a full blueprint in a Clarify-first response.

## Example (illustrative)

User: "We need to improve our collections."

> I understand you want better collection outcomes, but "improve collections" could mean several very different projects. Five things I need to scope it:
>
> 1. **What decision should improve?** Who to contact first, which channel or script, when to escalate, how much to offer in settlements, or something else? *Why: each is a different problem (ranking, treatment selection, optimisation).* Default: prioritising which accounts to contact.
> 2. **What does "improved" mean?** Recovered amount, number of accounts cured, cost per recovery, fewer complaints? *Why: determines the target and metric.* Default: amount recovered per contact-hour.
> 3. **What is the capacity limit?** (agents, calls per day, budget) *Why: ranking quality only matters at the capacity you can act on.* Default: assume a fixed daily contact capacity.
> 4. **Which stage and portfolio?** (early-stage vs late-stage delinquency; product; geography) *Why: behaviour and rules differ sharply by stage.* Default: early-stage delinquency, one product.
> 5. **What happens today?** (rules, manual lists, any scoring) *Why: it is the baseline to beat.* Default: rule-based prioritisation by days past due and balance.
>
> **Provisional direction if defaults hold:** a ranking problem for contact prioritisation, with a rules-based baseline, checked for whether contact actually changes payment behaviour (prediction vs intervention). Say "go with defaults" and I will write the full blueprint.

## Proceeding without answers

If the user cannot or does not answer, proceed on the stated defaults, tag them `[Assumption]`, and list them in the Assumption and Evidence Ledger with how to confirm each. Never silently drop a question that would have changed the answer; carry it as `[Open]`.

## Clarifying mid-blueprint

Sometimes a gap only becomes visible during M2 or M3. Then do not stop; flag it as `[Open]`, state the assumption used, and show how the recommendation would change under the alternative. That is more useful than a late interruption.
