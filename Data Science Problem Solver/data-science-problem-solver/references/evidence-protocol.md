# Evidence protocol (S1)

How to separate verified facts, standard knowledge, assumptions, hypotheses and recommendations; when to research; and how to cite honestly.

## Contents
1. Evidence tags and how to use them
2. When to research (and when not to)
3. Research depth: R0, R1, R2
4. Procedure for an R1 lookup
5. Source hierarchy and red flags
6. Citation rules
7. Conflicting or weak evidence
8. No web access
9. Full Blueprint: the research pass and research log
10. Standard disclosure wording

## 1. Evidence tags and how to use them

| Tag | Use it when | Example |
|---|---|---|
| `[Stated]` | The user gave the fact | "Collections team has ~40 agents `[Stated]`" |
| `[Verified]` | You checked it against a named source in this session: a web page or paper you opened, or a file the user attached | "Dataset has 12 columns, one row per loan `[Verified: loans.csv]`" |
| `[Established]` | Standard methodology or widely accepted practice from general knowledge that you did not look up now | "Random splits overstate performance on time-dependent data `[Established]`" |
| `[Assumption]` | Taken as true to proceed; must be confirmed | "Default means 90+ DPD `[Assumption]`" |
| `[Hypothesis]` | A testable claim | "Early payment-pattern changes precede default `[Hypothesis]`" |
| `[Recommendation]` | Your judgement, with reasons | "Start with a logistic baseline `[Recommendation]`" |
| `[Open]` | Unknown and unresolved | "Whether contact history is logged with timestamps `[Open]`" |

Why `[Established]` exists: much sound methodology comes from training knowledge. Calling it `[Verified]` would overstate what you checked; calling it unverified would hide that it is standard practice. The honest label is "standard, but not looked up today".

Tag where it matters for the decision. Tagging every sentence makes the text unreadable and hides the tags that matter. Tag: facts the recommendation depends on, claims about method performance, assumptions, and hypotheses. The Assumption and Evidence Ledger at the end consolidates them.

## 2. When to research

Research when:
- A recommendation **hinges on a claim about method performance or applicability** that you cannot state with confidence (e.g. "does approach X work well for intermittent demand with promotions?").
- The technique is **niche or recent**.
- A **regulatory or standards** reference matters (e.g. what a regulator expects).
- The user **asks** for evidence.

Do not research:
- Textbook methodology (stratified sampling, temporal validation, precision-recall trade-offs).
- Things fully determined by the user's own data and context.
- Just to decorate a response with citations.

Research serves the decision. If a lookup will not change the recommendation, skip it.

## 3. Research depth

| Level | What | When |
|---|---|---|
| **R0** | General knowledge only; tag `[Established]` | Default for Quick Take and most Standard Blueprints |
| **R1** | Targeted lookup: 1-3 sources to verify one specific claim | A recommendation hinges on a claim; every major methodology decision in a Full Blueprint |
| **R2** | Structured multi-source comparison of approaches | Rare; when the user asks for an evidence-based comparison or the choice is high-stakes and contested |

Deep literature review, paper summarisation and formal research reports belong to the Technical Documentation & Research Analyst skill. This skill researches only what it needs to choose an approach.

## 4. Procedure for an R1 lookup

1. **State the claim you need to settle** in one sentence ("Do gradient-boosted trees outperform logistic regression for application scoring on typical tabular credit data?").
2. **Search**, then **open** the best 1-3 sources. Reading a search snippet is not verification; open the page or paper.
3. **Extract what was actually claimed**: the setting (data, domain, size), the result, the comparison, and the caveats the authors state.
4. **Check transfer**: does that setting resemble the user's? Note differences (data size, label definition, class balance, time frame).
5. **Tag and cite**: `[Verified: <short source name>]` for what you read; your inference from it is a `[Recommendation]`.
6. **Log it** (Full Blueprint) in the research log.

Keep it quick. An R1 lookup should take a few tool calls, not an expedition.

## 5. Source hierarchy and red flags

Prefer, in order:
1. Primary and peer-reviewed sources (the paper, the standard itself)
2. Official documentation and regulator or standards-body publications
3. Reputable technical reports and well-known reviews
4. Practitioner write-ups (useful for pitfalls; weaker as evidence)
5. Vendor marketing (flag it as such; never the sole basis for a recommendation)

Red flags: single-source claims; leaderboard or benchmark wins on a different problem; results without a stated baseline; "state of the art" with no dataset named; effect sizes with no validation scheme described; very old results for fast-moving areas.

**Benchmarks shortlist; your validation decides.** Published results come from other data, labels and populations. Use evidence to decide which approaches to try, not to promise how well they will work here.

## 6. Citation rules

1. Cite **only sources you opened in this session**, with title and link, and say what you checked ("Section 4 reports X on dataset Y").
2. **Never cite from memory.** If you recall a paper or result but did not open it, say so: "I recall a result along these lines but have not verified it; please check before relying on it." Do not fabricate author names, years, titles, venues, or numbers.
3. **Never present a number you did not read.** If a source gives a figure, state it as that source's result for that source's setting. A figure that appeared only in a search-result snippet, or in a page you could not open, is not a figure you read: leave it out. The same goes for venue, volume, pages, DOI and year: take them from the opened source or its publisher page, never from a snippet, and omit what you could not confirm. You may say that other studies exist that you did not open, without numbers, and tell the user where to look. Do not name them: a paper named by author and year that you did not open is a citation you cannot support, so describe the kind of study and where to search instead.
4. If you could not find or open a source, say so. Do not paper over it. Before settling for an abstract, try another route to the full text (the arXiv or author-repository copy, the publisher's HTML view) and say whether your evidence is abstract-level or full-text.
5. Keep a **Sources** list at the end containing only what you opened. A search-result snippet or a record page you did not open is not an opened source; if you use one, say it is a snippet.
6. **Do not let your wording outrun your sources.** Before drafting any sentence the user may paste into a document ("gradient boosting tends to rank at or near the top"), check it against the figures you read, including the ones that cut against it (a source where the favoured method ranked behind the baseline). If the evidence is mixed, the wording must be mixed. Call a source's setting similar to the user's only after comparing the specifics (data frequency, share of zeros, size) and state them. The same applies to the executive summary: no "several studies agree" unless you opened several, no descriptors the sources do not give, and no stronger verb than the source uses ("may be inappropriate" must not become "is unsuitable").
7. A preprint or an updated edition is not the published paper. Say which version you read.
8. **Every source you cite gets its full title and a direct link** (DOI or the page you opened), in the Sources list at least. Write the title out in full; never shorten it with an ellipsis or leave it only inside the URL. If you cannot give a link, do not cite it as a source; do not name it; describe the kind of study to look for instead. Use the title of the version you read and name it ("author manuscript titled X; the published version is titled Y").
9. **When the user will paste your output into a formal document** (model risk, regulatory, board or audit papers), say plainly, once, near the end: "Check these figures and quotations against the published versions before you rely on them." Add that the document should rest on the team's own validation on their own data and name the governance trade-offs of the chosen method (explainability, monitoring, stability); published benchmarks only shortlist methods. State which numbers you read from which table or section, and how (rounded, or extracted from a PDF) so they can check quickly.
10. **Do not attribute positions to authors.** Report what a source says or finds, not what its authors "warn", "argue" or "believe", unless you read that sentence. A paper that finds X does not necessarily endorse a view about X.
11. `[Verified]` means you read the claim in the source itself. If you read it through a summarising fetch tool, or only as relayed by a review of the source, say "as summarised" or "as reported by <review>" next to the tag every time it appears, not only in the Sources list, and never put a paraphrase inside quotation marks. A summarising fetch tool can swap or garble numbers: copy each figure from the table or passage itself where you can, re-check every figure against it before writing, state fewer figures rather than more, and never describe summarised reading as "full text", in the executive summary either.

## 7. Conflicting or weak evidence

- Report conflict as conflict: "Source A reports X in setting S1; Source B reports the opposite in S2. The settings differ in ...".
- Do not pick the more convenient side silently.
- If the evidence is thin, say it is thin and say what would settle it (usually: a small experiment on the user's own data).
- A recommendation can still be made on weak evidence, but label it `[Recommendation]` with the uncertainty named.

## 8. No web access

If you have no search or fetch capability:
- State it once at the top: "Research status: no live research performed in this session."
- Tag external claims `[Established]` or `[Assumption]`. Do not use `[Verified]` for external claims.
- Do not name specific papers, figures or benchmark results. You may name well-known methods.
- Suggest what to look up and where, so the user can close the gap.

Facts from a file the user attached can still be `[Verified]`, because you opened the file.

## 9. Full Blueprint: the research pass and research log

For every major methodology decision (problem formulation approach, solution approach, validation design, primary metric), do an R1 lookup where one is relevant and tools are available. "Relevant" means a claim exists that you cannot state with confidence or that would change the recommendation; if none exists for a decision, record "no lookup needed: standard practice `[Established]`".

Research log format (Full Blueprint only):

| Decision | Claim to settle | Source(s) opened | What it actually says | Transfer to this problem | Effect on recommendation |
|---|---|---|---|---|---|

If research is unavailable, replace the log with the disclosure statement.

## 10. Standard disclosure wording

- No research done (Quick Take / Standard, none needed): no statement needed; tags carry the message.
- Research requested but unavailable: "Research status: no live research performed in this session; external claims below are `[Established]` or `[Assumption]` and have not been checked against sources."
- Partial: "Research status: lookups completed for decisions A and B; decision C relies on `[Established]` knowledge."
