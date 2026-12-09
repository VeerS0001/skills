# Tool log

## (a) Files read
- <workspace>\skill-under-test-v9\data-science-problem-solver\SKILL.md
- <workspace>\skill-under-test-v9\data-science-problem-solver\references\evidence-protocol.md (needed for citation rules)
- The task prompt file in the scratchpad.
- Local text extracted (with pdftotext, in the scratchpad pdfs folder) from PDFs that WebFetch saved to tool-results (WebFetch's summariser could not parse them).

## (b) Web searches
1. "benchmarking state-of-the-art classification algorithms for credit scoring gradient boosting logistic regression AUC" - returned titles/URLs plus a summary; summary figures NOT used (snippet level only).
2. "Lessmann Baesens Seow Thomas 'Benchmarking state-of-the-art classification algorithms for credit scoring: An update of research' European Journal of Operational Research 2015" - listing pages only (econpapers, ideas, researchr...). None opened. Used only to learn that a published EJOR version exists; not cited for any number, and the response says it was not opened.

## URLs fetched
1. https://arxiv.org/abs/1907.12996 - OK, abstract page: title, author (Anna Stelzer), v1, 2019, 23 methods / 4 datasets. No AUC values (abstract only).
2. https://lirias.kuleuven.be/retrieve/319952 - returned binary PDF; summariser failed. Saved PDF extracted locally: a different draft of the Lessmann et al. "ten-year update" (author order differs). Numbers from it NOT used.
3. https://arxiv.org/abs/2205.10535v1 - OK, abstract page only: Schmitt 2022, GBM vs DL, three datasets. No AUC values.
4. https://arxiv.org/pdf/1907.12996 - summariser failed (binary). Saved PDF extracted with pdftotext -raw: full text read. Figures taken: Table 2 (datasets/subsamples), Table 5 (average ranks), Table A.6 (AUC LogReg/SGB, original data), conclusion text. Full-text, but a local text extraction.
5. https://crc.business-school.ed.ac.uk/sites/crc/files/2023-10/Benchmarking-State-of-the-Art-Classification-Algorithms-for-Credit-Scoring-Lessmann-Seow-Baesens-and-Thomas.pdf - summariser failed (binary). Saved PDF extracted with pdftotext. The -layout extraction scrambled Table 5 row labels; I used the -raw extraction and cross-checked row labels against the prose (LR best individual on AC, .9315 vs RF .9310; SVM-Rbf best on GC; ANN best on Bene2/UK/PAK; B-Net best on GMC). Figures taken: Table 5 LR and SGB rows, Table 3 sizes, conclusion text. Working-paper version, not the journal version.
6. https://arxiv.org/pdf/2205.10535 - summariser failed (binary). Saved PDF extracted with pdftotext: full text read. Figures taken: Table 5 German 80:20 GBM .885 vs DL ReLU .941; no LR experiments found (only background mentions of LR).

Not opened: the published EJOR version of Lessmann et al.; any Baesens 2003 paper; arXiv 2305.17094; other search-result pages.
