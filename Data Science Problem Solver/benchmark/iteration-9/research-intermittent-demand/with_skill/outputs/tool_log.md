# Tool log

## (a) Files read
- <home> (task instructions)
- <workspace>\skill-under-test-v9\data-science-problem-solver\SKILL.md
- ...\references\playbooks\demand-forecasting.md
- ...\references\evidence-protocol.md
- ...\references\solution-ladder.md
- ...\references\handoff-map.md
- Saved fetch outputs (PDFs the WebFetch tool stored under <home>), read by extracting text locally with a PowerShell script I wrote to the scratchpad (pdftext.ps1; text is line-broken but readable):
  - webfetch-1796810700646-p9aytn.pdf (M5 results paper) - full text read
  - webfetch-1796810776656-1kd5nx.pdf (Kourentzes submitted version) - full text read
  - webfetch-1796810836599-zvzeiy.pdf (Syntetos, Babai, Gardner manuscript) - full text read
  - webfetch-1796810652061-02wvmj.pdf (arxiv.org/pdf/2103.08250v3): Read tool failed (no pdftoppm); never read; not used
- Not read: clarification-protocol, decision-card-guide, blueprint-template, evaluation-strategy and other references (not judged necessary).

## (b) Web searches (WebSearch, standard mode)
1. Syntetos Boylan accuracy of intermittent demand estimates Croston bias Syntetos-Boylan approximation
2. Teunter Syntetos Babai intermittent demand linking forecasting to inventory obsolescence TSB method
3. Hyndman Koehler another look at measures of forecast accuracy MASE intermittent demand
4. M5 accuracy competition results Makridakis intermittent sales LightGBM International Journal of Forecasting
5. spare parts demand forecasting review Boylan Syntetos intermittent demand forecasting accuracy inventory performance empirical
6. Turkmen Wang Januschowski intermittent demand forecasting with deep renewal processes arXiv
7. Kourentzes "On intermittent demand model optimisation and selection" cost-based accuracy measures
8. Prestwich Tarim Rossi Hnich mean-based error measures intermittent demand forecasting
9. temporal aggregation intermittent demand forecasting ADIDA Nikolopoulos Syntetos Boylan Petropoulos Assimakopoulos "An aggregate-disaggregate intermittent demand approach"
10. "Intermittent demand forecasting: An empirical study on accuracy and the risk of obsolescence" pdf TSB SBA Croston results 8000 SKUs
11. Hyndman "Another look at forecast accuracy metrics for intermittent demand" Foresight 2006 pdf
12. Syntetos Boylan Croston "On the categorization of demand patterns" cut-off values 1.32 0.49 smooth erratic intermittent lumpy
Search snippets were not used as evidence (figures such as "8000 SKUs", the 1.32/0.49 cut-offs, ADIDA details were left out of the reply).

## URLs opened (WebFetch) and what came back
1. https://orca.cardiff.ac.uk/id/eprint/73482/1/2%20Babai%20et%20al%20%282014%20-%20IJPE%29.pdf - FAILED, HTTP 403
2. https://arxiv.org/pdf/2103.08250v3 - binary PDF, summarizer could not read; Read tool failed; nothing obtained (ar5iv later showed this arXiv ID is Anderer & Li, hierarchical forecasting, not the M5 results paper)
3. https://ideas.repec.org/a/eee/jomega/v105y2021ics0305048321001225.html - record page, abstract only (Pinçe, Turrini, Meissner, Omega 2021)
4. https://figshare.com/articles/Another_look_at_measures_of_forecast_accuracy/5091436/1 - FAILED, 403
5. https://pmc.ncbi.nlm.nih.gov/articles/PMC9232271 - FAILED, browser-check page only
6. https://orca.cardiff.ac.uk/73482 - FAILED, 403
7. https://eprints.lancs.ac.uk/id/eprint/73005 - record page, abstract only (Boylan & Syntetos 2010)
8. https://ar5iv.labs.arxiv.org/html/2103.08250 - full text of Anderer & Li (M5 second-place hierarchical approach); fetched but not used in the reply
9. https://econpapers.repec.org/RePEc:eee:proeco:v:157:y:2014:i:c:p:212-219 - record page, abstract only (Babai, Syntetos, Teunter 2014)
10. https://eprints.lancs.ac.uk/id/eprint/73104 - record page, abstract only (Syntetos & Boylan 2001)
11. https://dx.doi.org/10.1016/j.ejor.2011.05.018 - redirect to linkinghub.elsevier.com; 12. https://linkinghub.elsevier.com/retrieve/pii/S0377221711004437 - returned only "Redirecting" (TSB paper NOT opened)
13. https://statmodeling.stat.columbia.edu/wp-content/uploads/2021/10/M5_accuracy_competition.pdf - summarizer returned unreadable PDF; I extracted the text locally and read it in full (M5 results paper, version without journal header)
14. https://ar5iv.labs.arxiv.org/html/2012.03854 - only first 100,000 of 565,138 characters; table of contents only, no intermittent-demand content; not used
15. https://ar5iv.labs.arxiv.org/html/1911.10416 - full text via summarizing fetch (Türkmen et al.); figures reported as summarised
16. https://core.ac.uk/download/42413549.pdf - FAILED, 403
17. https://research.birmingham.ac.uk/portal/files/89328860/Kourentzes_et_al_Optimising_forecasting_models_for_inventory_planning_International_Journal_of_Production_Economics_2019.pdf - FAILED, 403
18. https://ar5iv.arxiv.org/html/1310.5663 - full text via summarizing fetch (Prestwich et al.); as summarised
19. https://eprints.lancs.ac.uk/id/eprint/69640 - record page, abstract + link to submitted-version PDF
20. https://www.sciencedirect.com/science/article/pii/S0169207021001874 - FAILED, 403
21. https://core.ac.uk/download/288218802.pdf - FAILED, 403
22. https://eprints.lancs.ac.uk/id/eprint/69640/1/Kourentzes_2013_Intermittent_Optimisation.pdf - summarizer returned unreadable PDF; extracted locally and read in full
23. https://link.springer.com/article/10.1057/jors.2010.32 (ADIDA) - redirect to Springer auth host, not followed; ADIDA paper NOT opened
24. https://orca.cardiff.ac.uk/62791/1/A%20systemic%20view%20of%20the%20ADIDA%20framework.pdf - FAILED, 403
25. https://ar5iv.labs.arxiv.org/html/2204.08283 - full text via summarizing fetch (Li et al.); as summarised
26. https://www.bauer.uh.edu/gardner/docs/pdf/Forecasting intermittent demand R2 (JBR) 3.pdf - summarizer returned unreadable PDF; extracted locally and read in full (Syntetos, Babai, Gardner revised manuscript, 18 Feb 2014; published venue not confirmed)
27. https://typeset.io/pdf/another-look-at-forecast-accuracy-metrics-for-intermittent-33dutzg6bv.pdf - redirect; 28. https://scispace.com/pdf/another-look-at-forecast-accuracy-metrics-for-intermittent-33dutzg6bv.pdf - empty (Hyndman Foresight article NOT opened; Hyndman & Koehler NOT opened)

## Notes
- Only three papers were read in full text by me (manuscript, Kourentzes, M5); three arXiv items were read through a summarizing fetch tool and are labelled "as summarised" in the reply.
- Reply word count (wc -w): 3,327.
