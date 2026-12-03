# Nifty 50 Dividend Yield vs. Real Log Returns (Nov 2008 – Present)

An empirical replication and extension examining the relationship between **dividend yield** and **real stock returns** for the Indian equity market (**Nifty 50**) from **November 2008 to date**, inspired by **Campbell and Shiller (1998)**, *"Valuation Ratios and the Long-Run Stock Market Outlook"*.

---

## Reference & Theoretical Context

* **Reference Paper:** Campbell, John Y., and Robert J. Shiller. *"Valuation Ratios and the Long-Run Stock Market Outlook."* *The Journal of Portfolio Management*, Winter 1998, pp. 11–26.
* **Core Premise:** If valuation ratios (such as dividend-price / dividend yield) fluctuate within a stationary historical range rather than drifting indefinitely or remaining permanently at extremes, extreme valuation levels must forecast future movements in cash flows (dividends), future prices/returns, or both. Campbell and Shiller highlight both short-horizon noise, longer-horizon predictability, and econometric pitfalls such as overlapping observations and small-sample/regressor biases.

---

## Empirical Scope & Specification

* **Market:** Nifty 50 (Indian equity market)
* **Sample Window:** November 2008 – Present
* **Specifications Evaluated:**
  1. **Monthly Real Log Return vs. Dividend Yield (`%`)**
  2. **60-Month (5-Year) Rolling Log Return vs. 60-Month Rolling Dividend Yield (`%`)**

---

## Key Empirical Results

### 1. 60-Month Rolling OLS Regression & Sample Statistics

Ordinary Least Squares (OLS) regression of **60-month rolling log return ($y$)** on **60-month rolling dividend yield in percent ($x$)**:

$$\hat{y} = 0.038732 - 0.026405\,x$$

| Metric | Value | Notes / Interpretation |
| :--- | :---: | :--- |
| **Observations (`n_obs`)** | `158` | 60-month rolling observations |
| **Slope (`slope`)** | `-0.026405` | `SE = 0.004255`, `t = -6.206334`, `p = 0.000000` |
| **Intercept (`intercept`)** | `0.038732` | `SE = 0.005548`, `t = 6.980849`, `p = 0.000000` |
| **R-squared (`r_squared`)** | `0.198020` | ~19.80% in-sample variance explained |
| **Adjusted R-squared (`adj_r_squared`)** | `0.192879` | ~19.29% adjusted |
| **Pearson Correlation (`pearson_r`)** | `-0.444994` | Moderate negative linear association |
| **Residual Std. Error (`residual_std_err`)** | `0.002859` | Standard error of regression residuals |
| **Sum of Squares (`ss_reg` / `ss_res` / `ss_tot`)** | `0.000315` / `0.001276` / `0.001591` | `SS_reg + SS_res = SS_tot` |
| **Mean Dividend Yield (`x_mean`)** | `1.303003%` | `SD = 0.053640%`, Range: `[1.219125%, 1.429242%]` |
| **Mean Rolling Return (`y_mean`)** | `0.004326` | `SD = 0.003183`, Range: `[-0.003951, 0.012875]` |
| **Fitted Value at Mean X (`y_at_x_mean`)** | `0.004326` | Matches sample mean `y_mean` |

### 2. Monthly Real Log Return vs. Dividend Yield

* **Fitted OLS Line:** $y = 0.0339 - 0.0235\,x$
* **Mean Dividend Yield:** `1.3120%`
* **Intersection / Mean-Yield Implied Return:** `0.0031`
* **Takeaway:** At the monthly frequency, return dispersion is substantially wider relative to the shallow negative slope, consistent with short-run return noise dominating high-frequency regressions.

---

## Methodological & Econometric Notes

1. **Overlapping Horizons:** Rolling 60-month windows overlap across adjacent periods, inducing serial correlation in regression errors; standard inference should be interpreted alongside HAC / Newey-West or simulation-based checks noted by Campbell and Shiller (1998).
2. **Data & Deflation Conventions:** Ensure consistent alignment between index price levels, dividend yield definitions, and inflation/price deflators used to compute *real* returns across the full sample window.
3. **Sample Regime:** The post-November 2008 window begins around the Global Financial Crisis and spans modern Indian market structure, institutional participation, and payout/buyback dynamics.

---


This repository is for empirical research and educational replication purposes only and does not constitute investment advice.
