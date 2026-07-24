# Week 3 Statistics & Probability Insight Summary

## Overview

This summary presents the key insights from the Week 3 Statistics and Probability analysis using the cleaned Titanic and House Prices datasets from Week 1–2. The analysis focused on descriptive statistics, probability distributions, hypothesis testing, and the difference between correlation and causation.

## Dataset 1: Titanic Dataset

### Descriptive Statistics

The Titanic dataset contains 891 passenger records and 12 columns. Key numerical variables analysed included `Age`, `Fare`, `Survived`, and `Pclass`.

The average passenger age was approximately 29.36 years, while the median age was 28 years. This suggests that most passengers were young or middle-aged adults. The youngest passenger was 0.42 years old and the oldest was 80 years old.

The average fare was approximately 32.20, while the median fare was 14.45. This shows that fare values were not evenly distributed. Some passengers paid much higher fares, which increased the mean. This suggests that the fare distribution was skewed.

The overall survival rate was approximately 38.38%, meaning that fewer than half of the passengers in the dataset survived.

### Probability Findings

The probability of survival differed strongly across passenger groups.

Female passengers had a survival probability of approximately 74.20%, while male passengers had a survival probability of approximately 18.89%. This shows a clear difference in survival outcomes by sex.

Survival also differed by passenger class. First-class passengers had a survival probability of approximately 62.96%, second-class passengers had a survival probability of approximately 47.28%, and third-class passengers had a survival probability of approximately 24.24%. This suggests that passenger class was associated with survival outcomes.

### Hypothesis Testing

A chi-square test was used to test whether there was a statistically significant relationship between `Sex` and `Survived`.

The p-value was approximately 1.20e-58, which is far below 0.05. Therefore, the null hypothesis was rejected.

This means that sex and survival appear to be statistically related in the Titanic dataset. However, this does not mean that sex alone caused survival outcomes. Other factors such as passenger class, access to lifeboats, cabin location, evacuation procedures, and social context may also have influenced survival.

### Correlation Findings

The correlation analysis showed that `Pclass`, `Fare`, and `CabinKnown` were associated with survival. `Pclass` had a negative correlation with survival, which means that passengers in lower numerical classes, especially first class, were more likely to survive. `Fare` and `CabinKnown` had positive correlations with survival.

However, correlation does not prove causation. A variable may be associated with survival without directly causing it. For example, higher fare may be linked to better passenger class or cabin access, but fare itself may not directly cause survival.

## Dataset 2: House Prices Dataset

### Descriptive Statistics

The House Prices dataset contains 545 property records and 15 columns. Key numerical variables analysed included `price`, `area`, `bedrooms`, `bathrooms`, `stories`, and `parking`.

The average house price was approximately 4,766,729, while the median house price was 4,340,000. Since the mean is higher than the median, this suggests that the price distribution is skewed by higher-priced houses.

The average property area was approximately 5,150.54, while the median area was 4,600. This also suggests some variation in property sizes, with some large properties increasing the mean.

Most houses had around 3 bedrooms, 1 bathroom, and 2 stories. Parking ranged from 0 to 3 spaces.

### Probability Findings

The probability analysis showed that approximately 31.56% of houses had air conditioning, while approximately 68.44% did not.

The analysis also showed that approximately 23.49% of houses were located in a preferred area, while approximately 76.51% were not located in a preferred area.

These probabilities help describe the distribution of important housing features in the dataset.

### Hypothesis Testing

An independent samples t-test was used to test whether there was a statistically significant difference in average house prices between houses with air conditioning and houses without air conditioning.

The average price of houses with air conditioning was approximately 6,013,220.58. The average price of houses without air conditioning was approximately 4,191,939.68.

The p-value was approximately 2.80e-22, which is far below 0.05. Therefore, the null hypothesis was rejected.

This suggests that there is a statistically significant difference in average house prices between houses with and without air conditioning. Houses with air conditioning had a higher average price in this dataset.

### Correlation Findings

The strongest positive correlations with house price included `area`, `bathrooms`, `airconditioning`, `stories`, `parking`, and `bedrooms`.

The correlation between `area` and `price` was approximately 0.536, suggesting that larger houses tended to have higher prices. The correlation between `bathrooms` and `price` was approximately 0.518, suggesting that houses with more bathrooms also tended to have higher prices.

However, these relationships should not be interpreted as direct causation. For example, larger area is associated with higher price, but price may also be influenced by location, condition, demand, property type, and other market factors not fully captured in the dataset.

## Overall Key Insights

The Titanic analysis showed that survival outcomes differed across sex and passenger class. The chi-square test confirmed that sex and survival were statistically related in the dataset.

The House Prices analysis showed that property features such as area, bathrooms, air conditioning, stories, parking, and bedrooms were associated with house price. The t-test showed a statistically significant difference in average price between houses with and without air conditioning.

Across both datasets, the most important lesson was that statistical analysis helps move beyond basic observation. Descriptive statistics summarise the data, probability analysis explains group patterns, hypothesis testing checks whether differences are statistically meaningful, and correlation analysis identifies relationships between variables.

## Conclusion

This Week 3 analysis strengthened my understanding of statistics and probability in data science. I learned how to calculate descriptive statistics, interpret distributions, compare probabilities, perform hypothesis testing, and explain why correlation does not automatically mean causation.

These concepts are important because machine learning models should not be built blindly. Before modelling, a data scientist needs to understand the data, identify patterns, test assumptions, and recognise the limits of what the data can prove.
