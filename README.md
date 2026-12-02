<p align="center">
  <img src="assets/banner.svg" alt="Ekansh: systematic trading for Indian markets" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ekansh111/systematic-trading-platform"><img src="https://img.shields.io/badge/the_live_system-how_it_works-38bdf8?style=for-the-badge&labelColor=0b1220" alt="How the live system works"></a>
  <a href="https://github.com/ekansh111/unholy-grails-momentum"><img src="https://img.shields.io/badge/research-momentum_backtests-a78bfa?style=for-the-badge&labelColor=0b1220" alt="Momentum research"></a>
</p>

I trade Indian markets with systems I write myself. TradingView strategies fire webhooks into a
Python engine on AWS, and the engine sizes each trade, checks margin and works the orders with
Zerodha and Angel One. It runs every market day across index options, index futures, MCX and
NCDEX commodities, and a monthly momentum book.

Most of the work isn't the strategies. It's everything around them: orders that half-fill in a
thin NCDEX contract, a broker API that refuses a whole segment, margin that runs out at 09:15, a
webhook that never arrived. Each of those now has a fix and a test.

| ~46 | 4 | 2 | 98k | 88k | 831 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| TradingView systems | exchanges | brokers | lines of Python | lines of tests | commits since 2022 |

```mermaid
flowchart LR
    TV["TradingView strategies"] -->|webhook| EN["Python engine on AWS"]
    EN --> CK{"sizing, margin<br/>and risk checks"}
    CK --> Z["Zerodha"]
    CK --> A["Angel One"]
    CK --> W["browser robot<br/>for NCDEX"]
    EN -.-> M["order mails and<br/>daily P&L"]
```

### What's running

- **Options selling** on Nifty, Bank Nifty and Sensex, on fixed weekday schedules. Size comes out
  of a ladder of checks: volatility, a worst-case gap budget shared across books, a VIX add-on
  and a weekend rule. Short legs carry their stops at the broker.
- **Commodity trends** on MCX metals and energy and NCDEX agri contracts (castor, guar, jeera,
  turmeric), using MACD and 200-day rules. Each contract rolls inside its own delivery window.
- **Index futures** on Nifty and Bank Nifty with a daily MACD rule.
- **Momentum**: a monthly Clenow-style ranking of Nifty stocks.
- **Hedges**: monthly index puts (the new one is bought before the old one is sold) and deep
  in-the-money index calls rolled every month.

### Things I had to build along the way

- **An order chaser for thin markets.** Some NCDEX books are a few lots deep, so orders are limit
  only. They start passive, step toward the market and never go past 1.5% from the last trade.
  An "order placed" reply isn't a fill, so fills are checked against the broker's book.
- **A browser robot where the API stops.** Angel One's API refuses NCDEX orders for the account,
  so a Windows machine places them through the broker's web terminal and logs itself back in.
- **Margin checks before orders that add risk.** The engine asks the broker what the whole
  basket needs, keeps a buffer free and cuts to the lots that fit. If one account is short, a
  second account takes the sale.
- **Reconciliation that reports and never trades.** The engine's books are compared with the
  broker's after each session, and differences come to me by mail instead of being "fixed" with
  orders.
- **Heartbeats for every chart.** Each TradingView chart sends a regular beacon. When one goes
  quiet, I hear about it before a signal is missed.
- **A daily P&L mail I can trust:** mark-to-market, settlement rolls, holdings and per-account
  totals. More time than I'd like to admit went into making it readable in Gmail's dark mode.

### How something goes live

- It gets a backtest with real costs first. Plenty die there: pairs trading on NSE futures, a carry
  tilt, skipping news days and merger spreads were all tested and none of them trade.
- New sizing rules run in shadow first. They log what they would have done next to the live
  rule, and only get switched on after weeks of logs.
- Trials have their pass mark written down before they start. The NCDEX passive-order trial was
  scored on three weeks of live fills against a rule fixed in advance.
- Incidents get a write-up, a regression test and a rollback note before the fix ships.

### Public projects

| Repository | What it is |
|---|---|
| [systematic-trading-platform](https://github.com/ekansh111/systematic-trading-platform) | How the live system works: architecture, order flow, risk controls, incidents and a timeline. |
| [unholy-grails-momentum](https://github.com/ekansh111/unholy-grails-momentum) | Nick Radge's eight *Unholy Grails* momentum strategies on the S&P 500 and Nifty 500, against Clenow's *Stocks on the Move* on survivorship-aware data. |
| [StockPriceAnalyzer](https://github.com/ekansh111/StockPriceAnalyzer) | An early project: moving-average crossover signals from a daily price series. |

### Stack

Python (pandas, NumPy, Flask, SQLite, pytest, Selenium) · TradingView Pine Script ·
Zerodha Kite Connect · Angel One SmartAPI · AWS EC2 on Ubuntu · Windows · ngrok · cron

<sub>Nothing here is investment advice.</sub>
