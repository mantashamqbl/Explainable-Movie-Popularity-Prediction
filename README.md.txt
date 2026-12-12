# 🎬 Explainable Movie Popularity Prediction and Recommendation System

## Overview

This project combines Movie Popularity Prediction, Explainable AI, and Movie Recommendation into a single framework using the MovieLens 100K dataset.

## Dataset

- 100,000 Ratings
- 943 Users
- 1,682 Movies

Dataset Source:
https://grouplens.org/datasets/movielens/100k/

## Machine Learning Models

- Logistic Regression
- Decision Tree
- Random Forest
- KNN
- SVM
- XGBoost

## Best Results

| Metric | Value |
|----------|----------|
| F1 Score | 0.510 |
| ROC-AUC | 0.914 |
| Cross Validation F1 | 0.714 |

## Explainable AI

SHAP was used to identify the factors influencing movie popularity.

Top Features:

1. Rating Count
2. Log Rating Count
3. Release Year
4. Movie Age
5. Genre Count

## Recommendation System

A KNN-based collaborative filtering recommendation engine was developed to suggest similar movies based on user-rating behavior.

## Dashboard

The project was deployed using Streamlit.

## Technologies

- Python
- Scikit-Learn
- XGBoost
- SHAP
- Streamlit
- Pandas
- Seaborn

## Author

Mantasha Maqbool