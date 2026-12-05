Customer churn is a major challenge in the telecommunications industry. It occurs when customers discontinue their subscriptions or stop using a company's services.

Losing customers can negatively affect revenue, profitability and long-term business growth.

This project focuses on developing machine learning models capable of predicting customer churn using historical telecom subscription records.

The project will implement Random Forest and XGBoost classifiers to identify customers who are likely to leave a telecommunications service provider.

It will also investigate the most influential factors contributing to customer churn.

2. Problem Statement

Telecommunication companies often experience customer losses without having an effective system for identifying customers who are likely to discontinue their subscriptions.

Without early identification, companies may struggle to implement effective customer retention strategies.

Machine learning provides an opportunity to analyze customer information, identify patterns associated with churn and predict customers who may be at risk of leaving.

3. Project Objectives

The objectives are to:

1. Load and explore the Telecom Customer Churn dataset.
2. Clean and preprocess the dataset.
3. Convert the TotalCharges column into a numerical format.
4. Handle missing values.
5. Encode categorical variables using OneHotEncoder.
6. Examine the distribution of the target variable.
7. Address class imbalance using SMOTE or class weighting.
8. Develop Random Forest and XGBoost classification models.
9. Evaluate model performance using cross-validation and ROC-AUC.
10. Identify the ten most influential features contributing to customer churn.

4. Dataset Description

The project uses a Telecom Customer Churn dataset containing customer subscription information.

The dataset is expected to contain information relating to:

- Customer demographics.
- Subscription and service details.
- Account information.
- Payment information.
- Customer tenure.
- Churn status.

The target variable is the customer's churn status, which indicates whether a customer has discontinued the service.

5. Technical Approach and Methodology

Step 1: Dataset Loading

The Telecom Customer Churn dataset will be loaded using Pandas.

Step 2: Data Cleaning and Preprocessing

Data preprocessing will prepare the dataset for machine learning.

The following activities were performed:

Handling TotalCharges

The TotalCharges column will be converted into a numerical data type because some records may contain blank or non-numeric values.

Handling Missing Values

Missing values were identified and treated using appropriate imputation or removal techniques.

Categorical Feature Encoding

Categorical variables were converted into numerical representations using OneHotEncoder.

Feature Preparation

The features and target variable were separated in preparation for model training.

Step 3: Handling Class Imbalance

Customer churn datasets may contain unequal numbers of customers who churn and those who remain.

This imbalance can affect the ability of a model to identify customers who are likely to leave.

Two approaches will be considered:

- SMOTE (Synthetic Minority Over-sampling Technique).

The selected technique will be applied carefully to the training data to avoid data leakage.

Step 4: Model Development

Two machine learning classifiers will be developed.

Random Forest Classifier

Random Forest combines multiple decision trees to generate predictions. It can capture complex relationships between customer characteristics and churn behaviour.

XGBoost Classifier

XGBoost is a gradient boosting algorithm that builds an ensemble of decision trees sequentially to improve prediction performance.

Both models will be trained and evaluated using an appropriate validation strategy.

Step 5: Model Evaluation

The models will be assessed using:

- Accuracy.
- Precision.
- Recall.
- F1-score.
- ROC-AUC.

Cross-validation will be used to examine how consistently the models perform across different data splits.

ROC curves will be plotted to compare the classification performance of the models.

The project targets an ROC-AUC score greater than 0.80, although this is an objective rather than a guaranteed result.

Step 6: Feature Importance Analysis

Feature importance will be extracted from the trained models.

The ten most influential features will be identified and visualized.

This analysis will help explain which customer characteristics contribute most to the model's churn predictions.

6. Recommended Tools and Technologies

Tool| Purpose
Python| Programming language
Pandas| Data manipulation
Scikit-learn| Preprocessing, model training and evaluation
Random Forest| Classification
XGBoost| Gradient boosting classification
Imbalanced-learn| SMOTE implementation
Seaborn| Statistical visualization
Matplotlib| Graphs and charts
Jupyter Notebook| Development environment

7. Expected Deliverables

The project produce:

- A cleaned and preprocessed dataset.
- Encoded categorical features.
- Trained Random Forest model.
- Trained XGBoost model.
- Cross-validation results.
- ROC-AUC evaluation.
- ROC curve visualization.
- Top 10 feature importance analysis.
