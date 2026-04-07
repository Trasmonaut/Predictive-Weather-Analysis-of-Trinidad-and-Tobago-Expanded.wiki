# Changelog
***

## TT Weather Predict has been updated [Version 0.3.01]

### Changelog:
 - Updated Training dataset to refelct missing data, from March 4th 2025 to April 6th 2026.
-  Rewrote data collection method to allow for automation of colllection, processing and merging of data sets, allowing it to easily be appended unto old dataset for expanding training
-  Reordered data processing order for multioutput regression to increase accuracy
-  Reworked model training and hyper paramaters to allow for optimal model:
    model = xgb.XGBRegressor(
    n_estimators=3500,
    max_depth=6,
    eta=0.03,
    learning_rate=0.03,
    subsample=0.8,
)
-  Introduced SHAP analysis for weather models for further insight
-  Updated models used on website 

### Model Changes:
-  Models were optimized for new changes to hyperparamaters with the new version of XGBoost Regression. This resulted in an average MAE decrease of 30-60%
-  Overall weather prediction accuracy was increased from 96.86 to 98.03%

[Date 07/04/26]
***
## Expanded DataCleaner to include multiple categories originally excluded from the inital prediction alogirthms that we deemed unncessary. These include:
* Wind Direction (0-360 degrees)
* Sea Level Pressure (mb)
* Solar Radiation (W/m2)
* Solar Energy (MJ/m2)
* Sunrise Time (seconds)
* Sunset Time (seconds)


Missing values for Precipiation, Solar Energy, Solar Radiation, Sea Level Pressure were replaced by the day's average. Example if July 13th 2000 was missing, data from July 13th 2001-2025 would be used to find the average to backfill the missing day. This intrun would cause that data to air towards the daily average as opposed to being likely to predict outliers.

[Date 13/05/2025]
***

## Made the code actually decent:
* Rewrote Data Cleaner completely to read all csvs from directory and output them to a new directory (Report Directory). Data is now cleaned in batches and makes it easier. Automatically merges all csvs into Cleaned Data.csv
* Generates a report file with all the results from the Cleaned Data, and stores it in report.txt
* Created a new Data Visualzation.ipynb file, which has a series of generated graphs and diagrams based on the Cleaned Data.csv.
* Used heatmap generated from Visualzations to create 5 new orders for training targets, and Trained unique models based on each of them, resulting in an increase of accuracy to 97.66%, while including new data such as sunrise/sunset, etc.
* Web app rewritten to temporarily use the model with highest accuracy.

[Date 1/08/2025]
***

## Initial Deployment on Render
* Ran code through an optimizer for web code to create the best perfromance for a production environment.
* Deployed on Render at https://tt-weather-predict.onrender.com/
* Added project to resume
* Completly redesigned the UI to fit into a respnonsive and modern UI 

[Date 1/10/2025]


