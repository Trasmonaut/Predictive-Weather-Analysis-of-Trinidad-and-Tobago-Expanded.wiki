# Predictive Weather Analysis of Trinidad and Tobago Expanded

***
# Description:
 An expansion of the inital COMP 3610-Big Data Repository done as a group project for COMP 3610 at the University of the West Indies. This is my personal changes and improvments to it outside the inital scope of the project. 

# Overview
A predictive weather model for Trinidad and Tobago using historical weather data and XGBoost. Historical weather data was fed in on 16 reigions of Trinidad and Tobago into an XGBOOST model to predict what the future weather given a date and reigon might be in Trinidad and Tobago, based off what is was historically.This proejct allows persons to have a refrence of what the weather in future might be, down to specific features/aspects for a given date. This would facilitate better planning of daily activies further in the future.

This data is used to train the model to predict the following for the different regions of Trinidad and Tobago:

Max Actual Temp C
Min Actual Temp C
Average Actual Temp C
Max Relative Temp C
Min Relative Temp C
Average Relative Temp C
Dew Point C
Humidity %
WindSpeed MPH
Cloud Cover %
Visibiltiy Miles
Precipiation mm
This was done for the following regions

San Juan-Laventille
Point Fortin
Penal-Debe
Digeo Martin
Crown Point (Tobago)
Talparo-Couva-Tabaquite
Chaguanas
Arima
Piaco-Tunapuna
Siparia
Scarbrough (Tobago)
Sangre Grande
San Fernado
Rio Claro-Mayaro
Princes Town
Port of Spain
Data Source - Visual Crossing's Historical Weather data for Trinidad and Tobago

***

# XGBoost and Weather Prediction
This app uses XGBoost to make it's predictions, through Chained Multiouput Regression, where the output from one model is used to influence the output of the one that follows it. The result is a model with an average of 98.47% accuracy, on Time Series data for Trinidad and Tobago.

# Weather Prediction app - TTWeatherPredict
These models were used to form the back end of a website, where users can input a date and location in Trinidad and Tobago, and be output with a prediction of the weather on that given date.

![Homepage](https://github.com/Trasmonaut/Predictive-Weather-Analysis-of-Trinidad-and-Tobago-Expanded/blob/ded3f3a522db9c11160c9d897bb30ab979621fd7/Github%20Images/hero.png)