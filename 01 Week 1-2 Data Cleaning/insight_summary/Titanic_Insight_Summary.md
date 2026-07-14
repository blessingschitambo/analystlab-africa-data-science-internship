# Titanic Dataset Insight Summary

## Overview

This summary presents the key findings from the data cleaning and exploratory data analysis conducted on the Titanic dataset. The purpose of the analysis was to understand the structure of the dataset, identify missing values and duplicates, explore survival-related patterns, and prepare the data for future machine learning work.

## Data Quality Findings

The Titanic dataset contains passenger-level information such as passenger class, name, sex, age, ticket details, fare, cabin, embarkation point, and survival status.

The main data quality issue identified was missing data. Missing values were found in the following columns:

- `Age`: 177 missing values
- `Cabin`: 687 missing values
- `Embarked`: 2 missing values

The `Cabin` column had the highest proportion of missing data, with approximately 77.10% of its values missing. The `Age` column had approximately 19.87% missing values, while `Embarked` had only about 0.22% missing values.

No duplicate rows were found in the dataset.

## Cleaning Decisions

Different cleaning strategies were applied based on the type of variable and the extent of missing data.

- Missing values in `Age` were filled using the median age because `Age` is a numerical variable and the median is less affected by extreme values than the mean.
- Missing values in `Embarked` were filled using the most common embarkation point because only two values were missing.
- A new feature called `CabinKnown` was created to indicate whether cabin information was available.
- The original `Cabin` column was removed because it had a very high percentage of missing values.
- No duplicate rows were removed because none were found.

## Key EDA Insights

The analysis showed that more passengers did not survive than survived.

Survival appeared to differ by sex. Female passengers showed stronger survival outcomes compared with male passengers.

Passenger class also appeared to be related to survival. Passengers in higher classes appeared to have better survival outcomes than passengers in lower classes.

Fare may also be related to survival, possibly because fare is connected to passenger class. Passengers who paid higher fares may have had better survival outcomes.

The features that appear most relevant for future modelling include:

- `Sex`
- `Pclass`
- `Age`
- `Fare`
- `CabinKnown`
- `Embarked`

## Conclusion

The Titanic dataset was cleaned and explored successfully. Missing values were handled, duplicate rows were checked, and a new feature was created from the `Cabin` column. The exploratory analysis identified important survival-related patterns across sex, passenger class, age, fare, and cabin availability. The cleaned dataset can now be used for future statistical analysis or machine learning tasks.