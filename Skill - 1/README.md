# WEEK 1: Sales Prediction Using Simple Linear Regression

##  Project Overview

This project focuses on predicting retail sales using **Simple Linear Regression**, a supervised machine learning algorithm. The model uses numerical features from the Superstore dataset to predict sales values.

##  Objective

To understand and implement a basic Linear Regression model using Python and Scikit-learn to predict sales based on Quantity and Discount.

##  Dataset Details

- **Dataset Name:** Superstore Dataset – Final
- **Dataset File:** `Sample - Superstore.csv`
- **Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

The dataset contains retail transaction information, including:

- Order Details
- Customer Segments
- Product Categories
- Quantity
- Discount
- Sales
- Profit

##  Technologies Used

- Python
- Jupyter Notebook
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization (if used)
- Scikit-learn – Machine Learning model

##  Project Implementation

The following steps were performed:

1. **Import Libraries:** Imported the required Python libraries.
2. **Load Dataset:** Loaded the Superstore CSV dataset using Pandas.
3. **Explore Dataset:** Displayed the first five records, dataset shape, column names and data types.
4. **Select Input Features (X):** Selected Quantity and Discount.
5. **Select Target Variable (y):** Selected Sales.
6. **Split Dataset:** Divided the dataset into training and testing sets using `train_test_split()`.
7. **Build Model:** Created a Linear Regression model using `LinearRegression()`.
8. **Train Model:** Trained the model using the `fit()` method.
9. **Make Predictions:** Predicted sales values using the `predict()` method.
10. **Evaluate Model:** Evaluated model performance using MAE and R² Score.

##  Input Features and Target Variable

**Input Features (X):**
- Quantity
- Discount

**Target Variable (y):**
- Sales

##  Model Evaluation Metrics

The model performance is evaluated using:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted sales values.
- **R² Score:** Measures how well the model explains the variation in sales values.

##  Project Structure

```text
Week-1-Sales-Prediction/
│
├── Week1_Sales_Prediction.ipynb
├── README.md
└── Sample - Superstore.csv (Optional)
```

##  Learning Outcomes

After completing this project, I learned:

- How to load and explore datasets using Pandas.
- How to identify input features and target variables.
- Understanding training and testing datasets.
- How to implement Linear Regression using Scikit-learn.
- How to predict sales using a trained model.
- How to evaluate machine learning models using MAE and R² Score.
- How to upload and manage projects using GitHub.

##  How to Run This Project

1. Clone this repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Week1_Sales_Prediction.ipynb`.
5. Run all cells to execute the project.

##  Author

**S. Tharun Sasi**

Machine Learning – Week 1 Project

##  Conclusion

This project demonstrates the implementation of Linear Regression for retail sales prediction using the Superstore dataset. It provides practical experience in data preprocessing, model training, prediction and performance evaluation using Python and Scikit-learn.
