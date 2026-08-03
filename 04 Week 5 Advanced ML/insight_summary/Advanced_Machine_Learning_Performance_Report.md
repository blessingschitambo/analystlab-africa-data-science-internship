# Week 5 Advanced Machine Learning Performance Report

## Overview

This report summarises the Week 5 Advanced Machine Learning task for the AnalystLab Africa Data Science Internship.

The task focused on improving predictive performance using advanced machine learning algorithms, model comparison, and hyperparameter tuning.

## Dataset Used

The dataset used was the House Prices dataset from Week 1.

The cleaned dataset contained:

- 545 rows
- 15 columns

The target variable was:

- `price`

The features used were all remaining columns in the cleaned dataset.

## Problem Statement

The problem was to predict house prices using available property features.

This is a regression problem because the target variable, `price`, is a continuous numerical value.

## Models Used

The following models were trained and evaluated:

1. Baseline Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. Tuned Random Forest Regressor

## Evaluation Metrics

The models were evaluated using:

- MAE: Mean Absolute Error
- MSE: Mean Squared Error
- RMSE: Root Mean Squared Error
- R² Score

RMSE was the main comparison metric because it shows the average size of prediction errors in the same unit as the house price.

## Performance Comparison

| Model | MAE | MSE | RMSE | R² Score |
|---|---:|---:|---:|---:|
| Gradient Boosting Regressor | 966,840.67 | 1,685,770,579,802.71 | 1,298,372.28 | 0.6665 |
| Baseline Linear Regression | 970,043.40 | 1,754,318,687,330.67 | 1,324,506.96 | 0.6529 |
| Random Forest Regressor | 1,019,527.55 | 1,960,614,432,820.49 | 1,400,219.42 | 0.6121 |
| Tuned Random Forest Regressor | 1,028,922.33 | 1,987,834,029,826.41 | 1,409,905.68 | 0.6067 |
| Decision Tree Regressor | 1,280,133.03 | 2,997,569,493,119.27 | 1,731,349.04 | 0.4070 |


## Hyperparameter Tuning

GridSearchCV was used to tune the Random Forest Regressor.

The parameters tested were:

- `n_estimators`: 50, 100
- `max_depth`: None, 5, 10
- `min_samples_split`: 2, 5

The best parameters found were:

```text
{'max_depth': 10, 'min_samples_split': 5, 'n_estimators': 100}
```

## Best Performing Model

The best performing model based on RMSE was:

**Gradient Boosting Regressor**

Its RMSE was approximately:

**1,298,372.28**

Its R² Score was approximately:

**0.6665**

This means that, among the models tested, this model had the lowest average prediction error on the test dataset.

## Feature Importance

The most important features from the tuned Random Forest model were:

- `area`: 0.4763
- `bathrooms`: 0.1601
- `airconditioning`: 0.0645
- `stories`: 0.0531
- `parking`: 0.0522
- `bedrooms`: 0.0441
- `furnishingstatus_unfurnished`: 0.0349
- `prefarea`: 0.0296


## Key Findings

The advanced models allowed for better comparison than using only the baseline Linear Regression model.

The Decision Tree model was easier to understand but can overfit because it may learn very specific patterns in the training data.

The Random Forest model improved on the idea of a single decision tree by combining multiple trees.

The Gradient Boosting model also provided a strong advanced modelling approach because it builds models sequentially and corrects previous errors.

The tuned Random Forest model used GridSearchCV to test different hyperparameter settings. This made the model selection process more systematic.

## Challenges Encountered

The most challenging part of this task was understanding how to compare models fairly using the same evaluation metrics.

Another challenge was understanding hyperparameter tuning. The model does not automatically know the best settings, so GridSearchCV was used to test different combinations.

It was also important to understand that the best model should not be selected only because it sounds advanced. It should be selected based on model performance and proper interpretation.

## Recommendations

For future improvement, more feature engineering could be done before modelling.

Possible improvements include:

- Creating new property-related features
- Testing more hyperparameter values
- Using cross-validation more deeply
- Comparing additional models
- Checking whether outliers are affecting model performance

## Conclusion

This Week 5 task helped me understand advanced machine learning at a beginner level.

I learned how to train multiple models, compare their performance, tune hyperparameters, interpret feature importance, and explain why one model performed better than another.

The key lesson was that model selection should be based on evidence from evaluation metrics, not guessing.
