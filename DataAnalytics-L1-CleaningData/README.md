# Cleaning Data

Oasis Infobyte SIP - Data Analytics Track - Level 1, Task 3

## Objective
Take a deliberately messy dataset and systematically transform it into a clean, analysis-ready dataset, documenting every decision.

## Dataset
Titanic passenger dataset (public, well-known real-world dataset with missing values across Age/Cabin/Embarked).

## Tech Stack
Python, pandas, numpy, Jupyter Notebook

## Contents
- `Cleaning_Data.ipynb` - full notebook: data quality report, missing value handling, outlier capping (IQR on Fare), feature engineering (Title from Name, HasCabin flag), dtype correction, before/after summary
- `messy_customer_data.csv` - raw dataset
- `cleaned_customer_data.csv` - final cleaned output

## Key Steps
- Median-imputed Age
- Converted heavily-missing Cabin column into a HasCabin binary flag instead of fabricating values
- Filled missing Embarked with mode
- Engineered Title feature from the Name column
- Capped Fare outliers using IQR bounds rather than dropping rows
- Corrected dtypes across all columns
