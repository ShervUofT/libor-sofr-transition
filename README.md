# The LIBOR–SOFR Transition: Interest Rate Derivatives Pricing, Hedging and Model Risk

## Overview

This project investigates the quantitative implications of the transition from the London Interbank Offered Rate (LIBOR) to the Secured Overnight Financing Rate (SOFR), with an emphasis on interest rate derivatives valuation, yield curve modelling, basis risk and hedging effectiveness.

Using historical interest rate data from April 2018 to January 2022, the project develops a computational framework to compare the behaviour of LIBOR- and SOFR-linked financial instruments and evaluate the challenges associated with benchmark reform.

## Research Objectives

- Examine the statistical properties of LIBOR and SOFR, including volatility, correlation and spread dynamics.
- Investigate the implications of benchmark transition for yield curve construction and discounting.
- Compare the valuation of interest rate swaps, swaptions, caps and floors.
- Quantify interest rate sensitivities and LIBOR–SOFR basis risk.
- Evaluate dynamic hedging effectiveness through Monte Carlo simulation.
- Identify model risk arising from historical volatility estimation.

## Data

The analysis uses 934 matched daily observations between April 3, 2018 and January 21, 2022.

The underlying datasets include:

- Secured Overnight Financing Rate (SOFR).
- U.S. Treasury yields across maturities ranging from three months to 30 years.
- Federal Funds Rate.
- TED spread.

Historical three-month LIBOR is reconstructed using the three-month Treasury rate and TED spread.

## Methodology

### 1. Exploratory Data Analysis

- Historical interest rate and spread analysis.
- Descriptive statistics and autocorrelation.
- Rolling realized volatility and correlation.
- Distributional analysis of basis spreads and daily spread changes.

### 2. Yield Curve Modelling

- Nelson–Siegel parametric yield curve estimation.
- Construction of illustrative LIBOR and SOFR discounting frameworks.
- Analysis of discount factors across different interest rate environments.
- Comparison of single-curve and multi-curve pricing concepts using proxy curves.

### 3. Interest Rate Derivatives Pricing

- Par swap rate calculation across maturities from one to ten years.
- Mark-to-market valuation of five-year interest rate swaps.
- Swaption pricing using a Hull–White one-factor model formulation.
- Interest rate cap and floor pricing using Black's model.
- Historical volatility reconstruction using a 63-day rolling estimation window.

### 4. Risk Sensitivities and Basis Risk

- DV01 estimation through finite-difference calculations.
- Vega estimation for interest rate caps.
- Historical LIBOR–SOFR basis spread analysis.
- Basis swap P&L simulation under alternative spread assumptions.
- Linear regression analysis of the relationship between benchmark rates.

### 5. Monte Carlo Simulation and Hedging

- Mean-reverting Gaussian short-rate simulations.
- Historical parameter estimation.
- Generation of 2,000 interest rate paths over 252 trading days.
- Dynamic DV01-based hedging of interest rate swap exposures.
- Comparison of hedged and unhedged P&L distributions.
- Evaluation of 95% Value at Risk (VaR) and Conditional Value at Risk (CVaR).

## Key Results

### Benchmark Rate Comparison

| Metric | Result |
|---|---:|
| LIBOR–SOFR correlation | 0.9682 |
| Average basis spread | 25.18 bps |
| Basis spread standard deviation | 27.00 bps |
| Benchmark regression R² | 0.9374 |

Despite their strong historical correlation, LIBOR and SOFR exhibit meaningful differences in volatility and basis spread dynamics, demonstrating the importance of accounting for benchmark-specific risk.

### Simulated Hedging Effectiveness

| Risk Metric | LIBOR | SOFR |
|---|---:|---:|
| Unhedged P&L standard deviation | $17,612 | $103,137 |
| Hedged P&L standard deviation | $269 | $7,164 |
| Reduction in P&L volatility | 98.5% | 93.1% |
| Unhedged 95% CVaR loss | $62,098 | $138,092 |
| Hedged 95% CVaR loss | $961 | $24,920 |

Within the simulation framework, dynamic DV01-based hedging substantially reduces P&L volatility and downside risk for both benchmarks. The SOFR simulation exhibits greater residual risk under the specified model and calibration assumptions.

## Technologies

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Jupyter Notebook

## Repository Structure

```text
libor-sofr-transition/
├── data/
├── Libor-SOFR-Transition.ipynb
└── README.md
```

## Reproducing the Analysis

Install the required Python libraries:

```bash
pip install numpy pandas scipy matplotlib jupyter
```

Place the required historical interest rate datasets in the `data/` directory and execute the Jupyter notebook sequentially.

## Limitations and Future Research

The analysis uses simplified pricing frameworks and historically reconstructed volatility rather than directly observable market-implied volatility surfaces. The yield curves are constructed using Treasury-based proxies rather than fully bootstrapped market swap and OIS curves.

Potential extensions include:

- Full SOFR OIS discount curve bootstrapping.
- Separate projection and discount curve construction.
- Hull–White calibration to market-implied swaption volatility.
- SABR volatility smile calibration.
- GARCH and HAR-RV volatility forecasting.
- Kalman filtering for short-rate parameter estimation.
- Key-rate duration and multi-factor hedging.
- Incorporation of transaction costs and liquidity constraints.
- Out-of-sample validation of hedging strategies.

## Author

**Shervin Nayebzadeh**

M.S. Mathematical Finance & Financial Technology, Boston University

Research interests include quantitative finance, fixed-income modelling, derivatives pricing, systematic investing and financial risk management.

[LinkedIn](https://www.linkedin.com/in/shervin-nayebzadeh-6b8372155/) | [GitHub](https://github.com/ShervUofT)
