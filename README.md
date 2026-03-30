# customer_churn_project.ipynb
Developed a machine learning model using Logistic Regression to predict customer churn in a telecom dataset. Conducted data cleaning, exploratory data analysis, and feature encoding, followed by model training and evaluation using metrics such as accuracy and ROC-AUC. Identified key factors contributing to customer churn, enabling data-driven bus

# 📊 Customer Churn Prediction using Logistic Regression

## 🔹 Problem Statement

Customer churn is a major challenge for telecom companies. Retaining existing customers is more cost-effective than acquiring new ones.

This project aims to build a machine learning model to **predict whether a customer will churn (leave the company) or not**, enabling businesses to take proactive retention measures.

---

## 🔹 Dataset Information

* **Dataset Name:** Telco Customer Churn Dataset

* **Source:** Kaggle

* **Total Records:** ~7,000 customers

* **Features:**

  * Customer demographics (gender, senior citizen, etc.)
  * Account information (tenure, contract type, payment method)
  * Services used (internet, phone, streaming, etc.)

* **Target Variable:**

  * `Churn`

    * 1 → Customer leaves
    * 0 → Customer stays

---

## 🔹 Steps Performed

### 1. Data Cleaning

* Removed unnecessary columns (`customerID`)
* Converted `TotalCharges` to numeric
* Handled missing values

### 2. Exploratory Data Analysis (EDA)

* Checked class distribution (churn vs non-churn)
* Identified imbalance in dataset

### 3. Data Preprocessing

* Encoded categorical variables using one-hot encoding
* Split dataset into training and testing sets
* Applied feature scaling using StandardScaler

### 4. Model Building

* Used **Logistic Regression**
* Trained model on training dataset

### 5. Model Evaluation

* Evaluated using:

  * Confusion Matrix
  * Precision, Recall, F1-score
  * ROC-AUC Score

---

## 🔹 Results

* **Accuracy:** XX%
* **ROC-AUC Score:** XX

### Confusion Matrix Insights:

* True Positives: Correctly predicted churn customers
* True Negatives: Correctly predicted non-churn customers
* Some false positives/negatives observed due to class imbalance

---

## 🔹 Key Insights

* Customers with **month-to-month contracts** are more likely to churn
* Higher **monthly charges** increase churn probability
* Customers with **longer tenure** are less likely to churn
* Certain services (like fiber internet) show higher churn trends

---

## 🔹 Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib

---

## 🔹 Future Improvements

* Handle class imbalance using SMOTE or advanced techniques
* Try advanced models (Random Forest, XGBoost)
* Hyperparameter tuning
* Deploy model using Streamlit

---

## 🔹 Conclusion

This project demonstrates how logistic regression can be effectively used for binary classification problems like churn prediction. The model provides actionable insights that can help businesses reduce customer attrition.

---
