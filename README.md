Used Car Price Prediction

Project Overview

This project focuses on predicting used car prices using machine learning regression models. The project covers data preprocessing, exploratory data analysis, feature preparation, model training, evaluation, and model comparison.

Dataset

The project uses the Used Cars Dataset by Andrei Novikov from Kaggle.

Dataset Source:
https://www.kaggle.com/datasets/andreinovikov/used-cars-dataset

The original dataset contains 762,091 rows and 20 columns. The target variable is "price".

Data Preprocessing

The data preprocessing stage included:

- Handling missing values
- Removing duplicate records
- Investigating and handling extreme price outliers
- Cleaning inconsistent values
- Converting MPG ranges into numerical averages
- Standardizing categorical values
- Removing unnecessary features such as "price_drop" and "seller_name"

Exploratory Data Analysis

Several visualizations were used to understand the dataset and the relationship between car features and price, including:

- Price distribution
- Numerical feature distributions
- Numerical features vs. price
- Categorical feature distributions
- Categorical features vs. price
- Correlation analysis

Machine Learning Models

Five regression models were trained and compared:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression
4. Decision Tree Regression
5. Random Forest Regression

Evaluation Metrics

The models were evaluated using:

- MAE (Mean Absolute Error)
- MSE (Mean Squared Error)
- RMSE (Root Mean Squared Error)
- R² Score

Best Model

Random Forest Regression achieved the best validation performance among the five models.

Validation Results:

- MAE: 4,079.52
- R² Score: 0.8354

The Random Forest model was then evaluated on the unseen test dataset.

Final Test Results:

Metric| Result
MAE| 4,037.44
MSE| 65,743,690
RMSE| 8,108.25
R² Score| 0.8534

The final model achieved an R² Score of approximately 85.34% on the unseen test dataset.

Project Structure

Car Price/
│
├── data/
│   └── Car_sample_30000.csv
│
├── notebooks/
│   ├── preparing_visualization.ipynb
│   └── ML_Car_Final_Project.ipynb
│
├── README.md
│
└── project_report.pdf

How to Run

1. Open the Google Colab notebook using the link below.
2. Make sure the required dataset is available.
3. Run the notebook cells in order.
4. The notebook performs data preprocessing, exploratory data analysis, feature preparation, model training, and evaluation.
5. The final model results are displayed at the end of the notebook.

Google Colab

Colab Notebook:
https://colab.research.google.com/drive/1r1XQBxIiWLaMmYEKcElCHKGlQi4aK6zg?usp=sharing

Project Report

The detailed project report is available in:

"project_report.pdf"

References

- Scikit-learn Documentation
- NumPy Documentation
- Pandas Documentation
- Matplotlib Documentation
- Seaborn Documentation
- Andrei Novikov, Used Cars Dataset, Kaggle