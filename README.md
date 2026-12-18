# Telco Customer Churn Analysis

An end-to-end customer churn analytics project that combines Python data preparation and modeling with an interactive Microsoft Power BI report.

The project uses the IBM Telco Customer Churn dataset to explore customer behavior, clean and prepare the data, compare churn-prediction models, and explain model predictions with SHAP.

## Project Overview

- Analyzed 7,043 customer records with 33 source features.
- Prepared a cleaned modeling dataset with 19 features and the `Churn Value` target.
- Compared four classification models:
  - Gradient Boosting
  - XGBoost
  - LightGBM
  - CatBoost
- Used an 80/20 stratified train-test split and 5-fold stratified cross-validation.
- Evaluated models with accuracy, precision, recall, F1, ROC-AUC, and PR-AUC.
- Used SHAP to identify and compare important churn drivers.
- Delivered an interactive dashboard in Power BI.

### Cross-validation Results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|
| CatBoost | 0.8133 | 0.6797 | 0.5625 | 0.6151 | 0.8636 | 0.6892 |
| LightGBM | 0.8021 | 0.6527 | 0.5452 | 0.5939 | 0.8521 | 0.6626 |
| GBM | 0.7927 | 0.6305 | 0.5291 | 0.5751 | 0.8427 | 0.6481 |
| XGBoost | 0.7877 | 0.6174 | 0.5284 | 0.5691 | 0.8407 | 0.6431 |

CatBoost ranked first for every metric in this cross-validation run. Contract type, dependents, tenure, monthly charges, and service/support features were among the most important SHAP features across the models.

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
|   |-- figures/
|   |   |-- fig_eda_services.png
|   |   |-- fig_model_comparison.png
|   |   |-- fig_shap_beeswarm.png
|   |   `-- shap_beeswarm_*.png
|   `-- verbose_log/
|       `-- GBM.log, XGBoost.log, LightGBM.log, CatBoost.log
|-- powerbi/
|   `-- telco_churn.pbix
```

## Notebook Workflow

The [notebook](notebooks/telco_churn.ipynb) follows this process:

1. Download the dataset with `kagglehub`.
2. Inspect the source schema and data distributions.
3. Clean invalid or constant features:
   - Remove the constant `Count` column.
   - Convert `Total Charges` to a numeric value.
   - Fill 11 missing `Total Charges` values with zero for customers with zero tenure.
   - Drop `Churn Reason`, location, identifier, score, and churn-label fields that are unsuitable for modeling or the target.
4. Split the data into an 80/20 stratified training and test set.
5. One-hot encode categorical features for the GBM, XGBoost, and LightGBM pipelines.
6. Train CatBoost directly with categorical features.
7. Run 5-fold stratified cross-validation and compare classification metrics.
8. Generate model comparison, EDA, and SHAP visualizations.

## Power BI Dashboard

The Power BI report is stored in [powerbi/telco_churn.pbix](powerbi/telco_churn.pbix).

Open the file in Microsoft Power BI Desktop to explore the cleaned customer data and churn insights.

## Setup

### Prerequisites

- Windows
- Python 3.10 or later
- Microsoft Power BI Desktop
- Internet access for the first KaggleHub dataset download
- An NVIDIA GPU is recommended for the XGBoost and CatBoost `device="cuda"` / `task_type="GPU"` settings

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
- `Pillow` for combining visualization images
- `kagglehub` for dataset download
- `openpyxl` for Excel file support
- `jupyter` and `ipykernel` for the notebook environment

## Data Notes

- The raw dataset is stored as `data/raw/Telco_customer_churn.xlsx`.
- The cleaned modeling dataset is stored as `data/processed/Telco_churn_cleaned.xlsx`.
- The target variable used for modeling is `Churn Value`.
- The notebook uses 16 categorical features and 3 numerical features, giving 19 model features.
- No resampling or SMOTE class-balancing step is applied in the current modeling workflow.
- Running the notebook writes model logs to `outputs/verbose_log/` and PNG figures to `outputs/figures/`.
- Re-running the notebook regenerates the cleaned Excel file.
