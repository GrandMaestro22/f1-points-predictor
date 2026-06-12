# F1 Race Points Predictor

## Overview
This project predicts Formula 1 race points using historical race data from the Kaggle Formula 1 World Championship dataset. It trains a regression model on features such as qualifying position, grid position, retirements, and fastest lap performance to estimate how many points a driver is likely to score in a race.

The notebook also evaluates model quality and produces visualizations that compare actual vs. predicted points, show feature importance, and analyze residuals.

## Model Performance
- **R² Score:** 0.557
- **Mean Absolute Error:** 3.67 points

## Key Findings
Qualifying position has by far the strongest influence on race points with a coefficient of -0.70, meaning every position lost in qualifying costs approximately 0.7 points on race day. Grid position, retirements, and fastest lap are secondary factors that contribute much less to the final outcome.

## Visualizations
![Actual vs Predicted](charts/actual_vs_predicted.png)
![Feature Coefficients](charts/feature_coefficients.png)
![Residuals](charts/residuals.png)

## Data Source
Kaggle — Formula 1 World Championship Dataset  
https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020

## Tools Used
- Python
- pandas
- scikit-learn
- matplotlib
- Jupyter Notebook

## How to Reproduce
1. Download the dataset from Kaggle
2. Place the CSV files in a folder called `archive/`
3. Run `f1_analysis.ipynb`