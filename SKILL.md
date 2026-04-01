---
name: asx-finance
description: >
  Australian stock market (ASX) finance analysis skill. Use this whenever the user asks about
  ASX stocks, Australian shares, market news, stock prices, financial analysis, trading signals,
  sentiment, or investment research on any Australian company or the broader Australian market.
  Triggers on: ASX tickers (e.g. BHP, CBA, WES, NAB), "Australian shares", "ASX 200",
  "Australian market", "Aussie stocks", sector analysis (mining, banks, healthcare),
  RBA decisions, AUD/USD, commodity prices affecting Australia, and any finance-related
  question involving Australian companies or indices. Always use this skill proactively for
  any Australian stock or finance question — even casual ones like "how is BHP doing?".
---

# 🦘 ASX Finance Skill — Australian Market Edition

An adapted version of the Awesome Finance Skills collection, re-tuned for the **Australian Securities Exchange (ASX)** and Australian macroeconomic context.

---

## 🔑 Key Differences from US/China Finance Skills

| Dimension | Original (alphaear) | This Skill (ASX) |
|---|---|---|
| Exchange | NYSE, NASDAQ, A-shares | ASX (prefix: `.AX` in Yahoo Finance) |
| Currency | USD / CNY | AUD |
| Central Bank | Fed / PBOC | RBA (Reserve Bank of Australia) |
| Indices | S&P 500, CSI 300 | ASX 200 (^AXJO), All Ords (^AORD) |
| News sources | WSJ, Cailian, Weibo | AFR, The Australian, ABC Business, SMH |
| Key sectors | Tech, Finance, A-share specials | Mining, Banks, Healthcare, REITs |
| Ticker format | `AAPL`, `600519.SH` | `BHP.AX`, `CBA.AX` |
| Data APIs | alphaear API | Yahoo Finance (yfinance), ASX APIs |

---

## 📦 Skill Modules

This skill has **7 modules**. Use them independently or in combination based on what the user asks.

| Module | When to use |
|---|---|
| [1. ASX Stock Data](#1-asx-stock-data) | User wants price, volume, OHLCV history for any ASX ticker |
| [2. Market News & Trends](#2-market-news--trends) | User wants current market news, AFR headlines, sector moves |
| [3. Sentiment Analysis](#3-sentiment-analysis) | User wants bullish/bearish sentiment on a stock or sector |
| [4. Technical Analysis](#4-technical-analysis) | User wants chart patterns, indicators, signals |
| [5. Macro & RBA Context](#5-macro--rba-context) | User asks about RBA, inflation, AUD, interest rates |
| [6. Logic Chain Visualizer](#6-logic-chain-visualizer) | User wants to understand how macro events flow to stock impact |
| [7. Research Report Generator](#7-research-report-generator) | User wants a structured investment thesis or stock report |

---

## 1. ASX Stock Data

**Trigger phrases:** price of, stock data, OHLCV, chart data, how has X performed, 52-week high/low

### Data retrieval approach

Use **yfinance** (Python) to fetch ASX data. ASX tickers on Yahoo Finance require `.AX` suffix.

```python
import yfinance as yf

# Single stock
ticker = yf.Ticker("BHP.AX")
info = ticker.info
hist = ticker.history(period="3mo")  # or "1y", "5y", "ytd"

# Key fields to surface:
# info['currentPrice'], info['marketCap'], info['trailingPE']
# info['dividendYield'], info['fiftyTwoWeekHigh'], info['fiftyTwoWeekLow']
# info['sector'], info['industry']
```

### Common ASX tickers by sector

**Big 4 Banks:** `CBA.AX`, `NAB.AX`, `ANZ.AX`, `WBC.AX`
**Mining/Resources:** `BHP.AX`, `RIO.AX`, `FMG.AX`, `S32.AX`, `MIN.AX`
**Healthcare:** `CSL.AX`, `RMD.AX`, `COH.AX`, `SHL.AX`
**Retail:** `WES.AX` (Wesfarmers), `WOW.AX` (Woolworths), `COL.AX` (Coles)
**Tech:** `WTC.AX` (WiseTech), `XRO.AX` (Xero), `TNE.AX`, `TLX.AX`
**REITs:** `GMG.AX` (Goodman), `SCG.AX`, `VCX.AX`
**Energy:** `WDS.AX` (Woodside), `STO.AX` (Santos), `ORG.AX`
**Telco:** `TLS.AX` (Telstra)
**Indices:** `^AXJO` (ASX 200), `^AORD` (All Ordinaries)

### Output format

Present stock data as:
```
📊 [TICKER] — [Company Name]
Price: $X.XX AUD  |  Change: +X.XX% today
52-Week: $X.XX – $X.XX  |  Market Cap: $X.XB
P/E: XX.X  |  Div Yield: X.XX%
Sector: [Sector]

Recent performance (3M):
[Brief narrative of price trend]
```

---

## 2. Market News & Trends

**Trigger phrases:** news, what's happening, market today, ASX today, headlines, what's moving

### Australian financial news sources (in priority order)

1. **AFR (Australian Financial Review)** — afr.com — premium, most authoritative
2. **The Australian** — theaustralian.com.au/business
3. **ABC News Business** — abc.net.au/news/business — free, reliable
4. **Sydney Morning Herald Business** — smh.com.au/business
5. **Livewire Markets** — livewiremarkets.com — investor community
6. **Stockhead** — stockhead.com.au — small/micro cap focus
7. **Motley Fool Australia** — fool.com.au

### Web search strategy

Use web search with these query patterns:

```
# For today's market overview:
"ASX 200 today" OR "Australian stock market [date]"

# For sector news:
"ASX mining sector news" OR "ASX banks today"

# For specific stock:
"[Company name] ASX news" OR "[TICKER] ASX announcement"

# For macro news:
"RBA interest rate" OR "Australian inflation CPI"
```

### ASX Announcements (most authoritative for individual stocks)

Company announcements are the ground truth. For any specific stock query, note:
> ASX-listed companies must lodge price-sensitive announcements immediately to the ASX Market Announcements Platform. Encourage users to check asx.com.au/asx/statistics/announcements.do for primary source.

### Output format

```
📰 ASX Market Snapshot — [Date]

🟢/🔴 ASX 200: [level] ([+/-]%)

Top movers today:
  📈 [TICKER] +X% — [brief reason]
  📉 [TICKER] -X% — [brief reason]

Key themes:
  • [Theme 1 with brief explanation]
  • [Theme 2]

Sources: [list sources used]
```

---

## 3. Sentiment Analysis

**Trigger phrases:** bullish, bearish, sentiment on, what do people think about, market mood

### Sentiment framework for ASX stocks

Since FinBERT is US-trained, adapt your sentiment analysis using these Australian signals:

**Positive signals:**
- Commodity price rises (especially iron ore for BHP/FMG, LNG for WDS)
- RBA rate cuts or dovish tone
- China demand recovery (Australia's #1 export partner)
- Strong earnings beats vs consensus
- Broker upgrades (Goldman, Macquarie, UBS Australia coverage)
- AUD strengthening (for domestics) or weakening (for exporters)

**Negative signals:**
- Iron ore / coal / LNG price falls
- RBA rate hikes or hawkish commentary
- China economic slowdown signals
- Housing market stress (affects banks)
- US recession fears (risk-off hits ASX)
- Regulatory headwinds (ACCC for retail, APRA for banks)

### Scoring output

```
🎯 Sentiment: [TICKER]
Score: [X.X] (range -1.0 = very bearish → +1.0 = very bullish)

Factors driving sentiment:
  ✅ [Positive factor]
  ❌ [Negative factor]

Overall: [1-sentence thesis]
```

---

## 4. Technical Analysis

**Trigger phrases:** chart, technical, support, resistance, RSI, MACD, moving average, trend, breakout

### Technical indicators to calculate

```python
import yfinance as yf
import pandas as pd

def get_technicals(ticker_code):
    ticker = yf.Ticker(f"{ticker_code}.AX")
    df = ticker.history(period="6mo")
    
    # Moving averages
    df['MA20'] = df['Close'].rolling(20).mean()
    df['MA50'] = df['Close'].rolling(50).mean()
    df['MA200'] = df['Close'].rolling(200).mean()
    
    # RSI
    delta = df['Close'].diff()
    gain = delta.clip(lower=0).rolling(14).mean()
    loss = -delta.clip(upper=0).rolling(14).mean()
    df['RSI'] = 100 - (100 / (1 + gain/loss))
    
    # MACD
    ema12 = df['Close'].ewm(span=12).mean()
    ema26 = df['Close'].ewm(span=26).mean()
    df['MACD'] = ema12 - ema26
    df['Signal'] = df['MACD'].ewm(span=9).mean()
    
    return df.tail(1)
```

### ASX-specific technical notes

- **Ex-dividend dates** cause artificial price drops — always check before calling a dip significant (ASX stocks often have high dividends)
- **Resources stocks** correlate strongly with commodity futures (iron ore on SGX, LNG spot)
- **Reporting season** (Feb & Aug) causes outsized moves — note if near results
- **Options expiry** on ASX is typically 4th Thursday of expiry month

### Signal output format

```
📉 Technical Signals: [TICKER]

Trend: [Bullish / Bearish / Neutral]
Price vs MA20: [Above/Below] | MA50: [Above/Below] | MA200: [Above/Below]
RSI (14): [value] — [Overbought >70 / Oversold <30 / Neutral]
MACD: [Bullish cross / Bearish cross / No signal]

Key levels:
  Support: $X.XX  |  Resistance: $X.XX

⚠️ Note: Past technical signals are not predictive of future performance.
```

---

## 5. Macro & RBA Context

**Trigger phrases:** RBA, interest rates, inflation, economy, AUD, GDP, unemployment, housing

### Key Australian macro indicators

| Indicator | Source | Frequency | Relevance |
|---|---|---|---|
| Cash Rate Target | RBA | 8 meetings/year | Cost of capital |
| CPI Inflation | ABS | Quarterly | RBA decision driver |
| Unemployment Rate | ABS | Monthly | Labor market health |
| GDP Growth | ABS | Quarterly | Economic momentum |
| Iron Ore Price | SGX / CME | Daily | Mining sector proxy |
| AUD/USD | Forex | Real-time | Export earnings |
| House Price Index | CoreLogic | Monthly | Banking sector risk |
| China PMI | NBS | Monthly | Demand for resources |

### RBA decision framework

```
RBA Meeting Analysis:
├── Current cash rate: X.XX%
├── Inflation (latest CPI): X.X% (target: 2-3%)
├── Unemployment: X.X% (NAIRU ~4-4.5%)
├── Decision bias: [Hawkish / Neutral / Dovish]
└── ASX impact: [Higher rates → Banks ✅, REITs ❌, Growth stocks ❌]
```

### Sector sensitivity to macro

| Sector | Rate Rise | Rate Cut | AUD Rise | AUD Fall | Iron Ore Rise |
|---|---|---|---|---|---|
| Banks (CBA, NAB) | ✅ (NIM) | ❌ | Neutral | Neutral | Neutral |
| Mining (BHP, RIO) | ❌ | ✅ | ❌ | ✅ | ✅ |
| REITs | ❌ | ✅ | Neutral | Neutral | Neutral |
| Healthcare (CSL) | ❌ | ✅ | ❌ (USD earner) | ✅ | Neutral |
| Retail (WOW, WES) | ❌ (consumer) | ✅ | Neutral | Neutral | Neutral |

---

## 6. Logic Chain Visualizer

**Trigger phrases:** explain impact, how does X affect Y, transmission mechanism, chain of events, market logic

### Purpose

Generate a visual transmission chain showing how a macro event flows through to stock impact.

### Chain template

When a user asks something like "how does iron ore price drop affect ASX miners?", build this chain:

```
[Trigger Event]
     ↓
[Commodity / Macro effect]
     ↓
[Company-level impact]
     ↓  
[ASX sector reaction]
     ↓
[Individual stock impact] → [Sentiment score adjustment]
```

### Example: Iron Ore Price Drop → BHP

```
Iron ore -10% (e.g., demand slowdown from China)
     ↓
BHP revenue declines (iron ore = ~50% of EBITDA)
     ↓
EPS estimates cut by brokers
     ↓
Mining sector (Materials index) -3-5%
     ↓
BHP.AX: -4-6% expected | FMG.AX: -8-12% (pure play, higher beta)
Sentiment: -0.6 (Bearish)
```

Use the **Logic Chain Visualizer** module from this skill to render this as an SVG diagram when requested.

---

## 7. Research Report Generator

**Trigger phrases:** research report, investment thesis, stock analysis, write up on, analyse [stock], deep dive

### Report structure (ASX-adapted)

```markdown
# [Company Name] ([TICKER].AX) — Investment Research Note
Date: [Date] | Analyst: AI-Assisted | Disclaimer below

## Executive Summary
[2-3 sentence thesis: Buy/Hold/Sell + key catalyst]

## Company Overview
- Business: [What they do, revenue mix]
- Market position: [Rank in sector, moat]
- ASX listing: [Since when, index membership]

## Financial Snapshot
[Table: Revenue, EBITDA, Net Profit, EPS, P/E, Div Yield — last 3 years]

## Investment Thesis
### Bull Case
### Bear Case  
### Base Case

## Key Catalysts to Watch
1. [e.g., Next RBA meeting / Iron ore price / Earnings date]

## Technical Outlook
[Brief TA summary from Module 4]

## Sentiment
[Score and reasoning from Module 3]

## Risks
- Macro risks
- Company-specific risks
- Regulatory risks (ACCC, APRA, ASIC)

## Disclaimer
⚠️ This is AI-generated research for informational purposes only. 
It is NOT financial advice. Always consult a licensed financial adviser (AFS Licence holder) 
before making investment decisions. Past performance does not guarantee future results.
```

---

## ⚠️ Australian Regulatory Reminders

Always include in any investment-oriented output:

> **Disclaimer:** This analysis is for informational purposes only and does not constitute financial product advice under the *Corporations Act 2001* (Cth). Claude is not an Australian Financial Services (AFS) licence holder. Before making any investment decision, please consult a licensed financial adviser.

Relevant Australian regulators:
- **ASIC** — Australian Securities and Investments Commission (asic.gov.au)
- **APRA** — Australian Prudential Regulation Authority (banks, super)
- **ASX** — Market operator and listing rules (asx.com.au)
- **RBA** — Reserve Bank of Australia (rba.gov.au)

---

## 🛠 Installation (Claude Code)

Place this skill folder at:
```
~/.claude/skills/asx-finance/   ← global (all projects)
# or
.claude/skills/asx-finance/     ← project-level only
```

The folder must contain this `SKILL.md` file.

---

## 📚 References

- See `references/asx-tickers.md` for extended ticker list by sector
- See `references/data-sources.md` for free vs paid Australian data APIs
