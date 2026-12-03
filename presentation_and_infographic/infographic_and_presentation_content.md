# HR Analytics & Employee Attrition Prediction - Infographic & Presentation Content

## 1. Project Overview
- Dataset: IBM HR Analytics Employee Attrition & Performance (1470 employee records, 35 attributes).
- Goal: Identify key drivers of employee turnover, build predictive risk models, and support proactive HR retention decisions.

## 2. Business Problem
- High replacement and onboarding costs when key employees leave unexpectedly.
- Difficulty spotting early turnover signals across departments, tenure stages, and workload patterns.

## 3. Proposed Solution
- End-to-end analytics pipeline combining data preparation, exploratory analysis, machine learning risk scoring, and interactive BI reporting.

## 4. Core Features & KPIs
- Overall Attrition Rate: 16.12% (237 out of 1470 employees).
- Average Monthly Income: $6502.93 | Average Tenure: 7.01 years.
- Overtime & Tenure Risk Segmentation + ML Attrition Risk Score (Low / Medium / High Risk).

## 5. Target Users
- HR Leadership & CHRO
- HR Business Partners & Talent Retention Teams
- Department & People Managers

## 6. Key Outcomes & Recommendations
- Review overtime load and compensation alignment for high-risk roles and early-tenure staff.
- Prioritize proactive retention check-ins for employees flagged in the High Risk tier.

## 7. Dashboard & Visual Views
- Executive Attrition Summary, Department & Role Breakdown, Tenure & Income Analysis, and Employee Risk Table.

## 8. Data Model & Pipeline
- Raw HR Data -> Cleaning & Feature Engineering -> Train/Test Modeling (Logistic Regression & Random Forest) -> BI & Risk Reporting.

## 9. Technology Stack
- Python (Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn), Power BI / BI Visualization, Git & GitHub.

## 10. Model Performance Summary
              Model  Accuracy  Precision  Recall  F1_Score  ROC_AUC
Logistic Regression    0.7619     0.3678  0.6809    0.4776   0.8286
      Random Forest    0.8333     0.4167  0.1064    0.1695   0.7768

## 11. Top Drivers Identified
             Feature  Importance
       MonthlyIncome    0.061512
   TotalWorkingYears    0.050557
                 Age    0.050324
           DailyRate    0.045083
      YearsAtCompany    0.041636
          HourlyRate    0.039806
    DistanceFromHome    0.038563
         MonthlyRate    0.036650
YearsWithCurrManager    0.033880
        OverTime_Yes    0.032464
