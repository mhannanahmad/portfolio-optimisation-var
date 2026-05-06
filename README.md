# Portfolio Optimisation and Value-at-Risk

A Python/Jupyter implementation of modern portfolio theory applied to a multi-asset universe of equities, a bond ETF, and a synthetic savings account. Built as part of my MSc FinTech & Policy coursework at the University of Surrey.

---

## What This Project Does

The notebook walks through a full quantitative portfolio construction and risk management workflow:

1. **Data collection** - 10 years of adjusted close prices via `yfinance`, with DAX converted from EUR to USD using live FX data
2. **Log return analysis** - normalised price trends, daily volatility plots
3. **Portfolio metrics** - expected returns, standard deviation, Sharpe Ratio using a live 10-Year Treasury yield from the FRED API
4. **Monte Carlo simulation** - 10,000 randomly weighted portfolios mapped on a risk-return plane
5. **Portfolio optimisation** - SLSQP solver for two optimal portfolios:
   - Maximum Sharpe Ratio (Portfolio 1)
   - Minimum Variance (Portfolio 2)
6. **Efficient Frontier** - constrained minimisation across a range of target returns
7. **Capital Market Line & Tangency Portfolio** - spline approximation of the frontier + root-finding for the super-efficient portfolio
8. **Value-at-Risk** - Monte Carlo VaR at 95% and 99% confidence using GARCH(1,1) conditional volatility

---

## Asset Universe

| Asset | Ticker | Currency |
|---|---|---|
| Google | GOOGL | USD |
| Amazon | AMZN | USD |
| Tesla | TSLA | USD |
| Goldman Sachs | GS | USD |
| DAX Index | ^GDAXI | EUR → converted to USD |
| Vanguard Intl Bond ETF | BNDX | USD |
| Synthetic Savings Account | — | 3.5% p.a. |

---

## Key Technical Choices

**Adjusted Close vs Close:** Adjusted prices account for dividends and splits - using raw Close would underweight high-dividend assets in the optimisation.

**Absolute value normalisation:** Random portfolio weights are normalised via `weights /= np.sum(np.abs(weights))` rather than direct sum, allowing exploration of long/short positions in the feasibility space.

**SLSQP optimiser:** Sequential Least Squares Quadratic Programming - a gradient-based method that handles equality and inequality constraints efficiently for this non-linear optimisation problem. Bounds are set to [0, 0.5] per asset to prevent excessive concentration.

**GARCH(1,1) for VaR:** Captures volatility clustering in financial returns, a key limitation of the standard variance-covariance (normality assumption) approach. GARCH conditional volatility is fed into a geometric Brownian motion simulation to generate realistic return paths.

---

## Setup

```bash
pip install pandas numpy matplotlib yfinance scipy statsmodels fredapi arch
```

You'll need a free FRED API key from [https://fred.stlouisfed.org/docs/api/api_key.html](https://fred.stlouisfed.org/docs/api/api_key.html). Replace the placeholder in Section 3.1:

```python
FRED_API_KEY = 'YOUR_FRED_API_KEY_HERE'
```

---

## Running the Notebook

```bash
jupyter notebook portfolio_optimisation_var.ipynb
```

Run cells sequentially. All sections are self-contained and annotated with the theory behind each step.

---

## Skills Demonstrated

- Financial data wrangling with `yfinance` and `fredapi`
- Log return calculation and covariance matrix construction
- Constrained optimisation with `scipy.optimize` (SLSQP)
- Spline interpolation and root-finding for the Capital Market Line
- GARCH(1,1) fitting with the `arch` library
- Monte Carlo simulation (Geometric Brownian Motion)
- Data visualisation with `matplotlib`

---

## Background

This project was completed as part of my **MSc FinTech & Policy** at the University of Surrey (2024-25), where my major was Data Analytics. The coursework combined material from Risk Management and Financial Modelling modules.

---

## References

- Baldridge, R., & Curry, B. (2024). *Understanding The Sharpe Ratio*. Forbes Advisor.
- Dias, F. S. (n.d.). *Quadratic Programming Applied to Modern Portfolio Selection*. USP Brazil.
- O'Connell, R. (2023). *Value at Risk (VaR) using the Monte Carlo Method* [Video tutorial].
- Tamplin, T. (n.d.). *Tangency Portfolio*. Finance Strategists.
- SciPy Documentation. *scipy.optimize.minimize*.
