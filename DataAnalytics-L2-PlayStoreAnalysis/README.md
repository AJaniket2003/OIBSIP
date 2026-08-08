# Unveiling the Android App Market (Google Play Store Analysis)

Oasis Infobyte SIP - Data Analytics Track - Level 2, Task 4

## Objective
Comprehensive analysis of the Play Store ecosystem: cleaning messy real-world data, exploring categories, ratings, pricing, and running sentiment analysis on user reviews.

## Dataset
Public Google Play Store Apps dataset (googleplaystore.csv) and matching User Reviews dataset (googleplaystore_user_reviews.csv).

## Tech Stack
Python, pandas, numpy, matplotlib, seaborn, TextBlob, Jupyter Notebook

## Contents
- `Play_Store_Analysis.ipynb` - full notebook: cleaning (Installs/Size/Price string parsing, corrupt row removal, rating imputation), category/rating/pricing analysis, size-vs-installs correlation, revenue estimate by category, TextBlob sentiment analysis validated against the dataset's own pre-labelled sentiment, sentiment by category
- `playstore_apps.csv`, `playstore_reviews.csv` - datasets used
- PNG files - exported charts

## Key Findings
- Family, Game and Tools are the most saturated categories
- App size has little correlation with install count
- Lifestyle and Family paid apps show the highest estimated revenue by category
- TextBlob sentiment reasonably agrees with the dataset's own pre-labelled sentiment, validating the category-level sentiment breakdown
