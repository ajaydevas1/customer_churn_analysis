Customer Churn Analysis

## Overview

This project focuses on analyzing telecom customer churn behavior using SQL, Python, machine learning, and business analytics techniques.

The objective was to identify the key drivers behind customer churn and build predictive models capable of identifying high-risk customers.

---

## Project Objectives

* Analyze customer churn trends using SQL queries
* Perform exploratory data analysis on telecom customer behavior
* Engineer domain-specific behavioral features
* Handle class imbalance using SMOTE
* Compare Logistic Regression and Random Forest models
* Identify major churn drivers using feature importance analysis
* Generate business recommendations for customer retention

---

## Dataset

Dataset Used:
IBM Telco Customer Churn Dataset

Dataset Size:
7,000+ customer records

Features Included:

* Customer tenure
* Monthly charges
* Contract type
* Internet service
* Payment methods
* Streaming services
* Customer churn status

---

## Technologies Used

* Python
* SQL
* SQLite
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* SMOTE
* VS Code

---

## SQL Analysis

Performed SQL-based business analysis to identify:

* churn distribution
* high-risk customer segments
* contract type churn behavior
* payment method analysis
* internet service churn trends
* customer tenure patterns

---

## Machine Learning Workflow

### Data Preprocessing

* handled missing values
* converted categorical features
* cleaned data types

### Feature Engineering

Created behavioral features such as:

* high-risk contract users
* streaming users
* long-term customers
* average monthly spending

### Class Imbalance Handling

Used SMOTE oversampling to address churn class imbalance.

### Models Used

* Logistic Regression
* Random Forest Classifier

---

## Model Performance

### Random Forest Results

* Accuracy: 91%
* F1 Score: 0.88
* Reduced false-negative churn predictions compared to Logistic Regression baseline

---

## Key Churn Drivers

Top features influencing churn:

1. Contract Type
2. Customer Tenure
3. Monthly Charges

---

## Business Insights

* Month-to-month customers showed the highest churn risk
* Customers with high monthly bills were more likely to leave
* New customers churned more frequently than long-term users
* Fiber optic users demonstrated elevated churn probability

---

## Business Recommendations

* Promote annual subscription plans using discounts
* Target high-risk customers with retention campaigns
* Improve onboarding experience for new customers
* Review pricing and support quality for fiber optic services