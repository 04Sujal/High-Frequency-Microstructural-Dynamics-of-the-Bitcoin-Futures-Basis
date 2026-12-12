# High-Frequency Microstructural Dynamics of the Bitcoin Futures Basis

Undergraduate dissertation research on the relationship between Bitcoin perpetual-futures
funding rates, open interest, and spot/futures price dynamics at 15-minute frequency.

**Status:** Submitted to *Managerial Finance* (Emerald), manuscript ID MF-04-2026-0363.
The paper itself is under review and not included here — see [Data & Reproducibility](#data--reproducibility)
The paper itself is under review and not included here but you can see [Data & Reproducibility](#data--reproducibility)
below for the dataset and code, and feel free to reach out for a copy of the manuscript.

## Overview

- **Sample:** 6,911 observations, Jul 25 – Oct 5, 2023, aligned at 15-minute frequency
- **Data:** Binance BTC/USDT spot OHLCV, Binance perpetual-futures funding rate, open interest
- **Methods:** log-return transforms, zero-order-hold funding treatment, ADF unit-root tests,
  Granger causality (up to 4 lags), VAR modeling across returns, volatility, open interest, and funding
- **Headline finding:** no significant Granger causality from funding to open interest in the
  low-volatility regime (p = 0.447), consistent with a no-arbitrage-band interpretation; stronger
  price → open-interest dynamics observed, suggesting speculative flow can dominate structural
  funding incentives when arbitrage premia compress.

## Repo structure

```
.
├── data/
│   ├── btc_15m_data_2018_to_2025.csv   # Binance spot OHLCV, 15-min bars
│   ├── funding_rate.csv                # Binance perpetual funding rate
│   └── open_interest.csv               # Binance perpetual open interest
├── notebooks/
│   └── Research_code.ipynb             # full analysis pipeline
├── README.md
└── .gitignore
```

## Data & reproducibility

The full 15-minute OHLCV file (2018–2025) is large (~40 MB). It's tracked via
[Git LFS](https://git-lfs.com/) rather than committed as a plain blob.

**⚠️ If you're cloning this repo, you need Git LFS installed first**, or the big CSV will
download as a small text pointer instead of the actual data. Install it once (e.g. `brew install git-lfs`
on Mac, `sudo apt install git-lfs` on Linux, or the installer at [git-lfs.com](https://git-lfs.com/) on
Windows), then:

```bash
git lfs install
git clone <repo-url>
```

Alternatively, all three source files can be re-pulled directly from Binance's public REST/Futures
Data APIs; see the data-loading cell at the top of the notebook for the exact endpoints and parameters
used.

## Running the analysis

```bash
pip install pandas numpy matplotlib statsmodels
jupyter notebook notebooks/Research_code.ipynb
```

## Data attribution

Market data sourced from Binance's public market-data endpoints, used here for non-commercial
academic research and reproducibility. This repo does not redistribute Binance's data commercially.

## Contact

Sujal Kumar — [skumar64@ncsu.edu](mailto:skumar64@ncsu.edu) — [LinkedIn](https://www.linkedin.com/in/sujal-kumar-ncsu-mfm/)

Happy to share the manuscript directly on request while it's under review.
