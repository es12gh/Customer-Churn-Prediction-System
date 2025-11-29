# Customer-Churn-Prediction-System

End-to-end **Customer Churn Prediction** project with:

- **Python, Pandas, Scikit-learn**
- **FastAPI** for deployment as a REST API
- **MLflow** for experiment tracking
- **Docker** for containerizing the ML service
- Training done in **Google Colab**

---

## 1. Project Overview

This project predicts whether a telecom customer will **churn (leave)** based on their account and service details.

Main components:

1. **Data & Modeling (Colab notebook)**
   - Data cleaning & feature engineering
   - Model training with cross-validation
   - MLflow experiment tracking
   - Saving the final model as `churn_model.pkl`

2. **Serving**
   - FastAPI app exposing `/predict` endpoint
   - Dockerized service for easy deployment

---

## 2. Dataset

We use the **Telco Customer Churn** dataset from Kaggle:

- Dataset name: **Telco Customer Churn** (by `blastchar`)
- File: `WA_Fn-UseC_-Telco-Customer-Churn.csv`
- Target column: `Churn` (`Yes` / `No`)

Download from Kaggle, then:

- For Colab: upload the CSV to the Colab environment or mount Google Drive.

---

## 3. Project Structure

Suggested structure:

```text
customer-churn-prediction/
├─ notebooks/
│  └─ churn_training_colab.ipynb      # Colab notebook (you'll create and run this)
├─ api/
│  ├─ main.py                         # FastAPI app
│  └─ churn_model.pkl                 # Trained model (downloaded from Colab)
├─ Dockerfile
├─ requirements.txt
└─ README.md
