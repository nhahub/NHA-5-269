\# HR Analytics \& Employee Attrition Prediction — Complete Project Documentation



\## 1. Project Planning \& Management

\- \*\*Project Proposal:\*\* Analyze the IBM HR Analytics Employee Attrition \& Performance dataset (1,470 employee records, 35 attributes) to identify key turnover drivers, predict employee attrition risk scores, and support proactive HR retention decisions.

\- \*\*Scope \& Boundaries:\*\* Focuses on exploratory data analysis (EDA), HR segmentation (`Age\_Group`, `Tenure\_Group`, `Income\_Band`), classification modeling (Logistic Regression and Random Forest), employee risk tiering (`Low Risk`, `Medium Risk`, `High Risk`), and visual/presentation reporting.

\- \*\*Project Plan \& Milestones:\*\*

&#x20; - Planning, proposal, and requirements alignment.

&#x20; - Data preparation, EDA, and predictive modeling pipeline in Python/Google Colab.

&#x20; - Visual charts, infographic, presentation slides, and GitHub repository organization.

\- \*\*Task Assignment \& Roles:\*\* End-to-end execution covering data cleaning, exploratory analysis, machine learning modeling, documentation, and presentation preparation.

\- \*\*Risk Assessment \& Mitigation:\*\*

&#x20; - \*Class imbalance in attrition target:\* Mitigated using stratified train/test split and class-weight balancing.

&#x20; - \*Over-interpreting correlation as causation:\* Mitigated by presenting model feature importance alongside descriptive HR trends and recommending structured HR review before action.

&#x20; - \*File or version confusion across tools:\* Mitigated by organizing outputs cleanly into `docs/`, `src/`, and `presentation\_and\_infographic/` and documenting structure in `README.md`.

\- \*\*Success KPIs:\*\* Completion and reproducibility of the data pipeline, clarity of HR attrition KPIs and top drivers, model evaluation metrics (`Accuracy`, `Precision`, `Recall`, `F1-Score`, `ROC-AUC`), and completeness of GitHub deliverables.



\## 2. Literature Review \& Stakeholder Context

\- \*\*Domain Context:\*\* Voluntary employee turnover creates direct hiring, onboarding, and productivity costs while disrupting team stability. Pairing descriptive HR analytics with risk scoring helps HR teams spot flight-risk patterns earlier.

\- \*\*Review \& Refinement:\*\* Incorporates iterative refinements across data segmentation, model comparison, documentation structure, and visual presentation clarity.



\## 3. Requirements Gathering

\- \*\*Stakeholders:\*\* HR Leadership / People Analytics, HR Business Partners (HRBPs), Department \& People Managers, and Program Evaluators / Instructors.

\- \*\*User Stories \& Use Cases:\*\*

&#x20; - \*HR Manager / HRBP:\* View overall attrition rate, overtime share, tenure/income segments, and high-risk employees to prioritize retention check-ins.

&#x20; - \*People Manager:\* Understand key turnover drivers affecting teams and monitor workload/overtime balance.

&#x20; - \*Evaluator / Reviewer:\* Inspect reproducible source code, exported summary tables, documentation, infographic, and presentation slides in GitHub.

\- \*\*Functional Requirements:\*\*

&#x20; - Load and clean the 1,470-record IBM HR dataset and engineer analytical groups (`Age\_Group`, `Tenure\_Group`, `Income\_Band`).

&#x20; - Export `hr\_attrition\_cleaned.csv`, `hr\_kpi\_summary.csv`, `model\_evaluation\_metrics.csv`, and `top\_attrition\_drivers.csv`.

&#x20; - Train and evaluate Logistic Regression and Random Forest models and compute employee risk scores (0–100%) and risk tiers.

&#x20; - Generate overview visualizations (`hr\_attrition\_overview.png`), infographic, and presentation deck.

\- \*\*Non-Functional Requirements:\*\*

&#x20; - \*\*Reproducibility:\*\* Scripts execute cleanly in Google Colab with clear structure and readable outputs.

&#x20; - \*\*Usability \& Clarity:\*\* KPIs, risk tiers, and charts are concise and easy for non-technical HR stakeholders to interpret.

&#x20; - \*\*Maintainability:\*\* Modular code structure and organized GitHub folders (`docs/`, `src/`, `presentation\_and\_infographic/`).



\## 4. System Analysis \& Design

\- \*\*Problem Statement \& Objectives:\*\* Organizations need visibility into why employees leave and which current employees face higher attrition risk so retention actions are proactive rather than reactive.

\- \*\*Solution \& Pipeline Architecture:\*\*

&#x20; 1. \*Data Ingestion \& Cleaning:\* Load raw IBM HR dataset (1,470 rows × 35 columns), verify missing values, remove non-informative/constant columns, and encode target (`Attrition`).

&#x20; 2. \*Feature Engineering \& Segmentation:\* Create `Age\_Group`, `Tenure\_Group`, and `Income\_Band` to support clear HR trend analysis.

&#x20; 3. \*Exploratory Analysis \& KPIs:\* Compute headcount, attrition rate, average monthly income, average tenure, overtime share, and segmented attrition breakdowns.

&#x20; 4. \*Predictive Modeling \& Risk Scoring:\* Split data using stratified sampling, train Logistic Regression and Random Forest with balanced class weights, evaluate metrics, and output `Attrition\_Risk\_Score` and risk tiers.

&#x20; 5. \*Reporting \& Deliverables:\* Export CSV summaries, overview chart (`hr\_attrition\_overview.png`), infographic, and presentation slides.

\- \*\*Data Model / Schema Overview:\*\* Employee-level tabular dataset containing demographic attributes, job role/department attributes, compensation/satisfaction/work-life attributes, `Attrition` target, engineered bands, predicted risk probability/score, and risk tier.



\## 5. Implementation (Source Code \& Execution)

\- \*\*Source Code (`src/hr\_attrition\_pipeline.py`):\*\* Structured Python workflow using Pandas, NumPy, Scikit-Learn, and Matplotlib/Seaborn.

\- \*\*Version Control (`GitHub`):\*\* Repository organized into `docs/`, `src/`, and `presentation\_and\_infographic/` with `README.md` documenting overview, tech stack, structure, and execution steps.

\- \*\*Execution Steps:\*\*

&#x20; 1. Open `src/hr\_attrition\_pipeline.py` in Google Colab.

&#x20; 2. Ensure the IBM HR dataset is accessible in the working environment.

&#x20; 3. Run all cells to generate cleaned data, KPI tables, model metrics, top drivers, and charts.



\## 6. Testing \& Quality Assurance

\- \*\*Data Quality Checks:\*\* Verified dataset shape (1,470 records), checked for missing values, and confirmed removal of redundant/constant columns.

\- \*\*Pipeline \& Model Validation:\*\* Verified stratified train/test execution without runtime errors, checked evaluation metrics across models (`Accuracy`, `Precision`, `Recall`, `F1-Score`, `ROC-AUC`), and verified risk score range (0–100%) and tier assignment (`Low Risk`, `Medium Risk`, `High Risk`).

\- \*\*Output Verification:\*\* Confirmed generated CSV files and chart images exist, are non-empty, and match reported summary figures.



\## 7. Final Presentation, User Guide \& Reports

\- \*\*How to Use Outputs (Quick User Guide):\*\*

&#x20; - Check `hr\_kpi\_summary.csv` and `hr\_attrition\_overview.png` for high-level workforce and attrition trends.

&#x20; - Review `top\_attrition\_drivers.csv` and `hr\_attrition\_cleaned.csv` (risk scores and tiers) to identify segments needing attention.

&#x20; - Use the presentation deck and infographic in `presentation\_and\_infographic/` for stakeholder walkthroughs and project defense.

\- \*\*Final Deliverables:\*\* Complete documentation in `docs/`, source code and data outputs in `src/`, and presentation/infographic/visual assets in `presentation\_and\_infographic/`.

