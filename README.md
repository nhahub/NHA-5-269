# HR Analytics & Employee Attrition Prediction

## Project Overview
This project analyzes the **IBM HR Analytics Employee Attrition & Performance** dataset (**1,470 employee records** and **35 attributes**) to uncover key drivers of employee turnover, build predictive risk scores using machine learning, and support proactive HR retention decisions.

## Key Objectives
- Explore workforce demographics, tenure, compensation, and overtime patterns to identify key turnover drivers.
- Build and evaluate classification models (**Logistic Regression** and **Random Forest**) to estimate employee attrition risk scores and risk tiers.
- Deliver clear documentation, visual charts, an infographic, and a presentation deck for stakeholder review.

## Tech Stack
- **Programming & Environment:** Python 3.x, Google Colab
- **Data & ML Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn
- **Visualization & Reporting:** Analytical Charts, Infographic, Presentation Slides
- **Version Control:** Git & GitHub

## Repository Structure
- `docs/`: Project planning, literature review, requirements gathering, proposal files, and infographic/presentation content notes.
- `src/`: Source code pipeline (`hr_attrition_pipeline.py`) along with cleaned data and exported outputs (`hr_attrition_cleaned.csv`, `hr_kpi_summary.csv`, `model_evaluation_metrics.csv`, `top_attrition_drivers.csv`).
- `presentation_and_infographic/`: Presentation slides, final infographic, and visual charts (`hr_attrition_overview.png`).

## How to Run
1. Open the code in `src/hr_attrition_pipeline.py` inside **Google Colab**.
2. Run all cells to load the dataset, clean and segment features, generate charts, train and evaluate the models, and export the output files.
