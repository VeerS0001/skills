# Data readiness (M3)

Decide whether the available data can actually solve the problem, and specify exactly what is needed. This module ends with **Gate 2**.

## Contents
1. Required-data specification
2. The questions that decide feasibility
3. Quality dimensions
4. Missingness
5. Bias and representativeness
6. Sufficiency
7. Gate 2: Go / Conditional Go / No-Go
8. Data request template
9. Rules for describing data you have not seen

## 1. Required-data specification

For each dataset the solution needs, write:

| Item | Detail |
|---|---|
| Entity and **grain** | One row per what? (loan, account-day, transaction) |
| **Keys** | Primary key; join keys to other datasets; are they stable over time? |
| **Timestamps** | Event time vs recorded time vs load time. Which is available? |
| Source system and owner | Where it lives; who can explain it |
| History depth | How far back; does the history reflect current processes? |
| Refresh pattern | Is it a point-in-time snapshot or overwritten-in-place? |
| Key fields | The target, the candidate inputs (as *families*, not engineered features), identifiers, segmentation fields |

Keep the field list at the level of *families* ("payment history", "contact attempts", "balance and limit") so M3 does not duplicate the Feature Engineering skill.

## 2. The questions that decide feasibility

1. **Does a defensible label exist?** Is the outcome recorded reliably, how soon after the event, and with what bias (only investigated cases, only approved applicants, only customers who stayed)? If labels are absent, see the no-label path in [evaluation-strategy.md](evaluation-strategy.md).
2. **Is each input available at prediction time?** Many "features" are final statuses, later corrections, or fields filled in after the outcome. This is the main source of leakage.
3. **Is the data point-in-time correct?** Can you reconstruct what the system knew on the as-of date, or only the latest state?
4. **Does the population in the data resemble the one you will score?** (See bias.)
5. **Is there enough signal and enough positive events?** (See sufficiency.)
6. **Can the data be joined reliably?** Duplicates, key mismatches, many-to-many relationships.
7. **Will the same data exist in production**, at the same quality and latency? A training-only field is useless.
8. **Is use of the data permitted** for this purpose (consent, privacy, regulation)? Flag; do not rule.

## 3. Quality dimensions

Specify requirements for each and state how it would be checked (execution belongs to the EDA skill):

| Dimension | Requirement to specify | Typical issues |
|---|---|---|
| Completeness | Acceptable missing rate for key fields | Key fields empty for whole segments or periods |
| Validity | Allowed values, ranges, formats | Sentinel values (e.g. 9999), impossible dates |
| Consistency | Same concept recorded the same way across sources and time | Definitions changed; units differ; system migrations |
| Uniqueness | Expected duplicates policy | Duplicate customers or events; re-submitted records |
| Timeliness | Maximum lag between event and availability | Late-posted payments; delayed chargebacks |
| Lineage | Where each field comes from and how it is transformed | Undocumented derivations; manually edited fields |

## 4. Missingness

Distinguish why data is missing, because the right handling depends on it:

- **Completely at random** (rare in practice): little bias from dropping or simple imputation.
- **At random given other observed fields:** modelling with those fields can correct much of it.
- **Not at random** (missing *because* of the value or outcome): informative; the missingness itself may be a signal and a leakage risk (e.g. a field filled in only after a collections call).

For each important field note: how much is missing, which segments/periods, and the likely mechanism `[Hypothesis]` until checked. Do not assume missing means zero or means fine.

## 5. Bias and representativeness

Name the specific biases that apply to *this* problem:

| Bias | What it looks like | Example |
|---|---|---|
| **Selection** | Data exists only for those who passed a filter | Outcomes known only for approved applicants; only contacted accounts have call results |
| **Survivorship** | Only units that lasted appear | Only currently active customers in the table |
| **Treatment-assignment** | Past actions were not random | Collectors called "easy" accounts first, so contact appears more effective than it is |
| **Measurement** | The recording process distorts the value | Fraud found only where investigators looked |
| **Historical/policy** | Past decisions shaped the data | Past approval cut-offs removed whole risk bands |
| **Temporal** | The period is not representative | Training only in a benign economic period |
| **Label delay/noise** | Outcome known late or wrongly | Chargebacks arriving weeks later; mislabelled cases |

For each, state how it would distort the model and what mitigation is available (reweighting, reject inference, randomised holdouts, restricting scope, label cleaning, extending the window). Do not claim a bias exists; state it as a risk `[Hypothesis]` unless the user's description or data confirms it.

## 6. Sufficiency

Reason qualitatively and honestly:
- **Count of events matters more than count of rows.** A million rows with a handful of positives is a small dataset for classification.
- Segment-level analysis divides events further. Check that the segments you care about have enough events.
- Rules of thumb for events per candidate variable exist and are contested; do not quote one as law. Prefer: "assess whether the number of positive events supports the planned model complexity and the segments of interest; if marginal, favour simpler models, fewer features, or pooled estimation `[Established]`".
- Enough **history** to cover seasonality and at least one relevant regime (and, for out-of-time validation, enough recent history to hold out).
- If the data cannot support the plan, say so and offer a smaller scope, a simpler method, or a data-collection plan.

## 7. Gate 2: Go / Conditional Go / No-Go

| Verdict | Criteria | What to write |
|---|---|---|
| **Go** | Defensible label, inputs available at prediction time, representative enough, sufficient events | Proceed; note the residual risks |
| **Conditional Go** | Feasible if specific gaps are closed (a field to be captured historically, a label to be re-derived, a bias to be mitigated) | List each gap, who closes it, and what the blueprint assumes in the meantime; mark the affected recommendations `[Assumption]` |
| **No-Go / Collect Data First** | No usable label, key inputs unavailable at prediction time, population mismatch that cannot be fixed, or too few events | State clearly why; give the minimal data to collect, for how long, and what interim non-model option exists (rules, reporting, manual review) |

A No-Go is a successful, valuable output. Do not soften it into a blueprint that pretends the data is adequate.

## 8. Data request template

Offer this when the user needs to ask their data team:

```
Dataset: <name>        Grain: <one row per ...>        Period: <from-to>
Needed fields (families): <list>
Must be point-in-time as of: <as-of date logic>
Label source and definition: <how/when recorded>
Known caveats to confirm: <late postings, definition changes, exclusions>
Volume expectation: <rows, positive events>
Refresh: <batch/real-time>; available in production? <yes/no>
```

## 9. Rules for describing data you have not seen

- Say what you *would* need to look at, not what you found.
- Use `[Assumption]`/`[Hypothesis]` for anything about the data's content, quality or biases unless the user stated it or you opened a file they attached.
- If a file is attached, do only a light feasibility read (columns, grain, apparent target, time coverage, obvious leakage columns) and tag `[Verified: <filename>]`. Recommend Advanced EDA & Data Profiling for the real work.
