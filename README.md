# 📊 Time Series Forecasting of U.S. Total Bank Credit (TOTBKCR)

## 📌 Project Overview
This project performs a **comprehensive statistical and econometric analysis** of over **50 years of weekly U.S. Total Bank Credit (TOTBKCR)** data obtained from the Federal Reserve Economic Data (FRED).  
The goal is to **analyze trends, detect volatility patterns, and forecast future values** using a combination of **ARIMA** (trend modeling) and **EGARCH** (volatility modeling) techniques.

---

## 🛠 Key Steps & Methodology

### 1️⃣ Data Collection & Preparation
- **Source:** [FRED - U.S. Total Bank Credit (TOTBKCR)](https://fred.stlouisfed.org/series/TOTBKCR)  
- **Time Range:** 1973–2025 (weekly data)  
- Minimal missing values handled via interpolation.

### 2️⃣ Exploratory Data Analysis
- Visualized long-term trends and short-term fluctuations.
- Identified non-stationarity through statistical tests.

### 3️⃣ Statistical Testing
- **ADF Test** – Checked for unit roots (stationarity)
- **KPSS Test** – Confirmed results from ADF
- **ACF/PACF** – Guided ARIMA order selection
- **Ljung-Box Test** – Verified absence of autocorrelation in residuals
- **ARCH Test** – Detected volatility clustering

### 4️⃣ Modeling
- **ARIMA** – Modeled underlying trend and seasonal structure
- **EGARCH** (with *t* & *skew-t* distributions) – Captured time-varying volatility
- Validated using statistical diagnostics and forecast evaluation metrics

### 5️⃣ Results
- Achieved **~0.83% MAPE**, indicating extremely high forecast accuracy
- Residuals passed Ljung-Box autocorrelation tests
- Volatility patterns successfully modeled with EGARCH

---

## 📈 Results Summary

| Metric        | Value   |
|--------------|--------|
| **RMSE**     | 180.01 |
| **MAE**      | 149.77 |
| **MAPE**     | 0.83%  |

**Interpretation:** On average, forecasts deviate by less than 1% from actual values, which is exceptional for financial time series.  
**Visual Outcome:** Forecast plots show alignment with both trend and volatility.

---

## 📦 Technologies & Libraries Used
- **Python**
- `pandas`, `numpy` – Data manipulation
- `statsmodels` – ARIMA, statistical tests
- `arch` – EGARCH volatility modeling
- `matplotlib`, `seaborn` – Visualization
- `scipy` – Statistical computations

---

## 📚 Learning & Insights
- ARIMA captures trends well but underestimates volatility.
- EGARCH improves forecast realism by modeling time-varying variance.
- Statistical diagnostics prevent overfitting and false confidence.

---

## 🚀 Future Work
- Incorporate macroeconomic variables (FEDFUNDS, CPI, UNRATE, etc.) for **multivariate modeling**
- Explore **hybrid models** (ARIMA+XGBoost, ARIMA+LSTM) for non-linear patterns
- Test **seasonal decomposition** and **regime-switching volatility models**

---

## 👨‍💻 Author
Sahil Singh
