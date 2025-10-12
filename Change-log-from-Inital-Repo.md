# Changelog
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


