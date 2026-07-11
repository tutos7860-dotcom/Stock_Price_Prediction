# 📈 Stock Price Prediction Using Linear Regression

## Overview

This project predicts the closing price of Tesla (TSLA) stock using the
**Linear Regression** algorithm. Historical stock data is downloaded
directly from Yahoo Finance using the `yfinance` library.

## Objectives

-   Download real-world stock data
-   Perform data preprocessing
-   Explore and visualize stock trends
-   Train a Linear Regression model
-   Predict closing prices
-   Evaluate model performance

## Technologies Used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Scikit-learn
-   yfinance

## Project Structure

``` text
Stock_Price_Prediction/
├── Professional_Stock_Price_Prediction.ipynb
├── README.md
├── requirements.txt
```

## Dataset

Historical Tesla (TSLA) stock prices downloaded automatically from Yahoo
Finance.

## Machine Learning Model

**Algorithm:** Linear Regression

**Features** - Open - High - Low - Volume - 20-Day Moving Average -
50-Day Moving Average

**Target** - Close Price

## Evaluation Metrics

-   Mean Absolute Error (MAE)
-   Mean Squared Error (MSE)
-   Root Mean Squared Error (RMSE)
-   R² Score

## Visualizations

-   Closing Price Trend
-   Opening Price Trend
-   Trading Volume
-   Histogram
-   Box Plot
-   Correlation Heatmap
-   Actual vs Predicted Plot
-   Residual Distribution

## How to Run

``` bash
pip install -r requirements.txt
jupyter notebook
```

Open **Professional_Stock_Price_Prediction.ipynb** and run all cells.

## Future Scope

-   Random Forest
-   XGBoost
-   LSTM
-   Real-time prediction dashboard

## Author

MIANDZE OLOA CHARBEL ARCHANGE

Minor Project -- Corizo Machine Learning Training
