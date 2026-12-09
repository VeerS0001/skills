**Use classification if the output triggers an action (chase, escalate, call), and a days-to-pay model only if you need the timing itself, for example cash-flow forecasting. Either way, the unpaid invoices are the part most likely to trip you up.**

**Choosing between them**
- **Chasing or prioritising:** I'm assuming this is your use. Define a label such as "paid more than N days after the due date", with N set by when someone would act. A review team has limited capacity and a false alarm costs them time, so what matters is how many of the top-ranked invoices are really late, not overall accuracy.
- **Cash forecasting:** you need the timing. Predict days-to-pay as a range (a median plus a high-end estimate), not one number. Payment delays are usually skewed, with a long tail of very late payers, so a plain average-based regression gets pulled around by the extremes. This is standard practice, not something I've looked up.
- **Middle path:** bucket days-to-pay (on time, 1-30 late, 30+ late) and you get both views from one model.

**The catch: unpaid invoices**
Invoices still open have no final "days to pay". Train only on paid ones and the model learns that everyone pays quickly, because the slow payers are exactly the ones missing. Keep open invoices in as "at least X days so far" with a method built for this (survival analysis), or use a fixed-window label and wait until it has closed. Test on later invoices than you trained on, and keep each customer on one side of the split.

**Next step:** what will someone do with the prediction, and roughly how many invoices can they act on per week?
