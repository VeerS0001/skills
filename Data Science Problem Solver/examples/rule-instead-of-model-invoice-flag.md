**Start with a rule, not a model.** "Invoice over $10,000 with no PO number" is something your ERP can already see: two fields, amount and PO number, known the moment the invoice is entered. A filter on them catches every such invoice exactly, needs no training data, and can be live in days. There is nothing to predict, so a model would add cost and some misses and no benefit.

**What I'd build:** a payment-hold or daily exception report on that filter, with these checks:
- **PO field quality.** You told me invoices lack PO numbers; I'm assuming that means blank. Check for "N/A", "TBD", "0000", or a PO added after approval, because those slip past a simple blank-check.
- **Legitimate no-PO spend** (utilities, rent, tax, some legal fees). Maintain an exclusion list, or the review queue fills with false alarms.
- **Capacity and error cost.** How many invoices can finance review per week, and what does a false alarm (reviewer time, a delayed payment, an annoyed vendor) cost against a miss (an unapproved payment going out)? Those set where the threshold sits, and whether $10,000 is the right line.
- **Measuring it.** Count from the three years of ERP history how many such invoices were paid, with their spread across months. Then compare before and after, or pilot on one business unit.

**Where a model could earn its place:** if the real worry is invoices the rule cannot see, such as duplicates, invoices split to sit just under $10,000, or invoices with a PO that doesn't match. That would be a ranking problem with the rule as the baseline, and it needs labels (past reviews with known outcomes). "No PO" is not itself a label for a bad invoice.

**One question:** of the past no-PO invoices over $10,000, roughly how many turned out to be a real problem versus legitimate?
