# Credit Card Fraud Detection using Unsupervised Anomaly Detection

## 📌 Project Overview

This project focuses on detecting fraudulent credit card transactions
using unsupervised anomaly detection techniques. Since fraudulent
transactions are extremely rare, the models are trained only on
legitimate transactions to learn normal transaction behavior and
identify suspicious transactions.

------------------------------------------------------------------------

## 🎯 Objectives

-   Detect fraudulent credit card transactions using anomaly detection.
-   Compare multiple unsupervised machine learning models.
-   Evaluate model performance using standard evaluation metrics.
-   Recommend the best model for production deployment.
-   Design a simple production-ready fraud detection system.

------------------------------------------------------------------------

## 📊 Dataset

-   **Dataset:** Credit Card Fraud Detection Dataset
-   **Total Transactions:** 284,807
-   **Fraud Transactions:** 492 (0.17%)
-   **Features:** Time, Amount, and PCA-transformed features (V1--V28)

------------------------------------------------------------------------

## 🤖 Models Implemented

-   Isolation Forest
-   Autoencoder
-   Local Outlier Factor (LOF)

------------------------------------------------------------------------

## 📈 Evaluation Metrics

-   Precision
-   Recall
-   F1-Score
-   PR-AUC
-   ROC-AUC
-   Confusion Matrix

------------------------------------------------------------------------

## 🔄 Project Workflow

1.  Data Loading
2.  Exploratory Data Analysis (EDA)
3.  Data Preparation
4.  Model Training
5.  Model Evaluation
6.  Model Comparison
7.  Model Recommendation
8.  Feature Importance Analysis
9.  Model Persistence
10. Production Service Architecture
11. REST API Design

------------------------------------------------------------------------

## 🛠️ Technologies Used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Scikit-learn
-   Joblib
-   FastAPI

------------------------------------------------------------------------

## 🚀 Key Features

-   Unsupervised fraud detection
-   Isolation Forest, Autoencoder, and LOF implementation
-   Model comparison and evaluation
-   Feature importance analysis
-   Model persistence
-   Production architecture design
-   REST API design for real-time scoring

------------------------------------------------------------------------

## 📂 Project Structure

``` text
fraud-detection-anomaly-detection/
│
├── fraud_detection_assessment.ipynb
└── README.md
```

------------------------------------------------------------------------

## ✅ Results

-   Performed exploratory data analysis on an imbalanced fraud dataset.
-   Trained and evaluated three anomaly detection models.
-   Compared model performance using Precision, Recall, F1-Score,
    PR-AUC, and ROC-AUC.
-   Analyzed feature importance for model interpretability.
-   Designed a production-ready deployment architecture and REST API.
-   Demonstrated model persistence for reuse without retraining.

------------------------------------------------------------------------

## 🎯 Conclusion

This project demonstrates how unsupervised anomaly detection techniques
can identify fraudulent credit card transactions without requiring fraud
labels during training. By comparing Isolation Forest, Autoencoder, and
Local Outlier Factor (LOF), the project highlights the strengths and
trade-offs of each model and demonstrates how a fraud detection model
can be prepared for deployment in a production environment.
