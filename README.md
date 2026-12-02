# Infosys (INFY.NS) Volatility Modeling & Monte Carlo Price Forecasting (EGARCH)

## Overview

This project analyzes 10 years of historical stock price data for **Infosys Limited (`INFY.NS`)** using an **Exponential Generalized Autoregressive Conditional Heteroskedasticity (EGARCH)** model. By capturing asymmetric volatility (the leverage effect) and high volatility persistence, the notebook projects 30-day forward volatility and runs a **10,000-path Monte Carlo simulation** to forecast potential future stock price trajectories.

---

## Key Features

* **Automated Data Retrieval:** Fetches 10 years of daily closing prices (`2016-12-01` to `2026-12-01`, $N = 2,470$ trading days) directly from Yahoo Finance via `yfinance`.
* **Asymmetric Volatility Modeling:** Fits an **EGARCH(1, 1, 1)** model using the `arch` library to capture both volatility clustering and the leverage effect.
* **Dynamic Monte Carlo Simulation:** Runs 10,000 simulations over a 30-day horizon, combining Geometric Brownian Motion (GBM) with time-varying simulated EGARCH volatility.
* **Dark-Themed Visualizations:** Generates a 3-panel comparative dashboard displaying historical realized vs. conditional volatility, simulated price paths, and projected volatility.

---

## Model Summary & Key Findings

The **Constant Mean - EGARCH(1, 1, 1)** model (assuming a Normal distribution) was fitted to daily percentage returns via Maximum Likelihood Estimation:

| Parameter | Coefficient | Std. Error | $t$-Statistic | $p$-Value | Interpretation |
| :--- | :---: | :---: | :---: | :---: | :--- |
| $\mu$ | `0.0856` | `0.0310` | `2.763` | `0.0057` | Statistically significant positive daily mean return. |
| $\omega$ | `0.0535` | `0.0228` | `2.343` | `0.0191` | Baseline log-variance constant. |
| $\alpha_1$ | `0.1371` | `0.0463` | `2.964` | `0.0030` | Significant reaction of volatility to market shocks. |
| $\gamma_1$ | `-0.0555` | `0.0220` | `-2.525` | `0.0116` | **Leverage Effect:** Negative shocks increase volatility more than positive shocks of the same magnitude. |
| $\beta_1$ | `0.9552` | `0.0206` | `46.418` | `0.0000` | **High Persistence:** Volatility shocks decay slowly over time. |

* **Log-Likelihood:** `-4701.92`
* **AIC:** `9413.85` | **BIC:** `9442.91`

---

## Methodology

1. **Return Calculation:**
   Daily percentage returns are computed for the EGARCH model, while daily log returns are used to estimate the historical drift ($\mu_{\text{log}}$).
2. **EGARCH Volatility Forecasting:**
   The fitted EGARCH(1, 1, 1) model forecasts conditional variance 30 days ahead using `method="simulation"` across 10,000 paths.
3. **EGARCH-Adjusted Price Simulation:**
   Starting from the last observed closing price ($S_0 = 1184.40$), each simulated price path evolves according to:
   $$S_i = S_{i-1} \cdot \exp\left(\left(\mu_{\text{log}} - \frac{1}{2}\sigma_i^2\right) + \sigma_i Z_i\right)$$
   where $\sigma_i$ is the simulated daily volatility at step $i$ and $Z_i \sim \mathcal{N}(0, 1)$.

---

## Visualizations

The notebook outputs a 3-panel dark-themed visualization:

1. **Realized vs. EGARCH Volatility (10 Years):** Compares absolute daily returns against the EGARCH conditional volatility estimate.
2. **EGARCH-Adjusted Price Prediction:** Plots 1,000 simulated 30-day price trajectories alongside the expected average price path.
3. **30-Day Projected Volatility:** Displays 1,000 simulated volatility paths and the expected mean volatility path.
