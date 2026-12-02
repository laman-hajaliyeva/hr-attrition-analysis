# HR Analytics: Employee Attrition Analysis & Prediction

End-to-end analysis of employee attrition using the IBM HR Analytics dataset: exploratory data analysis, feature engineering, machine learning models, and an interactive Power BI dashboard.

## Project Goal

Understand **why employees leave** and build a model that flags employees at risk of leaving, so HR can act before it happens.

## Dataset

- **Source:** IBM HR Analytics Employee Attrition dataset (`WA_Fn-UseC_-HR-Employee-Attrition.csv`)
- **Size:** 1,470 employees, 35 original columns
- **Target:** `Attrition` (Yes = 237, No = 1,233, attrition rate 16.12%)
- **Note:** This is a fictional dataset created by IBM data scientists, so results illustrate the method and do not describe a real company.

## Tools

Python (pandas, NumPy, matplotlib, seaborn, SciPy, scikit-learn), Jupyter Notebook, Power BI Desktop.

## Methodology

1. **Data understanding and cleaning:** structure, missing values, duplicates, constant columns.
2. **Exploratory data analysis:** attrition by overtime, satisfaction, age, travel, department, job role, income, tenure.
3. **Feature engineering:** `AgeGroup`, `PromotionRatio`, `TenureGroup`, `CareerStage`, `YearsPerCompany`.
4. **Preprocessing:** stratified 80/20 train/test split (`random_state=42`), `ColumnTransformer` with imputation, scaling and one-hot encoding.
5. **Modeling:** Logistic Regression, Decision Tree (max depth 5), Random Forest (100 trees), all with `class_weight='balanced'` to handle the class imbalance.
6. **Evaluation:** accuracy, precision, recall, F1-score, ROC-AUC, confusion matrix.
7. **Dashboard:** Power BI report built from the exported processed data.

## Key Findings

- **Overtime is the strongest signal:** 30.5% attrition for employees working overtime vs 10.4% without.
- **Young employees leave most:** 35.8% attrition in the 18-25 age group vs 9.2% for ages 36-45.
- **Frequent travelers leave more:** 24.9% attrition vs 8.0% for non-travelers.
- **Low job satisfaction hurts retention:** 22.8% attrition at satisfaction level 1 vs 11.3% at level 4.
- **Pay gap:** employees who left earned on average 4,787 per month vs 6,833 for those who stayed.
- **Early tenure is the riskiest period:** 29.8% attrition in the early tenure group; risk drops with experience.
- **Role matters:** Sales Representatives (39.8%), Laboratory Technicians (23.9%) and Human Resources roles (23.1%) show the highest attrition; Research Directors the lowest (2.5%).

## Model Results (test set, 294 employees)

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| **Logistic Regression** | 0.75 | 0.35 | 0.66 | 0.46 | 0.83 |
| Decision Tree | 0.70 | 0.26 | 0.47 | 0.33 | 0.58 |
| Random Forest | 0.84 | 0.56 | 0.11 | 0.18 | 0.74 |

**Selected model: Logistic Regression.** The goal is to catch employees who are about to leave, so recall matters more than accuracy. Random Forest has the highest accuracy, but it finds only 11% of leavers. Logistic Regression finds 66% of them (31 of 47) and has the best ROC-AUC.

Confusion matrix (Logistic Regression): 190 true negatives, 57 false positives, 16 false negatives, 31 true positives.

## Power BI Dashboard

The dashboard has five pages: Overview, Attrition Analysis, Department and Role, Risk Analysis, Machine Learning.

### Overview
![Overview](reports/01_overview.png)

### Attrition Analysis
![Attrition Analysis](reports/02_attrition_analysis.png)

### Department and Role
![Department and Role](reports/03_department_and_role.png)

### Risk Analysis
![Risk Analysis](reports/04_risk_analysis.png)

### Machine Learning
![Machine Learning](reports/05_machine_learning.png)

The file is `dashboard/HR_Attrition_Dashboard.pbix` (open with Power BI Desktop on Windows).

## Repository Structure

```
HR-Analytics-Employee-Attrition/
├── data/
│   ├── raw/                  # original IBM dataset
│   └── processed/            # CSV files exported for Power BI
├── notebooks/
│   └── hr_attrition_analysis.ipynb
├── dashboard/
│   └── HR_Attrition_Dashboard.pbix
├── reports/                  # dashboard screenshots
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/hr_attrition_analysis.ipynb
```

Tested with Python 3.8.19. Library versions are pinned in `requirements.txt`; some model results (especially Random Forest) can differ slightly with other versions.

## Limitations

- The dataset is synthetic, so conclusions should not be generalized to real organizations.
- The data is imbalanced (16% attrition) and small; the test set contains only 47 leavers, so metrics vary noticeably between runs and splits.
- Models were evaluated on a single train/test split without cross-validation.
- Class imbalance was handled only with `class_weight`; resampling methods (e.g. SMOTE) were not tested.
- Overlap between engineered features (for example tenure-related ones) was not formally tested.

## Next Steps

Cross-validation and hyperparameter tuning, threshold selection on a validation set, additional imbalance techniques, and model explainability (e.g. SHAP).# HR Analytics: Employee Attrition Analysis & Prediction

End-to-end analysis of employee attrition using the IBM HR Analytics dataset: exploratory data analysis, feature engineering, machine learning models, and an interactive Power BI dashboard.

## Project Goal

Understand **why employees leave** and build a model that flags employees at risk of leaving, so HR can act before it happens.

## Dataset

- **Source:** IBM HR Analytics Employee Attrition dataset (`WA_Fn-UseC_-HR-Employee-Attrition.csv`)
- **Size:** 1,470 employees, 35 original columns
- **Target:** `Attrition` (Yes = 237, No = 1,233, attrition rate 16.12%)
- **Note:** This is a fictional dataset created by IBM data scientists, so results illustrate the method and do not describe a real company.

## Tools

Python (pandas, NumPy, matplotlib, seaborn, SciPy, scikit-learn), Jupyter Notebook, Power BI Desktop.

## Methodology

1. **Data understanding and cleaning:** structure, missing values, duplicates, constant columns.
2. **Exploratory data analysis:** attrition by overtime, satisfaction, age, travel, department, job role, income, tenure.
3. **Feature engineering:** `AgeGroup`, `PromotionRatio`, `TenureGroup`, `CareerStage`, `YearsPerCompany`.
4. **Preprocessing:** stratified 80/20 train/test split (`random_state=42`), `ColumnTransformer` with imputation, scaling and one-hot encoding.
5. **Modeling:** Logistic Regression, Decision Tree (max depth 5), Random Forest (100 trees), all with `class_weight='balanced'` to handle the class imbalance.
6. **Evaluation:** accuracy, precision, recall, F1-score, ROC-AUC, confusion matrix, plus 5-fold stratified cross-validation on the training set to confirm the model ranking.
7. **Dashboard:** Power BI report built from the exported processed data.

## Key Findings

- **Overtime is the strongest signal:** 30.5% attrition for employees working overtime vs 10.4% without.
- **Young employees leave most:** 35.8% attrition in the 18-25 age group vs 9.2% for ages 36-45.
- **Frequent travelers leave more:** 24.9% attrition vs 8.0% for non-travelers.
- **Low job satisfaction hurts retention:** 22.8% attrition at satisfaction level 1 vs 11.3% at level 4.
- **Pay gap:** employees who left earned on average 4,787 per month vs 6,833 for those who stayed.
- **Early tenure is the riskiest period:** 29.8% attrition in the early tenure group; risk drops with experience.
- **Role matters:** Sales Representatives (39.8%), Laboratory Technicians (23.9%) and Human Resources roles (23.1%) show the highest attrition; Research Directors the lowest (2.5%).

## Model Results (test set, 294 employees)

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| **Logistic Regression** | 0.75 | 0.35 | 0.66 | 0.46 | 0.83 |
| Decision Tree | 0.70 | 0.26 | 0.47 | 0.33 | 0.58 |
| Random Forest | 0.84 | 0.56 | 0.11 | 0.18 | 0.74 |

**Selected model: Logistic Regression.** The goal is to catch employees who are about to leave, so recall matters more than accuracy. Random Forest has the highest accuracy, but it finds only 11% of leavers. Logistic Regression finds 66% of them (31 of 47) and has the best ROC-AUC.

Confusion matrix (Logistic Regression): 190 true negatives, 57 false positives, 16 false negatives, 31 true positives.

5-fold stratified cross-validation on the training set confirms the ranking: Logistic Regression has the best recall (0.73 ± 0.06), F1-score (0.51 ± 0.03) and ROC-AUC (0.83 ± 0.02), while Random Forest reaches only 0.18 recall despite its higher accuracy.

## Power BI Dashboard

The dashboard has five pages: Overview, Attrition Analysis, Department and Role, Risk Analysis, Machine Learning.

| | |
|---|---|
| ![Overview](reports/01_overview.png) | ![Attrition Analysis](reports/02_attrition_analysis.png) |
| ![Department and Role](reports/03_department_and_role.png) | ![Risk Analysis](reports/04_risk_analysis.png) |

![Machine Learning](reports/05_machine_learning.png)

The file is `dashboard/HR_Attrition_Dashboard.pbix` (open with Power BI Desktop on Windows).

## Repository Structure

```
HR-Analytics-Employee-Attrition/
├── data/
│   ├── raw/                  # original IBM dataset
│   └── processed/            # CSV files exported for Power BI
├── notebooks/
│   └── hr_attrition_analysis.ipynb
├── dashboard/
│   └── HR_Attrition_Dashboard.pbix
├── reports/                  # dashboard screenshots
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/hr_attrition_analysis.ipynb
```

Tested with Python 3.8.19. Library versions are pinned in `requirements.txt`; some model results (especially Random Forest) can differ slightly with other versions.

## Limitations

- The dataset is synthetic, so conclusions should not be generalized to real organizations.
- The data is imbalanced (16% attrition) and small; the test set contains only 47 leavers, so metrics vary noticeably between runs and splits.
- The final test-set results come from a single train/test split. Cross-validation was used only to confirm the model ranking, not to tune hyperparameters or select a threshold.
- Class imbalance was handled only with `class_weight`; resampling methods (e.g. SMOTE) were not tested.
- Overlap between engineered features (for example tenure-related ones) was not formally tested.

## Next Steps

Hyperparameter tuning, threshold selection on a validation set, additional imbalance techniques, and model explainability (e.g. SHAP).
