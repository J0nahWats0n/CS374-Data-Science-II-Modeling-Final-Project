# CS374-Data-Science-II-Modeling-Final-Project

In this project, I am utilzing machine learning modeling techniques to find out what contributes to the sale price of a home, based on the data available in the spreadsheet "miami-housing.csv"

The dataset can be found here: https://www.kaggle.com/datasets/deepcontractor/miami-housing-dataset
This dataset contains information on 13,932 single family homes in Miami, FL.
There are 17 columns describing the single-family homes.

RUNNING THE CODE:
The code is in final_project.ipynb
For running my code, all of the installs and imports are included in the first two code cells.
Also, the code assumes that you have the miami_housing.csv file in a folder named 'data'
In my case, I had the data folder and my .ipnyb file inside of my main project folder, and then the .csv file inside of data.

RESULTS:
I ran this data through both a Random Forest (RF) Regressor model and an XGBoost (XGB) Regressor.
I developed the code so that both models could try many iterations using different number of estimators, number of layers, etc and provide me with the best iteration.
The RF model resulted in 91.1% accuracy, $44,762 in MAE, and a runtime of 94 seconds.
The XGB model resulted in 93.1% accuracy, $42,700 in MAE, and a runtime of 12 seconds.

Looking at the XGB model, which performed better in every way I tracked...
Total living area (~27%) and structure quality (~23%) covered nearly 50% of the variance explained by the model.
Distance to subcenter, city center, ocean, and value of special features all accounted for around 5-10% each.

My main recommendations in this project are to attempt to get information on number of bedrooms and number of bedrooms to increase predictive power.
Additionally, when looking at what a real estate firm could do with what's currently available, they should be prioritizing properties with large total living area and strong structural integrity, also paying attention to special features in the house, and distance to city center, sub center, and ocean.
