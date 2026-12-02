<p align="center">
  <img src="assets/banner.svg" alt="Ekansh: systematic trading for Indian markets" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ekansh111/systematic-trading-platform"><img src="https://img.shields.io/badge/Live_platform-how_it_works-38bdf8?style=for-the-badge&labelColor=0b1220" alt="Live platform write-up"></a>
  <a href="https://github.com/ekansh111/unholy-grails-momentum"><img src="https://img.shields.io/badge/Research-momentum_backtests-a78bfa?style=for-the-badge&labelColor=0b1220" alt="Momentum research"></a>
  <a href="https://github.com/ekansh111/Kite_Automation"><img src="https://img.shields.io/badge/Code-Kite__Automation-22c55e?style=for-the-badge&labelColor=0b1220" alt="Platform code"></a>
</p>

---

### 👋 About me

I build systematic trading systems for Indian markets, from the first backtest to the live code
that places the orders. Everything I trade runs through software I wrote: TradingView strategies
send signals, a Python engine on AWS sizes them, checks margin and risk, and works the orders with
Zerodha and Angel One.

I enjoy the unglamorous parts that keep real money safe: reconciling with the broker every day,
refusing orders that would not fit the margin, and writing a regression test for every incident.

### 📊 The live platform at a glance

<table>
  <tr>
    <td align="center" width="16%"><h3>~46</h3><sub>TradingView systems</sub></td>
    <td align="center" width="16%"><h3>4</h3><sub>exchanges<br>NSE · BSE · MCX · NCDEX</sub></td>
    <td align="center" width="16%"><h3>2</h3><sub>brokers<br>Zerodha · Angel One</sub></td>
    <td align="center" width="16%"><h3>98k</h3><sub>lines of Python</sub></td>
    <td align="center" width="16%"><h3>88k</h3><sub>lines of tests</sub></td>
    <td align="center" width="16%"><h3>831</h3><sub>commits since<br>Feb 2022</sub></td>
  </tr>
</table>

```mermaid
flowchart LR
    A["📈 TradingView<br/>Pine Script strategies"] -->|webhook| B["🐍 Python engine<br/>AWS EC2"]
    B --> C{"🛡️ Risk and<br/>margin checks"}
    C --> D["🏦 Zerodha<br/>Kite Connect"]
    C --> E["🏦 Angel One<br/>SmartAPI"]
    B -.-> F["📬 Order mails<br/>and daily P&L"]
```

### 🛠️ What it trades

| | Book | How |
|---|---|---|
| 🧾 | **Options selling** | Nifty, Bank Nifty and Sensex options, with volatility-scaled size and stop safety |
| 🛢️ | **Commodity trends** | MCX metals and energy, NCDEX agri contracts, worked with patient limit orders in thin markets |
| 📈 | **Index futures** | Nifty and Bank Nifty daily trend rules |
| 🚀 | **Equity momentum** | Nifty stocks ranked and rebalanced monthly, Clenow style |
| 🛡️ | **Hedges** | Monthly index puts spread across Midcap, Nifty and Bank Nifty |

### 🔬 Research notes

Rules go live only after a backtest with realistic costs, and plenty do not make it.

| Question | What I found |
|---|---|
| Do Nick Radge's *Unholy Grails* momentum rules work outside the ASX? | Tested on the S&P 500 and Nifty 500 against Clenow's *Stocks on the Move* → [unholy-grails-momentum](https://github.com/ekansh111/unholy-grails-momentum) |
| Where do MCX trend profits come from? | Split between overnight gaps, the first hours and the rest of the day |
| Is pairs trading on NSE futures worth it? | Not after realistic costs, so it was never traded |
| Should NCDEX orders wait or cross the spread? | Measured the slippage: patient limit orders stayed |

### 📂 Featured projects

<table>
<tr>
<td width="50%" valign="top">

#### [⚙️ systematic-trading-platform](https://github.com/ekansh111/systematic-trading-platform)
How the live multi-broker platform works: architecture, order flow, risk controls and the
problems it had to solve.

`system-design` `trading` `python`

</td>
<td width="50%" valign="top">

#### [📈 unholy-grails-momentum](https://github.com/ekansh111/unholy-grails-momentum)
Eight *Unholy Grails* momentum strategies on the S&P 500 and Nifty 500, head to head with
Clenow on survivorship-aware data.

`backtesting` `momentum` `research`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [🐍 Kite_Automation](https://github.com/ekansh111/Kite_Automation)
The working code: Flask webhook server, position engine, order execution, broker adapters and
141 test files.

`flask` `kiteconnect` `aws`

</td>
<td width="50%" valign="top">

#### [🕯️ StockPriceAnalyzer](https://github.com/ekansh111/StockPriceAnalyzer)
An early project: moving-average crossover buy and sell signals from a daily price series.

`pandas` `technical-analysis`

</td>
</tr>
</table>

### 🧰 Toolbox

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white" alt="Selenium">
</p>
<p>
  <img src="https://img.shields.io/badge/TradingView-Pine_Script-131722?style=flat-square&logo=tradingview&logoColor=white" alt="TradingView Pine Script">
  <img src="https://img.shields.io/badge/Zerodha-Kite_Connect-387ED1?style=flat-square" alt="Zerodha Kite Connect">
  <img src="https://img.shields.io/badge/Angel_One-SmartAPI-1E3A8A?style=flat-square" alt="Angel One SmartAPI">
</p>
<p>
  <img src="https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white" alt="AWS EC2">
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/ngrok-1F1E37?style=flat-square&logo=ngrok&logoColor=white" alt="ngrok">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
</p>

---

<p align="center"><sub>Shared to show how the systems are built. Nothing here is investment advice.</sub></p>
