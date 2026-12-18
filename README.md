# Gowtham Padigi

**Financial data scientist working on Indian derivatives and crypto markets.**
I build my own datasets and backtesters, write the hypothesis down before I test it,
and keep a holdout I touch once. When a result dies out of sample, I report that too.

[LinkedIn](https://www.linkedin.com/in/padigi-gowtham-444b85259/) · [Email](mailto:padigigowtham@gmail.com)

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

[**Do volatility-managed factors survive out of sample?**](https://github.com/PGowtham001/vol_managed_factors) · *Python, statsmodels, public data*

A 2017 paper shows that holding less of a stock factor after volatile months raises its
risk-adjusted return. I reproduce it on its own period, then test it on later years and other
regions, with trading costs and a test plan committed before the results.

- The average gain does **not** survive costs: −0.18 Sharpe in the US since 2016, and zero across 18 factors
  in Europe, Japan and Asia Pacific.
- Momentum outside the US is the exception (+0.40 Sharpe after costs), though most of that came before 2016.
- Fully reproducible: free data, and tests that include a check for look-ahead.

[**Stock-futures carry on NSE**](https://github.com/PGowtham001/nse_futures_carry) · *Python, pandas, parquet*

Is the dividend-adjusted futures basis on Indian single stocks a borrow fee that a systematic
book can collect? India has almost no usable stock lending, so short demand shows up in the
future's discount. The cross-sectional median basis tracks the RBI repo rate for eleven years,
which checks the prices, dividends and annualisation before anything is ranked.

- The cheap (long) leg beat the universe in all three periods.
- The long/short book did **not** survive: net Sharpe 0.62 → 0.20 → 0.07 (DEV 2015–21 / VAL 2022–23 / HOLDOUT 2024–26).
- Found and handled NSE data traps: unrestated previous closes, date formats that change
  mid-history, and dividends listed only days ahead of the ex-date.

[**Perpetual funding carry on Binance**](https://github.com/PGowtham001/crypto_futures_carry) · *Python, Binance public archive + REST*

Can a delta-neutral book (long spot, short USD-M perp) collect funding, and does picking
high-funding alts beat doing it on BTC and ETH? Universe of 865 perps, including 153 delisted.

- Funding carry was a large premium in 2020–24 and mostly disappeared in 2025–26.
- Alt top-20 book: 12.7% / 7.8% / −0.2% on capital, against 12.7% / 8.3% / 2.8% for BTC+ETH
  always-on. Picking alts never beat the majors after costs, with ~7× the liquidation risk.
- High funding does not predict price direction.
- The archive panel reproduces the live REST API exactly.

<img src="assets/funding_carry_equity.png" width="720" alt="Cumulative net return on capital, 2020 to 2026: the alt book goes flat in the 2025-26 holdout while BTC+ETH keeps a small gain">

*Each repository has the code, results and a full research log, including the dead ends.*

### Tools

- **Languages:** Python, SQL, Bash
- **Data and ML:** pandas, Polars, NumPy, SciPy, scikit-learn, XGBoost, PyTorch, TensorFlow
- **Storage and services:** PostgreSQL, TimescaleDB, MongoDB, Parquet, FastAPI
- **Platforms:** Linux, Git, AWS

### Certifications and education

- NISM Series VIII, Equity Derivatives ([certificate](certificates/NISM_Series_VIII_Equity_Derivatives.pdf), valid to May 2027)
- NISM Series XVI, Commodity Derivatives ([certificate](certificates/NISM_Series_XVI_Commodity_Derivatives.pdf), valid to May 2029)
- Udemy: [Deep Learning A-Z](https://www.udemy.com/certificate/UC-7e053caa-5276-454c-ab0f-3b4a75752ac4/) (Jan 2026)
- Udemy: [Machine Learning A-Z: AI, Python & R](https://www.udemy.com/certificate/UC-6b332204-b61d-4f26-967e-72cc075e227a/) (Sep 2025)
- Udemy: [Python for Data Science and Machine Learning Bootcamp](https://www.udemy.com/certificate/UC-0e07b4e2-f734-4e87-ad92-60d2f453203c/) (May 2025)
- Udemy: [The Ultimate Pandas Bootcamp: Advanced Python Data Analysis](https://www.udemy.com/certificate/UC-dfd3f88b-85fe-491d-a972-c077fe98709b/) (Mar 2025)
- B.Tech, Computer Science and Engineering (Artificial Intelligence), Parul University, 2020–2024
