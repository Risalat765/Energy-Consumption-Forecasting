# ST1511 CA2 – Part B: Energy Consumption Forecasting

**Author:** Risalat Masrafi  
**Admin No:** P2508290  
**Class:** DAAA/FT/1B/04

---

## Project Overview
This project implements a rigorous time-series machine learning pipeline to forecast 60 months (5 years) of energy consumption for **Electricity, Gas, and Water**. By utilizing the **Statsmodels** library, the analysis transitions from simple baseline estimates to high-precision seasonal models. 

The goal is to provide a data-driven foundation for utility providers to optimize infrastructure maintenance, manage budgetary allocations, and ensure resource availability through **2028**.

## Dataset Description
The analysis is performed on `CA2-Energy-Consumption-Data.csv`, consisting of monthly observations from 1990 to 2023.
* **Electricity Consumption (MWh):** Historically stable with consistent, repeating seasonal patterns.
* **Gas Consumption (tons):** Highly sensitive to seasonal climate shifts with significant variance.
* **Water Consumption (tons):** Exhibits complex seasonal behavior requiring detailed transformation.

## Time-Series Methodology
1. **Stationarity Testing:** Conducted **Augmented Dickey-Fuller (ADF)** tests to identify trends and determine necessary differencing.
2. **Seasonal Decomposition:** Analyzed the underlying Trend, Seasonality, and Residuals for each resource.
3. **Model Selection:**
    * Implemented **SARIMA (Seasonal AutoRegressive Integrated Moving Average)** to capture both local trends and annual cycles.
    * Developed a **Baseline (Naive) Model** for performance benchmarking.
4. **Hyperparameter Optimization:** * Conducted an exhaustive grid search to find the optimal `(p, d, q)x(P, D, Q, s)` parameters for each utility.
    * Validated models using **90% Confidence Intervals** to account for "worst-case" scenario risks.
5. **Evaluation:** Measured accuracy using **MAPE (Mean Absolute Percentage Error)** and **RMSE** against a 2018–2023 test period.

## Getting Started

### Prerequisites
Install the necessary Python stack:
```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn