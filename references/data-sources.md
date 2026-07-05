# Data Sources

Use this reference when choosing data sources, explaining source quality, handling Tonghuashun-like exports, or deciding whether a crawl is acceptable.

## Source Priority

Prefer sources in this order:

1. User-provided files or screenshots with timestamps, especially exported watchlists from Tonghuashun, Eastmoney, broker terminals, or spreadsheets.
2. Official sources: exchanges, company announcements, CNINFO, HKEX, SEC/EDGAR, investor relations pages, and regulatory disclosures.
3. Public or semi-public data libraries and sites: AKShare, Tushare, BaoStock, yfinance, exchange market data pages, and mainstream finance pages.
4. News and commentary sources only as context; separate confirmed facts from opinions, rumors, and market narratives.

For A-shares, public data is often enough for screening and conditional plans, but high-quality real-time, minute, tick, L2 order book, and proprietary "main capital" data usually require authorization or paid terminals.

## Market Notes

- A股: prioritize trading date, stock code suffix, sector/theme strength, turnover, amount, limit-up/limit-down context, ST risk, CNINFO announcements, exchange notices, and valuation versus Chinese peers.
- 港股: prioritize liquidity, southbound flow when available, HKEX/company disclosures, currency and rate sensitivity, sector cycle, and large bid-ask spread risk for smaller names.
- 美股: prioritize latest quote session, premarket/after-hours caveats, SEC filings, earnings guidance, sector/ETF comparison, rates, dollar sensitivity, and valuation versus global peers.

## Latest Data Rule

For any operation-timing answer, try to obtain the latest available quote and recent K-line data before concluding. State whether the data is real-time, near-real-time, latest close, user export, or screenshot.

If latest data is unavailable:

- Say exactly what is missing.
- State how the missing data weakens the conclusion.
- Provide conditional zones or a framework instead of precise intraday buy/sell points.
- Ask the user to provide an export, screenshot, current quote, or key fields when needed.

## Tonghuashun-Like Platform Workflow

Use a two-pass workflow:

1. Public-data initial screening: produce a candidate watchlist and explain why each name is worth observing.
2. User action: the user adds candidates to Tonghuashun watchlist and exports CSV or Excel.
3. File-based second pass: analyze the exported file first, then supplement with public data.
4. Final output: rank candidates, remove weak/high-risk names, and produce conditional operation plans.

Preferred export fields include code, name, market, industry, concept, latest price, change percent, amount, volume, turnover, volume ratio, market cap, PE, PB, dividend yield, money flow fields if available, recent returns, user notes, and export time.

## Crawling Boundaries

Allowed:

- Public pages intended for normal browser access when access terms and robots rules allow it.
- Official announcements and public regulatory disclosures.
- Low-frequency retrieval that identifies source and timestamp.

Not allowed:

- Bypassing login, paywalls, captchas, encrypted signatures, anti-crawling controls, client-only data files, or unauthorized APIs.
- Treating Tonghuashun/iFinD, Wind, Choice, or similar paid-terminal data as public data.
- Fabricating values when a source fails or returns incomplete data.

If a source is blocked, unstable, or conflicts with another source, report the conflict and prefer the more official, more recent, and more directly sourced data.
