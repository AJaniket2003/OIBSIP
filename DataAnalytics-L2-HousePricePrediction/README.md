# Predicting House Prices with Linear Regression

Oasis Infobyte SIP - Data Analytics Track - Level 2, Task 1

## Objective
Build and evaluate a linear regression model that predicts house prices based on area, room counts, and structural/location features.

## Dataset
Public Housing.csv dataset (price, area, bedrooms, bathrooms, stories, mainroad, guestroom, basement, hotwaterheating, airconditioning, parking, prefarea, furnishingstatus).

## Tech Stack
Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## Contents
- `House_Price_Prediction.ipynb` - full notebook: EDA, encoding of binary amenity flags + furnishing status, correlation analysis, train/test split, Linear Regression, evaluation (MSE/RMSE/R2), actual vs predicted + residual plots, coefficient analysis, Ridge comparison
- `house_prices.csv` - dataset used
- PNG files - exported charts

## Key Findings
- Area is the strongest single predictor of price
- Air conditioning, bathroom count, and preferred-area location add a meaningful premium
- Ridge regularisation performs comparably to plain linear regression
