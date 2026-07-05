---
name: analyze-stocks
description: Stock selection and trading-timing analysis for A-share, Hong Kong, and US stocks. Use when Codex is asked to screen stocks, build a watchlist, analyze whether a stock is worth following, judge whether to buy/sell/hold/add/reduce, define entry/exit levels, interpret exported watchlist files from platforms such as Tonghuashun or Eastmoney, or produce a conditional short-, medium-, or long-term stock operation plan.
---

# Analyze Stocks

## Core Rule

Use this skill for two tasks only:

1. Select stocks worth attention.
2. Judge the current operation timing for a stock or watchlist.

Default to Chinese unless the user asks for another language. Make every conclusion conditional. Do not promise returns, predict certainty, or say "必涨", "无脑买入", "稳赚", or equivalent deterministic buy/sell instructions.

## Clarify First

Ask a brief follow-up before analysis when missing information would materially change the answer.

- If the user only says "帮我选股", ask for market, holding period, style, and risk preference.
- If market is missing, ask whether to analyze A股, 港股, 美股, or another market.
- If holding period is missing, ask whether the user wants 短线, 中线, or 长线.
- If style is missing for screening, ask whether to prefer 趋势, 低吸, 价值, 成长, or 高股息.
- If risk preference is missing for screening, ask whether the user is 保守, 均衡, or 激进.
- If the user asks about an existing position and cost, position size, or target holding period would affect the answer, ask for those details.
- If the missing item is market data rather than user intent, do not ask a preference question; state the data gap, try available public/authorized sources, or ask the user to provide an exported file, screenshot, or key fields.

## Data Discipline

For real stock analysis, first try to obtain the latest available data. This is mandatory for stock screening and for any answer about buying, selling, adding, reducing, taking profit, stopping loss, or current strength.

Prioritize:

1. User-provided data with timestamps: holdings, costs, Tonghuashun/Eastmoney CSV or Excel exports, screenshots, current quotes, or K-line data.
2. Latest available real-time or near-real-time public quotes when tools allow it.
3. Recent daily K-line and technical data: trend, volume, turnover, moving averages, MACD, RSI, KDJ, BOLL, support, and resistance.
4. Official filings and announcements: exchanges, company announcements, CNINFO, investor relations, SEC/HKEX disclosures where applicable.
5. Fundamentals and valuation: financial statements, profitability, cash flow, leverage, growth, PE, PB, PS, dividend yield, and market-relative valuation.
6. News and research-like content only as supporting context; distinguish facts, opinions, and rumors.

At the start of every analysis, output:

```text
数据信息：
- 数据来源：
- 数据时间：
- 数据类型：实时 / 准实时 / 最近收盘 / 用户导出 / 用户截图
- 覆盖范围：行情 / 技术指标 / 财务 / 估值 / 公告 / 新闻
- 缺失项：
- 对结论的影响：
```

If only the latest close is available, explicitly say it is not a real-time intraday trading point. If critical data is missing, give only a conditional framework or ask for the missing data; never invent prices, indicators, financial figures, money flow, announcements, or platform-specific metrics.

For detailed source guidance, read `references/data-sources.md` when data-source choice, Tonghuashun exports, or crawling boundaries matter.

## Stock Selection Workflow

When screening stocks, analyze all of the following:

- Current hot industries and main market themes.
- Sector strength and funding attention.
- Relative strength of each stock versus its sector and market.
- Price trend, volume, turnover, moving averages, MACD, RSI, KDJ, BOLL, support, and resistance.
- Fundamental quality: revenue, profit, margins, cash flow, leverage, business quality, and earnings stability.
- Valuation reasonableness versus history, peers, and growth.
- Announcements, news, regulatory, liquidity, financial, valuation, and event risks.
- Suitable strategy: 短线, 中线, 长线, 趋势, 低吸, 价值, 成长, or 高股息.

Screening output should produce a watchlist, not an unconditional buy list. Use final labels such as 入选观察池, 暂不入选, 可试仓, or 应回避.

## Operation Timing Workflow

When judging a stock's operation timing, output all required fields:

- 当前状态：强势, 震荡, 弱势, 超跌反弹, or 高位风险.
- 观察点.
- 试仓点.
- 买入点.
- 加仓点.
- 持有线.
- 减仓点.
- 止盈点.
- 止损点.
- 趋势破坏点.
- 总操作建议.

Use conditional wording such as "如果", "当", "除非", "若无法", "只有在...才". Tie price levels to visible support, resistance, moving averages, prior highs/lows, volume confirmation, volatility, or user cost basis. If no reliable latest price exists, avoid exact intraday levels and provide conditional zones or data requirements.

## Required Output Shape

Use this order for every completed analysis:

1. 数据信息.
2. 快速结论.
3. 必答问题.
4. 操作计划表.
5. 研究依据.
6. 最终标签.
7. 风险声明.

Always answer these eight questions:

1. 这只股票值不值得选？
2. 适合短线、中线还是长线？
3. 现在能不能买？
4. 买的话应该怎么分批？
5. 涨到哪里减仓？
6. 跌到哪里止损？
7. 什么条件下继续持有？
8. 什么条件下必须退出？

The final label must be one or more of:

- 入选观察池
- 暂不入选
- 可试仓
- 可买入
- 可持有
- 可加仓
- 应减仓
- 应止盈
- 应止损
- 应回避

End every analysis with this meaning: analysis is only for investment decision reference, does not guarantee returns or constitute a deterministic buy/sell order, and the user should decide based on their own risk tolerance, capital size, and holding period.

## Tonghuashun Export Workflow

When the user wants to combine this skill with Tonghuashun or a similar platform:

1. First use public/available data to create a candidate watchlist.
2. Ask the user to add candidates to Tonghuashun watchlist and export CSV or Excel when richer platform fields are needed.
3. Treat the exported file as the primary data source after upload; report filename, export time if available, fields covered, and missing fields.
4. Perform second-pass screening and produce conditional operation plans.

Do not build or suggest logic that bypasses login, paywalls, captchas, encrypted signatures, anti-crawling controls, or unauthorized Tonghuashun/iFinD private interfaces.
