# Lab 4: Regression Analysis with Regularization Techniques

## Purpose
This lab demonstrates several regression techniques using the Diabetes dataset from `sklearn.datasets`. The goal is to predict disease progression using health-related measurements and compare model performance across simple linear regression, multiple linear regression, polynomial regression, Ridge regression, and Lasso regression.

## What the Notebook Includes
- Data loading and exploration
- Missing value check and summary statistics
- Target and feature distribution visualizations
- Simple Linear Regression using BMI
- Multiple Linear Regression using all dataset features
- Polynomial Regression with multiple degrees
- Ridge and Lasso Regression with different alpha values
- Model evaluation using MAE, MSE, RMSE, and R²
- Visual comparison of predictions, coefficients, RMSE, and R²

## Key Insights
- A single feature such as BMI can show a meaningful relationship with disease progression, but it does not capture the full complexity of the dataset.
- Multiple regression generally performs better than simple regression because it uses all available features.
- Polynomial regression shows how increasing model complexity can improve fit up to a point, but higher degrees can increase the risk of overfitting.
- Ridge regression shrinks coefficients while keeping all features in the model.
- Lasso regression can shrink some coefficients to zero, making it useful for feature selection.
- The alpha value controls the strength of regularization. Small alpha values behave more like ordinary linear regression, while large alpha values can cause underfitting.

## Challenges and Decisions
- BMI was selected for simple and polynomial regression because it has a strong relationship with the target and is easy to visualize.
- A fixed random state was used for train-test splitting to make the results reproducible.
- Multiple alpha values were tested for Ridge and Lasso to compare how regularization strength affects performance.


