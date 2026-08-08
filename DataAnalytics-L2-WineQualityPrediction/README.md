# Wine Quality Prediction

Oasis Infobyte SIP - Data Analytics Track - Level 2, Task 2

## Objective
Train and compare multiple classification models to predict wine quality from its physicochemical properties.

## Dataset
UCI Red Wine Quality dataset (fixed/volatile acidity, citric acid, residual sugar, chlorides, sulfur dioxide, density, pH, sulphates, alcohol, quality).

## Tech Stack
Python, pandas, numpy, scikit-learn (Random Forest, SGD, SVC), seaborn, matplotlib, Jupyter Notebook

## Contents
- `Wine_Quality_Prediction.ipynb` - full notebook: EDA, class imbalance discussion, 3-class binning, stratified split, 3 classifiers trained/evaluated, confusion matrices, feature importance, model comparison
- `wine_quality.csv` - dataset used
- PNG files - exported charts

## Key Findings
- Quality scores are naturally imbalanced (clustered around average), addressed via binning + stratified split
- Alcohol and volatile acidity are the strongest predictors of quality (matches published research on this dataset)
- Random Forest outperforms SGD and SVC and is the recommended model for deployment
