## Executive summary

Four of your eight features cannot be used for scoring new applicants: `days_past_due_at_month_6`, `number_of_collection_calls`, `account_status_current` and `restructured_flag` are all recorded after the loan is booked, and most of them are consequences of the default you are predicting. A model trained with them would look excellent in testing and be unusable on day one, because a new applicant has none of those values. The usable core is income, bureau score, loan amount and employment length. The second main risk is that you only see outcomes for loans you approved and booked, and the third is that a random 80/20 split hides both problems. Next step: fix the feature list and the split, then confirm the default definition and past approval policy.

Legend: [Stated] you told me, [Assumption] taken as true for now, [Established] standard practice (from general knowledge, not looked up), [Hypothesis] to be tested, [Recommendation] my judgement, [Open] unknown.

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| Lower credit losses on new lending | Approve, decline (or price) at application | Probability a booked loan defaults within 12 months, using only application-date information | Rules/bureau cut-off baseline, then a simple statistical model, ML only if it earns it | Bad rate at a fixed approval rate, plus calibration | Loss rate at target volume |

## 1. What you are really building

You said "new applicants", so this is an **application-stage** default model `[Stated]`. Its information is whatever exists on the application date, nothing later. I'm assuming the decision is approve/decline, possibly pricing `[Assumption]`. If you actually want to monitor existing loans, that is a different (behavioural) model, and then some of these features become legitimate, but the target and split change.

## 2. Feature review (the main finding)

| Feature | Verdict | Why |
|---|---|---|
| Applicant income | Keep | Known at application (verify how it was captured) |
| Bureau score at application | Keep | Only if it is the **point-in-time** score, not a later refresh |
| Loan amount | Keep | Known at application |
| Employment length | Keep | Known at application; check it was not updated after booking |
| `days_past_due_at_month_6` | Remove | Observed 6 months into the loan, and a loan that is 90+ days late at month 6 has largely already defaulted. It nearly is the target |
| `number_of_collection_calls` | Remove | Calls only happen after someone misses payments; it is an effect of default |
| `account_status_current` | Remove | Today's status is the outcome, or a close relative of it |
| `restructured_flag` | Remove | Restructuring follows distress; it is also often part of the default definition itself |

`[Established]` Using information recorded after the prediction date is leakage; it inflates test scores and collapses in production. Because these four are so strong, I expect any test metric from your current list to be unrealistically good `[Hypothesis]`. If a model on this list looks great, that is the warning sign, not the result.

One caveat: the four "keep" features also need a timestamp check. Fields in a loan table are often overwritten after booking, so confirm each was captured as at the application date.

## 3. Formulation I'd start from `[Assumption]` until you confirm

DECISION: Target definition
RECOMMENDATION: For each booked loan, at the application date, predict whether it reaches 90+ days past due at any point within 12 months on booking, using application-date data only.
WHY IT FITS: Matches an approve/decline decision and your `defaulted_within_12m` target.
ALTERNATIVES & WHY LESS SUITABLE: 60 or 30 DPD, more events but more accounts that later cure, a different business question. "At month 12" instead of "ever within 12", easier but misses defaults that happen and then are written off or restructured.
SUPPORTING ASSUMPTIONS: [Open] How your 'defaulted' flag is actually defined (DPD threshold, charge-off, restructure included?). [Assumption] One row per loan, one loan per customer.
LIMITATIONS & TRADE-OFFS: 12 months may miss slow-burn defaults.
WOULD CHANGE IF: Finance or regulation uses a different default definition, or the default-rate curve by months on book is still rising at month 12.

Label problems to settle:
- **Immature loans.** "All booked loans from the last 3 years" includes loans booked in the last 12 months that have not had a full year to default. Treating them as "no default" understates recent default rates. Use only loans with a complete 12-month window, which means the training data is really about 2 years.
- **Loans that leave early** (prepaid, closed, sold): decide whether they are censored or non-default; each choice biases the result differently.

## 4. Biggest structural risk: selection bias

You only have outcomes for applicants you approved and who took the loan. The model will score everyone who applies, including bands your old policy declined, where it has no outcomes `[Established]`. So any performance you measure is on the approved population and **overstates** performance on all applicants. Overrides add hidden drivers (underwriters knew things the data does not). Mitigations: keep claims to the observed score range, check the model's applicant mix against the booked mix, and ask compliance and the business about reject-inference or a small controlled exploration slice (only if permitted).

## 5. Validation design

DECISION: Split
RECOMMENDATION: Replace the random 80/20 with an out-of-time split: train on earlier booking months, test on later ones, with only matured loans in both. [Recommendation]
WHY IT FITS: You will score future applicants in a changed economy and policy; a random split mixes vintages so the test set looks like the training set. If a customer has several loans, keep them all on the same side.
ALTERNATIVES & WHY LESS SUITABLE: Random split, optimistic and blind to vintage drift. Cross-validation by vintage block, a good addition, once the final holdout is fixed.
SUPPORTING ASSUMPTIONS: [Assumption] At least a couple of years of matured loans exist.
LIMITATIONS & TRADE-OFFS: Fewer training rows and a noisier test; the benign-period risk remains if the whole history is one economic regime.
WOULD CHANGE IF: Origination volume is too small to hold out a later period (then use vintage-block cross-validation).

Report the baseline (your current cut-off or scorecard) on the same holdout, ranking power **and** calibration (do predicted 4% bands really default at about 4%?, essential if the output feeds pricing), bad rate at a fixed approval rate, and results by vintage and segment (thin-file, product, channel). Execution belongs to a model-evaluation step.

## 6. Approach

DECISION: Solution approach
RECOMMENDATION: Start with the existing policy/bureau-score cut-off as the baseline, then an interpretable statistical model (L2) on the clean features; test gradient-boosted trees only as a candidate that must show a material out-of-time gain. [Recommendation]
WHY IT FITS: Four features is a small, simple set; lenders usually need explainable decisions and reason codes `[Established]`.
ALTERNATIVES & WHY LESS SUITABLE: Rules only, a fine baseline but leaves bureau and income interactions unused. Boosted trees first, harder to explain and govern; worth it only if the gain is real.
SUPPORTING ASSUMPTIONS: [Open] Your explainability requirements.
LIMITATIONS & TRADE-OFFS: A simple model may leave some signal behind.
WOULD CHANGE IF: Governance allows complex models and the trees show a clear out-of-time lift.

With only four legitimate features, the achievable lift over a bureau-score cut-off may be modest. That is a finding, not a failure `[Hypothesis]`; more application-time data (other bureau attributes, product, channel, consented alternative data) would help more than a fancier algorithm.

## 7. Error cost and capacity

Approving a loan that defaults costs the loss given default; declining a good applicant costs lost margin. These costs are not symmetric, and they set the operating threshold. The capacity here is volume (the approval rate you need). What are your target approval rate and the rough cost ratio between a bad loan and a lost good one? `[Open]` The metric to show the business is bad rate at your target approval rate, not a headline accuracy or AUC.

## 8. Measuring impact

I won't estimate loss reduction. To estimate it you need the current loss rate and how much it moves between vintages, volumes, loss given default, and the change seen in a backtest on matured later vintages and then a pilot (for example a champion/challenger split on a slice of applications).

## 9. Fairness and compliance flag

Credit decisions usually carry adverse-action or explanation duties, restrictions on protected attributes and their proxies, and model governance and independent validation requirements. Requirements depend on jurisdiction; confirm with compliance before finalising features.

## 10. Roadmap and hand-off

1. Confirm default definition, past cut-off/overrides, and field timestamps (exit: signed-off target and feature list).
2. Build the matured, application-date dataset and an out-of-time holdout.
3. Baseline, then statistical model, then the tree candidate.
4. Backtest by vintage, then a pilot.

Next step: a proper data-profiling pass (population mix, default curve by months on book, field timestamps), then credit-risk modelling for the model itself. Brief for the modelling step: "Application-stage PD for booked loans; target = 90+ DPD within 12 months (to be confirmed); features limited to income, point-in-time bureau score, loan amount, employment length; matured loans only; out-of-time split grouped by customer; baseline = current cut-off; report bad rate at fixed approval rate and calibration."

To start: what exactly does `defaulted_within_12m` mean in your data, and is that the same default definition finance uses?
