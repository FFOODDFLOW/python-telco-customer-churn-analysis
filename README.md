# Python Telco Customer Churn Analysis

Exploratory data analysis (EDA) on a telecommunications customer dataset to identify factors associated with customer churn and propose retention-focused recommendations.

## Project Overview

This project analyzes customer churn behavior using Python. The notebook covers:
- Data quality checks and cleaning (including hidden missing values)
- Exploratory analysis across key customer attributes
- Visualizations and business interpretation
- Actionable recommendations to reduce churn

## Dataset

- **Source:** Kaggle — Telco Customer Churn (blastchar)
- **Target:** `Churn` (Yes/No)

> Note: The dataset is a commonly used sample dataset for churn analysis and is treated as a fictional telco scenario.

## Tools Used

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- JupyterLab

## Repository Structure

```text
python-telco-customer-churn-analysis/
├── README.md
├── analysis.ipynb
├── requirements.txt
├── data/
│   ├── raw/
│   │   └── Telco-Customer-Churn.csv
│   └── processed/
│       └── telco_clean.csv
└── outputs/
    ├── figures/
    └── tables/
```

## How to Run

### Option A-pip (venv)
```bash 
python -m venv .venv
# Windows:
.venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```
### Option B-conda
```bash 
conda create -n telco-eda python=3.11 -y
conda activate telco-eda
pip install -r requirements.txt
jupyter lab
```
Open `analysis.ipynb` and run all cells to reproduce the full analysis.


## Data Cleaning Summary

- Identified `TotalCharges` stored as an object with blank-string values not detected by standard missing-value checks
- Converted blank strings to `NaN`, cast `TotalCharges` to numeric, and removed affected rows due to their minimal impact on the dataset
- Encoded `SeniorCitizen` as a categorical variable (`Yes` / `No`) for correct analytical interpretation

## Key Findings

- Overall customer churn rate is approximately **26.6%**
- **Contract type is strongly associated with churn:**
  - Month-to-month churn rate: **~43%**
  - One-year contract churn rate: **~11%**
  - Two-year contract churn rate: **~3%**
- **Churn is front-loaded in early tenure:**
  - Median tenure (Churn = Yes): **~10 months**
  - Median tenure (Churn = No): **~38 months**
- Customers who churn exhibit **higher average MonthlyCharges** than retained customers, suggesting price sensitivity

## Business Recommendations

- Incentivize month-to-month customers to transition to longer-term contracts through discounts or bundled services
- Focus retention programs on customers within their first year, where churn risk is highest
- Review pricing and packaging strategies for higher-cost plans, particularly for new customers
- Track churn drivers over time to evaluate the effectiveness of retention initiatives

## Next Steps (Optional Extensions)

- Perform segmented analysis by internet service type and add-on services
- Build a simple predictive churn model (e.g., logistic regression)
- Develop a lightweight dashboard (Power BI or Tableau) using the cleaned dataset

## Conclusion
This analysis highlights contract structure, early tenure, and pricing as key drivers of customer churn, providing actionable guidance for improving customer retention. 
