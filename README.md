# Customer Conversion Analysis — PrimeStop

A solo predictive modeling project for MIS 431 (Data Mining) at George Mason
University. PrimeStop is a regional fuel and convenience retailer that wants
more of its fuel-only customers to also shop inside the store, since
convenience purchases carry higher margins than fuel. This project analyzes a
5,000-row customer dataset to find out what actually drives that conversion.

## What I did

- **Exploratory Data Analysis:** examined conversion rates overall and by
  loyalty enrollment, visit behavior, and store characteristics.
- **Model building:** built and compared four classification models predicting
  whether a customer converts (tidymodels in R):
  - Logistic regression
  - Decision tree
  - Random forest
  - Tuned random forest (grid search on mtry and min_n)
- **Evaluation:** compared all four models on accuracy, precision, recall, F1,
  and AUC using a held-out test set (75/25 split, 5-fold cross-validation for
  tuning).

## Key findings

- About 43% of customers converted into convenience shoppers overall.
- **Loyalty program enrollment was the single strongest driver of conversion:**
  customers enrolled in the loyalty program converted at 61%, vs. 28% for
  customers who weren't enrolled.
- **Logistic regression was the best-performing model** (76.2% accuracy, 0.839
  AUC), edging out random forest (75.7% accuracy, 0.825 AUC). This suggests the
  relationship between the predictors and conversion is mostly linear and
  interpretable, not something that needed a more complex model to capture.

## Recommendations made to PrimeStop

- Push loyalty program sign-ups, especially among repeat fuel-only customers
- Use the logistic regression model to score customers and build simple
  high/low-likelihood segments for targeted offers
- Prioritize fuel-only customers with multiple visits but zero convenience
  visits for pump-side promotions or small in-store incentives

## Contents

- `PrimeStop_Customer_Conversion_Report.docx` — full report: EDA, all four
  models with code and output, model comparison table, and business
  recommendations
- `PrimeStop_Customer_Conversion_Analysis.Rmd` — the R Markdown source behind
  the report (all code chunks, no course-provided boilerplate)
- `Datasets/primestop_customer_conversion_data.csv` — the 5,000-row source
  dataset
- `PrimeStop_Case_Background.pdf` — the case brief the assignment was built
  around (background only, not my own writing)

## Tools

R, tidymodels, tidyverse

---
Jacob Morris
