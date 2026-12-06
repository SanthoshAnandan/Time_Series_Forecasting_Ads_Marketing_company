# Time Series Forecasting

## Project Overview
This project uses **Time Series Forecasting** techniques to predict the Wikipedia page views for future dates for a marketing company.

## Approach
- Analyze historical Wikipedia page traffic.
- Identify trends and seasonal patterns across languages and regions.
- Understand the impact of advertising campaigns and significant events.
- Forecast future page views using time-series models.
- Support data-driven advertising placement decisions.

## Dataset Description

**1. training_data.csv**
- Contains daily page views for 1000s of Wikipedia articles.
- Each row represents an article, and each column represents a date.
- Page names contain language, access type, and access origin information.

**2. Exog_Campaign_eng.csv**
- Contains campaign/event information for English Wikipedia pages.
- `1` indicates a campaign or significant event; `0` indicates otherwise.
- Used as an exogenous variable in forecasting.

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Analyze dataset structure, missing values, and page-view distributions.
- Extract language, access type, and access origin.
- Visualize traffic patterns and identify trends.

### 2. Data Preprocessing
- Convert dates into datetime format.
- Reshape data into time-series format.
- Handle missing values and prepare individual time series.

### 3. Stationarity Analysis
- Perform Augmented Dickey-Fuller (ADF) test.
- Apply time-series decomposition.
- Use differencing to achieve stationarity.

### 4. ACF & PACF Analysis
- Examine autocorrelation and partial autocorrelation.
- Identify suitable ARIMA parameters.

### 5. Model Building
- **ARIMA:** Forecasting using historical observations and errors.
- **SARIMAX:** Incorporates seasonal patterns and campaign information.
- **Facebook Prophet:** Captures trends, seasonality, and event effects.

### 6. Model Evaluation
- Tune model parameters.
- Compare actual and predicted values.
- Evaluate performance using Mean Absolute Percentage Error (MAPE).
