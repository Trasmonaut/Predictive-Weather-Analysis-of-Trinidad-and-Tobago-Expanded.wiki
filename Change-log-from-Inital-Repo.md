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




