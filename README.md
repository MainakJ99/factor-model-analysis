# Factor Model Analysis of US Mega-Cap Stocks

This project explores how well standard asset pricing models explain the returns of large US stocks between 2012 and 2026.

I used:
- CAPM
- Fama-French 3 Factor
- Carhart 4 Factor
- Fama-French 5 Factor models

The analysis includes:
- HAC/Newey-West corrected regressions
- residual diagnostics
- model comparison using AIC/BIC
- alpha significance testing
- equal-weight portfolio analysis

The goal was not just to run factor regressions, but to check whether the results actually hold up statistically after accounting for heteroskedasticity, autocorrelation, and model complexity.

## Main Takeaway

After applying HAC-adjusted inference, none of the individual stocks showed statistically significant alpha under the FF5 model.

The equal-weight portfolio did show a positive and statistically significant alpha (~6% annualized), but this likely comes from:
1. diversification reducing variance, and
2. survivorship/selection bias since the universe consists of successful mega-cap firms from 2026.

So while some stocks show large raw alpha estimates, the evidence for persistent “unexplained” outperformance becomes much weaker once standard errors and model specification are handled properly.

## Stocks Analyzed

- AAPL
- MSFT
- GOOGL
- META
- JPM
- JNJ
- XOM
- WMT
- Equal-weight portfolio

## Data Sources

- Kenneth French Data Library
- yfinance

Monthly data was used from:
- June 2012 → January 2026

## Methodology

| Component | Choice |
|---|---|
| Frequency | Monthly |
| Estimation | OLS with Newey-West HAC errors |
| HAC lags | 6 |
| Models | CAPM, FF3, Carhart, FF5 |
| Diagnostics | Breusch-Pagan, Ljung-Box, Jarque-Bera |
| Model selection | AIC, BIC, Adjusted R² |

I used HAC standard errors because plain OLS assumptions are usually unrealistic for equity return data. Monthly returns often show volatility clustering and changing variance over time.

BIC was used as the primary selection metric since it penalizes unnecessary complexity more aggressively than AIC.

## Some Interesting Observations

### 1. FF5 generally captures the return structure reasonably well

For most assets, Ljung-Box tests failed to reject residual autocorrelation, which suggests the models are not missing large serial patterns.

However, heteroskedasticity still appeared in some cyclical names like:
- JPM
- XOM

### 2. Factor explanatory power varies a lot across stocks

Some firms behaved like classic factor-driven stocks:
- MSFT
- JPM
- XOM

Others were much more idiosyncratic:
- META
- WMT

META was especially difficult for FF5 to explain consistently.

### 3. Momentum was less useful than expected

The Carhart momentum factor improved fit slightly for a few assets, but not enough to consistently justify the additional parameter cost under BIC.

### 4. Large alpha estimates do not automatically imply significance

Several stocks showed fairly large annualized alpha estimates, but the HAC-adjusted standard errors were also large.

That means the null hypothesis of zero alpha could not be rejected for any individual stock under FF5.

This was one of the main conclusions of the project.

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

## Limitations

A few important caveats:

- The stock universe is survivorship-biased.
- The sample period includes unusual macro regimes (COVID, zero-rate era, 2022 drawdown).
- Residuals are not perfectly normal.
- Analysis is monthly only.
- Factor loadings may not be stable through time.

## Future Improvements

Some extensions I would like to add later:
- rolling-window factor estimation
- GRS joint alpha testing
- out-of-sample validation
- factor contribution decomposition
- survivorship-bias-free universe expansion

## References

- Fama & French (1993)
- Fama & French (2015)
- Carhart (1997)
- Newey & West (1987)
- Gibbons, Ross & Shanken (1989)

---

Author: Mainak Jana

GitHub Repository: https://github.com/MainakJ99/factor-model-analysis