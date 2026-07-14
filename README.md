# SentinelAI – Insider Threat Detection & Behavioral Analytics Framework

## Overview

SentinelAI is a machine learning-based insider threat detection system that analyzes Electronic Health Record (EHR) access logs to identify suspicious employee activities. The system combines anomaly detection and classification techniques to calculate employee risk scores, classify threat levels, and present insights through an interactive dashboard.

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming Language |
| Pandas | Data Processing |
| NumPy | Numerical Computing |
| Scikit-learn | Machine Learning |
| Isolation Forest | Anomaly Detection |
| Random Forest | Threat Classification |
| Plotly | Interactive Visualizations |
| Streamlit | Dashboard Development |
| Joblib | Model Saving |

---

## How It Works

The project follows the workflow below:

1. Load employee access log data.
2. Preprocess and clean the dataset.
3. Perform feature engineering.
4. Scale the data using StandardScaler.
5. Detect anomalous behavior using Isolation Forest.
6. Classify threat levels using Random Forest.
7. Generate employee risk scores.
8. Display results through an interactive Streamlit dashboard.

---

## Dataset

The project uses an EHR access log dataset (`ehr_access_log.csv`) containing employee activity records and behavioral risk features such as login details, department, user role, failed login attempts, device risk, location risk, privilege risk, bulk download flag, and session anomaly score.

---

## Project Structure

```
SentinelAI/
│
├── Project_InsiderThreat.ipynb
├── ehr_access_log.csv
└── README.md
```

---

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Open `Project_InsiderThreat.ipynb` in Google Colab or Jupyter Notebook.
4. Run all cells.
5. Launch the Streamlit dashboard.

---

## Author

- Muskan Sachdeva
