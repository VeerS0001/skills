# Playbook: customer segmentation

## Contents
1. When this applies
2. Reframe the request
3. Choose the basis of segmentation
4. Formulation options
5. Data and feature families
6. Traps specific to segmentation
7. Solution ladder notes
8. Evaluation and validation
9. Decision linkage and KPIs
10. Prediction vs intervention
11. Fairness and compliance
12. Hand-offs
13. Questions to ask first

## 1. When this applies

"Segment our customers", "find customer groups", "personas", "cluster analysis", "RFM", "which customers are similar", "target different groups differently".

## 2. Reframe the request

Segmentation is only useful if **different segments will be treated differently**. The key question is "what will we do differently for each group?" If nobody can say, the project will produce neat charts with no action. Establish:
- **The action** each segment would get (different offers, service levels, collection strategies, product development).
- **The number of segments the business can actually operationalise** (often few).
- **Whether the segments need to be stable** over time and explainable to non-technical staff.
- **Whether a rule or a business-defined grouping already exists** (this is the baseline).

## 3. Choose the basis of segmentation

| Basis | Example | Fits when |
|---|---|---|
| **Value-based** | Revenue, margin, lifetime value tiers | Resource allocation |
| **Behavioural** | Usage, purchase, payment patterns | Engagement and lifecycle actions |
| **Need/attitude-based** | Survey-derived needs | Product and messaging design |
| **Risk-based** | Credit or fraud risk bands | Risk policy (often better served by scoring than clustering) |
| **Response-based** | Responsiveness to offers | Marketing; better served by uplift if treatment data exist |
| **Demographic/firmographic** | Age, region, industry | Simple, but often weakly tied to behaviour; mind fairness |

Choose the basis from the action, not from the available columns.

## 4. Formulation options

| Option | Note |
|---|---|
| **Business-rule segmentation** (e.g. RFM tiers, value x tenure grid) | Transparent, stable, the baseline |
| **Unsupervised clustering** (partitioning, density, hierarchical, mixture) | Finds structure the rules miss; no ground truth; outcome depends on features and scaling |
| **Supervised segmentation** (tree-based segments on an outcome) | Segments defined by differences in a business outcome |
| **Latent/behavioural sequence segmentation** | For rich event data; more complex |
| **No segmentation** | If one treatment fits all, say so |

Choosing the number of groups is a business and stability question as much as a statistical one: an "elbow" in an internal index is evidence, not a decision.

## 5. Data and feature families

Select inputs that reflect the chosen basis: transactions and value; usage and engagement; payments; product holdings; tenure; channel preferences; survey data. Consider scaling, skew, correlated variables (which double-weight a concept), outliers, and sensitive attributes. Feature building -> Feature Engineering skill.

## 6. Traps specific to segmentation

1. **No action attached** to the segments.
2. **Clustering on whatever columns exist**, producing segments that reflect data artefacts (e.g. one big numeric field dominating).
3. **Correlated inputs** inflating one dimension's influence.
4. **Instability:** segments change completely with a new sample, period or random seed.
5. **Over-interpretation:** inventing narratives for noise.
6. **Choosing k by a single index** without business meaning.
7. **Ignoring that segments migrate:** customers move between groups; the operational plan must handle it.
8. **Segment sizes** too small to act on or too large to differ.
9. **Using sensitive attributes or proxies** that raise fairness issues.
10. **Time leakage:** segmenting on information from after the period the segments are meant to guide.

## 7. Solution ladder notes

- **L0/L1:** a rule-based or RFM-style grid is a legitimate, often sufficient solution.
- **L2/L3:** clustering when the dimensions are many and the rules inadequate; check that the added structure translates into different actions or outcomes.
- **L4:** embeddings/deep clustering only with unstructured or very high-dimensional data and a clear gap.
- Recommend: baseline grid first; clustering justified if it reveals actionable, stable differences the grid misses `[Hypothesis]`.

## 8. Evaluation and validation

No ground truth, so evaluate on **usefulness and robustness**:
- **Stability:** do segments re-appear across resamples, time periods and reasonable method variations?
- **Distinctiveness:** do segments differ on the variables that matter for decisions (and on outcomes not used to build them)?
- **Actionability:** can each segment be identified in operations, and is there a distinct treatment?
- **Interpretability:** can a business user describe each segment in a sentence?
- **Downstream test:** does treating segments differently improve a KPI (A/B test; Statistical Analysis skill)?
Internal cluster-quality indices support but do not replace these.

## 9. Decision linkage and KPIs

Per-segment KPIs: response, retention, margin, cost to serve, satisfaction. The Translation Chain should show: objective -> differentiated action by segment -> segmentation -> stability/actionability -> segment-level KPI. Do not claim expected lift.

## 10. Prediction vs intervention

Segmentation describes; it does not show that treatments work. If the plan is to treat segments differently, the effect of that differentiation needs testing.

## 11. Fairness and compliance

Differential treatment by segment can amount to unfair discrimination if segments correlate with protected attributes or if pricing/credit access is affected. Review inputs and outcomes by group; confirm legal constraints.

## 12. Hand-offs

Advanced EDA (distributions, correlation, outliers); Feature Engineering (inputs, scaling); Machine Learning Engineer (clustering methods); Statistical Analysis & Experimentation (testing differentiated treatment); Business Problem Solving & AI Consulting (value of segment strategies).

## 13. Questions to ask first

1. What will we do differently for each segment?
2. How many segments can operations handle, and must they be explainable?
3. What is the basis (value, behaviour, needs, risk)?
4. Is there an existing segmentation or rule to beat?
5. How often will segments be refreshed, and do customers need stable labels?
