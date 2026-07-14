# House Prices Dataset Insight Summary

## Overview

This summary presents the key findings from the data cleaning and exploratory data analysis conducted on the House Prices dataset. The purpose of the analysis was to understand the structure of the dataset, identify data quality issues, explore patterns in house prices, and prepare the data for future machine learning work.

## Data Quality Findings

The House Prices dataset contains 545 rows and 13 columns. Each row represents one house, while each column represents a house-related feature.

The dataset includes numerical variables such as:

- `price`
- `area`
- `bedrooms`
- `bathrooms`
- `stories`
- `parking`

It also includes categorical variables such as:

- `mainroad`
- `guestroom`
- `basement`
- `hotwaterheating`
- `airconditioning`
- `prefarea`
- `furnishingstatus`

No missing values were found in the dataset. No duplicate rows were found.

## Cleaning Decisions

The dataset did not require missing-value imputation or duplicate removal. However, cleaning was still performed to prepare the data for analysis and future modelling.

The following cleaning decisions were applied:

- A copy of the original dataset was created to preserve the raw data.
- Categorical text values were standardised by removing extra spaces and converting text to lowercase.
- Binary yes/no columns were encoded as `1` and `0`.
- The `furnishingstatus` column was one-hot encoded because it contains more than two categories.
- The cleaned dataset was exported as `house_prices_cleaned.csv`.

## Key EDA Insights

The exploratory analysis showed that house prices vary widely across the dataset. Prices range from 1,750,000 to 13,300,000, with a median price of 4,340,000.

The distribution of house prices is right-skewed, meaning that most houses fall within the lower to middle price range, while a smaller number of houses are much more expensive.

Area appears to be one of the most important numerical features. The correlation between `area` and `price` is approximately 0.536, suggesting that larger houses generally tend to have higher prices.

Bathrooms also appear important, with a correlation of approximately 0.518 with price. Houses with more bathrooms generally tend to have higher prices.

Other numerical features such as `stories`, `parking`, and `bedrooms` also show positive relationships with price.

Categorical features also appear to influence price. Houses with air conditioning, preferred-area status, and furnished status tend to show higher prices than houses without those features.

## Important Features for Future Modelling

Based on the exploratory analysis, the following features appear important for future price prediction:

- `area`
- `bathrooms`
- `stories`
- `parking`
- `bedrooms`
- `airconditioning`
- `prefarea`
- `furnishingstatus`

## Conclusion

The House Prices dataset was inspected, cleaned, and explored successfully. The dataset had no missing values and no duplicate rows, so cleaning focused on standardising and encoding categorical features. The exploratory analysis identified several property-related variables that appear to influence house prices. The cleaned dataset can now be used for future statistical analysis or machine learning tasks.
