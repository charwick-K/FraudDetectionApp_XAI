# FraudDetectionApp_XAI

An Explainable AI (XAI)-based Fraud Detection Web Application that leverages Machine Learning models to identify potentially fraudulent transactions and generate interpretable predictions for users.

## Features

- Fraud transaction prediction using Machine Learning models
- Random Forest and XGBoost model integration
- Transaction behavior profiling
- Explainable AI insights for prediction transparency
- Interactive web interface
- Real-time fraud risk assessment

---

## Project Structure

```
FraudDetectionApp_XAI/
│
├── assets/                     # Images and static resources
├── scratch/                    # Experimental notebooks/files
├── backend.py                  # Flask backend application
├── train_models.py             # Model training script
├── profile.html                # Frontend webpage
├── script.js                   # Frontend logic
├── style.css                   # Styling
│
├── rf_model.pkl                # Trained Random Forest model
├── xgb_model.pkl               # Trained XGBoost model
├── scaler.pkl                  # Feature scaler
├── behavior_profiler.pkl       # User behavior profiling model
│
├── SDPThesis(Main).pdf         # Project thesis/report
├── LICENSE
└── README.md
```

---

## Prerequisites

Make sure the following are installed:

- Python 3.9 or higher
- pip
- Git

Verify installation:

```bash
python --version
pip --version
git --version
```

---

## Clone the Repository

```bash
git clone https://github.com/charwick-K/FraudDetectionApp_XAI.git

cd FraudDetectionApp_XAI
```

---

## Create Virtual Environment (Recommended)

### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv

source venv/bin/activate
```

---

## Install Required Dependencies

Install the required Python packages:

```bash
pip install flask
pip install numpy
pip install pandas
pip install scikit-learn
pip install xgboost
pip install joblib
```

Or install everything together:

```bash
pip install flask numpy pandas scikit-learn xgboost joblib
```

---

## Running the Application

Start the backend server:

```bash
python backend.py
```

The Flask server should start successfully and display output similar to:

```bash
* Running on http://127.0.0.1:5000/
```

Open your browser and navigate to:

```text
http://127.0.0.1:5000
```

---

## Retraining the Models

If you want to retrain the machine learning models:

```bash
python train_models.py
```

This will regenerate:

- rf_model.pkl
- xgb_model.pkl
- scaler.pkl
- behavior_profiler.pkl

---

## Technology Stack

### Frontend

- HTML5
- CSS3
- JavaScript

### Backend

- Flask (Python)

### Machine Learning

- Scikit-Learn
- XGBoost
- Random Forest
- Explainable AI Techniques

---

## Workflow

```text
Transaction Input
        │
        ▼
Feature Processing
        │
        ▼
Behavior Profiling
        │
        ▼
ML Model Prediction
        │
        ▼
Fraud Probability Score
        │
        ▼
Explainable AI Interpretation
        │
        ▼
Result Display
```

---

## Research Contribution

This project was developed as part of an academic Software Development Project (SDP) focusing on:

- Fraud Detection using Machine Learning
- Explainable Artificial Intelligence (XAI)
- Behavioral Risk Profiling
- Transparent Decision Support Systems

Refer to:

```text
SDPThesis(Main).pdf
```

for detailed methodology, experimentation, and results.

---

## Future Enhancements

- SHAP-based explanation dashboard
- Live transaction monitoring
- Deep Learning fraud detection models
- Cloud deployment (AWS/Azure)
- Real-time streaming analytics

---

## Authors

**Kondru Charwick Hamesh**

B.Tech Computer Science and Engineering (AI & ML)  
VIT-AP University

GitHub:
https://github.com/charwick-K

---

## License

This project is licensed under the terms specified in the LICENSE file.
