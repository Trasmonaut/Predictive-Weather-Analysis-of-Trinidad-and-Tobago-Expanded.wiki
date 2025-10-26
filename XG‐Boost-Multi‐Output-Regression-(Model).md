# A deep dive into how the model works from a fundamental level

***


# Overview

This projects uses XGBoost machine learning prediction model to make all forecasting and predictions used in this web application. It uses time series data (Data structrued by time, example day of year, year, month of year. etc) to create non-linear progressions across multiple seemingly unrelated colums to create a relationship amongst features, which can be used to predict weather data.

### Glossary

* Time Series Data-
* Regression -
* Model-


# Model Architecture

## Why XGBoost was choosen

The most important decision in creating a data sceince project that relies on a predictive model, is to chose the appropriate model. Different models specalize in different applications, making it important to chose the appropriate model for your applications. Multiple models were initally considered for this application, including ARMA, ARIMA, LSTM, RIDGE REGRESSION.

### LSTM (Long-Short Term Memory)

One of the more popular models for Time Series prediction, which is why this was initally considered for this project. Best for detecting extreme weather events & long-term forecasts:
Pros:
* ✅ Handles complex, non-linear weather patterns.
* ✅ Captures long-term dependencies in time series.
Cons:
* ❌ Computationally expensive, slow training.
* ❌ Requires large datasets to generalize well.


### ARMA / ARIMA (AutoRegressive Integrated Moving Average)

Another very popular model for prediction of Time Series data. ARMA is sepcalized for stationary datasets, while ARIMA is taylored for Non-Stationary datasets. As a result, ARIMA would be more appropriate than ARMA for this application. Best for short-term temperature predictions when trends are stable:
Pros:
* ✅ Good for univariate time-series forecasting.
* ✅ Works well with non-stationary data.
* ✅ Simple to implement for continuous trends.
Cons:
* ❌ Cannot handle multiple weather variables.
* ❌ Assumes linear relationships.
* ❌ Struggles with sudden weather changes.

### XGBoost (Extreme Gradient Boosting)

A weather prediction model that captures non linear trends across multiple categories, allowing to observe seemingly unmatched trends, and how they can affect another variable. Best for short-to-medium-term forecasts & extreme weather classification:
Pros:
* ✅ Handles multiple variables efficiently.
* ✅ Works well with missing/noisy data.
* ✅ Fast training with GPU support.
* ✅ Captures non-linear interactions.
Cons:
* ❌ Can be overkill for purely time-series forecasting.
* ❌ Requires feature engineering for time-series data.
