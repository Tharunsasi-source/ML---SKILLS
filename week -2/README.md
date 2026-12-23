# Customer Churn Prediction Using Logistic Regression

## Project Overview
This project uses Machine Learning to predict customer churn using Logistic Regression. The model analyzes customer information to predict whether a customer will leave the company or continue using its services.

## Objective
To build a Logistic Regression model that predicts customer churn and evaluates its performance using accuracy.

## Dataset
- **Dataset Name:** Telco Customer Churn
- **Source:** [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **File Name:** WA_Fn-UseC_-Telco-Customer-Churn.csv
- **Total Records:** 7,043
- **Total Columns:** 21

## Technologies Used
- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Input Features
- Tenure
- Monthly Charges
- Total Charges
- Senior Citizen
- Gender
- Partner
- Dependents
- Phone Service
- Multiple Lines
- Internet Service
- Online Security
- Online Backup
- Device Protection
- Tech Support
- Streaming TV
- Streaming Movies
- Contract
- Paperless Billing
- Payment Method

## Target Variable
- **Churn**
  - 0 – No Churn
  - 1 – Churn

## Implementation Steps
1. Import the required Python libraries.
2. Load the customer churn dataset.
3. Display the first five records.
4. Check dataset shape, columns and data types.
5. Handle missing values in TotalCharges.
6. Select input features and target variable.
7. Convert categorical features using One-Hot Encoding.
8. Split the dataset into 80% training and 20% testing data.
9. Scale numerical features using StandardScaler.
10. Train the Logistic Regression model.
11. Predict customer churn.
12. Calculate model accuracy.
13. Display the confusion matrix and classification report.
14. Visualize customer churn results using Matplotlib.

## Model Details
- **Algorithm:** Logistic Regression
- **Training Data:** 80%
- **Testing Data:** 20%
- **Random State:** 42
- **Maximum Iterations:** 1000

## Model Performance
- **Accuracy:** 80.55%
- **Confusion Matrix:** [[926, 109], [165, 209]]

## Visualizations
The project includes:
- Customer Churn vs No Churn
- Customer Tenure Distribution
- Monthly Charges by Churn
- Churn by Contract Type
- Actual vs Predicted Churn

## Conclusion
The Logistic Regression model achieved an accuracy of 80.55% on the test dataset. This project demonstrates how Machine Learning can be used to analyze customer behavior and predict customer churn, helping companies improve customer retention strategies.
