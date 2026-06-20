# Ethereum Market Behavior Analysis

**Can data analysis make sense of something as volatile as Ethereum — enough to actually inform how someone invests?**

Ethereum is one of the most actively traded cryptocurrencies, and also one of the most volatile. That volatility is exactly what makes it attractive (big upside) and exactly what makes it dangerous (big downside). For my capstone, I wanted to see whether a structured, data-driven look at Ethereum's history could turn that noise into something an investor could actually reason about — where the risk concentrates, when the market is calm versus chaotic, and what the price action and trading volume are really saying.

## The question

Ethereum's price swings make it hard to read: when is it genuinely trending, when is it just noise, and how much risk are you actually taking on at any given moment? I set out to answer that using nothing but its historical market data.

## The data

Daily Ethereum (ETH-USD) market data from roughly **2017 through 2026**, pulled from Kaggle's *Top 50 Crypto Daily Prices & Market Metrics* dataset. I worked with the standard OHLCV fields — open, high, low, close, and volume — then engineered the features that actually answer the question: daily returns, 7-day and 30-day moving averages, and 7-day and 30-day rolling volatility.

## How I approached it

I broke Ethereum's behavior into four lenses, each answering a different part of "how risky is this, really?":

1. **Price trends** — moving averages to separate real direction from short-term noise
2. **Volatility** — rolling standard deviation, short window vs. long window
3. **Return distribution** — how often, and how hard, daily returns swing
4. **Trading volume** — how investor participation lines up with price moves

## What I found

**Price moves in cycles, not straight lines.** Ethereum's history is a series of sustained trends punctuated by deep corrections. The 7-day and 30-day moving averages made those turning points legible — where the short average crosses the long one tends to mark a shift in direction.

**Short-term risk dwarfs long-term risk.** Rolling volatility was consistently higher on the 7-day window than the 30-day. In plain terms: day to day, Ethereum is far choppier than its longer trend suggests, and the volatility spikes line up with major market events and big corrections. The 30-day view smooths that noise into something closer to the "real" risk trend.

**It's a high-risk, high-reward asset, and the returns prove it.** Daily returns cluster around zero but with very wide tails — frequent large swings in both directions. That fat-tailed shape is the statistical fingerprint of an asset that can reward and punish quickly.

**Volume follows the chaos.** Trading volume spikes when price is moving fast and volatility is high, and dries up when the market settles. Participation and turbulence move together.

## So what — the investor takeaway

If I were handing this to someone trading or holding Ethereum, the message is: don't fight the volatility, account for it. Concretely — use the moving averages to confirm trend direction before entering rather than reacting to a single day's move; check where volatility sits before sizing a position, since short-term risk runs much higher than the long trend implies; treat a volume spike as a sign that a price move has real conviction behind it; and lean on risk-management tools like stop-losses and diversification hardest exactly when volatility is elevated. The data doesn't predict the next move — but it does tell you how much uncertainty you're standing in, which is half the battle.

## How it was built

- **Python** (Pandas, NumPy) for cleaning and feature engineering
- **Matplotlib** for the visualizations
- **Jupyter Notebook** for the analysis and documentation
- Daily ETH-USD data, ~2017–2026 (Kaggle — Top 50 Crypto Daily Prices & Market Metrics)

## What's in this repo

| File | What it is |
|---|---|
| `Ethereum_Capstone_Analysis.ipynb` | The full analysis notebook — charts render inline right here on GitHub |
| `ethereum.csv` | The dataset |
| `Analyzing Ethereum Market Behavior...pdf` | The written report, with all figures and full discussion |

> The four charts — price with moving averages, volatility over time, the return distribution, and trading volume — live inside the notebook and the report. GitHub renders the notebook in the browser, so you can read the whole analysis without downloading a thing.
