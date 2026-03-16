# DAV Assignment 1 - BIOCON Stock Time Series Analysis

## Student Details
- **Name:** Mulla Huzaifa Sufyan
- **UIN:** 231A017
- **Stock Assigned:** BIOCON
- **Course:** Data Analytics and Visualization (CSC601)
- **Class:** TE AI&DS (2025-26), Semester VI
- **College:** Rizvi College of Engineering

## Dataset
- **Source:** National Stock Exchange of India (NSE) - Historical Data
- **Link:** https://www.nseindia.com/report-detail/eq_security
- **Period:** 17 March 2025 – 13 March 2026
- **Total Records:** 247 trading days
- **Features Used:** Date, Close Price

## Tasks Performed
1. Data Preprocessing
2. ARIMA Model Implementation
3. Future Price Prediction (30 days)
4. Result Interpretation

## Results & Visualizations

### Closing Price Trend
![Trend](outputs/biocon_closing_trend.png)

### ACF & PACF Plots
![ACF PACF](outputs/biocon_acf_pacf.png)

### ARIMA Model: Actual vs Predicted
![ARIMA](outputs/biocon_arima_eval.png)

### 30-Day Forecast
![Forecast](outputs/biocon_forecast.png)

## Summary of Findings
- The ADF test confirmed the series was **non-stationary** (ADF Statistic: -2.21, 
  p-value: 0.20 > 0.05), requiring first differencing (d=1) to achieve stationarity.
- ACF and PACF plots confirmed optimal parameters **p=1, q=1**, giving **ARIMA(1,1,1)**.
- The model achieved **RMSE: 14.53** and **MAE: 12.11**, indicating a moderate fit 
  typical for volatile stock price prediction.
- The AR coefficient (0.9359) close to 1 confirms strong price momentum in the series.
- Based on the 30-day forecast, BIOCON stock shows a **mildly upward to stable** trend, 
  continuing its recovery from ~₹323 to ~₹395 over the analysis period.
- BIOCON being a biopharmaceutical company, its price is influenced by drug approvals, 
  biosimilar pipeline performance, and quarterly earnings — factors not captured by ARIMA.

## AI Ethics & Responsible Usage Declaration
Included as `AI_Ethics_Declaration.pdf` in this repository.