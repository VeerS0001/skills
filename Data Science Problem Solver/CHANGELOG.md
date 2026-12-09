# Changelog

## 1.0.3

Fixes for the two assertions that failed in the v8 run. Final run of this version: 137/138 (121/122 required, 16/16 smoke); all four previously failing assertions pass.

- `SKILL.md` S2: a Standard Blueprint carries at least three Decision Cards (target definition, solution approach, validation design), each written as a card with alternatives and "would change if".
- `SKILL.md` Gate 0: for investment or ROI questions, list explicitly the inputs a business case needs (baseline and its spread, build and running costs, capacity, error and complaint costs, incremental effect from a pilot), never the figures.
- Two matching lines in the "Before sending" checklist.
- Known limitation: long research responses need human review of evidence tags and wording before their findings are relied on. A trial rule for this was tested, did not fix it, and was not shipped (see `docs/testing.md`).

## 1.0.2

Final-review fixes for the two assertions that failed in the previous full run. Final run of that version (v8): 136/138 assertions (120/122 required, 16/16 smoke); both targeted assertions now pass.

- `SKILL.md`: new section "Validation rules that always apply", so the rules do not live only in the playbooks.
  - Many rows per account: time-aware validation with a gap at least as long as the outcome horizon; group by account to prevent account leakage; correlated overlapping snapshots mean the effective sample size is closer to the number of accounts than rows; features computed as of the snapshot date.
  - No or unreliable labels: analyst-reviewed samples (top-ranked plus random); precision at review capacity; proxy labels validated against the reviewed sample; what the evaluation cannot show (small samples, recall needs the random sample, reviewer error, blocked cases with no outcome).
  - Two matching lines in the "Before sending" checklist.
- `references/playbooks/delinquency-transition.md`, `references/playbooks/fraud.md` and `references/evaluation-strategy.md`: the same points stated in more detail.

## 1.0.1

Changes made after repeated full-suite testing (iterations 2 to 7; see `docs/testing.md`). Final run of that version (v7): 136/138 assertions (120/122 required, 16/16 smoke).

- Skip-planning reply is a Quick Take of about 300 to 400 words: 2 to 4 named choices with a concrete default each, no complete training script, one easy reply to proceed.
- Decision Cards may be compact but never drop "alternatives and why less suitable" or "would change if".
- "Illustrative" numbers narrowed: only small worked concept examples; never AUC, accuracy, lift or savings for the user's own case, even when labelled illustrative. This is stricter than the originally approved wording.
- Evidence protocol: figures, venue, volume, pages, DOI and year only from opened sources, never from snippets; unopened papers are not named; full title and direct link for every cited source; a source's setting is called similar only after comparing specifics; `[Verified]` via a summarising fetch is labelled "as summarised" every time and never called full text.
- Formal-document reminder: check figures against published versions, and rest the document on the team's own validation and the governance trade-offs (explainability, monitoring, stability); benchmarks only shortlist methods.
- Demand-forecasting playbook trap added; delinquency playbook baseline caveat.

## 1.0.0

First release of Skill 01, Data Science Problem Solver.

- `SKILL.md` with 10 operating principles, triage (Gate 0, Gate 1), four output tiers, workflow M1 to M9, Gate 2 data-feasibility verdict, Gate 3 complexity budget, and the four standards (evidence tags, Decision Cards, Concept Notes, Translation Chain).
- 11 reference files and 11 playbooks: a shared credit-framing core, three deep credit playbooks (loan default, collections and propensity to pay, delinquency transition), and seven others (fraud, churn, segmentation, sales forecasting, demand forecasting, process optimization, AI automation).
- Blueprint template in `assets/`.
- 20 test cases with graders in `evals/`; results and analysis in `docs/testing.md` and `benchmark/`.
- Changes made after the first full test run: word budgets for Quick Take and Standard, plain-language and proportion rules, research-status line only when relevant, provisional feasibility verdicts when no data is seen, compact hand-offs, a required default for every framing choice in the skip-planning response, the stable-transition caveat for roll-rate baselines, and tighter citation rules (wording must not outrun sources, snippets are not opened sources, `[Verified]` via a summary is labelled).
