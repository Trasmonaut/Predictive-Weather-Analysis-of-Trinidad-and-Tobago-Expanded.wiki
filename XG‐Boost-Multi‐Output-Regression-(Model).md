# A deep dive into how the model works from a fundamental level

***


# Overview

This projects uses XGBoost machine learning prediction model to make all forecasting and predictions used in this web application. It uses time series data (Data structrued by time, example day of year, year, month of year. etc) to create non-linear progressions across multiple seemingly unrelated colums to create a relationship amongst features, which can be used to predict weather data.

### Glossary

* Time Series Data-
* Regression -
* Model-
* MAE
* RSME


# Model Architecture

## Why XGBoost was choosen

The most important decision in creating a data sceince project that relies on a predictive model, is to chose the appropriate model. Different models specalize in different applications, making it important to chose the appropriate model for your applications. Multiple models were initally considered for this application, including ARMA, ARIMA, LSTM, RIDGE REGRESSION.

### LSTM (Long-Short Term Memory)

One of the more popular models for Time Series prediction, which is why this was initally considered for this project. Best for detecting extreme weather events & long-term forecasts:

* ✅ Handles complex, non-linear weather patterns.
* ✅ Captures long-term dependencies in time series.
* ❌ Computationally expensive, slow training.
* ❌ Requires large datasets to generalize well.


### ARMA / ARIMA (AutoRegressive Integrated Moving Average)

Another very popular model for prediction of Time Series data. ARMA is sepcalized for stationary datasets, while ARIMA is taylored for Non-Stationary datasets. As a result, ARIMA would be more appropriate than ARMA for this application. Best for short-term temperature predictions when trends are stable:

* ✅ Good for univariate time-series forecasting.
* ✅ Works well with non-stationary data.
* ✅ Simple to implement for continuous trends.
* ❌ Cannot handle multiple weather variables.
* ❌ Assumes linear relationships.
* ❌ Struggles with sudden weather changes.

### XGBoost (Extreme Gradient Boosting)

A weather prediction model that captures non linear trends across multiple categories, allowing to observe seemingly unmatched trends, and how they can affect another variable. Best for short-to-medium-term forecasts & extreme weather classification:

* ✅ Handles multiple variables efficiently.
* ✅ Works well with missing/noisy data.
* ✅ Fast training with GPU support.
* ✅ Captures non-linear interactions.
* ❌ Can be overkill for purely time-series forecasting.
* ❌ Requires feature engineering for time-series data.

### Ridge Regression

Ridge was never seriously considered for this project, as the way it makes predictions and calcuations are way to simple for this applciation. Rather it was done as, "What would happen if we try this," as opposed to actually being considered for this project. Best for basic weather predictions when relationships are mostly linear:

* ✅ Fast and simple.
* ✅ Handles multicollinearity well.
* ✅ Prevents overfitting with regularization.

* ❌ Assumes linear relationships.
* ❌ Struggles with sudden weather anomalies.
* ❌ Limited capability for complex interactions.


After comparing and contrasting the pros and cons of each model, difficulty in implementation, and other factors which might affect the implementation of the projects, XGBOOST was choosen. RIDGE was never considered as a final model, only as a,"I wonder what would happen." LSTM may have resulted in higher accuracy, but required a larger dataset than what I used. While potentially it can be done with the existing dataset, it may have resulted in less accuracy, and was not a risk we wanted to take given our timeframe. ARIM/ARIMA while generally are good for this applciation, XGBOOST are typically considered better for this application, and thus XGBOOST was choosen over it.

## Chained-Multioutput vs Single Model Regression

`core_features = ['location_encoded', 'dayofweek', 'dayofyear', 'month', 'year']` - Input features used in prediction
`targed_features=['avgtemp c','tempmax c','tempmin c', feelslikemax c','feelslikemin c','avgfeelsliketemp c',','feelslikemax c','feelslikemin c','avgfeelsliketemp c','humidity','dewpoint c', 'precipcover','precip','cloudcover','sealevelpressure','solarradiation','solarenergy','sunrise','sunset','visibility','windspeed','winddir']` - Predicated results Features

When this project was in its early stages of creation, we attempted to only use a single weather XGB model to predict all 16+ categories of weather features. While this did work, since it later features relied on the relationships between themselves and the other features, it resulted in a model that signiciantly underfitted, often predicting temperature 5 -10 degrees C lower than actual temperature. This simple method had a MAE of 1.9896150080248702, and RSME of 3.5887129371050115. Seeing these very insufficent and horrible results, a change needed to be made.

<img width="1489" height="489" alt="image" src="https://github.com/user-attachments/assets/1e0c8f25-3c6a-4d92-a835-e6988fa49e93" />
