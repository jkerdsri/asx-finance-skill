# Australian Financial Data Sources

## Free Data Sources

### Stock Price & Fundamentals
| Source | Access | Best for |
|--------|--------|---------|
| **Yahoo Finance** (via `yfinance`) | Free Python library | OHLCV history, fundamentals, dividends |
| **ASX Website** | Free web scraping | Official announcements, company info |
| **OpenBB** | Free, open source | Multi-source aggregation |
| **Alpha Vantage** | Free tier (25 req/day) | OHLCV, some fundamentals |

### Macro & Economic Data
| Source | URL | Data |
|--------|-----|------|
| **RBA** | rba.gov.au/statistics | Cash rate, inflation, exchange rates |
| **ABS** | abs.gov.au | CPI, GDP, employment |
| **Treasury** | treasury.gov.au | Budget, economic forecasts |

### News (Free)
| Source | URL |
|--------|-----|
| ABC Business | abc.net.au/news/business |
| SMH Business | smh.com.au/business |
| Guardian Australia Business | theguardian.com/australia-news/business |
| Reuters Australia | reuters.com (filter by region) |

---

## Paid / Premium Sources

| Source | Cost | Best for |
|--------|------|---------|
| **AFR** | ~$50/month | Authoritative AU financial journalism |
| **Refinitiv / LSEG** | Enterprise | Institutional-grade data |
| **Bloomberg Terminal** | ~$25k/year | Professional trading |
| **Morningstar AU** | ~$30/month | Fundamental research, fair value |
| **Commsec** | Free with CommBank account | Real-time ASX data, charting |
| **Superhero / Stake** | Free with account | Real-time prices, basic data |

---

## Python Setup for ASX Data

```bash
pip install yfinance pandas matplotlib
```

```python
import yfinance as yf

# Single stock - note .AX suffix
bhp = yf.Ticker("BHP.AX")

# Price history
hist = bhp.history(period="1y")  # 1d, 5d, 1mo, 3mo, 6mo, 1y, 2y, 5y, 10y, ytd, max

# Fundamentals
info = bhp.info
# Key fields: currentPrice, marketCap, trailingPE, forwardPE, 
#             dividendYield, fiftyTwoWeekHigh, fiftyTwoWeekLow,
#             revenueGrowth, profitMargins, debtToEquity

# Financial statements
bhp.quarterly_financials  # Income statement
bhp.quarterly_balance_sheet
bhp.quarterly_cashflow

# Dividends
bhp.dividends  # Historical dividend payments

# Multiple tickers
tickers = yf.download(["BHP.AX", "CBA.AX", "CSL.AX"], period="1y")
```

---

## ASX API (Official)

The ASX has a free JSON API for market data:

```
# ASX 200 constituents and prices:
https://asx.com.au/asx/research/ASXListedCompanies.csv

# Company announcements (requires login):
https://www.asx.com.au/markets/trade-our-cash-market/announcements
```

---

## Commodity Prices (Important for Mining Sector)

| Commodity | Relevance | Free Source |
|-----------|-----------|-------------|
| Iron Ore (62% Fe CFR China) | BHP, RIO, FMG | tradingeconomics.com |
| Coking Coal | WHC, NHC | tradingeconomics.com |
| Thermal Coal | WHC, NHC | tradingeconomics.com |
| LNG / Natural Gas | WDS, STO | tradingeconomics.com |
| Gold (USD/oz) | NST, EVN | yfinance: `GC=F` |
| Copper (USD/lb) | BHP | yfinance: `HG=F` |
| Lithium Carbonate | MIN, PLS, IGO | benchmarkminerals.com |
| Aluminium | S32, AWC | yfinance: `ALI=F` |
| AUD/USD | All exporters | yfinance: `AUDUSD=X` |
