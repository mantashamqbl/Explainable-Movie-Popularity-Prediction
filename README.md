# 🎬 Explainable Movie Popularity Prediction and Recommendation System

# Overview

This project combines Machine Learning, Explainable AI, and Recommendation Systems using the MovieLens 100K dataset.

# Dataset

- 100,000 Ratings
- 943 Users
- 1,682 Movies

# Models Evaluated

- Logistic Regression
- Decision Tree
- Random Forest
- KNN
- SVM
- XGBoost

# Best Results

| Metric | Value |
|----------|----------|
| F1 Score | 0.510 |
| ROC-AUC | 0.914 |
| Cross Validation F1 | 0.714 |

# Explainability

SHAP analysis identified:

1. Rating Count
2. Log Rating Count
3. Release Year
4. Movie Age

as the most important factors affecting movie popularity.

# Recommendation System

A collaborative filtering recommendation engine was implemented using KNN and cosine similarity.

# Dashboard

The project includes a Streamlit dashboard for movie popularity prediction, recommendation, and result visualization.

## Author

Mantasha Maqbool
