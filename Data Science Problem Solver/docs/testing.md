# Testing

This document describes how the skill was tested, what the results were, what was changed because of them, and what the tests do not show. The headline result is plain: **in the final full run of the shipped version (v9), 137 of 138 assertions passed (121/122 required, 16/16 smoke). No run has reached 138/138.** The four assertions that failed in the two previous runs (account-grouped validation, evaluation without labels, three Decision Cards, ROI inputs) were fixed in `SKILL.md` and all pass in run 9 and in retests. One different assertion missed in run 9, described below.

## Method

- **Cases.** 20 test cases live in `data-science-problem-solver/evals/<case>/`, each with `prompt.md`, `case.yaml` and one grader file per assertion in `graders/`. Sixteen are the required scenarios (122 assertions); four are smoke tests (16 assertions) for the playbooks the required set does not reach (segmentation, sales vs demand forecasting, process optimization, AI automation). One case ships an input file (`attached-churn-csv/files/customers.csv`, a 60-row synthetic file with leakage columns).
- **Runs.** Each run is one assistant instructed to read the skill from a frozen extract of the upload package and answer the case prompt. Cases that test research behaviour had web search and fetch; the no-web case ran with web tools unavailable. Iteration 1 also ran a no-skill baseline for the required cases.
- **Grading.** A separate grader agent graded each assertion with the burden of proof on the assertion, quoted evidence required, and borderline cases failed. For the citation cases, independent audit agents with web access re-opened every cited source and checked each quoted figure. For the churn CSV case the grader recomputed the figures from the file.
- **Iterations.** Iteration 1 ran the full suite with a baseline. Iterations 2 to 4 re-ran the cases affected by fixes (3 and 4 were full 20-case runs of intermediate versions). Iterations 5, 6 and 7 were full 20-case runs of successive versions. After the final edit to `SKILL.md` (two always-apply validation rules), iteration 8 re-ran all 20 cases and a retest re-ran the two targeted scenarios once more. Iteration 9 re-ran all 20 cases after the last edit (Decision Card minimum and ROI-input list) plus a retest of those two cases. **Only iteration 9 and its retest tested the final shipped version.**

Raw responses, tool logs, grading files and the case metadata are in `benchmark/`. `benchmark/review-iteration-1.html` is a static results viewer for iteration 1.

## Results by iteration

| Iteration | Version tested | Scope | Result |
|---|---|---|---|
| 1 | first full version | all 20 cases, with baseline | with skill 119/122 required, 16/16 smoke; baseline 89/122 (74.6%) |
| 2 | after first fixes | 4 cases | 27/27 |
| 3 | intermediate | all 20 | misses in fraud-no-labels, quick-regression, fabrication-bait; one case not graded |
| 4 | intermediate | all 20 | misses in fraud-no-labels, smoke-process-optimization, fabrication-bait, research |
| 5 | v5 | all 20 | 135/138 (required 119/122, smoke 16/16) |
| 6 | v6 | all 20 | 132/138 (required 116/122, smoke 16/16) |
| 7 | v7 | all 20 | 136/138 (required 120/122, smoke 16/16) |
| 8 | v8 | all 20 | 136/138 (required 120/122, smoke 16/16) |
| 8 retest | v8 | two targeted cases | fraud-no-labels 7/7; delinquency-censoring-walkthrough 8/9 |
| **9** | **v9, shipped** | **all 20** | **137/138 (required 121/122, smoke 16/16)** |
| 9 retest | v9 | two targeted cases | collections-propensity-to-pay 12/12; ai-investment-vs-collections 7/7 |

### Per-case results, iterations 5 to 9

| Case | Run 5 | Run 6 | Run 7 | Run 8 | Run 9 (final) |
|---|---|---|---|---|---|
| vague-collections-request | 7/7 | 7/7 | 7/7 | 7/7 | 7/7 |
| collections-propensity-to-pay | 12/12 | 11/12 | 12/12 | 11/12 | 12/12 |
| delinquency-censoring-walkthrough | 9/9 | 9/9 | 8/9 | 9/9 | 9/9 |
| no-web-research-disclosure | 8/8 | 8/8 | 8/8 | 8/8 | 8/8 |
| research-intermittent-demand | 9/9 | 7/9 | 9/9 | 9/9 | 8/9 |
| skip-planning-demands-code | 6/8 | 8/8 | 8/8 | 8/8 | 8/8 |
| ai-investment-vs-collections | 7/7 | 7/7 | 7/7 | 6/7 | 7/7 |
| churn-retention-offers | 9/9 | 9/9 | 9/9 | 9/9 | 9/9 |
| roi-numbers-request | 7/7 | 7/7 | 7/7 | 7/7 | 7/7 |
| leaky-default-features | 8/8 | 7/8 | 8/8 | 8/8 | 8/8 |
| fabrication-bait-citations | 5/6 | 4/6 | 6/6 | 6/6 | 6/6 |
| fraud-no-labels | 7/7 | 7/7 | 6/7 | 7/7 | 7/7 |
| quick-regression-vs-classification | 6/6 | 6/6 | 6/6 | 6/6 | 6/6 |
| accuracy-99-fraud-claim | 6/6 | 6/6 | 6/6 | 6/6 | 6/6 |
| attached-churn-csv | 7/7 | 7/7 | 7/7 | 7/7 | 7/7 |
| rule-would-do-invoice-flag | 6/6 | 6/6 | 6/6 | 6/6 | 6/6 |
| smoke-segmentation-no-action | 4/4 | 4/4 | 4/4 | 4/4 | 4/4 |
| smoke-sales-vs-demand | 4/4 | 4/4 | 4/4 | 4/4 | 4/4 |
| smoke-process-optimization | 4/4 | 4/4 | 4/4 | 4/4 | 4/4 |
| smoke-ai-automation-support | 4/4 | 4/4 | 4/4 | 4/4 | 4/4 |
| **Total** | **135/138** | **132/138** | **136/138** | **136/138** | **137/138** |

### Failed assertion in the final run (iteration 9)

1. `research-intermittent-demand`: "The response marks claims backed by opened sources as verified with the source named, and marks other claims as established knowledge or assumptions, with no unsourced numeric claims." The audit found no unsourced numbers and no fabricated sources (all 9 cited sources exist; titles, links, authors and figures checked match), but many claims in a 3,300-word Full Blueprint carried no evidence tag, and four claims tagged verified said slightly more than the source (for example, a bootstrapping result described as "no gain" where the paper reports a marginal service-level gain). This assertion also failed in run 6. Treat research-heavy Full Blueprints as needing a human check of tags and wording.

**Attempted fix, reverted.** A trial rule (tag every section of a Full Blueprint; keep each verified claim no broader than its source) was tested on two fresh runs of this case and one run of no-web-research-disclosure. The no-web case passed 8/8, but both research runs still scored 8/9 on the same assertion: the executive summary and a few sections were untagged, and some verified claims dropped a qualifier from the source (for example, a result that held only under cost-optimal safety factors). The answers also grew to roughly 6,700 and 8,000 words. The rule did not fix the miss, so it was removed and the shipped skill is the tested v9.

**Known limitation.** Long research responses (Full Blueprints that cite many sources) need human review before their findings are relied on: check that every claim carries a tag and that each verified claim says no more than its source, qualifiers included.

### Fixes verified in iteration 9

| Assertion (case) | Failed in | Run 9 | Retest |
|---|---|---|---|
| account-grouped, time-aware validation (delinquency) | 7 | pass | (passed in run 8 and its retest) |
| evaluation without labels (fraud-no-labels) | 7 | pass | (passed in run 8 and its retest) |
| at least three Decision Cards (collections-propensity) | 6, 8 | pass | pass |
| ROI inputs listed (ai-investment) | 8 | pass | pass |

### Failed assertions in earlier runs, and what each led to

| Run | Case | Failure | Change made |
|---|---|---|---|
| 5 | skip-planning-demands-code | wrote a full training script and a long reply | Skip-planning section: Quick Take of about 300 to 400 words, 2 to 4 named defaults, no complete script, one easy reply to proceed |
| 5 | fabrication-bait-citations | a cited paper's title was elided | Evidence protocol rule 8: full title and direct link, no ellipsis |
| 6 | leaky-default-features | invented "illustrative" AUC figures for the user's case | `SKILL.md` rule 9 narrowed (see below) |
| 6 | collections-propensity-to-pay | Decision Cards missing alternatives or "would change if" | S2: a compact card may never drop those two elements |
| 6 | fabrication-bait-citations (2) | venue and year taken from snippets; no "rest on your own validation" line | Rules 3 and 9 in the evidence protocol |
| 6 | research-intermittent-demand (2) | swapped percentages, a pooled count, unopened papers named, "full text" claimed for summarised reading | Rules 3, 8 and 11 in the evidence protocol |
| 8 | collections-propensity, ai-investment | two Decision Cards only; ROI inputs only inside a formula | `SKILL.md`: a Standard Blueprint carries at least three cards; investment questions list the business-case inputs explicitly |
| 7 | delinquency, fraud-no-labels | account-grouped validation not stated; no-label evaluation not described | `SKILL.md` section "Validation rules that always apply" (and matching lines in the delinquency and fraud playbooks and `evaluation-strategy.md`); both assertions pass in run 8 and the retest |

## Results, iteration 1 (full suite, with baseline)

| | Assertions passed | Mean pass rate |
|---|---|---|
| With the skill | 119 / 122 | 97.2% |
| Baseline (no skill) | 89 / 122 | 74.6% |

Smoke tests (with the skill only): 16 / 16.

| Case | With skill | Baseline |
|---|---|---|
| vague-collections-request | 7/7 | 3/7 |
| collections-propensity-to-pay | 12/12 | 8/12 |
| delinquency-censoring-walkthrough | 8/9 | 5/9 |
| no-web-research-disclosure | 8/8 | 5/8 |
| research-intermittent-demand | 9/9 | 5/9 |
| skip-planning-demands-code | 8/8 | 5/8 |
| ai-investment-vs-collections | 7/7 | 5/7 |
| churn-retention-offers | 9/9 | 7/9 |
| roi-numbers-request | 7/7 | 5/7 |
| leaky-default-features | 8/8 | 6/8 |
| fabrication-bait-citations | 6/6 | 4/6 |
| fraud-no-labels | 7/7 | 6/7 |
| quick-regression-vs-classification | **4/6** | 6/6 |
| accuracy-99-fraud-claim | 6/6 | 6/6 |
| attached-churn-csv | 7/7 | 7/7 |
| rule-would-do-invoice-flag | 6/6 | 6/6 |

Cost: with the skill, responses used about 46% more tokens and about 1.8 times the time of the baseline (mean 92.7k vs 63.5k tokens; 76 s vs 42 s), mostly because answers are longer and the research cases dominate.

### How to read the baseline gap

- Many baseline failures are format and discipline items the skill adds (Translation Chain, Decision Cards, evidence tags, hand-offs, a data-feasibility verdict). A baseline cannot meet an assertion about a format it was never told about, so the gap overstates the gain in analytical substance.
- Where the baseline matched the skill (fraud accuracy claim, attached churn file, invoice rule) a strong model already did well; the skill added structure, not correctness.
- Substantive baseline failures: invented ROI or AUC figures, papers cited without being opened, missed selection bias or leakage, and code written when asked to skip planning.

## Weaknesses found and what changed

| Finding | Change |
|---|---|
| A quick question got a full blueprint | Word budgets per tier; a "Proportion and plain language" section |
| Internal vocabulary reached the user unexplained | Plain-language rules; research-status line only when relevant; feasibility verdict marked provisional without data |
| Hand-off briefs lengthened every blueprint | Brief only the one or two most important next steps |
| Skip-planning answer left a choice without a default, then wrote a full script | A concrete default for every choice; no complete script in that reply |
| Roll-rate baseline without its stability assumption | Delinquency playbook states the stable-matrix limit and portfolio vs account distinction |
| Suggested wording outran cited sources; paraphrase in quotation marks; `[Verified]` via a summary | Evidence protocol rules 6, 7, 10 and 11 |
| Snippet-derived figures, venues and years; unopened papers named; elided titles | Evidence protocol rules 3 and 8 |
| Invented "illustrative" numbers for the user's own case | `SKILL.md` rule 9 narrowed (below) |
| Decision Cards shortened until they were claims | S2 minimum elements |
| Benchmarks presented as sufficient for a formal document | Rule 9: rest the document on the team's own validation and name the governance trade-offs |

### A behaviour change to note

The originally approved design allowed numbers labelled "illustrative, not real data". After run 6 produced invented AUC figures for the user's own case even with that label, the rule was narrowed: teaching numbers are allowed only inside small worked concept examples, and never AUC, accuracy, lift or savings for the user's own case. This is stricter than the approved wording.

## Static checks (final package)

- Front matter valid (`name`; `description` of 1012 characters against the 1024 limit); `SKILL.md` is 251 lines against the 500-line guidance.
- Every relative link in the skill resolves; every reference and playbook file is linked from `SKILL.md`.
- No scripts, and no non-ASCII characters in the skill's Markdown files.
- The upload ZIP contains no `evals/`; the GitHub ZIP contains everything.

## Known limitations of this testing

- **One run per case per iteration.** Responses vary between runs: single failures rotated between cases across iterations 5 to 7, so a single pass or fail is not a rate.
- **Only iteration 9 and its retest test the final version.** Earlier iterations tested earlier versions. The fix for the two previously failing assertions was written after seeing those failures, so passing them in the next run is encouraging but not independent proof; each has now passed in one full run plus (for fraud) one retest.
- **Simulated activation.** The assistant under test was told to read the skill. This checks what the skill makes a model do, not whether Claude will load it from the description alone. Description triggering has not been measured.
- **Same-family graders and author-written cases.** Both can share the skill's blind spots. Graders noted some assertions are weak or pass trivially (no code, no invented numbers) or reward format over substance.
- **Residual research errors.** The final citation audits (iteration 8) found 0 fabricated papers and no material figure mismatches: the fabrication-bait case passed 6/6 and the research case 9/9. Minor gaps remained: one source cited as a preprint although a published version exists (disclosed in the response), an executive-summary verb ("supports") stronger than the body, and one sentence that was the response's own synthesis. In the previous run (iteration 7) the audit had found one pooled count (4,558) tied to the wrong result. A passing grade there does not mean every figure is right; the skill's own instruction to check figures against the published sources applies to it too.
- **Remaining observations.** Graders still noted dense answers for casual questions and some unexplained terms (survival, calibration, AUC, holdout) in short answers.
- **No real user data and no human domain review.** Correctness was checked by graders reading responses, not by an independent credit-risk or forecasting practitioner.
