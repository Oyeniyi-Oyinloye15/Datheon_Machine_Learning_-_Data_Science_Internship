
Project Overview

This project focuses on developing and comparing machine learning regression models to predict house prices using the California Housing dataset.

The project implements Linear Regression as a baseline model, alongside Ridge Regression and Lasso Regression. GridSearchCV is used to identify optimal regularization parameters (alpha) for the Ridge and Lasso models.

The models were evaluated using Root Mean Squared Error (RMSE), Mean Absolute Error (MAE), and R² score to determine their predictive performance.

Project Objectives

The major objectives of this project are to:

1. Load and explore the California Housing dataset.
2. Identify and handle missing values.
3. Perform exploratory data analysis using correlation analysis and heatmaps.
4. Standardize numerical features and encode categorical attributes where applicable.
5. Develop Linear, Ridge and Lasso regression models.
6. Optimize Ridge and Lasso hyperparameters using GridSearchCV.
7. Evaluate and compare model performance using RMSE, MAE and R².
8. Visualize predicted versus actual values and residual distributions.
9. Identify the best-performing regression model.

Dataset Description

The dataset contains information about housing characteristics and demographic factors across California.

Features

Feature| Description
MedInc| Median income in a block group
HouseAge| Median house age
AveRooms| Average number of rooms
AveBedrms| Average number of bedrooms
Population| Block group population
AveOccup| Average household occupancy
Latitude| Geographic latitude
Longitude| Geographic longitude

Target Variable: "MedHouseVal"

This represents the median house value in units of $100,000.

Technologies and Libraries

The project uses the following tools:

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

Machine Learning Algorithms

- Linear Regression
- Ridge Regression (L2 Regularization)
- Lasso Regression (L1 Regularization)

Model Optimization

GridSearchCV is used with five-fold cross-validation to identify suitable alpha values for Ridge and Lasso regression.

Methodology

The project follows these stages:

1. Data Loading

The California Housing dataset is loaded using Scikit-learn.

2. Data Exploration

The dataset is examined using:

- Dataset dimensions
- Data types
- Descriptive statistics
- Missing value analysis
- Correlation heatmap

3. Data Preprocessing

- Missing numerical values are handled using median imputation.
- Numerical variables are standardized using StandardScaler.
- Categorical variables are handled using OneHotEncoder where applicable.

4. Data Splitting

5. Model Development

6. Hyperparameter Tuning

GridSearchCV is applied to Ridge and Lasso regression using multiple alpha values and five-fold cross-validation.

7. Model Evaluation

The models are evaluated using:

- RMSE
- MAE
- R² Score

8. Model Visualization

The project includes:

- Model performance comparison charts
- Actual versus predicted value plots
- Residual distribution plots

Evaluation Metrics

Metric| Meaning| Interpretation
RMSE| Root Mean Squared Error| Lower values indicate better performance
MAE| Mean Absolute Error| Lower values indicate better performance
R²| Coefficient of Determination| Higher values indicate better performance

Expected Deliverables

The project produces:

1. A Jupyter Notebook (".ipynb") containing the complete implementation.
2. Data exploration and correlation heatmap.
3. Trained Linear, Ridge and Lasso regression models.
4. Optimal alpha values for Ridge and Lasso.
5. Model evaluation results using RMSE, MAE and R².
6. Predicted versus actual visualization.
7. Residual distribution visualization.
8. A comparison identifying the best-performing model.

Conclusion

This project demonstrates how regularization techniques can be applied to regression problems to improve model generalization and control model complexity.

By comparing Linear Regression, Ridge Regression and Lasso Regression, the project provides an opportunity to understand the differences between ordinary least squares regression, L1 regularization and L2 regularization.

The use of GridSearchCV, cross-validation, preprocessing pipelines and multiple evaluation metrics provides a systematic approach to building and evaluating regression models.
