# Real Estate — House Price Index Prediction (Time Series)

Time series analysis and forecasting of the Canadian House Price Index using weekly macroeconomic data. Models compared: ETS, ARIMA, SARIMA, and ARIMAX with exogenous economic variables.

Published report: [RPubs](https://rpubs.com/khala1391/1377582) · Video walkthrough: [YouTube](https://www.youtube.com/watch?v=_H_DCNGjhYw)

---

## Overview

| Component | Description |
| --- | --- |
| **Target Variable** | House Price Index (weekly frequency) |
| **Exogenous Variables** | Wage, Cement, Energy, Lumber, Metal indices |
| **Train / Test Split** | Last 104 weeks (2 years) held out as test |
| **Best Model** | ARIMA(0,1,2) — Test MAPE 2.131%, RMSE 2.986 |

---

## Models Compared

| Model | Test MAPE | Test RMSE |
| --- | --- | --- |
| ETS(A,A,N) — Holt's linear trend | 2.628% | 3.695 |
| **ARIMA(0,1,2)** ✅ Best | **2.131%** | **2.986** |
| SARIMA(0,1,1)(0,0,1)\[52\] | 2.801% | 3.937 |
| ARIMAX(2,1,2) + Energy | 2.142% | 2.971 |

---

## Tech Stack

- **Language:** R
- **Report:** Quarto (`.qmd`) — rendered via RStudio
- **Key Packages:** `forecast`, `TSA`, `tseries`, `vars`, `lmtest`, `zoo`, `lubridate`, `tswge`, `nlme`, `car`, `combinat`

---

## Dataset

Weekly consolidated data (`weekly_consolidated_data.csv`) with the following variables:

| Variable | Description |
| --- | --- |
| `REF_DATE` | Week reference date |
| `HOUSE_PRICE_IDX` | House Price Index (target) |
| `Wage` | Wage index |
| `Cement` | Cement price index |
| `Energy` | Energy price index |
| `Lumber` | Lumber price index |
| `Metal` | Metal price index |

Data is not included in this repository — place `weekly_consolidated_data.csv` in the `data/` folder.

---

## Project Structure

```text
├── analysis/
│   └── RealEstate_Quarto_Final.qmd   # Main Quarto analysis document
├── data/                              # Not tracked — place CSV here
│   └── weekly_consolidated_data.csv
├── .gitattributes
├── .gitignore
└── README.md
```

---

## Setup

### Requirements

- [R](https://cran.r-project.org/) ≥ 4.3
- [RStudio](https://posit.co/download/rstudio-desktop/) (recommended) or [Quarto CLI](https://quarto.org/docs/get-started/)

### Install R Packages

```r
install.packages(c(
  "tidyverse", "TSA", "tseries", "lubridate",
  "forecast", "car", "nlme", "vars", "lmtest",
  "tswge", "zoo", "combinat"
))
```

### Run

1. Place `weekly_consolidated_data.csv` in the `data/` folder
2. Open `analysis/RealEstate_Quarto_Final.qmd` in RStudio
3. Click **Render** (or run `quarto render analysis/RealEstate_Quarto_Final.qmd` from terminal)

---

## Modeling Pipeline

```text
Weekly Data (data/weekly_consolidated_data.csv)
    │
    ├── EDA
    │   ├── BoxCox transformation check (λ ≈ 1 → no transform needed)
    │   ├── ADF test (stationary → suitable for ARIMA)
    │   ├── ACF / PACF / Periodogram
    │   └── Granger causality → select Energy, Wage, Metal as exogenous
    │
    ├── Univariate Models
    │   ├── ETS(A,A,N)               — Holt's linear trend, ignores seasonality
    │   ├── ARIMA(0,1,2)  ✅ Best    — grid search p∈[0,3], q∈[0,3], d=1
    │   └── SARIMA(0,1,1)(0,0,1)\[52\] — auto.arima with seasonal component
    │
    └── Multivariate Models
        └── ARIMAX(2,1,2) + Energy   — auto.arima with exogenous regressor
```

---

## Key Result

ARIMA(0,1,2) forecasts the House Price Index to rise from **114.34** (end of 2024) to **115.14** (end of 2025), representing a **+0.7% year-over-year increase**.

---

## Author

Yuttapong M. — [linkedin.com/in/yuttapong-m](https://www.linkedin.com/in/yuttapong-m/)
