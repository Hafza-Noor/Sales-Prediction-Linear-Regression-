# Sales Prediction from Advertising Spend (Simple Linear Regression)

A simple linear regression model that predicts product sales from TV advertising budget, with
exploratory analysis, statistical inference using ordinary least squares (statsmodels), residual
diagnostics and evaluation on a held-out test set.

![Regression fit on the test set](images/test_fit.png)

## Problem
How much do sales rise as more money is spent on advertising, and which channel matters most?

## Data
- `advertising.csv`: **200 markets**, each with advertising budgets for **TV, radio and newspaper** and
  the resulting **sales**. No missing values and no notable outliers (checked with box plots).
- Correlation with sales: **TV 0.90**, radio 0.35, newspaper 0.16. TV was therefore chosen as the predictor.

![Correlation heatmap](images/correlation_heatmap.png)

## Method
1. Data inspection, missing-value check and outlier analysis with box plots.
2. Exploratory analysis: pair plots and a correlation heatmap.
3. 70/30 train/test split (`random_state = 100`).
4. Ordinary least squares regression with statsmodels: **Sales = β₀ + β₁ · TV**.
5. Residual analysis: distribution of errors and residuals versus TV.
6. Evaluation on the test set with R² and RMSE.

## Results
| | Value |
|---|---|
| Fitted model | **Sales = 6.949 + 0.0545 × TV** |
| R² (training set) | 0.816 |
| R² (test set) | **0.792** |
| RMSE (test set) | **2.02** |
| F-statistic p-value | 1.5 × 10⁻⁵² |

- Each additional unit of TV budget is associated with about **0.055 more units of sales**, and the slope is
  highly significant.
- Training and test R² are close (0.816 versus 0.792), so the model is not overfitting.
- Residuals are centred on zero and roughly normal, but their spread grows with TV budget (heteroscedasticity)
  and they form a slight curve, negative at very low and very high budgets. This suggests the true relationship
  is not perfectly linear.

| Training fit | Distribution of residuals |
|---|---|
| ![Training fit](images/regression_line_train.png) | ![Residuals](images/residuals.png) |

## Limitations and next steps
- Uses only TV. Adding radio, which carries independent information, as a **multiple regression** should
  explain more of the variation in sales.
- The relationship flattens at high TV budgets; a log transform or an interaction term (TV × radio) could
  capture diminishing returns.
- With 200 observations, cross-validation would give a more stable estimate of test performance than a
  single split.

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels
jupyter notebook sales_prediction.ipynb
```

## Tools
Python · Pandas · NumPy · Statsmodels · Scikit-learn · Matplotlib · Seaborn

---
Author: [Hafza Noor](https://github.com/hafzanoor)
