# CS374-Data-Science-II-Modeling-Final-Project

In this project, I am utilzing machine learning modeling techniques to find out what contributes to the sale price of a home, based on the data available in the spreadsheet "miami-housing.csv"

The dataset can be found here: https://www.kaggle.com/datasets/deepcontractor/miami-housing-dataset
This dataset contains information on 13,932 single family homes in Miami, FL.
There are 17 columns describing the single-family homes.

For running my code, all of the installs and imports are included in the first code cells.
Also, the code assumes that you have the miami_housing.csv file in a folder named 'data'

As of writing this on March 28, I have tested both a Random Forest Regressor model and an XGBoost Regressor model to try to identify what predicts home sale prices.
XGBoost Regressor outperformed Random Forest Regressor in every way, and so I am looking to now improve and optimize this model's performance, which is curretly sitting at ~92% accuracy.
