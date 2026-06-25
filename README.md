# financial-crisis-prediction

> **⚠️ В архиве — песочница на синтетических данных.** Репозиторий работает на *синтетических*
> данных, которые лишь имитируют распределение реальных отчётов Росстата/ФНС; метрики
> иллюстративные, а не эмпирические. Та же задача на **реальных** данных по компаниям
> (открытая база RFSD, с тестами на структурные сломы и бэктестом прогноза) — в актуальном
> флагмане: **[rfsd-construction-distress](https://github.com/arkaniton/rfsd-construction-distress)**.
>
> *(README ниже оставлен на английском как есть — проект архивный.)*

![Python](https://img.shields.io/badge/python-3.11+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.4+-orange.svg)
![Jupyter](https://img.shields.io/badge/jupyter-notebook-orange.svg)

ML models for predicting financial distress at municipal, regional, and federal levels using Russian government statistics. Covers 200 municipalities over a 5-year period with interpretable classifiers and time-series decomposition.

---

## Problem Statement

Municipal and regional governments in Russia face recurring budget shortfalls driven by structural revenue dependency, high debt service obligations, and macroeconomic volatility. Early identification of financial distress — before it escalates into default or federal bailout — enables policymakers and auditors to intervene proactively.

This project applies supervised machine learning to publicly available fiscal and macroeconomic indicators to classify municipalities into **distressed** vs **stable** categories one budget period ahead.

---

## Approach

1. **Data collection** — Rosstat (Federal State Statistics Service) and FNS (Federal Tax Service) open data portals provide annual fiscal reports, budget execution data, and socioeconomic indicators per municipality.
2. **Feature engineering** — ratio-based and trend-based features computed from raw budget line items.
3. **Modelling** — three classifiers compared: Logistic Regression (baseline), Random Forest, Gradient Boosting.
4. **Evaluation** — classification report, ROC-AUC, and SHAP-style feature importance.
5. **Time-series analysis** — seasonal decomposition of aggregate deficit trends to identify cyclical patterns.

---

## Models Used

| Model | Description |
|-------|-------------|
| Logistic Regression | Linear baseline with L2 regularisation |
| Random Forest | Ensemble of 200 decision trees; robust to outliers |
| Gradient Boosting | Sequential boosting (sklearn GBM); best overall AUC |

---

## Results

| Model | Accuracy | ROC-AUC | F1 (distressed) |
|-------|----------|---------|-----------------|
| Logistic Regression | ~0.74 | ~0.79 | ~0.61 |
| Random Forest | ~0.82 | ~0.88 | ~0.74 |
| Gradient Boosting | ~0.84 | ~0.91 | ~0.77 |

*Results are based on synthetic data that mimics the statistical distribution of real Rosstat/FNS reports.*

---

## Key Features

| Feature | Description |
|---------|-------------|
| `debt_ratio` | Total municipal debt / total revenue |
| `budget_deficit` | Expenditure – revenue (normalised by GDP) |
| `own_revenue_share` | Own-source revenue / total revenue (transfer dependency) |
| `gdp_growth` | Regional GDP year-on-year growth rate |
| `unemployment_rate` | ILO-methodology unemployment (%) |
| `capex_share` | Capital expenditure / total expenditure |
| `debt_service_ratio` | Debt service payments / own revenue |
| `population_trend` | Year-on-year population change (%) |

---

## Data Sources

- **Rosstat** — Federal State Statistics Service: [rosstat.gov.ru](https://rosstat.gov.ru)
  - Municipal finance statistics (Form 4-Finance)
  - Regional socioeconomic indicators
- **FNS (Federal Tax Service)** — open budget execution data per municipality
- **MinFin RF** — consolidated regional budget reports

> The notebook uses **synthetic data** that replicates the statistical properties of these real datasets. No proprietary or restricted data is included.

---

## Setup

```bash
git clone https://github.com/arkaniton/financial-crisis-prediction.git
cd financial-crisis-prediction

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt

jupyter notebook financial_crisis_prediction.ipynb
```

---

## License

MIT — see [LICENSE](LICENSE)
