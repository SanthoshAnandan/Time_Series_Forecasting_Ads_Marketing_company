
# Wikipedia Page Views Forecasting

## Project Overview

This project focuses on analyzing and forecasting daily Wikipedia page views using time series forecasting techniques. The objective is to predict future page traffic across different languages and regions to help businesses optimize digital advertising placements.

## Problem Statement

The dataset contains daily view counts for approximately **145,000 Wikipedia pages**. The goal is to analyze historical traffic patterns and forecast page views for the next **550 days**.

Key objectives:
- Analyze page-view patterns across languages and regions.
- Identify trends, seasonality, and unusual traffic variations.
- Understand the impact of campaigns and significant events.
- Build and compare time series forecasting models.
- Develop a reusable forecasting pipeline.

## Dataset Description

Two CSV files are provided:

### 1. `train_1_only 9k_rows.csv`
- Contains historical daily Wikipedia page views.
- Each row represents a Wikipedia article.
- Each column represents a date, with values indicating daily visits.
- Page names contain information about article name, language, access type, and access origin.

### 2. `Exog_Campaign_eng.csv`
- Contains campaign and significant event information for English Wikipedia pages.
- `1` indicates a campaign/event and `0` indicates no campaign/event.
- Used as an exogenous variable in the SARIMAX model.

## Approach and Methodology

1. **Data Preprocessing:** Load datasets, handle missing values, extract page attributes (language, access type, access origin), and reshape data for time series analysis.

2. **Exploratory Data Analysis:** Analyze page-view trends, distributions, language-wise patterns, and visualize traffic variations.

3. **Stationarity Analysis:** Perform the Augmented Dickey-Fuller (ADF) test, time series decomposition, and differencing.

4. **ACF & PACF Analysis:** Examine autocorrelation plots to identify suitable model parameters.

5. **Model Building:**
   - **ARIMA:** Forecast future views using historical patterns.
   - **SARIMAX:** Incorporate campaign information as an exogenous variable.
   - **Facebook Prophet:** Capture trends and seasonal patterns.

6. **Model Optimization:** Experiment with different parameter combinations and compare model performance.

7. **Evaluation:** Evaluate forecasts using Mean Absolute Percentage Error (MAPE). Previous batches achieved approximately 4–8% MAPE.

8. **Forecasting Pipeline:** Develop reusable functions to preprocess, train, forecast, and evaluate multiple time series.


