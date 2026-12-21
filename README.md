# Credit Card Fraud Detection

## Project Overview

A machine learning classification project that identifies fraudulent credit card transactions using Logistic Regression.

The project focuses on evaluating a classifier on highly imbalanced data and understanding the limitations of accuracy as an evaluation metric.

## Dataset

- Source: Kaggle Credit Card Fraud Detection Dataset
- Total transactions: 284,807
- Legitimate transactions: 284,315
- Fraudulent transactions: 492
- Features: 30
- Target column: `Class`

Target values:
- 0: Legitimate
- 1: Fraudulent

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Model

Logistic Regression with balanced class weights.

## Evaluation Metrics

- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1-score

## Threshold Selection

Multiple classification thresholds were compared using validation data.

The threshold with the highest validation F1-score was selected for final evaluation on an independent test dataset.

## Why Accuracy Is Misleading

The dataset is highly imbalanced, with fraudulent transactions representing approximately 0.173% of all transactions.

A model that predicts every transaction as legitimate could achieve approximately 99.83% accuracy while failing to detect any fraud.

Therefore, precision, recall, F1-score and the confusion matrix provide more meaningful evaluation.

## Project Structure

```text
credit-card-fraud-detection/
├── credit_card_fraud_detection.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone this repository.
2. Install dependencies using:

```bash
pip install -r requirements.txt
```

3. Download the dataset from Kaggle:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

4. Upload `creditcard.csv` to Google Colab.
5. Open and run `credit_card_fraud_detection.ipynb`.

## Author

Machine Learning Classification Project
