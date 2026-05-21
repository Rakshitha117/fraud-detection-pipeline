# Fraud Detection Pipeline

A production-grade fraud detection system built on the Kaggle Credit Card Fraud dataset.

## Results
- AUC Score: 0.98
- Fraud Recall: 94%
- API Response Time: <150ms

## Tech Stack
Python · XGBoost · FastAPI · Docker · SHAP

## Project Structure
fraud-detection/
├── data/               # Dataset (not tracked)
├── notebooks/
│   ├── 01_eda.ipynb    # Exploratory Data Analysis
│   └── 02_model.ipynb  # Model Training + SHAP
├── src/
│   └── main.py         # FastAPI application
├── models/             # Saved model (not tracked)
├── Dockerfile
├── requirements.txt
└── README.md

## How It Works
1. EDA revealed 99.83% class imbalance
2. SMOTE balanced training data
3. XGBoost trained with cost-sensitive learning
4. SHAP explains every prediction
5. FastAPI serves predictions in real time
6. Docker containerizes the entire system

## Run Locally
### Without Docker
pip install -r requirements.txt
uvicorn src.main:app --reload

### With Docker
docker build -t fraud-detection-api .
docker run -p 8000:8000 fraud-detection-api

## API Usage
POST /predict
{
  "Time": 0,
  "V1": -1.36,
  ...
  "Amount": 149.62
}

Response:
{
  "prediction": "LEGIT",
  "fraud_probability": 0.0126,
  "alert": false
}

## Dataset
Kaggle Credit Card Fraud Detection
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

## Key Findings from EDA
- V14 and V4 are strongest fraud indicators
- Fraud transactions cluster at small amounts
- Fraud activity consistent at night unlike legit transactions