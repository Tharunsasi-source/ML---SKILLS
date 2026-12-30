# Week 4 – Regularized Price Prediction Using Ridge Regression

## Project Overview

This project uses Ridge Regression to predict electric vehicle prices using the Indian Electric Vehicle Dataset.

Ridge Regression is a machine learning algorithm that uses L2 regularization to reduce overfitting and improve model performance.

## Objective

- Predict electric vehicle prices.
- Understand Ridge Regression.
- Apply feature scaling using StandardScaler.
- Test different alpha values.
- Evaluate model performance.
- Find the best alpha value.

## Dataset Details

- Dataset Name: Indian Electric Vehicle Dataset
- Source: Kaggle
- Dataset Link: https://www.kaggle.com/datasets/visnukumar/indian-electric-vehicle-dataset
- Problem Type: Regression
- Algorithm: Ridge Regression
- Target Variable: Price

## Tools and Technologies

- Python
- Jupyter Notebook / Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Project Implementation

1. Imported the required Python libraries.
2. Loaded the electric vehicle dataset.
3. Performed Exploratory Data Analysis (EDA).
4. Checked missing values and duplicate records.
5. Converted categorical data into numerical data using pd.get_dummies().
6. Separated input features (X) and target variable (y).
7. Split the dataset into 80% training and 20% testing data.
8. Applied StandardScaler for feature scaling.
9. Implemented Ridge Regression using Scikit-learn.
10. Tested different alpha values (0.01, 0.1, 1, 10, 100).
11. Evaluated the model using MAE, RMSE, and R2 Score.
12. Visualized model performance using graphs.

## Model Evaluation

The model was evaluated using:

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R2 Score (Coefficient of Determination)

## Expected Results

- Dataset information and statistics.
- Missing value and duplicate analysis.
- Training and testing data.
- Model coefficients and intercept.
- Predicted electric vehicle prices.
- Model evaluation metrics.
- Alpha value comparison.
- Best alpha value.
- Actual vs Predicted Price graph.

## How to Run the Project

1. Download the dataset from Kaggle.
2. Open Google Colab or Jupyter Notebook.
3. Upload the dataset.
4. Rename the dataset as ev_car_India_dataset.csv.
5. Open Week4_Ridge_Regression.ipynb.
6. Run all cells.

## Project Folder Structure

```text
ML-Skill/
│
└── Week-4-Regularized-Price-Prediction/
    │
    ├── Week4_Ridge_Regression.ipynb
    ├── README.md
    └── ev_car_India_dataset.csv
```

## Conclusion

This project demonstrates how Ridge Regression is used to predict electric vehicle prices.

By testing different alpha values, we can understand how regularization reduces overfitting and improves model performance.

This project provides practical knowledge of machine learning, data preprocessing, feature scaling, regression, and model evaluation using Python and Scikit-learn.
