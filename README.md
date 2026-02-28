\# Telecom Customer Churn Prediction



\## Project Overview

Customer churn refers to customers discontinuing a service. In highly competitive industries like telecommunications—where switching costs are low—predicting churn is critical for retaining customers and optimizing business strategy.



This project applies \*\*machine learning classification techniques\*\* to predict whether a telecom customer is likely to churn based on demographic data, service subscriptions, and billing information.



The dataset used is the \*\*Telecom Customer Churn Dataset\*\*, a commonly used real-world dataset for churn analysis.



---



\## Objectives

\- Perform Exploratory Data Analysis (EDA) to understand customer behavior

\- Clean and preprocess real-world telecom data

\- Handle categorical and numerical features

\- Build and compare multiple classification models

\- Evaluate models using appropriate performance metrics

\- Identify key drivers behind customer churn



---



\## Dataset Description

\- \*\*Total records:\*\* 7,043  

\- \*\*Total features:\*\* 21  

\- \*\*Target variable:\*\* `Churn` (Yes / No)



\### Key Notes

\- `CustomerID` was removed as it does not contribute to prediction

\- `TotalCharges` required type conversion due to data inconsistencies

\- `SeniorCitizen` is categorical despite being numerically encoded

\- Dataset contains a mix of categorical and numerical variables



---



\## Tech Stack

\- Python

\- NumPy

\- Pandas

\- Matplotlib

\- Seaborn

\- Scikit-learn



---



\## Methodology



\### 1️⃣ Data Preprocessing

\- Converted incorrect data types

\- Handled missing and invalid values

\- Encoded categorical variables

\- Scaled numerical features where necessary

\- Split data into training and testing sets



\### 2️⃣ Exploratory Data Analysis (EDA)

\- Analyzed churn distribution

\- Studied relationship between churn and contract types

\- Examined impact of tenure, monthly charges, and services

\- Visualized categorical and numerical feature distributions



\### 3️⃣ Model Building

The following machine learning models were implemented:

\- Logistic Regression

\- Decision Tree Classifier

\- Random Forest Classifier



\### 4️⃣ Model Evaluation

Models were evaluated using:

\- Accuracy

\- Precision

\- Recall

\- F1-score

\- Confusion Matrix



---



\## Results \& Insights

\- Customers on \*\*month-to-month contracts\*\* exhibit significantly higher churn

\- Shorter tenure strongly correlates with churn

\- Higher monthly charges increase churn probability

\- Long-term contracts and bundled services improve retention

\- Ensemble models (e.g., Random Forest) performed better than simple linear models



---

