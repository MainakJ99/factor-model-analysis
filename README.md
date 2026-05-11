# Factor Model Analysis of US Mega-Cap Equity Returns

An empirical finance project analyzing whether the returns of major US stocks can be explained by standard asset pricing factors or whether they exhibit statistically significant alpha.

The project compares:
- CAPM
- Fama-French 3-Factor Model (FF3)
- Carhart 4-Factor Model
- Fama-French 5-Factor Model (FF5)

using robust econometric techniques including:
- Newey-West HAC standard errors
- residual diagnostics
- model selection with AIC/BIC
- alpha significance testing

Repository: https://github.com/MainakJ99/factor-model-analysis

---

## Project Objective

A common mistake in retail-level factor analysis is treating large positive alpha estimates as proof of stock-picking skill or market inefficiency without checking whether the estimates are statistically reliable.

This project focuses on a more careful question:

> After controlling for known equity risk factors and correcting for statistical issues in financial time series, do these mega-cap stocks still exhibit significant alpha?

The analysis emphasizes:
- robust statistical inference,
- econometric diagnostics,
- and interpretation of factor exposures rather than pure prediction.

---

## Stocks Analyzed

The study uses monthly returns for:

- AAPL
- MSFT
- GOOGL
- META
- JPM
- JNJ
- XOM
- WMT

along with an equal-weight portfolio constructed from the same universe.

Sample period:
- June 2012 – January 2026

The start date is constrained by META's IPO history.

---

## Data Sources

### Return Data
- `yfinance`
- Adjusted close prices resampled to month-end

### Factor Data
- Kenneth French Data Library
- Fama-French 5 Factors
- Carhart Momentum Factor

---

## Methodology

| Component | Implementation |
|---|---|
| Frequency | Monthly |
| Regression Method | OLS |
| Inference Correction | Newey-West HAC |
| HAC Lags | 6 |
| Models Compared | CAPM, FF3, Carhart, FF5 |
| Diagnostics | Breusch-Pagan, Ljung-Box, Jarque-Bera |
| Model Selection | AIC, BIC, Adjusted R² |

### Why HAC Standard Errors?

Financial return series often violate classical OLS assumptions because:
- volatility changes over time,
- residuals may be serially correlated,
- shocks cluster during stressed market periods.

Using Newey-West HAC corrections produces more reliable:
- standard errors,
- t-statistics,
- and p-values.

This prevents overstating statistical significance.

---

## Residual Diagnostics

The project performs diagnostic testing on regression residuals for every specification.

### Breusch-Pagan Test
Checks for heteroskedasticity (changing variance).

### Ljung-Box Test
Checks for residual autocorrelation across multiple lags.

### Jarque-Bera Test
Checks whether residuals are approximately normally distributed.

These diagnostics help evaluate whether the assumptions behind regression inference are reasonable.

---

## Key Findings

### 1. Most apparent alpha weakens after robust inference

Several stocks show large raw alpha estimates under simpler specifications, but statistical significance declines after:
- expanding factor controls,
- and applying HAC-adjusted standard errors.

Under FF5:
- none of the individual stocks exhibit statistically significant alpha at the 5% level.

---

### 2. The equal-weight portfolio retains positive alpha

The equal-weight portfolio shows statistically significant positive alpha under FF5.

However, this likely reflects:
- diversification reducing variance,
- and survivorship/selection bias from using successful mega-cap firms as of 2026.

---

### 3. Factor explanatory power differs across firms

Some stocks are strongly explained by standard factors:
- MSFT
- JPM
- XOM

Others remain more idiosyncratic:
- META
- WMT

META in particular appears less compatible with traditional FF-style factor structure.

---

### 4. Additional factors do not always improve the model

Although FF5 often improves in-sample fit, BIC frequently prefers simpler specifications when additional parameters do not justify their complexity.

Momentum factors were generally not preferred under BIC.

---

## Repository Structure

```text
factor-model-analysis/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_ff5_hac_comparison.ipynb
│   └── 02_diagnostics_and_model_comparison.ipynb
└── reports/
    └── figures/
```

---

## Running the Project

```bash
git clone https://github.com/MainakJ99/factor-model-analysis.git

cd factor-model-analysis

python -m venv venv

# Linux / Mac
source venv/bin/activate

# Windows
venv\Scripts\activate

pip install -r requirements.txt

jupyter notebook notebooks/
```

The notebooks are self-contained and fetch data directly from online sources.

---

## Main Libraries Used

- pandas
- numpy
- statsmodels
- scipy
- matplotlib
- yfinance

---

## Limitations

A few important limitations should be noted:

- The stock universe is survivorship-biased.
- Monthly data limits sample size (~164 observations).
- Factor loadings may vary across market regimes.
- Residuals are not perfectly normal.
- The analysis is explanatory rather than predictive.

---

## Possible Extensions

Some natural next steps include:

- Rolling-window factor estimation
- GARCH-based conditional volatility models
- Out-of-sample testing
- GRS joint alpha testing
- Regime-switching analysis
- Expansion to a survivorship-bias-free universe

---

## References

- Fama, E. F., & French, K. R. (1993)
- Fama, E. F., & French, K. R. (2015)
- Carhart, M. M. (1997)
- Newey, W. K., & West, K. D. (1987)
- Gibbons, Ross, & Shanken (1989)

---

## Author

Mainak Jana

GitHub: https://github.com/MainakJ99/factor-model-analysis