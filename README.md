# Fintech AML Intelligence System
### Transaction Risk Monitoring & SAR Analytics

**Author:** Emmanuel Bitrus  
**Focus:** Regulatory Compliance · Transaction Monitoring · Machine Learning  
**Tools:** Python (pandas, scikit-learn, XGBoost) · SQL (SQLite) · Power BI

---

## Business Case

Financial institutions are under continuous regulatory pressure to maintain effective Anti-Money Laundering (AML) controls. Regulators expect firms to detect unusual transaction patterns, prioritise high-risk activity, and file timely Suspicious Activity Reports (SARs).

Many transaction monitoring systems generate large volumes of low-quality alerts. This increases the burden on compliance teams and raises the risk of missing genuinely suspicious activity.

This project develops an end-to-end AML analytics system that improves the detection of potentially suspicious transactions. The goal is to support stronger regulatory compliance by combining behavioural risk indicators with supervised machine learning.

**Key Business Objectives:**
- Improve detection of suspicious transactions
- Support better prioritisation of alerts for SAR review
- Strengthen compliance with AML monitoring expectations
- Reduce the risk of regulatory findings linked to weak transaction monitoring

---

## Project Overview

The project follows a full analytics workflow:

1. **Data Cleaning & Quality Checks**  
   - Handled missing transaction amounts and receiver country values  
   - Fixed inconsistent account type labels (e.g. “personal” vs “Personal”)  
   - Removed duplicate records  
   - Converted transaction amount into a proper numeric format  

2. **Feature Engineering**  
   Created behavioural risk indicators commonly used in AML monitoring, including:
   - Transaction velocity (Frequency_7days)
   - Previous SAR history (Previous_SAR_Flag)
   - Cross-border transaction patterns
   - Transaction type and account type risk signals

3. **Exploratory & SQL Analysis**  
   Used SQL to segment transactions by risk characteristics and examine patterns linked to suspicious activity.

4. **Predictive Modelling**  
   Trained and compared three classification models to predict suspicious transactions (`AML_Label`):
   - Logistic Regression
   - Random Forest
   - XGBoost
  


5. **Model Evaluation**  
   Evaluated models using metrics that matter in compliance settings:
   - Precision
   - Recall
   - F1-Score
   - Confusion Matrix

6. **Visualization**  
   Prepared outputs suitable for executive and compliance reporting in Power BI.

![AML Intelligence Dashboard](visualisations/aml_intelligence_system_dashboard.png)
---

## Model Performance

| Model                  | Precision | Recall | F1-Score |
|------------------------|-----------|--------|----------|
| Logistic Regression    | 97%       | 80%    | 88%      |
| Random Forest          | 97%       | 76%    | 85%      |
| XGBoost                | 89%       | 83%    | 86%      |


 - Logistic Regression


   ![](visualisations/logistic_regression_model_CM.PNG)


 - Random Forest


   ![](visualisations/random_forest_CM.PNG)


 - XGBoost


   ![](visualisations/xgboost_CM.PNG)

---

## Conclusions & Model Selection

**Final Model Selected: XGBoost**

In AML and regulatory compliance use cases, **Recall** is prioritised because missing a truly suspicious transaction (False Negative) creates higher regulatory and financial risk than investigating a false alert.

Although Logistic Regression achieved higher Precision and a slightly higher F1-Score, **XGBoost delivered the highest Recall (83%)**. This made it the most suitable model for a compliance-focused monitoring system where detecting suspicious activity is the primary objective.

**Key Takeaways:**
- Behavioural features such as transaction velocity and prior SAR history are useful signals for identifying higher-risk activity.
- Model selection in AML should be driven by business and regulatory priorities, not accuracy alone.
- A combined approach of rule-based risk indicators and machine learning can improve alert relevance and support better SAR prioritisation.

---

## Project Structure

```bash
├── data/
│   └── raw_data/
├── notebooks/
│   └── AML_Modeling_&_Analysis.ipynb
├── reports/                  # Power BI dashboard / exports
└── README.md
