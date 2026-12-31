# BMW (`BMW.DE`) Stock Price Time Series Analysis & 2027 Forecast

An end-to-end univariate econometric time series pipeline analyzing **26 years of BMW (`BMW.DE`) historical stock data (2000–2026)** to forecast monthly closing prices for **2027**. Built interactively inside Jupyter Notebook using **Gemini Flash** via custom `%%py` AI cell magics alongside strict econometric validation.

---

## 📊 Key Results & Methodology

1. **Data Extraction & Resampling**
   - Pulled daily `BMW.DE` closing prices (`2000-01-01` to `2026-12-29`) via `yfinance` (6,897 trading days).
   - Resampled to **month-end closing prices** (`resample('ME').last()`) to align the data frequency with the 12-month 2027 forecast horizon.

2. **Variance Stabilization & Stationarity Testing**
   - Split data chronologically (90% training / 10% testing) prior to transformations to prevent data leakage.
   - Applied natural log transformation (`np.log`) to stabilize compounding variance, followed by first-order differencing (`d = 1`).
   - Confirmed stationarity via **ADF** (`p = 0.0000`) and **KPSS** (`p = 0.1000`) tests.

3. **Order Selection & Residual Diagnostics**
   - Inspected **ACF/PACF** plots and ran an **AIC/BIC grid search** to select **`ARIMA(2, 1, 0)` with drift (`trend='t'`)**.
   - Validated residual white noise via the **Ljung-Box test** (`p = 0.9712 > 0.05` on daily fit; `p = 0.9949` on monthly fit).

4. **Out-of-Sample Validation (Static vs. Walk-Forward)**
   - **Static Multi-Year Forecast:** 49.36% MAPE (€33.29 MAE) due to multi-year compounding drift blindness.
   - **Walk-Forward (Rolling 1-Month-Ahead) Validation:** Dropped out-of-sample error to **6.43% MAPE** (**€4.53 MAE** / **€5.80 RMSE**), reaching the classic univariate random-walk floor.

5. **2027 Production Forecast**
   - Refitted `ARIMA(2, 1, 0)` with drift on 100% of the 2000–2026 monthly log-price series to forecast **Jan–Dec 2027** (rising from **€62.76** in Jan 2027 to **€66.57** in Dec 2027) with 95% confidence intervals.

---

## 🛠️ Tech Stack
- **Language:** Python 3.13
- **Econometrics & Stats:** `statsmodels` (`ARIMA`, `adfuller`, `kpss`, `acorr_ljungbox`), `scikit-learn`
- **Data & Visualization:** `yfinance`, `pandas`, `numpy`, `matplotlib`
- **AI Workflow:** Jupyter Notebook with custom `%%py` magic powered by **Gemini Flash**

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com<your-username>/<your-repo-name>.git
   ```
2. Install dependencies:
   ```bash
   pip install yfinance pandas numpy matplotlib statsmodels scikit-learn jupyter-ai
   ```
3. Set your Gemini API key as an environment variable (never hardcode it in the notebook):
   ```bash
   export GEMINI_API_KEY="your_api_key_here"
   ```
4. Open the `.ipynb` notebook in Jupyter and run the cells sequentially.

## © License & Copyright
Copyright © 2026 Arijit. All Rights Reserved.

This repository is shared publicly for viewing and portfolio evaluation purposes only. No part of this code, notebook, or analysis may be copied, modified, distributed, or reused without explicit written permission from the author.

