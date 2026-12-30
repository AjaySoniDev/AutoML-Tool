<h1 align="center">AutoML-Tool</h1>

<p align="center">
  <strong>Guided Python Shiny prototype for end-to-end tabular machine-learning workflows</strong><br>
  Upload a dataset, handle missing values, cast column types, encode categories, generate degree-2 polynomial features, compare regression or classification baselines, choose a fitted model, and run interactive predictions.
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-prototype-blue">
  <img alt="Python" src="https://img.shields.io/badge/language-Python-3776AB">
  <img alt="Framework" src="https://img.shields.io/badge/framework-Shiny-informational">
  <img alt="ML" src="https://img.shields.io/badge/ML-scikit--learn-orange">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#what-this-repo-contains">Contents</a> ·
  <a href="#implemented-workflow">Workflow</a> ·
  <a href="#models-and-preprocessing">Models</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#trust-boundaries--known-limitations">Limitations</a> ·
  <a href="#local-run">Local Run</a>
</p>

---

## Overview

**AutoML-Tool** is a compact Python Shiny application (`app.py`, 702 lines) that provides a browser-based guided workflow for tabular machine learning.

```text
Upload dataset
  ↓
Impute or drop missing values
  ↓
Optional type casting (int / float)
  ↓
Categorical encoding (OneHotEncoder / LabelEncoder)
  ↓
Optional degree-2 PolynomialFeatures
  ↓
Select features & target → 80/20 train_test_split (random_state=42)
  ↓
Compare baseline models (Regression or Classification)
  ↓
Choose a fitted model → enter values & predict
```

It is an **educational AutoML-style prototype**, not a production AutoML platform or multi-user model-training service.

---

## What This Repo Contains

| File | Purpose |
|---|---|
| `app.py` | Complete Shiny UI/server, preprocessing helpers, model comparison/selection, and prediction workflow (702 lines). |
| `how-to-run.txt` | Quick Windows PowerShell setup and launch guide. |
| `LICENSE` | MIT License. |
| `README.md` | Project documentation. |

---

## Implemented Workflow

| Stage | Helper / Implementation | Notes |
|---|---|---|
| Missing values | `missing_val_impute(value)` | `1`: drop rows (`dropna`), `2`: fill numeric columns with mean, `3`: fill numeric columns with median. |
| Type casting | `data_type_change(column_name, choice)` | Casts selected column to `int` (`1`) or `float` (`2`). |
| Categorical encoding | `encoding_fn(column_name, method)` | `OneHotEncoder(sparse_output=False, drop='first')` for `<= 10` unique values (`En_<col>_<i>`), or `LabelEncoder` for `<= 20` unique values (`En_<col>`). |
| Feature expansion | `polynomial_features(selected)` | Degree-2 `PolynomialFeatures(include_bias=False)` appended as `Poly_<i>` columns. |
| Split | `feature_selections(feature, target)` | `train_test_split(X, y, test_size=0.2, random_state=42)`. |
| Regression comparison | `model_compare_R()` | `LinearRegression` vs. `RandomForestRegressor(random_state=42)`. |
| Classification comparison | `model_compare_C()` | `LogisticRegression(random_state=42)` vs. `SVC(kernel='linear', C=1)` vs. `RandomForestClassifier(random_state=42)`. |
| Model selection | `model_choose(selection)` | Instantiates and fits the selected algorithm for interactive predictions. |

---

## Models and Preprocessing

| Category | `scikit-learn` Classes |
|---|---|
| Preprocessing | `OneHotEncoder`, `LabelEncoder`, `PolynomialFeatures` |
| Split | `train_test_split` |
| Regression | `LinearRegression`, `RandomForestRegressor` |
| Classification | `LogisticRegression`, `SVC(kernel='linear', C=1)`, `RandomForestClassifier` |

---

## Architecture

```mermaid
flowchart TD
  UI["Python Shiny Browser UI"] --> UP["Dataset Upload"]
  UP --> PREP["missing_val_impute() / data_type_change() / encoding_fn()"]
  PREP --> POLY["polynomial_features() (degree=2)"]
  POLY --> SPLIT["feature_selections() (80/20 split, seed=42)"]
  SPLIT --> CMP_R["model_compare_R()"]
  SPLIT --> CMP_C["model_compare_C()"]
  CMP_R --> CHOOSE["model_choose() & Interactive Predict"]
  CMP_C --> CHOOSE
```

---

## Trust Boundaries & Known Limitations

1. **Module-level global state** — `data`, `X`, `y`, `X_train`, `X_test`, `y_train`, `y_test`, and `model` are stored as module globals (`global ...`), which is fine for a single local user but **unsafe for concurrent multi-user hosting**.
2. **No hyperparameter tuning** — baseline models use fixed defaults (no GridSearch/Optuna/cross-validation).
3. **Encoding cardinality limits** — one-hot encoding is skipped when `nunique() > 10`; label encoding is skipped when `nunique() > 20`.
4. **No leakage isolation** — missing-value imputation, encoding, and polynomial fitting operate on the full `data` table before `train_test_split`.
5. **No persistence or tests** — no saved model export, experiment registry, pinned lockfile, or automated test suite.
6. **Note on `numpy`** — listed in `how-to-run.txt` as a dependency alongside `shiny`, `pandas`, and `scikit-learn`.

---

## Structure

```text
AutoML-Tool/
├── app.py           # Shiny UI, server & ML helpers (702 lines)
├── how-to-run.txt   # Quick setup & launch notes
├── LICENSE          # MIT License
└── README.md        # Project documentation
```

---

## Local Run

```bash
pip install shiny pandas scikit-learn numpy
shiny run --reload app.py
```

---

## Validation & Maturity

AutoML-Tool is a **functional educational prototype** with no automated tests, CI pipeline, or production deployment configuration. Always verify class balance, data leakage, and evaluation methodology before drawing conclusions from baseline scores.

---

## License

Released under the [MIT License](LICENSE).
