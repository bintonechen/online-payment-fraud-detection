# Fraud Detection in Online Payments Using Machine Learning

## Overview
This project focuses on fraud detection in online payment systems using machine learning techniques. 
The dataset includes transaction-related attributes and an isFraud label to classify transactions as fraud or non-fraud. 
Key sections include exploratory data analysis, data preprocessing, data analytics, and model development and evaluation. 
Machine learning models like Random Forest, Logistic Regression, and K-Nearest Neighbors are implemented. 
To address class imbalance, techniques such as SMOTE and undersampling are applied. 
Model performance is evaluated using accuracy, confusion matrix, precision, recall, and F1 score under different data settings.

## Files
- **`online_payment_fraud_detection.ipynb`**: The Jupyter Notebook containing all code. 
- **`OnlinePaymentFraud.csv`**: The dataset used in the project. If missing, please download the dataset from the source provided.
- **`README.md`**: The scripts and manual detailing how to replicate the experiments.
- **`requirements.txt`**: The file listing the required Python libraries and dependencies needed to run the project.

## Requirements
This project requires the following Python libraries:

- **pandas**: For data manipulation and analysis.
- **numpy**: For numerical computations.
- **matplotlib**: For data visualization.
- **seaborn**: For data visualization.
- **scikit-learn**: For machine learning models and metrics.
- **imbalanced-learn**: For handling class imbalance (SMOTE, undersampling).
- **Jupyter**: For running the Jupyter Notebook.

To install these dependencies using the following command:
```
pip install -r requirements.txt
```

## Dataset
- **Source**: [Kaggle - Online Payment Fraud Detection Dataset](https://www.kaggle.com/datasets/rupakroy/online-payments-fraud-detection-dataset/data)
- **Description**: 
The Online Payments Fraud Detection Dataset contains 6,362,620 rows and 11 attributes. 
It includes detailed transaction information such as amounts, balances, and transaction types, 
as well as a target variable 'isFraud' indicating whether the transaction is fraudulent. 
A column 'isFlaggedFraud' is also present, though it is dropped as it might represent an artifact from prior model experimentation.
This dataset is a great option for building and evaluating machine learning models to detect fraudulent transactions 
because it provides a substantial amount of data with features that represent real-world transaction scenarios.

## How to Replicate the Experiments
1. Ensure you have the dataset (`OnlinePaymentFraud.csv`) included in the project directory.
2. Install the required dependencies by running:
```
pip install -r requirements.txt
```
3. Open the Jupyter Notebook `online_payment_fraud_detection.ipynb`.
4. Execute the cells in sequence to replicate the analysis and model evaluations.

## Project Workflow
1. **Data Loading**: 
   - The dataset used is included in the project file. 
   - It is originally sourced from Kaggle's Online Payments Fraud Detection Dataset.

2. **Exploratory Data Analysis (EDA)**:
   - Perform an initial analysis to understand data characteristics and the class distribution.
   - Visualize class imbalances and identify potential data issues.

3. **Data Preprocessing**:
   - Handle missing values, outliers, categorical features, and adjust features.
   - Provide a clean dataset for later data analytics model development.

4. **Data Analytics**:
   - Provide data visualizations to uncover patterns and trends in fraud transactions.
   - Feature importance from the Random Forest model is analyzed to discover which factors contribute most to identifying fraudulent transactions.

5. **Model Development & Evaluation**: 
   - Implement machine learning models such as Random Forest, Logistic Regression, and K-Nearest Neighbors for fraud detection.
   - Handle class imbalance and apply standardization to numerical features.
   - Evaluate model performance under different data settings: the initial dataset, dataset after oversampling (SMOTE), and dataset after undersampling.
   - Evaluate model performance using accuracy, precision, recall, F1-score, and confusion matrix metrics.

