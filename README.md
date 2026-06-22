Loan Approval Prediction using Machine Learning
📌 Project Overview

This project aims to predict whether a loan application will be approved or rejected based on applicant information such as income, education, marital status, loan amount, and credit history.

The project demonstrates a complete Machine Learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and prediction.

🎯 Objective

Build a classification model that can accurately predict loan approval status and help financial institutions automate the loan approval process.

📂 Dataset Features
| Feature           | Description            |
| ----------------- | ---------------------- |
| Loan_ID           | Unique Loan Identifier |
| Gender            | Applicant Gender       |
| Married           | Marital Status         |
| Education         | Education Level        |
| Self_Employed     | Self Employment Status |
| ApplicantIncome   | Applicant's Income     |
| CoapplicantIncome | Co-applicant's Income  |
| LoanAmount        | Loan Amount Requested  |
| Loan_Amount_Term  | Loan Repayment Term    |
| Credit_History    | Credit History (0/1)   |
| Loan_Status       | Loan Approved (Y/N)    |

🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Scikit-learn
Jupyter Notebook

📊 Project Workflow
1. Data Collection
Load the loan dataset using Pandas.

2. Data Preprocessing
Handle missing values
Remove duplicates
Encode categorical variables
Prepare data for machine learning

3. Exploratory Data Analysis (EDA)
Analyze loan approval distribution
Study income patterns
Examine the impact of credit history
Visualize relationships between features

4. Feature Engineering
Convert categorical variables into numerical format
Select relevant features

5. Model Building
Implemented the following classification algorithms:

Logistic Regression
Decision Tree Classifier
Random Forest Classifier

6. Model Evaluation

Evaluated model performance using:

Accuracy Score
Confusion Matrix
Classification Report

7. Prediction

Predict loan approval status for new applicants.
