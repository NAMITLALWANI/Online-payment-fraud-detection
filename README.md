# Online payment-fraud-detection
# Online Payment Fraud Detection using Machine Learning

An end-to-end machine learning project for detecting fraudulent online payment transactions using the **PaySim** dataset. This project covers the complete machine learning pipeline, including data preprocessing, exploratory data analysis, feature engineering, model training, evaluation, and comparison.



## Project Overview

Online payment fraud has become a significant challenge for financial institutions. The objective of this project is to build a machine learning model capable of accurately identifying fraudulent transactions while minimizing false positives.

The project compares multiple machine learning algorithms and selects the best-performing model based on evaluation metrics.



## Dataset

**Dataset:** PaySim Mobile Money Fraud Detection Dataset

The dataset simulates mobile money transactions and contains millions of transaction records.

### Features

- `step`
- `type`
- `amount`
- `oldbalanceOrg`
- `newbalanceOrig`
- `oldbalanceDest`
- `newbalanceDest`
- `isFraud`
- `isFlaggedFraud`

**Target Variable**

- `isFraud`



# Project Workflow

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Feature Engineering
- Feature Encoding
- Train-Test Split
- Logistic Regression
- Decision Tree
- Random Forest
- Model Evaluation
- Feature Importance Analysis



# Exploratory Data Analysis

The following analyses were performed:

- Missing Value Analysis
- Duplicate Record Detection
- Fraud Distribution
- Transaction Type Distribution
- Transaction Amount Distribution
- Correlation Heatmap
- Log Transformation for Skewed Features



# Feature Engineering

The following custom features were created to improve model performance:

- `balance_error_org`
- `balance_error_dest`
- `balance_change_org`
- `balance_change_dest`

These engineered features helped capture inconsistencies in account balances that are highly indicative of fraudulent activity.



# Machine Learning Models

The following models were trained and evaluated:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier



# Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|--|-|--||--|-|
| Logistic Regression | 96.13% | 2.99% | 92.15% | 5.79% | 98.74% |
| Decision Tree | 99.9984% | 99.09% | 99.70% | 99.39% | 99.85% |
| Random Forest | **99.9997%** | **100.00%** | **99.76%** | **99.88%** | **99.91%** |



# Best Model

The **Random Forest Classifier** achieved the highest overall performance.

### Final Metrics

- Accuracy: **99.9997%**
- Precision: **100.00%**
- Recall: **99.76%**
- F1 Score: **99.88%**
- ROC-AUC Score: **99.91%**



# Visualizations

The project includes visualizations such as:

- Fraud Distribution
- Transaction Type Distribution
- Transaction Amount Distribution
- Confusion Matrix (All Models)
- Feature Importance
- Model Performance Comparison

Example:

```
images/
├── Logistic Regression - Confusion Matrix.png
├── Decision Tree Confusion Matrix.png
├── Random Forest Confusion Matrix.png
├── Model Performance Comparison.png
├── Top 10 Feature Importances (Random Forest).png
```



# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook



# Repository Structure

```
Online-Payment-Fraud-Detection/
│
├── data/
│   ├── dataset.csv
│   └── dataset.zip
│
├── notebooks/
│   └── 01_Data_Understanding.ipynb
│
├── images/
│   ├── Decision Tree Confusion Matrix.png
│   ├── Logistic Regression - Confusion Matrix.png
│   ├── Random Forest Confusion Matrix.png
│   ├── Model Performance Comparison.png
│   ├── Top 10 Feature Importances (Random Forest).png
│   └── ...
│
├── requirements.txt
├── README.md
└── .gitignore
```



# ▶Installation

Clone the repository:

```bash
git clone https://github.com/NAMITLALWANI/fraud-detection-.git
```

Navigate to the project folder:

```bash
cd fraud-detection-
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```



# Future Improvements

- XGBoost
- LightGBM
- Hyperparameter Tuning
- SHAP Explainability
- Model Deployment using Streamlit or Flask
- Real-time Fraud Detection API



# License

This project is intended for educational and portfolio purposes.



#  Author

**Namit Lalwani**

GitHub: https://github.com/NAMITLALWANI



If you found this project useful, consider giving the repository a star.

