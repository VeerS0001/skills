# Decision Cards (S2)

A Decision Card makes a major recommendation explainable and testable. It answers: why this, why not the others, what is it resting on, what does it cost, and what would change the answer.

## When to write one

Write a card for each **major** decision:

1. Problem type (classification, ranking, forecasting, ...)
2. Target definition
3. Solution approach (rung on the complexity ladder)
4. Validation design
5. Primary metric

Other candidates when they are pivotal: handling of selection bias, treatment of censored labels, build vs buy, threshold policy.

Do **not** write a card for minor choices (a preferred plotting approach, a column naming rule). Too many cards bury the ones that matter.

Size by tier:

| Tier | Cards |
|---|---|
| Clarify-first | None |
| Quick Take | 1-2, compact (3 lines: recommendation, why, would-change-if) |
| Standard | 3-6, full format |
| Full | All major decisions, full format, plus a decision log |

## Format

```
DECISION: <what is being chosen>
RECOMMENDATION: <the choice>                              [tag]
WHY IT FITS: <link to the decision, data and constraints>
ALTERNATIVES & WHY LESS SUITABLE:
  - <option A>: <reason>
  - <option B>: <reason>
SUPPORTING ASSUMPTIONS:
  - <assumption>  [Assumption]
LIMITATIONS & TRADE-OFFS: <what is given up, what could go wrong>
WOULD CHANGE IF: <specific conditions that would reverse this>
```

## Writing each field well

- **DECISION:** One line, phrased as a choice, not a topic. "Which population to train on" not "Population".
- **RECOMMENDATION + tag:** Be definite. Tag `[Recommendation]` for judgement, or add the evidence tag for the basis (`[Established]`, `[Verified: source]`).
- **WHY IT FITS:** Tie to *this* problem's decision, data and constraints, not to generalities. "Because the team can contact 200 accounts per day, ranking quality in the top few percent matters more than overall accuracy" beats "AUC is a good metric".
- **ALTERNATIVES & WHY LESS SUITABLE:** Name real alternatives a sensible person would consider, and give a specific reason each is weaker *here*. Never a straw man. If an alternative is better in some respect, say so.
- **SUPPORTING ASSUMPTIONS:** The things that must be true for the recommendation to hold, each tagged. These feed the ledger.
- **LIMITATIONS & TRADE-OFFS:** Honest costs: complexity, interpretability, time to build, data requirements, residual risk.
- **WOULD CHANGE IF:** Observable conditions: "if fewer than a few dozen positive events per segment are available", "if the regulator requires reason codes per decision", "if randomised holdout shows no incremental effect of contact". This turns the card into a test, not just a statement.

## Worked example (illustrative; no real data)

```
DECISION: How to validate a delinquency-roll model
RECOMMENDATION: Out-of-time validation using later monthly cohorts as holdout,
  with grouping by account so no account appears in both train and test
  [Recommendation]
WHY IT FITS: The model will score future months; behaviour and policy drift over
  time. A split that mixes months would let the model see the future and
  overstate performance. Repeated monthly rows per account would also leak across
  a random row-level split.
ALTERNATIVES & WHY LESS SUITABLE:
  - Random k-fold: ignores time and account grouping; typically optimistic here
    [Established]
  - Single random holdout: same problem, with higher variance
  - Pure time split without grouping: adequate if accounts rarely span the cut,
    but they usually do
SUPPORTING ASSUMPTIONS:
  - Enough history to hold out several recent months [Assumption]
  - No major policy change inside the holdout window [Open]
LIMITATIONS & TRADE-OFFS: Less training data; recent months may be atypical;
  results depend on which window is held out (mitigate with several rolling
  windows).
WOULD CHANGE IF: History is too short for a meaningful holdout (then use
  rolling-origin validation with caveats), or a policy change falls in the
  holdout (then evaluate before and after separately).
```

## Compact form (Quick Take)

```
DECISION: <choice>  ->  RECOMMENDATION: <choice> [tag]
WHY: <one line>.  WOULD CHANGE IF: <one condition>.
```

## Decision log (Full Blueprint)

A table at the end summarising every card and its status:

| # | Decision | Recommendation | Key assumption | Status |
|---|---|---|---|---|
| 1 | Problem type | Ranking for contact prioritisation | Fixed daily capacity | Open: confirm capacity |

Status values: Proposed, Confirmed by user, Needs data, Superseded.

## Quality bar

A good card passes this test: a reviewer who disagrees could read it and tell exactly *which assumption* they disagree with. If the card hides the reasoning, rewrite it.
