# Customer Churn Prediction: A Statistical and Machine Learning Analysis

## 🔗 View Full Analysis

Interactive report with full model results, visualizations, and evaluation:

[Click here to view the HTML report](outputs/churn.html)

---

## Project Overview

This project predicts customer churn in a telecommunications dataset using statistical analysis and machine learning models, with the goal of identifying key drivers of churn and improving customer retention strategies.

The analysis combines exploratory data analysis, statistical testing, and predictive modeling to understand the drivers of churn and evaluate model performance.

---

## Dataset

The analysis uses the Telco Customer Churn dataset, which contains information about telecom customers including demographics, service subscriptions, contract details, and churn status.

Key variables include:

- Customer tenure
- Monthly charges
- Contract type
- Internet service type
- Additional service features
- Payment method
- Churn indicator

---

## Methods Used

The project combines statistical analysis and predictive modeling techniques:

- Exploratory Data Analysis (EDA)
- Chi-square tests for categorical variables
- Cramér's V effect size analysis
- Pearson correlation analysis
- Logistic regression modeling
- Variance Inflation Factor (VIF) diagnostics
- Train/Test validation
- ROC curve and AUC evaluation
- Random Forest model comparison
- Feature importance analysis

---

## Key Findings

Several factors consistently appear as important drivers of customer churn:

- **Contract type** is the strongest predictor of churn, with month-to-month customers exhibiting significantly higher churn rates.
- **Higher monthly charges** are associated with increased churn risk.
- **Customers with shorter tenure** are substantially more likely to churn.
- **Service features**, such as online security and technical support, also influence churn behavior.
- **Demographic characteristics**, such as gender, show relatively little influence on churn.

---

## Model Performance

Two predictive models were evaluated:

| Model | AUC |
|------|------|
| Logistic Regression | ~ 0.84 |
| Random Forest | ~ 0.83 |

The logistic regression model achieved a slightly higher AUC of approximately 0.84, indicating strong ability to distinguish between customers who churn and those who remain.

---

## Business Insight

Identifying customers with a higher probability of churn allows companies to focus retention efforts on those most at risk, helping improve customer loyalty and reduce revenue loss.

---

## Tools and Technologies

- R
- dplyr
- tidyr
- rcompanion
- ggplot2
- caret
- pROC
- randomForest
- car

---

## Project Structure

```
customer-churn-prediction/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── notebooks/
│   └── churn.Rmd
│
├── outputs/
│   └── churn.html
│
├── README.md
└── .gitignore
    
```
---

## How to Run

1. Clone the repository
2. Open `notebooks/churn.Rmd` in RStudio
3. Install required packages
4. Knit the file to reproduce the analysis

---

## Author

Master's student in **Data Science and Machine Learning - Hellenic Open University**, focusing on statistical analysis, predictive modeling, and business analytics.

---