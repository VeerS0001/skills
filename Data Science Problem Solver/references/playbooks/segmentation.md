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

Segmentation is only useful if **different segments will be treated differently**. Ask what action each segment will receive. Establish the number of groups operations can manage, the need for stable and explainable labels, and the existing rule-based segmentation that acts as a baseline.

## 3. Choose the basis

| Basis | Example | Fits when |
|---|---|---|
| Value-based | Revenue, margin, lifetime value | Resource allocation |
| Behavioural | Usage, engagement, purchase or payment patterns | Lifecycle actions |
| Need/attitude-based | Survey-derived needs | Product and messaging design |
| Risk-based | Credit or fraud risk bands | Risk policy; scoring may be better than clustering |
| Response-based | Responsiveness to offers | Marketing; uplift needs treatment data |
| Demographic/firmographic | Age, region, industry | Use carefully and check fairness |

Choose the basis from the action, not from the available columns.

## 4. Formulation options

| Option | Note |
|---|---|
| Business-rule segmentation (e.g. RFM tiers) | Transparent, stable baseline |
| Unsupervised clustering | Finds structure rules miss; no ground truth |
| Supervised segmentation | Groups defined by differences in a business outcome |
| Behavioural sequence segmentation | For rich event data |
| No segmentation | Appropriate when one treatment fits all |

An elbow plot or internal clustering score is evidence, not a business decision.

## 5. Data and feature families

Choose inputs that reflect the intended business action: transactions and value, usage and engagement, payments, product holdings, tenure, channels and survey data. Check scale, skew, correlated variables, outliers and sensitive attributes. Feature creation belongs to Feature Engineering & Selection.

## 6. Common traps

- No action attached to the segments.
- Clustering on every available column without a business reason.
- Correlated inputs double-weighting one concept.
- Unstable clusters across samples, periods or random seeds.
- Inventing stories for noisy groups.
- Choosing the number of clusters from one score alone.
- Ignoring that customers can move between segments.
- Segments too small or too large to act on.
- Sensitive attributes or proxies creating fairness concerns.
- Using information from after the time the segment is meant to guide.

## 7. Solution ladder

- **L0/L1:** start with a rule-based or RFM-style grid.
- **L2/L3:** use clustering only when the rules miss meaningful, actionable structure.
- **L4:** embeddings or deep clustering only for a justified high-dimensional problem.

Recommend clustering only when it reveals stable differences that lead to different actions.

## 8. Evaluation and validation

There is usually no ground truth. Evaluate:
- Stability across samples, time periods and reasonable method variations.
- Distinctiveness on business-relevant variables and outcomes not used to form the segments.
- Actionability: whether each segment can be identified and treated differently.
- Interpretability for business users.
- Downstream impact through a controlled test when segments receive different treatments.

Internal cluster-quality indices support this assessment but do not replace it.

## 9. Decision linkage and KPIs

Track segment-level response, retention, margin, cost to serve and satisfaction. Do not claim expected lift without evidence.

## 10. Prediction vs intervention

Segmentation describes groups; it does not prove that different treatments work. Measure the effect of differentiated actions.

## 11. Fairness and compliance

Check whether segments correlate with protected attributes or proxies, especially where pricing, credit access or service levels differ. Confirm applicable requirements with compliance.

## 12. Hand-offs

Advanced EDA & Data Profiling; Feature Engineering & Selection; Advanced Machine Learning Engineer; Statistical Analysis & Experimentation; Business Problem Solving & AI Consulting.

## 13. Questions to ask first

1. What action changes for each segment?
2. How many segments can operations handle?
3. What is the business basis: value, behaviour, needs or risk?
4. What existing grouping or rule is the baseline?
5. How often will segments be refreshed, and must labels remain stable?
