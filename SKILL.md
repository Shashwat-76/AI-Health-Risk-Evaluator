---
name: ai-health-risk-evaluator
description: Use when running, debugging or extending the AI Health Risk Evaluator, a Streamlit app that estimates a synthetic 0-100 health risk score with a Random Forest model, labels it Low, Moderate or High, and shows patient trends.
---

# AI Health Risk Evaluator

An educational prototype. The data and target are synthetic, the thresholds are not clinical guidelines, and nothing here is medical advice.

## Setup and run

All code lives in `AI-Health-Risk-Evaluator/`. Run every command from that folder.

```bash
cd AI-Health-Risk-Evaluator
pip install -r requirements.txt
python src/train_model.py     # creates or overwrites models/risk_model.pkl
python -m streamlit run app.py
```

## Code map

| File | Role |
|---|---|
| `app.py` | Streamlit UI: patient selector, inputs, trend chart, result |
| `src/preprocessing.py` | `FEATURES`, CSV loading and `validate_data()` |
| `src/train_model.py` | Validates data, trains the model, prints MAE and R² |
| `src/health_agent.py` | `HealthEvaluationAgent`: prediction, risk level, rule-based factors |
| `data/health_data.csv` | 60 synthetic rows for 6 patients |

## Behaviour

- Inputs: `age`, `glucose` (mg/dL), `cholesterol` (mg/dL), `systolic_bp` (mmHg), `bmi`
- Score is limited to 0-100. Low is 30 or below, Moderate is above 30 up to 60, High is above 60.
- Factor flags: glucose 126+, cholesterol 200+, systolic BP 140+, BMI 25+, age 60+. These are fixed rules and do not explain what the model computed.

## When changing things

- **New feature:** add it to the CSV and to `FEATURES`, add a sidebar input and a `patient` dict entry in `app.py`, then retrain.
- **New factor or threshold:** edit `health_agent.py`. Keep wording general, with no diagnosis or treatment advice.

## Gotchas

- `train_model.py` imports `preprocessing` directly, so run it as `python src/train_model.py`, not with `python -m`.
- `scikit-learn` is not pinned. Retrain after installing to avoid `InconsistentVersionWarning`.
- Evaluation splits rows randomly, so the same patient appears in both training and test data. Do not treat R² as evidence of accuracy on new patients.
- There are no automated tests.
