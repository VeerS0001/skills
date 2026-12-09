**Short answer:** this is a well-posed early-warning problem. Treat each account at each month-end as one example, and label it "did it reach 60+ DPD at any month-end in the next three snapshots?". Start with a simple roll-rate baseline and add an account-level model only if someone will act on the ranked list. The traps are in how you build the label and split the data, so most of this walkthrough covers those.

Tags used below: [Stated] you told me, [Established] standard practice (from general knowledge, not looked up), [Assumption] I'm taking it as true until you confirm, [Hypothesis] to be tested, [Recommendation] my judgement.

| Business objective | Decision / action | Analytical question | Method | Metric | Business KPI |
|---|---|---|---|---|---|
| Fewer accounts reaching 60+ DPD | Which 1-29 DPD accounts get earlier or stronger outreach | Probability an account now in 1-29 reaches 60+ within 3 months | Roll-rate baseline, then a simple account-level model | Precision among the top N accounts, where N is what the team can contact | 60+ roll rate, cure rate, cost to collect |

**Step 1. What you are really asking**

You gave me the 1-29 DPD bucket as the starting state, 60+ as the bad state, a one-quarter horizon, and 18 monthly snapshots [Stated]. Two different needs hide in "predict who will move":

- **Portfolio view:** how many accounts and how much balance will be 60+ next quarter, for planning or staffing.
- **Account view:** which specific accounts to act on now.

I'm assuming you want the account view, since you said "which accounts" [Assumption]. The roll-rate baseline answers only the portfolio question.

**Step 2. Define the target precisely**

*DECISION: target definition*
- *RECOMMENDATION:* One row = one account at one month-end snapshot t, kept only if it is in 1-29 DPD at t. Label = 1 if the account is 60+ DPD at any of the next three month-end snapshots (t+1 to t+3); label = 0 otherwise. Features use only information recorded on or before t. [Recommendation]
- *WHY IT FITS:* "Ever within the quarter" matches an early-action decision; you want to catch accounts on the way to 60+, not only those sitting there on the last day.
- *ALTERNATIVES:* "Is 60+ at exactly t+3" gives fewer events and ignores accounts that hit 60+ and then partly recovered. A one-month-ahead target is easier to predict but too late to act on.
- *ASSUMPTIONS:* Month-end snapshots capture the state accurately; 60+ means 60 or more DPD at snapshot; bucket edges are as you described. [Assumption]
- *LIMITATIONS:* An account that hits 60+ and cures between two month-ends is invisible.
- *WOULD CHANGE IF:* The business cares about the balance at risk, not the count (weight by balance), or the action needs more than three months' lead time.

**Step 3. Censoring: why you cannot use all 18 months**

CONCEPT NOTE: label censoring
- *What it is:* A label is only final once its full outcome window has passed. Accounts observed for less time than the window are censored; "no event so far" does not mean "no event".
- *Why it matters here:* A snapshot from month 17 has only one month of follow-up, not three. If you label it 0 because no 60+ has happened yet, recent months look safer than they are, and the model learns that the latest accounts are low risk.
- *Example (illustrative, not real data):* An account is in 1-29 at month 16. It is 30-59 at month 17 and 60+ at month 19, which is after your data ends. Its label looks like 0 when it is really 1.
- *What to do:* With 18 snapshots and a 3-month horizon, only origins t = 1 to 15 have complete labels. Use those, and treat months 16-18 as the current accounts you will actually score, not as training data.

**Step 4. Handle accounts that leave**

Accounts can pay off, close, be sold or be charged off before the quarter ends. They cannot reach 60+ afterwards, so how you label them changes the answer. My default [Recommendation]: paid-off or closed with no 60+ reached counts as 0; charge-off or sale counts as 1, since it is a worse outcome than 60+; flag re-aged or modified accounts, because a reset DPD looks like a cure but is not one. Confirm how your system records these.

**Step 5. Compare approaches**

| Approach | Fit | Data readiness | Explainability | Effort |
|---|---|---|---|---|
| Roll-rate table by segment (product, time in bucket, vintage) | Portfolio view; weak per account | High | High | Low |
| Simple rules (e.g. 15-29 DPD, prior roll, missed last payment) | Good if the team can only act on a short list | High | High | Low |
| Account-level logistic or tree model | Account view; needs enough 60+ events | Medium (unknown until you count events) | Medium | Medium |

*DECISION: solution approach*
- *RECOMMENDATION:* Build the segmented roll-rate table and a simple DPD-and-history rule first, then add one account-level model, and keep it only if it beats both on the same test months. [Recommendation]
- *WHY IT FITS:* You are new to this, the baselines are quick and explain themselves, and they show whether a model is worth its complexity.
- *ALTERNATIVES:* A hazard or time-to-event model handles censoring more elegantly but needs specialist methods (handed off below). Deep or sequence models are not justified with 18 months of data.
- *LIMITATIONS:* The roll-rate matrix assumes next state depends only on current state and stays stable over time. A policy change or seasonal pattern breaks it. [Established]
- *WOULD CHANGE IF:* The count of 60+ events is too small for a model (stay with the baselines), or the team has no capacity to act on an account list (a portfolio forecast is enough).

**Step 6. Validation: the part most beginners get wrong**

*DECISION: validation design*
- *RECOMMENDATION:* Split by time, with a gap, and keep every row of one account on the same side. [Recommendation]
- *Time:* With origins 1-15, train on 1-9 (their labels run to month 12), skip 10-12, and test on 13-15 (labels run to month 18). The gap stops training outcome windows from overlapping the test period. [Established]
- *Account:* An account appears in many snapshots with near-identical history. If one account is in both training and test, the score measures memory of that account, not skill on new ones.
- *Overlap:* Consecutive snapshots share most of their history and outcome window, so your effective sample is closer to the number of accounts than the number of rows.
- *As-of features:* Compute every feature (time in bucket, payment history) only from data up to the snapshot date.
- *ALTERNATIVES:* A random split looks better on paper and fails in use. Rolling origins give a more stable estimate but need more months than you have.
- *LIMITATIONS:* Only three test months, so results are noisy. With 18 months you also cannot separate seasonality from trend. [Open]
- *WOULD CHANGE IF:* You find a definition or system change mid-history, which would shorten the usable window.

**Step 7. Metric: tie it to capacity and cost**

Do not report accuracy. Most accounts in 1-29 probably do not reach 60+, so a model that says "no" every time would look accurate and catch nothing. I don't know your actual rate yet [Open]. Measure **precision at your contact capacity** (of the top N accounts flagged, how many reached 60+), and compare it with the baselines. Pick N from how many accounts your team can work in a month, and decide up front what a false alarm costs (wasted contact, possibly annoyed good customers) against a miss (an account rolling to 60+ with no early touch). Those two inputs set the threshold.

**Step 8. Risks specific to this setup**

- **Leakage:** a snapshot's state may include payments posted after the nominal date, and fields like "promise to pay" notes are written after a call. Leave out anything not known at t.
- **Treatment confounding:** past outreach was not random. A model may learn "contacted accounts roll less" or the reverse. It can tell you who is likely to roll, not who will change if you act. If you want to know whether the action works, run a pilot with a randomised holdout.
- **Fairness and conduct:** if scores drive who gets contacted or offered relief, check for proxies of protected attributes and local contact rules. Compliance should confirm requirements for your jurisdiction.
- **Definitions:** how DPD, grace periods and partial payments are calculated shapes who is in 1-29.

**Step 9. Data readiness (provisional, no data seen)**

Conditional Go. I have not seen your data, so this rests on what you described. Before modelling, confirm: snapshots include accounts that later closed, DPD and bucket logic stayed constant over 18 months, and there are enough 60+ outcomes among origins 1-15 to support a model at all.

**Step 10. Measuring whether it works**

Record today's baseline (current rule or list, and how its roll rate varies month to month) before changing anything. Then run a pilot where the flagged list is split randomly into outreach and no-outreach groups, and compare 60+ roll rates.

**Next step**

A proper data-profiling pass on the snapshots (counts per bucket, 60+ events by origin month, gaps, definition changes), then feature building and model fitting. Brief for that: "Monthly account snapshots, 18 months; target is 60+ DPD at any of the next 3 month-ends for accounts in 1-29 at t; usable origins 1-15; check snapshot completeness, definition drift and event counts."

Three questions would change my advice (otherwise I'll use the defaults): (1) Is the aim account-level action or portfolio planning? Default: action. (2) How many accounts can your team contact per month? Default: a fixed number you give me. (3) How do you treat paid-off, charged-off and re-aged accounts? Default: as above.
