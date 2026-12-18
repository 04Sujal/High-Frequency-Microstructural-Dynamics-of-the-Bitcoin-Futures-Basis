# High-Frequency Microstructural Dynamics of the Bitcoin Futures Basis

This undergraduate dissertation examines how Bitcoin perpetual futures funding rates, open interest, and spot and futures prices interact at 15-minute frequency.

See [Data & reproducibility](#data--reproducibility) for the dataset and code. A copy of the manuscript is available on request.

## Overview

- **Sample.** 6,911 observations from July 25 through October 5, 2023, aligned at 15-minute frequency.
- **Data.** Binance BTC/USDT spot OHLCV and perpetual futures funding rates and open interest.
- **Methods.** Log-return transformations, zero-order hold for funding rates, augmented Dickey–Fuller (ADF) unit-root tests, Granger causality tests with up to four lags, and vector autoregression (VAR) across returns, volatility, open interest, and funding.
- **Main finding.** In the low-volatility regime, funding rates did not significantly Granger-cause changes in open interest (p = 0.447). This result is consistent with a no-arbitrage band. Price movements had a stronger predictive relationship with open interest, suggesting that speculative flows may play a larger role when arbitrage premia narrow.

## Repository structure

```text
.
├── data/
│   ├── btc_15m_data_2018_to_2025.csv  # Binance spot OHLCV, 15-minute bars
│   ├── funding_rate.csv              # Binance perpetual futures funding rates
│   └── open_interest.csv             # Binance perpetual futures open interest
├── notebooks/
│   └── Research_code.ipynb            # Full analysis pipeline
├── README.md
└── .gitignore
```

## Data & reproducibility

The full 15-minute OHLCV file covers 2018 through 2025, is approximately 40 MB, and is tracked with [Git LFS](https://git-lfs.com/). Install Git LFS before cloning so Git retrieves the full CSV. You can use `brew install git-lfs` on macOS, `sudo apt install git-lfs` on Debian or Ubuntu, or the [Git LFS installer](https://git-lfs.com/) on Windows.

```bash
git lfs install
git clone https://github.com/04Sujal/High-Frequency-Microstructural-Dynamics-of-the-Bitcoin-Futures-Basis.git
cd High-Frequency-Microstructural-Dynamics-of-the-Bitcoin-Futures-Basis
```

You can also retrieve the three source files from Binance's public APIs. See the data-loading cell in the notebook for the endpoints and parameters.

## Running the analysis

From the repository root, install the dependencies and open the notebook.

```bash
python -m pip install pandas numpy matplotlib statsmodels notebook
jupyter notebook notebooks/Research_code.ipynb
```

## Data attribution

Market data comes from Binance's public market-data endpoints and is used for non-commercial academic research and reproducibility.

## Contact

Sujal Kumar · [Email](mailto:skumar64@ncsu.edu) · [LinkedIn](https://www.linkedin.com/in/sujal-kumar-ncsu-mfm/)
