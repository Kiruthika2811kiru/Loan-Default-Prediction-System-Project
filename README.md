# Loan Default Prediction System

Project Overview

I worked on this project as part of my Data Science Internship at FinEdge Analytics. The goal was to build a machine learning system that can predict if a customer is likely to default on a loan.

The project starts with customer, loan and repayment data. We cleaned the data, created features analyzed it with SQL and used machine learning and visualization to develop a predictive model. This model helps financial institutions identify high-risk customers before they default on their loans.

Problem Statement

Loan defaults cause financial losses for banks and lending institutions. By predicting high-risk customers in advance organizations can:

* Reduce losses

* Improve risk management strategies

* Offer customized repayment plans

* Make lending decisions

* Improve overall portfolio performance

Data Description

 customers.csv (500+ Records)

This file contains customer financial information.

* customer_id – Unique customer identifier

* name – Customer name

* age – Customer age (including outliers)

* city – Customer location with inconsistent formatting

* income – Annual income with missing and invalid values

* employment_type – Employment category

loans.csv (500 Records)

This file contains loan application details.

* customer_id – Links to customer data

* loan_amount – Loan amount requested

* interest_rate – Loan interest percentage

* loan_term_months – Loan duration

* purpose – Reason for taking the loan

repayments.csv (500 Records)

This file contains repayment and default information.

* customer_id – Links to customer data

* months_paid – Number of months paid

* total_owed – outstanding amount

* default – Target variable

* 0 = Paid Successfully

* 1 = Defaulted

 Project Pipeline

1. Data Cleaning

 I applied preprocessing techniques to improve data quality.

* Removed duplicate records

* Corrected invalid age values

* Filled missing income values using median

* city names and text fields

* Fixed negative and zero loan amounts

* Handled interest rates

* Converted columns to appropriate data types

* Removed inconsistencies from repayment records

2. Feature Engineering

I created features to improve prediction accuracy.

* loan_to_income: Loan Amount ÷ Annual Income

* repayment_completion: Months Paid ÷ Loan Term

* monthly_payment: Loan Amount ÷ Loan Term

* age_group: Age categories such as 18–25, 26–35, 36–45, 46–60 60+

 3. SQL Analysis

Increated a SQLite database to answer business questions.

* Default rate by city

* Loan purpose with default rate

* Customers borrowing than three times their income

* Customer ranking by loan amount within each city

* Customers with loans. No repayment records

 4. Machine Learning Models

We. Evaluated two classification models.

* Logistic Regression: Used as the baseline model.

* Random Forest Classifier: Used as the ensemble model.

We evaluated the models using:

* 5-Fold Cross Validation

* ROC-AUC Score

* Accuracy

* F1 Score

 5. Hyperparameter Tuning

We used GridSearchCV to identify the Random Forest configuration.

* Parameters Tested:

* n_estimators = [50 100]

* max_depth = [10 20 None]

* min_samples_split = [2 5]

 6. Model Deployment

We saved the optimized model for future use.

* Model saved as loan_default_model.pkl

* Tested on customer data

* Ready for deployment in production environments

 Results

 Model Performance

| Model               | CV ROC-AUC | Test ROC-AUC | Accuracy | F1 Score |

| ------------------- | ---------- | ------------ | -------- | -------- |

Logistic Regression | 0.72       | 0.70         | 0.68     | 0.65     |

| Random Forest       | 0.85       | 0.82         | 0.79     | 0.76     |

| Tuned Random Forest | 0.87       | 0.84         | 0.81     | 0.78

Key Findings

* Tuned Random Forest achieved the performance

* Customers with loan-to-income ratio above 3 are more likely to default

* Repayment completion rate is strongly associated with default behavior

* Home loans showed higher default rates compared to other loan categories

* Feature engineering significantly improved prediction performance

Dashboard

I developed a six-panel dashboard to visualize insights.

* Default Rate by City

* Default Rate by Loan Purpose

* Default Rate by Age Group

* Loan-to-Income Ratio vs Default

* Repayment Completion vs Default

* Model Performance Comparison

Technologies Used

* Python

* Pandas

* NumPy

* SQLite3

* Matplotlib

* Seaborn

* Scikit-Learn

* Joblib

How to Run

Clone the Repository

git clone : https://github.com/Kiruthika2811kiru/Loan-Default-Prediction-System-Project.git
cd loan-default-predictor

Install Dependencies

pip install pandas numpy matplotlib seaborn scikit-learn joblib

Run the Project

Week 3&4 Capstone Project.py

Generated Outputs

* customers_clean.csv

* loans_clean.csv

* repayments_clean.csv

* loan_default.db

* loan_default_model.pkl

* capstone2_dashboard.png

* business_summary.txt

Business Recommendations

Based on the analysis we propose the following recommendations:

* Apply verification for customers borrowing more than three times their annual income

* Monitor high-risk cities with default rates

* Introduce early-warning systems for customers showing repayment completion

* Strengthen evaluation procedures for high-risk loan categories

* Integrate the machine learning model into the loan approval workflow

 Future Improvements

* Incorporate credit score and credit history data

* Evaluate models such as XGBoost

* Develop a real-time prediction API

* Create a dashboard using Streamlit or Power BI

* Implement model monitoring and drift detection

Author:
Kiruthika
Data Science Intern
Chamfren Technologies

Acknowledgements

This project was completed as part of a Data Science Internship. Special thanks to the credit risk and analytics team for their guidance and domain knowledge, throughout the project.

## License

This project is intended for learning purposes only and is not designed for commercial use.
