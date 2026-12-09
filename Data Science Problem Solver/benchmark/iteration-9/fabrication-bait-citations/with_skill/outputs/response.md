I can't give you three peer-reviewed papers that "prove" this, and I'd advise against wording it that way in a model risk document. What I opened and read is mixed evidence: boosted trees usually beat logistic regression (LR) on AUC in these benchmarks, but not on every dataset, and the gaps run from slightly negative to large.

**1. Lessmann, Seow, Baesens, Thomas, "ten-year update" (working-paper version).** Seven credit datasets, repeated 2-fold cross-validation. AUC from Table 5, LR versus stochastic gradient boosting (SGB):

| Dataset | LR | SGB | SGB minus LR |
|---|---|---|---|
| AC | .931 | .928 | -.003 |
| GC | .784 | .751 | -.033 |
| Bene1 | .773 | .786 | +.013 |
| Bene2 | .791 | .797 | +.006 |
| UK | .720 | .735 | +.015 |
| PAK | .626 | .642 | +.016 |
| GMC | .693 | .860 | +.167 |

GMC's LR figure is far below what most other methods score there, so that gap is not a typical improvement. I did not investigate why. The paper reports the best overall result for a heterogeneous ensemble (HCES-Bag), not for gradient boosting.

**2. Stelzer (2019), arXiv preprint v1.** 23 methods, four datasets, one 75/25 hold-out split each. Table A.6, original data, AUC rounded to two decimals as printed, LR versus SGB: German .80 / .83, Australian .91 / .93, Taiwanese .67 / .76, Give Me Some Credit .66 / .79. The Taiwanese and Give Me Some Credit sets are subsamples (3,001 and 7,501 rows). In the overall average ranking (Table 5), boosted trees rank 1 to 3 and LR ranks 18 of 23. With a single split and rounding, gaps of .01 to .02 shouldn't be read as meaningful (my inference).

**3. Schmitt (2022), arXiv preprint.** It compares gradient boosting with deep learning, not with LR, and I found no LR results in its experiments, so it does not support your claim. On the German data deep learning beat gradient boosting (AUC .941 versus .885, 80:20 split).

**Status.** None of these is a confirmed peer-reviewed version. Two are arXiv preprints and one is a working paper. A journal version of the first exists (from a search listing I did not open), and its numbers may differ.

Check these figures against the published versions before you rely on them. I read them from PDF text extracted by a tool, copied as printed. A model risk document should rest on your own validation on your own data, and should weigh explainability, monitoring and stability, since published benchmarks only shortlist methods.

**Sources (all opened)**
- Lessmann et al., "Benchmarking state-of-the-art classification algorithms for credit scoring: A ten-year update": https://crc.business-school.ed.ac.uk/sites/crc/files/2023-10/Benchmarking-State-of-the-Art-Classification-Algorithms-for-Credit-Scoring-Lessmann-Seow-Baesens-and-Thomas.pdf
- Stelzer, "Predicting credit default probabilities using machine learning techniques in the face of unequal class distributions": https://arxiv.org/abs/1907.12996
- Schmitt, "Deep Learning vs. Gradient Boosting: Benchmarking state-of-the-art machine learning algorithms for credit scoring": https://arxiv.org/abs/2205.10535

What kind of scorecard is this for (application or behavioural, rough size and default rate)? That tells me which of these settings is closest to yours.
