# Health Insurance Cost Predictor

An end-to-end machine learning project that estimates annual health insurance cost from personal, lifestyle, and medical inputs. The trained models are served through a **Streamlit** web app.

**Repository:** [github.com/ittihadur/ML-Regression-Project](https://github.com/ittihadur/ML-Regression-Project)

---

## What this project does

Users enter details such as age, income, BMI category, smoking status, medical history, insurance plan tier, and related attributes. The app returns a predicted health insurance cost.

Under the hood, the project uses **two separate regression models**:

| Segment | Rule | Artifact |
|---------|------|----------|
| Young adults | Age ≤ 25 | `model_young.joblib` + `scaler_young.joblib` |
| Everyone else | Age > 25 | `model_rest.joblib` + `scaler_rest.joblib` |

This age-based split was introduced after exploratory analysis showed that prediction error patterns differed by age group, so training one model per segment improved results.

---

## How the models were built

Jupyter notebooks in the repo walk through the full workflow:

1. **Data preparation** — missing values, outlier handling (including age), and IQR-based cleanup  
2. **Encoding** — categorical features encoded for modeling; insurance plan mapped as Bronze → 1, Silver → 2, Gold → 3  
3. **Feature engineering** — includes a normalized medical-history risk score derived from reported conditions  
4. **Scaling** — selected numeric columns scaled with `MinMaxScaler`  
5. **Multicollinearity checks** — VIF used to reduce redundant features  
6. **Model comparison** — Linear Regression, Ridge, and **XGBoost** Regressor  
7. **Tuning** — `RandomizedSearchCV` on XGBoost (estimators, learning rate, max depth) with R² as the scoring metric  
8. **Error analysis** — residual / percentage-error review, with focus on extreme errors  

The final deployed predictors are the tuned XGBoost models, exported with Joblib along with their scalers and column metadata.

---

## Streamlit app inputs

The app UI collects:

- Age, number of dependants, income (lakhs)  
- Genetical risk (0–5)  
- Insurance plan (Bronze / Silver / Gold)  
- Employment status, gender, marital status  
- BMI category, smoking status, region  
- Medical history  

Prediction routing and preprocessing live in `app/Artifacts/prediction_helper.py`.

---

## Project structure

```
ML-Regression-Project/
├── app/Artifacts/
│   ├── main.py                      # Streamlit UI
│   ├── prediction_helper.py         # Preprocessing + inference
│   ├── model_young.joblib           # Model for age ≤ 25
│   ├── model_rest.joblib            # Model for age > 25
│   ├── scaler_young.joblib
│   ├── scaler_rest.joblib
│   ├── model_columns.json           # Expected feature columns
│   ├── insurance_plan_encoding.json
│   └── requirements.txt
├── Artifacts/                       # Training export copies of models/scalers
├── *.ipynb                          # Exploration, training, and evaluation notebooks
├── .gitignore
└── README.md
```

---

## Tech stack

- Python  
- pandas, NumPy, scikit-learn, XGBoost, Joblib  
- matplotlib, seaborn, statsmodels (notebooks)  
- Streamlit (deployment UI)

---

## Run locally

1. Clone the repository:

```bash
git clone https://github.com/ittihadur/ML-Regression-Project.git
cd ML-Regression-Project
```

2. Create a virtual environment and install dependencies:

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r app/Artifacts/requirements.txt
```

3. Launch the app from the project root:

```bash
streamlit run app/Artifacts/main.py
```

---

## Datasets (not in this repository)

Training data lives in local Excel workbooks used by the notebooks. Those files are **sensitive** and are excluded via `.gitignore` (`*.xlsx` / `*.xls`). They are **not** published on GitHub.

To retrain models yourself, place the Excel files in the project root (as referenced by the notebooks), re-run the relevant notebooks, and refresh the Joblib / JSON artifacts under `app/Artifacts/`.

---

## Notebooks (high level)

| Notebook | Purpose |
|----------|---------|
| `New_book.ipynb` | Initial load and age-based dataset split |
| `ML REGRESSION.ipynb` | Baseline full-data regression experiments |
| `ML Regression_young.ipynb` / `ML_Regression_rest.ipynb` | Segment models without genetical risk |
| `ML Regression_young_with_gr.ipynb` / `ML_regression_rest_with_gr.ipynb` | Final segment models with genetical risk → saved artifacts |

---

## Disclaimer

This project is for **educational / portfolio** purposes. Predictions are model estimates only and should not be treated as real insurance quotes or medical advice.

---

## Author

**Ittihadur Rahman**  
[LinkedIn](https://www.linkedin.com/in/ittihadur-rahman/)
