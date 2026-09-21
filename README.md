# Gowtham Padigi

**Financial data scientist working on Indian derivatives and crypto markets.**
I build my own datasets and backtesters, write the hypothesis down before I test it,
and keep a holdout I touch once. When a result dies out of sample, I report that too.

---

### What I work on

- **Market data engineering.** Tick and 1-minute bars across NSE, BSE and MCX; F&O bhavcopy
  pipelines; point-in-time corporate actions, dividends and share counts; reconciling
  archive data against live REST feeds.
- **Derivatives research.** Futures basis and carry, option pricing (Black-76 / Black-Scholes,
  implied vol), straddle and option-buying backtests on real traded prices rather than model proxies.
- **Research discipline.** DEV / VAL / HOLDOUT splits fixed in advance, realistic costs and
  turnover, survivorship-free universes, and a written log of the dead ends.

### Selected research

**Stock-futures carry on NSE** · *Python, pandas, parquet*
Is the dividend-adjusted futures basis on Indian single stocks a borrow fee that a systematic
book can collect? India has almost no usable stock lending, so short demand shows up in the
future's discount. The cross-sectional median basis tracks the RBI repo rate for eleven years,
which checks the prices, dividends and annualisation before anything is ranked.
- The cheap (long) leg beat the universe in all three periods.
- The long/short book did **not** survive: net Sharpe 0.62 → 0.20 → 0.07 (DEV 2015–21 / VAL 2022–23 / HOLDOUT 2024–26).
- Found and handled NSE data traps: unrestated previous closes, date formats that change
  mid-history, and dividends listed only days ahead of the ex-date.

**Perpetual funding carry on Binance** · *Python, Binance public archive + REST*
Can a delta-neutral book (long spot, short USD-M perp) collect funding, and does picking
high-funding alts beat doing it on BTC and ETH? Universe of 865 perps, including 153 delisted.
- Funding carry was a large premium in 2020–24 and mostly disappeared in 2025–26.
- Alt top-20 book: 12.7% / 7.8% / −0.2% on capital, against 12.7% / 8.3% / 2.8% for BTC+ETH
  always-on. Picking alts never beat the majors after costs, with ~7× the liquidation risk.
- High funding does not predict price direction.
- The archive panel reproduces the live REST API exactly.

*Both repositories are private. Code and full research logs are available on request.*

### Also here

- [**Advertising dataset: ML model comparison**](https://github.com/PGowtham001/Advertising-Dataset-Machine-Learning-Model-Comparison):
  logistic regression, decision trees, random forest, SVM and naive Bayes compared on
  decision boundaries, bias-variance and confusion matrices.

### Tools

`Python` · `pandas` · `NumPy` · `SciPy` · `scikit-learn` · `SQL / PostgreSQL / TimescaleDB` ·
`Parquet` · `FastAPI` · `Jupyter` · `Git` · `Linux`

### Contact

📫 padigigowtham@gmail.com
