# SBA Loan Default Prediction & Profit Optimization

## Project Overview

An end-to-end machine learning project focused on predicting loan default risk and optimizing lending decisions using historical U.S. Small Business Administration (SBA) loan data.

The project goes beyond traditional classification accuracy by incorporating financial risk, loan guarantees, and profit-based decision-making to identify the most profitable lending strategy.

## Dataset

- 899,164 original loan records
- 897,167 records after target cleaning
- 8 selected predictors
- 70% training, 15% validation, and 15% testing
- Binary classification: Default (1) and Non-default (0)

[Download the SBA National Dataset](https://www.kaggle.com/datasets/mirbektoktogaraev/should-this-loan-be-approved-or-denied)

## Project Workflow

1. Exploratory data analysis and data cleaning
2. Feature selection and data leakage prevention
3. Data preprocessing and stratified partitioning
4. Machine learning model development
5. Hyperparameter tuning using GridSearchCV
6. Model evaluation and probability prediction
7. Risk-based lending decisions
8. Profit optimization and final model selection

## Machine Learning Models

Ten primary classification models were evaluated:

- Unpenalized Logistic Regression
- LASSO
