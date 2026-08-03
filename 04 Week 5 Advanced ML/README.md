# Week 5: Advanced Machine Learning

## Overview

This folder contains my Week 5 deliverables for the AnalystLab Africa Data Science Internship.

The focus of Week 5 was advanced machine learning using the House Prices dataset.

The goal was to build multiple machine learning models, compare their performance, tune at least one model, and identify the best-performing model.

## Objective

The objective of this task was to improve predictive performance using advanced machine learning algorithms and hyperparameter tuning.

The task included:

- Loading the cleaned House Prices dataset
- Preparing features and target variables
- Splitting the data into training and testing sets
- Building a baseline model
- Training advanced machine learning models
- Applying hyperparameter tuning
- Evaluating model performance
- Comparing model results
- Identifying the best-performing model

## Dataset Used

The dataset used was:

- `house_prices_cleaned.csv`

This dataset is stored in the `data_cleaned` folder.

The target variable was:

- `price`



## Models Used

The following models were built and compared:

1. Baseline Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. Tuned Random Forest Regressor

## Hyperparameter Tuning

GridSearchCV was used to tune the Random Forest Regressor.

The parameters tested included:

- `n_estimators`
- `max_depth`
- `min_samples_split`

The best parameters found were:

```text
{'max_depth': 10, 'min_samples_split': 5, 'n_estimators': 100}
```

## Evaluation Metrics

The models were evaluated using:

- MAE
- MSE
- RMSE
- R² Score

RMSE was used as the main comparison metric because it shows the average prediction error in the same unit as the house price.

## Performance Summary

| Model | RMSE | R² Score |
|---|---:|---:|
| Gradient Boosting Regressor | 1,298,372.28 | 0.6665 |
| Baseline Linear Regression | 1,324,506.96 | 0.6529 |
| Random Forest Regressor | 1,400,219.42 | 0.6121 |
| Tuned Random Forest Regressor | 1,409,905.68 | 0.6067 |
| Decision Tree Regressor | 1,731,349.04 | 0.4070 |


## Best Performing Model

The best performing model based on RMSE was:

**Gradient Boosting Regressor**

Its RMSE was approximately:

**1,298,372.28**

## Key Insights

The baseline Linear Regression model provided a starting point for comparison.

The advanced models allowed for better model comparison and showed how different algorithms perform on the same dataset.

The tuned Random Forest model used GridSearchCV to test different hyperparameter combinations.

The feature importance results helped identify which property features contributed most to the model's predictions.

## Tools Used

The following tools and libraries were used:

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- GitHub

## Deliverables

The Week 5 deliverables include:

1. Jupyter Notebook
2. Performance comparison report
3. GitHub repository files
4. README documentation

## Conclusion

This task introduced advanced machine learning using multiple regression models.

I learned how to compare models, apply hyperparameter tuning, interpret feature importance, and select the best-performing model using evaluation metrics.

The main lesson was that model selection should be based on measured performance, not assumptions.
