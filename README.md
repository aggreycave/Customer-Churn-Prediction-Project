# Customer Churn Prediction & Explainable AI System

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/ML-Scikit--Learn-orange)
![Explainable AI](https://img.shields.io/badge/XAI-SHAP-green)
![Status](https://img.shields.io/badge/Status-Portfolio%20Ready-brightgreen)

## Project Overview

This project predicts customer churn using an end-to-end machine learning pipeline. It is designed as a professional AI Engineering portfolio project, showing practical skills in data preprocessing, model training, evaluation, explainability, and deployment readiness.

The project starts from a Telco Customer Churn-style dataset and builds a reusable pipeline that can be trained, evaluated, saved, and explained.

## Business Problem

Customer churn is expensive for subscription-based businesses. The goal of this project is to identify customers who are likely to leave so that retention teams can take action earlier.

## Objectives

- Build a clean machine learning pipeline for churn prediction.
- Compare baseline and tuned models.
- Evaluate the model using business-relevant metrics.
- Explain predictions using feature importance and SHAP.
- Save the trained model for future deployment.
- Prepare the project for GitHub and AI Engineer job applications.

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- SHAP
- MLflow
- Joblib
- Streamlit

## Repository Structure

```text
customer-churn-ai-v2/
├── data/
│   └── README.md
├── notebooks/
│   └── churn_prediction_original.ipynb
├── src/
│   ├── __init__.py
│   ├── config.py
│   ├── preprocessing.py
│   ├── training.py
│   ├── evaluation.py
│   ├── explainability.py
│   ├── predict.py
│   └── app.py
├── models/
│   └── .gitkeep
├── reports/
│   └── .gitkeep
├── tests/
│   └── test_preprocessing.py
├── .github/workflows/python-ci.yml
├── .gitignore
├── LICENSE
├── requirements.txt
└── README.md
```

## Dataset

Place the dataset in the `data/` folder as:

```text
data/telco_customer_churn.csv
```

Expected target column:

```text
Churn
```

The code is written to support common Telco Customer Churn formats, including columns such as `TotalCharges`, `MonthlyCharges`, `tenure`, `Contract`, `InternetService`, and `PaymentMethod`.

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/customer-churn-ai-v2.git
cd customer-churn-ai-v2
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate  # macOS/Linux
# .venv\Scripts\activate   # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Save your CSV file as:

```text
data/telco_customer_churn.csv
```

### 5. Train the model

```bash
python -m src.training
```

### 6. Evaluate the model

```bash
python -m src.evaluation
```

### 7. Generate explainability report

```bash
python -m src.explainability
```

### 8. Run Streamlit app

```bash
streamlit run src/app.py
```

## Model Evaluation

The evaluation module reports:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Classification report
- Confusion matrix
- ROC curve

## Explainable AI

The explainability module includes:

- Feature importance plot
- SHAP summary plot where SHAP is available
- Key model drivers for churn prediction

This helps answer questions such as:

- Which customer attributes increase churn risk?
- Which features reduce churn risk?
- Can the model's decisions be explained to non-technical stakeholders?

## Example Resume Bullet Points

**Customer Churn Prediction & Explainable AI System**

- Built an end-to-end machine learning pipeline using Python and Scikit-Learn to predict customer churn.
- Applied preprocessing, feature engineering, hyperparameter optimization, and cross-validation.
- Evaluated model performance using accuracy, precision, recall, F1 score, and ROC-AUC.
- Implemented Explainable AI using feature importance and SHAP to interpret model predictions.
- Saved trained models using Joblib and prepared the project for deployment through Streamlit.
- Structured the repository using production-style modules for preprocessing, training, evaluation, and prediction.

## Future Improvements

- Add XGBoost and LightGBM model comparisons.
- Deploy the app on Streamlit Community Cloud.
- Add FastAPI inference endpoint.
- Add Docker support.
- Integrate automated MLflow experiment tracking dashboard.

## Author

Aggrey Cave  
Aspiring AI Engineer | Computer Science and Applied Mathematics Student
