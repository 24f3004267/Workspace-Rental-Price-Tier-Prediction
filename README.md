# Workspace Rental Price Tier Prediction

## Overview

This project focuses on predicting workspace rental price tiers using machine learning. It is a multiclass classification problem where the objective is to predict one of four price categories (1–4) based on workspace, location, operator and other related features.

The model performance is evaluated using the **Macro F1 Score**.

## Dataset

- Training data: 279,746 rows and 60 columns.
- Test data: 114,538 rows and 59 columns.
- Target variable: `price_tier`
- Number of classes: 4

## Data Preprocessing and Feature Engineering

- Handled missing numerical and categorical values using appropriate imputation strategies.
- Applied feature scaling to numerical features.
- Used One-Hot Encoding for categorical features.
- Applied MultiLabelBinarizer to encode workspace facilities.
- Extracted useful information from date columns, including year, month, day of the week and duration-related features.
- Removed identifier-like and unnecessary columns.

## Machine Learning Models

The following algorithms were explored:

- Logistic Regression
- Random Forest Classifier
- LightGBM Classifier

## Model Evaluation and Hyperparameter Tuning

- Used stratified train-validation splitting to maintain class proportions.
- Evaluated model performance using Macro F1 Score.
- Used Stratified K-Fold Cross-Validation for model evaluation and hyperparameter tuning.
- Applied GridSearchCV to explore Random Forest hyperparameters.
- Compared model performance using classification reports and confusion matrices.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- LightGBM

## Objective

The objective is to build a reliable multiclass classification model that can predict workspace rental price tiers and perform consistently across all four classes.
