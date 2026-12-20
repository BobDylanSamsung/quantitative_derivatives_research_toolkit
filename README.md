# Quantitative Derivatives Research Toolkit

[![CI](https://github.com/BobDylanSamsung/quantitative_derivatives_research_toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/BobDylanSamsung/quantitative_derivatives_research_toolkit/actions/workflows/ci.yml)

A Python toolkit for pricing European options with Black-Scholes-Merton, a Cox-Ross-Rubinstein binomial tree and Monte Carlo simulation, including analytical Greeks and a Brent-method implied-volatility solver. The reports in `reports/` study convergence and variance of the numerical methods and calibrate the model against a fixed SPY option-chain snapshot.

## What's implemented

- **Black-Scholes-Merton pricing** for European calls and puts with a continuous dividend yield (`src/derivative_pricing/pricing/black_scholes_model.py`).
- **Cox-Ross-Rubinstein binomial tree** for European calls and puts, with configurable step count and a dividend-adjusted risk-neutral probability (`src/derivative_pricing/pricing/cox_ross_rubinstein_model.py`).
- **Monte Carlo pricing** with seeded random draws, sample-mean price, standard error and a normal-approximation confidence interval (`src/derivative_pricing/pricing/monte_carlo_model.py`).
- **Analytical Greeks** delta, gamma, vega, theta and rho for Black-Scholes, with vega and rho per one percentage point and theta per calendar day (`src/derivative_pricing/greeks/greeks.py`).
- **Implied-volatility solver** using Brent's method, with input validation, no-arbitrage price-bound checks and convergence diagnostics (`src/derivative_pricing/calibration/implied_volatility.py`).
- **Option-chain utilities** to select target expirations, download and snapshot Yahoo Finance quotes through `yfinance`, filter quotes by liquidity and moneyness, and calibrate the chain (`src/derivative_pricing/calibration/option_chain.py`, `scripts/download_option_chain.py`).
- **Experiment helpers** for CRR convergence analysis and Monte Carlo variance, coverage and required-simulation studies (`src/derivative_pricing/utils/`).
- **Test suite** of 120 pytest tests covering pricing models, Greeks, dividends, implied volatility and Monte Carlo behaviour.

## Key findings

- **SPY implied-volatility calibration.** On a fixed 18 July 2026 snapshot of 892 SPY quotes, 378 quotes (42.4%) passed the filters and all 378 calibrated successfully. Mean implied volatility was 0.185832 versus 0.189335 from Yahoo Finance, with a median absolute difference of 0.010519 and RMSE of 0.023741.
- **Implied-volatility skew.** All three expirations showed a clear downside skew: implied volatility was around 15-17% near the forward and approached 40% at the lowest retained 27-day strikes, compared with roughly 30% at 90 days and 27-28% at 181 days on the downside. The skew flattened with maturity, and one constant volatility could not reproduce the cross-section of prices.
- **Put-call parity.** Across 135 matched call-put pairs the median absolute parity error was $0.607573; the longest maturity had the largest median error at $1.658747.
- **CRR convergence.** CRR prices approached the Black-Scholes benchmark as the number of steps increased, with odd-even oscillation. At 500 steps the absolute errors were 0.00005259 (ITM), 0.00399844 (ATM) and 0.00077510 (OTM), and the fitted convergence orders ranged from 0.9515 to 1.0741, close to first order.
- **Monte Carlo variance.** Across 1,350 repeated pricing runs, empirical estimator variance decreased at fitted slopes of -1.02 to -1.05 (theory: -1) and mean standard error at slopes of -0.497 to -0.499 (theory: -0.5). Average 95% confidence-interval coverage was 94-96%, except 80% for the OTM option at 100 simulations. A follow-up precision test reached a $0.01 confidence-interval half-width at 14.5 million (ITM), 8.5 million (ATM) and 3.0 million (OTM) simulations.

## Figures

![OTM SPY implied-volatility smiles against log-forward moneyness for 27, 90 and 181 days to expiry](docs/images/Pasted%20image%2020260718172219.png)

*Figure 3 of `reports/spy_market_calibration_report.md`: OTM SPY implied-volatility smiles against log-forward moneyness for the 27-, 90- and 181-day expirations.*

![Monte Carlo 95% confidence-interval half-width against simulation count](docs/images/mc_precision_convergence.png)

*Monte Carlo 95% confidence-interval half-width against simulation count for ITM, ATM and OTM calls, from `reports/monte_carlo/monte_carlo_variance_rerun.ipynb`.*

## Installation and usage

Requires Python 3.13 or later and [uv](https://docs.astral.sh/uv/).

```sh
git clone https://github.com/BobDylanSamsung/quantitative_derivatives_research_toolkit.git
cd quantitative_derivatives_research_toolkit
uv sync
```

Example:

```python
from derivative_pricing.calibration.implied_volatility import ImpliedVolatilitySolver
from derivative_pricing.models.market import CalibrationMarketData, MarketData
from derivative_pricing.models.options import EuropeanOption, OptionType
from derivative_pricing.pricing.black_scholes_model import BlackScholesModel
from derivative_pricing.pricing.cox_ross_rubinstein_model import CoxRossRubinsteinModel
from derivative_pricing.pricing.monte_carlo_model import MonteCarloModel

option = EuropeanOption(strike=100, maturity=1, type=OptionType.CALL)
market = MarketData(
    spot=100,
    risk_free_rate=0.05,
    dividend_yield=0.0,
    volatility=0.2,
)

bs_price = BlackScholesModel(option, market).price
crr_price = CoxRossRubinsteinModel(option, market, steps=500).price()
mc_result = MonteCarloModel(option, market, simulations=100_000, seed=42).simulate()
iv = ImpliedVolatilitySolver(
    option=option,
    market=CalibrationMarketData(spot=100, risk_free_rate=0.05),
    market_price=bs_price,
).solve()

print(f"Black-Scholes: {bs_price:.4f}")
print(f"CRR (500 steps): {crr_price:.4f}")
print(f"Monte Carlo: {mc_result.price:.4f} +/- {mc_result.standard_error:.4f}")
print(f"Implied volatility: {iv.volatility:.4f}")
```

Running this with `uv run python example.py` prints:

```text
Black-Scholes: 10.4506
CRR (500 steps): 10.4466
Monte Carlo: 10.4205 +/- 0.0468
Implied volatility: 0.2000
```

Run the tests with:

```sh
uv run pytest
```

## Repository layout

```text
.
├── .github/workflows/ci.yml
├── data/raw/options/          # fixed SPY option-chain snapshot and metadata
├── docs/                      # mathematical notes; docs/images holds report figures
├── experiments/               # exploratory notebooks
├── reports/
│   ├── crr_convergence/       # CRR convergence notebook
│   ├── monte_carlo/           # variance investigation report and rerun notebook
│   └── spy_market_calibration_report.md
├── scripts/
│   └── download_option_chain.py
├── src/derivative_pricing/
│   ├── calibration/           # implied-volatility solver and option-chain tools
│   ├── greeks/                # analytical Black-Scholes Greeks
│   ├── models/                # option, market and result dataclasses
│   ├── pricing/               # Black-Scholes, CRR and Monte Carlo models
│   └── utils/                 # convergence and variance experiment helpers
├── tests/                     # pytest suite
├── LICENSE
├── main.py
├── pyproject.toml
├── README.md
└── uv.lock
```

## Possible extensions

- American, barrier and Asian options
- Finite difference methods and Longstaff-Schwartz
- Variance reduction, parallel and GPU Monte Carlo
- Heston and SABR stochastic-volatility models
