# credit-risk-segmentation

Two end-to-end data analytics workflows on loan and customer transaction data:
unsupervised **customer segmentation** for marketing strategy, and a
**Basel-style credit risk scorecard** for predicting loan default risk.

## 1. Customer Segmentation — `Credit_segmentation.ipynb`

**Goal:** Group customers by spending behavior to support targeted marketing
and prioritize high-value segments.

- Exploratory data analysis on customer purchase patterns and distributions.
- **K-Means clustering** for unsupervised segmentation.
- **PCA** for dimensionality reduction and cleaner cluster separation.
- Segment profiling (e.g. high-value vs. low-engagement customers) to inform
  business strategy.
- 2D PCA visualizations of resulting clusters.

## 2. Credit Risk Modelling — `Credit Risk Modelling.ipynb`

**Goal:** Predict probability of loan default and estimate potential losses,
following a Basel-style credit scoring approach.

- Data cleaning and preprocessing of historical loan data, including handling
  class imbalance.
- **Weight of Evidence (WOE)** and **Information Value (IV)** for feature
  selection and variable binning.
- **Logistic Regression** to estimate Probability of Default (PD), with
  ROC-based threshold tuning.
- Final output scaled into an interpretable **credit scorecard** suitable for
  day-to-day risk decisions.

## Tech Stack

Python, Pandas, Scikit-learn, Matplotlib/Seaborn

## Repo Structure

```
credit-risk-segmentation/
├── Credit_segmentation.ipynb       # K-Means + PCA customer segmentation
├── Credit Risk Modelling.ipynb     # WOE/IV + logistic regression scorecard
└── README.md
```
