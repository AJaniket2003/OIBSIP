# Customer Segmentation Analysis

Oasis Infobyte SIP - Data Analytics Track - Level 1, Task 2

## Objective
Apply clustering to segment an e-commerce customer base into distinct groups based on purchasing behaviour, using RFM (Recency, Frequency, Monetary) analysis and K-Means.

## Dataset
Sample of the UCI Online Retail transaction dataset (InvoiceNo, InvoiceDate, CustomerID, Quantity, UnitPrice).

## Tech Stack
Python, pandas, scikit-learn (KMeans), matplotlib, seaborn, Jupyter Notebook

## Contents
- `Customer_Segmentation.ipynb` - full notebook: cleaning (dropped cancelled orders/missing CustomerID), RFM feature engineering, scaling, elbow method, K-Means clustering, cluster profiling
- `ecommerce_orders.csv` - dataset used
- PNG files - exported charts

## Key Findings
Four customer segments identified via K-Means (K=4 chosen via elbow method):
- High-value loyal customers - reward with loyalty perks
- Occasional big spenders - personalised, well-timed offers
- Frequent small spenders - upsell/bundle to raise order value
- Dormant/at-risk customers - winback campaigns with time-limited discounts
