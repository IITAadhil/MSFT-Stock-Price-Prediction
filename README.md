# MSFT-Stock-Price-Prediction
Microsoft (MSFT) Stock Price Prediction Using Linear Regression and Random Forest

1. Project Overview

This project focuses on predicting the next trading day's adjusted closing price of Microsoft Corporation (MSFT) using historical stock market data and machine learning techniques. The project explores technical indicators and compares the predictive performance of Linear Regression and Random Forest models against a baseline persistence model.

2. Dataset

The historical stock market data was obtained from Yahoo Finance using the yfinance Python library.

Company: Microsoft Corporation

Ticker: MSFT

Data period: 1 January 2021 – 31 December 2025

Data frequency: Daily

Main variables: Adjusted closing price and trading volume

The dataset is available in the data folder.

3. Methodology

The project follows these main stages:

Historical stock-price data collection and inspection.

Data cleaning and preprocessing.

Technical indicator calculation.

Creation of the next-trading-day prediction target.

Chronological training and testing split.

Development and evaluation of machine learning models.

Comparison of model performance.

Technical Indicators

The following indicators were calculated:

Moving Average (MA20)

Exponential Moving Average (EMA20)

Moving Average (MA50)

Relative Strength Index (RSI14)

Prediction Models

Linear Regression

Random Forest Regressor

Baseline Persistence Model

An 80% training and 20% testing split was used, maintaining the chronological order of the observations. The Random Forest model used a random state of 42.

4. Model Evaluation

The models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE) and R-squared (R²).

Model

MAE

RMSE

R²

Baseline

4.4777

6.5200

0.9835

Linear Regression

11.4699

15.2265

0.9098

Random Forest

42.6961

51.0077

-0.0122

The baseline persistence model achieved the best predictive performance on the test dataset. Linear Regression performed better than Random Forest, while Random Forest produced a negative R² score.

6. Tools and Technologies

Python

Google Colab

Pandas

NumPy

Matplotlib

yfinance

Scikit-learn

7. How to Run the Project

Open the Jupyter notebook located in the notebooks folder.

Open the notebook using Google Colab.

Install the required Python libraries if they are not already available.

Upload or load the historical dataset from the data folder.

Run the notebook cells in sequential order to reproduce the analysis, predictions and visualisations.

8. Project Limitations

The analysis uses historical stock market information and technical indicators. Stock prices are influenced by various factors that are not included in this project, such as economic conditions, company announcements and market sentiment. Therefore, the predictions should not be considered guaranteed future stock prices or investment recommendations.
