# Bank Customer Churn Classification

## a. Problem Statement

Customer retention is an important challenge for banking organizations. Predicting customers who are likely to leave the bank helps organizations take preventive actions such as targeted offers, improved customer service, and personalized engagement strategies.

The objective of this project is to build and compare multiple machine learning classification models to predict whether a bank customer will exit the bank or continue as an active customer.

---

## b. Dataset Description

The dataset used for this project is a Bank Customer Churn dataset containing customer demographic, financial, and behavioral attributes.

The target variable is:

- `exit` - Indicates whether the customer has left the bank.

The dataset contains features related to:

- Credit score
- Gender
- Age
- Occupation
- Account balance
- Interest rate
- Address information
- Tenure
- Marriage status
- Number of cards
- Number of services
- Activity status
- Customer segment
- Digital behavior

The dataset was used to train and evaluate multiple classification models.

---

## c. GitHub Repository Link

GitHub Repository:

https://github.com/Avish-Khan-Works/bank-churn-streamlit

The repository contains:

- Streamlit application (`app.py`)
- Required dependencies (`requirements.txt`)
- Trained machine learning models
- Test dataset required for application testing

---

## d. Models Used and Performance Comparison

The following classification models were implemented:

1. Logistic Regression
2. Decision Tree
3. k-Nearest Neighbors (kNN)
4. Naive Bayes
5. Random Forest (Ensemble)

| ML Model Name | Accuracy | AUC | Precision | Recall | F1 Score | MCC |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.8427 | 0.8553 | 0.6175 | 0.3312 | 0.4312 | 0.3723 |
| Decision Tree | 0.8350 | 0.8417 | 0.5816 | 0.2969 | 0.3931 | 0.3325 |
| kNN | 0.8206 | 0.7855 | 0.5027 | 0.3181 | 0.3896 | 0.3011 |
| Naive Bayes | 0.5969 | 0.8300 | 0.3017 | 0.9431 | 0.4572 | 0.3594 |
| Random Forest (Ensemble) | 0.8374 | 0.8521 | 0.5979 | 0.2958 | 0.3958 | 0.3401 |

---

## Model Performance Observations

| ML Model Name | Observation |
|---|---|
| Logistic Regression | Achieved the best overall performance with the highest Accuracy, AUC, and MCC. It provided a good balance between prediction capability and generalization. |
| Decision Tree | Produced competitive results but showed slightly lower performance compared to Logistic Regression across most evaluation metrics. |
| kNN | Achieved moderate performance but had the lowest AUC and MCC among the evaluated models, indicating weaker separation capability. |
| Naive Bayes | Achieved the highest Recall, successfully identifying most churn customers. However, low Precision and Accuracy indicate a high number of false positive predictions. |
| Random Forest (Ensemble) | Provided strong performance with a high AUC value but had lower Recall compared to Logistic Regression and Naive Bayes. |

---

## Overall Winner

### Logistic Regression

Logistic Regression was selected as the overall winner because it achieved:

- Highest Accuracy: 84.27%
- Highest AUC: 85.53%
- Highest MCC: 0.3723

It provided the best overall balance among all evaluation metrics and demonstrated reliable performance for customer churn prediction.

---

## Streamlit Application

The trained models are deployed through an interactive Streamlit application where users can upload test data, select a machine learning model, and view prediction results.

Live Application:

https://bank-churn-app-bw4aygpdpqcnut3uxthllx.streamlit.app/
