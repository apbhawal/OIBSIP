# Credit Card Fraud Detection Using Machine Learning

## Project Overview

This project focuses on detecting fraudulent financial transactions using Machine Learning techniques. The primary challenge is class imbalance, where fraudulent transactions represent a very small proportion of the overall dataset.

The objective is to develop and evaluate machine learning models that can identify fraudulent transactions while balancing Precision and Recall.

## Objectives

- Analyze transaction data and identify class imbalance.
- Perform Exploratory Data Analysis (EDA) to discover fraud patterns.
- Understand why accuracy is misleading for imbalanced datasets.
- Apply different class imbalance handling techniques.
- Train and compare multiple classification models.
- Evaluate model performance using appropriate metrics.
- Identify important features associated with fraudulent transactions.
- Discuss model scalability for high-volume transaction processing.

## Dataset Information

**Dataset:** `credit_card_fraud_detection_10k.xlsx`

The dataset contains transaction-related information, including:

| Column | Description |
|---|---|
| transaction_id | Unique transaction identifier |
| amount | Transaction amount |
| transaction_hour | Hour of transaction |
| merchant_category | Merchant category |
| foreign_transaction | Foreign transaction indicator |
| location_mismatch | Location mismatch indicator |
| device_trust_score | Device trust score |
| velocity_last_24h | Transaction frequency in the last 24 hours |
| cardholder_age | Age of the cardholder |
| is_fraud | Target variable (0 = Non-Fraud, 1 = Fraud) |

## Technologies & Libraries

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Imbalanced-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading & Inspection
- Importing the dataset.
- Understanding data structure and data types.
- Checking missing values and duplicate records.
- Validating target variable values.

### 2. Exploratory Data Analysis (EDA)
- Fraud vs. non-fraud transaction distribution.
- Transaction amount analysis.
- Time-of-day transaction analysis.
- Fraud rate by merchant category.
- Foreign transaction and location mismatch analysis.

### 3. Class Imbalance Analysis

Analyzed the distribution of fraudulent and legitimate transactions and explored why standard accuracy can be misleading when dealing with highly imbalanced datasets.

### 4. Handling Class Imbalance

Implemented three approaches:

- **SMOTE Oversampling:** Generates synthetic minority-class samples.
- **Random Undersampling:** Reduces majority-class samples.
- **Class Weight Balancing:** Assigns higher importance to minority-class errors.

### 5. Machine Learning Models

Developed and compared the following classification models:

- Logistic Regression with SMOTE.
- Random Forest with Balanced Class Weights.
- Logistic Regression with Random Undersampling.

### 6. Model Evaluation

Evaluated model performance using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC (Average Precision)
- Confusion Matrix
- ROC Curve

Also explored different classification thresholds to understand the Precision-Recall trade-off.

### 7. Feature Importance

Used Permutation Importance to identify which transaction features contribute most to model predictive performance.

### 8. Scalability Analysis

Discussed the potential architecture and technical considerations for processing approximately 1 million transactions per hour, including:

- Streaming data ingestion.
- Scalable model inference.
- Real-time fraud monitoring.
- Model performance monitoring.
- Data and model drift detection.

## Key Learning Outcomes

- Understanding imbalanced classification problems.
- Applying SMOTE and undersampling techniques.
- Building Scikit-learn and Imbalanced-learn pipelines.
- Preventing data leakage during preprocessing and resampling.
- Understanding Stratified Train-Test Split.
- Comparing classification models using appropriate evaluation metrics.
- Understanding the Precision-Recall trade-off.
- Performing feature importance analysis.
- Exploring machine learning scalability considerations.

## Repository Structure

```text
Credit-Card-Fraud-Detection/
│
├── Fraud_Detection.ipynb
├── credit_card_fraud_detection_10k.xlsx
├── fraud_detection_model_results.xlsx
└── README.md
```

*Note: The model results Excel file is generated after successfully running the notebook.*

## Conclusion

This project demonstrates an end-to-end machine learning workflow for financial fraud detection, with particular emphasis on handling imbalanced datasets and selecting appropriate evaluation metrics.

It provides practical experience in data preprocessing, exploratory analysis, model development, performance evaluation, and feature importance analysis.

---

**Project Category:** Machine Learning | Classification | Fraud Detection

**Developed as a Data Analytics & Machine Learning Portfolio Project.**
