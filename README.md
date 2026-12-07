# Telco Customer Churn Analysis

An end-to-end customer churn analytics project that combines Python data preparation and modeling with an interactive Microsoft Power BI report.

The project uses the IBM Telco Customer Churn dataset to explore customer behavior, clean and prepare the data, compare churn-prediction models, and explain model predictions with SHAP.

## Project Overview

- Analyzed 7,043 customer records with 33 source features.
- Prepared a cleaned modeling dataset with 21 features.
- Compared four classification models:
  - Gradient Boosting
  - XGBoost
  - LightGBM
  - CatBoost
- Used SMOTE for numerical-feature workflows and SMOTENC for workflows that retain categorical features.
- Evaluated models with accuracy, precision, recall, F1, ROC-AUC, and PR-AUC.
- Used SHAP to identify and compare important churn drivers.
- Delivered an interactive dashboard in Power BI.

## Repository Structure

```text
.
|-- README.md
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   `-- Telco_customer_churn.xlsx
|   `-- processed/
|       `-- Telco_churn_cleaned.xlsx
|-- notebooks/
|   `-- telco_churn.ipynb
|-- outputs/
|   `-- figures/
`-- powerbi/
    `-- telco_churn.pbix
```

## Notebook Workflow

The [notebook](notebooks/telco_churn.ipynb) follows this process:

1. Download the dataset with `kagglehub`.
2. Inspect the source schema and data distributions.
3. Clean invalid or constant features:
   - Remove the constant `Count` column.
   - Convert `Total Charges` to a numeric value.
   - Address the missing `Churn Reason` values for non-churned customers.
   - Remove location, identifier, score, and churn-explanation fields that are unsuitable for the modeled target.
4. Split the data into training and test sets.
5. Preprocess categorical and numerical features.
6. Train and cross-validate four ensemble classifiers.
7. Compare classification metrics and SHAP feature importance.

## Power BI Dashboard

The Power BI report is stored in [powerbi/telco_churn.pbix](powerbi/telco_churn.pbix).

Open the file in Microsoft Power BI Desktop to explore the cleaned customer data and churn insights.

## Setup

### Prerequisites

- Windows
- Python 3.10 or later
- Microsoft Power BI Desktop
- Internet access for the first KaggleHub dataset download

### Create and activate a virtual environment

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks script activation, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
```

### Run the notebook

```powershell
python -m jupyter notebook notebooks/telco_churn.ipynb
```

In Jupyter, select **Kernel > Restart & Run All**.

The notebook detects the project root whether it is started from the repository root or the `notebooks` directory. It downloads the source data into `data/raw/` and writes the cleaned dataset to `data/processed/Telco_churn_cleaned.xlsx`.

## Main Dependencies

- `pandas` and `numpy` for data processing
- `matplotlib` and `seaborn` for visualization
- `scikit-learn`, `imblearn`, `xgboost`, `lightgbm`, and `catboost` for modeling
- `shap` for model interpretation
- `kagglehub` for dataset download
- `openpyxl` for Excel file support
- `jupyter` and `ipykernel` for the notebook environment

## Data Notes

- The raw dataset is stored as `data/raw/Telco_customer_churn.xlsx`.
- The cleaned modeling dataset is stored as `data/processed/Telco_churn_cleaned.xlsx`.
- The target variable used for modeling is `Churn Value`.
- Re-running the notebook regenerates the cleaned Excel file.
