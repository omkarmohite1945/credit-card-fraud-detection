# Credit Card Fraud Detection & Risk Analysis

## Project Overview

This project focuses on detecting fraudulent credit card transactions using Machine Learning techniques.

The dataset contains highly imbalanced transaction records, where fraudulent transactions represent a very small percentage of the total transactions.

The main objective is to analyse transaction patterns, build classification models, evaluate their performance, and identify potential fraud-related insights.

## Objectives

- Analyse genuine and fraudulent transaction patterns.
- Perform Exploratory Data Analysis (EDA).
- Handle the highly imbalanced dataset.
- Train and compare multiple Machine Learning models.
- Optimize the classification threshold.
- Identify important features associated with fraud predictions.
- Perform time-based fraud analysis.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Dataset

Dataset: Credit Card Fraud Detection

Source: Kaggle  
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

The dataset contains 284,807 transactions and 31 columns, including:

- Time
- V1 to V28
- Amount
- Class (Target Variable)

Target variable:
- 0 – Genuine transaction
- 1 – Fraudulent transaction

After removing duplicate records, the dataset contains 283,726 transactions.

## Project Workflow

1. Dataset Collection and Understanding
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Scaling
5. Handling Class Imbalance
6. Model Training
7. Model Evaluation and Comparison
8. Classification Threshold Optimization
9. Time-Based Fraud Analysis
10. Feature Importance Analysis
11. Model Saving and Verification

## Machine Learning Models

The following models were trained and evaluated:

- Logistic Regression
- Balanced Logistic Regression
- Random Forest Classifier
- Optimized Random Forest Classifier

## Model Performance

The optimized Random Forest model achieved the following results on the test dataset:

| Metric | Score |
|---|---:|
| Precision | 95.77% |
| Recall | 71.58% |
| F1 Score | 81.93% |

The classification threshold was optimized to 0.4 using validation data.

## Key Business Insights

- The dataset is highly imbalanced, with fraudulent transactions representing approximately 0.17% of the cleaned dataset.
- Fraudulent transactions have a higher average transaction amount but a lower median amount than genuine transactions.
- Fraud percentages vary across different time intervals.
- V14, V10, V12, V17, and V4 were among the most important features in the Random Forest model.
- Threshold optimization improved the F1 score compared with the default Random Forest threshold.

## Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── models/
│   └── fraud_detection_model.pkl
│
├── Credit_card_fraud_detection.ipynb
├── README.md
└── .gitignore
```
## How to Run the Project

1. Download the dataset from Kaggle.
2. Place the CSV file in the project folder.
3. Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn joblib jupyter
```

4. Open the Jupyter Notebook.
5. Run the notebook cells sequentially to perform data analysis, model training, and evaluation.

## Conclusion

This project demonstrates how Machine Learning can be applied to credit card fraud detection.

By analysing transaction patterns and comparing different classification models, the project highlights the importance of precision, recall, F1 score, and threshold optimization when working with highly imbalanced datasets.

