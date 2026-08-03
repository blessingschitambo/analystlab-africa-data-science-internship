# Week 4 Supervised Learning Insight Summary

## Overview

This summary presents the key insights from the Week 4 Supervised Learning task for the AnalystLab Africa Data Science Internship.

The task focused on building and evaluating two basic supervised machine learning models:

1. A Linear Regression model using the House Prices dataset to predict house prices.
2. A Logistic Regression model using the Titanic dataset to predict passenger survival.

The cleaned datasets from previous weeks were used for this task.

## Dataset 1: House Prices Dataset

### Problem Type

The House Prices task was a regression problem because the goal was to predict a continuous numerical value: `price`.

### Model Used

A Linear Regression model was used to predict house prices based on available property features.

The features used included:

- `area`
- `bedrooms`
- `bathrooms`
- `stories`
- `mainroad`
- `guestroom`
- `basement`
- `hotwaterheating`
- `airconditioning`
- `parking`
- `prefarea`
- `furnishingstatus_furnished`
- `furnishingstatus_semi-furnished`
- `furnishingstatus_unfurnished`

The target variable was:

- `price`

### Model Evaluation

The House Prices model was evaluated using RMSE, which stands for Root Mean Squared Error.

The RMSE was approximately:

**1,324,506.96**

This means that, on average, the model's house price predictions were off by about 1.32 million in the price unit used by the dataset.

### Key Insight

The Linear Regression model was able to use property features to make house price predictions, but the prediction error was still quite large. This shows that basic Linear Regression can be useful as a starting model, but it may not fully capture all the factors that influence house prices.

House prices can be affected by many factors, including location, property condition, market demand, neighbourhood quality, and other variables that may not be fully represented in the dataset.

## Dataset 2: Titanic Dataset

### Problem Type

The Titanic task was a classification problem because the goal was to predict a category: whether a passenger survived or did not survive.

The target variable was:

- `Survived`

Where:

- `0` means the passenger did not survive
- `1` means the passenger survived

### Model Used

A Logistic Regression model was used to predict passenger survival.

The features used included:

- `Pclass`
- `Sex`
- `Age`
- `SibSp`
- `Parch`
- `Fare`
- `Embarked`
- `CabinKnown`

Categorical variables such as `Sex` and `Embarked` were encoded into numerical form so that they could be used by the model.

### Model Evaluation

The Titanic model was evaluated using Accuracy Score.

The accuracy score was approximately:

**80.45%**

This means that the model correctly predicted survival outcomes for about 80% of the passengers in the test dataset.

The confusion matrix showed:

- 96 passengers correctly predicted as not surviving
- 48 passengers correctly predicted as surviving
- 14 passengers incorrectly predicted as surviving
- 21 passengers incorrectly predicted as not surviving

### Key Insight

The Logistic Regression model performed reasonably well for a beginner-level classification model. It was able to identify survival patterns using features such as sex, passenger class, age, fare, embarkation point, and cabin availability.

However, the model was not perfect. Some passengers were still incorrectly classified. This is expected because survival was influenced by many real-world factors that may not be fully captured in the dataset.

## Comparison of Both Models

| Dataset | Problem Type | Model | Target Variable | Evaluation Metric | Result |
|---|---|---|---|---|---|
| House Prices | Regression | Linear Regression | price | RMSE | 1,324,506.96 |
| Titanic | Classification | Logistic Regression | Survived | Accuracy Score | 80.45% |

## Overall Key Learnings

This task helped me understand the basic supervised machine learning workflow.

The main steps included:

1. Loading cleaned datasets
2. Selecting feature variables and target variables
3. Splitting the data into training and testing sets
4. Training machine learning models
5. Making predictions
6. Evaluating model performance
7. Interpreting the results

I also learned that regression and classification are different types of supervised learning problems.

Regression is used when the target variable is numerical, such as house price.

Classification is used when the target variable is categorical, such as survived or did not survive.

## Challenges Encountered

One challenge was understanding how to choose features and target variables correctly. Another challenge was understanding the difference between RMSE and Accuracy Score.

RMSE is used for regression because it measures the size of numerical prediction errors.

Accuracy Score is used for classification because it measures the proportion of correct category predictions.

Another challenge was understanding that a model result must be interpreted carefully. A model can produce a number, but the data scientist still needs to explain what that number means and what the limitations are.

## Conclusion

This Week 4 task introduced supervised machine learning using two basic models.

The House Prices Linear Regression model showed how regression can be used to predict continuous numerical values. The Titanic Logistic Regression model showed how classification can be used to predict categories.

This task helped me understand the full beginner machine learning workflow from data preparation to model evaluation. It also showed that model performance needs to be interpreted carefully instead of only reporting the result.
