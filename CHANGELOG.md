# Changelog

## 1.0.2 (2027-01-02)

- Morningstar costs less on Apify since 2027-01-02: USD 0.006 per fund and USD 0.0125 per run, not USD 0.16 and USD 0.071. One fund is now about USD 0.02 instead of USD 0.23, and ten are about USD 0.07 instead of USD 1.67. The README, the price table, the skills and the commands use the new prices and no longer call it the costliest source; that is MarketWatch.
- The known problem with Morningstar is solved. The Actor reads Morningstar's new ETF pages again since 2027-01-02 (mutual funds were not affected): category, expense ratio, yield, assets, price and the one-day return are back, and a page without any fund figure is not charged. The skill runs it again for those fields. The ISIN is no longer on the page and stays empty.
- Every other price was read again on Apify on 2027-01-02 and has not changed.

## 1.0.1 (2026-12-31)

- Works with one shared Apify connector. In the Claude app (chat and Cowork) you add the FuelMyAgent connector once, `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`, and sign in to Apify. That one connector serves every FuelMyAgent plugin. The README's set-up step says how. In Claude Code and the other apps nothing changes: the plugin brings its Apify server as before.
- Every skill has a new section, "How to start an Actor": it starts each Actor with the Actor's own tool where the plugin's server is connected, and otherwise with `call-actor` on any connected Apify connector, with a spending limit. It uses only this plugin's Actors and starts each run once.
- The short descriptions no longer promise Morningstar fund fees, which the Actor does not return at the moment.

## 1.0.0 (2026-12-31)

- First release under FuelMyAgent, wrapping 9 Apify Actors through Apify's hosted MCP server (`market-data`).
- Quotes, price history and ticker search from Yahoo Finance for stocks, ETFs, indices and crypto, and Phemex spot and perpetual tickers with funding rates and open interest.
- US economic series from FRED, and yearly country figures with projections marked from the IMF World Economic Outlook.
- US ETF and mutual fund ratings from Morningstar. It is the costliest source, about USD 0.23 for one fund, and the skill says so before each run. Known problem: expense ratio, category, yield, assets and price come back empty since Morningstar changed its page in December 2026, so the skill links the free page for those.
- Institutional holdings from SEC Form 13F filings, with a check that the table is complete and a comparison of two quarters by shares.
- Market news from Seeking Alpha (by ticker), MarketWatch's public feeds and TradingView ideas, reported as their authors' views with links.
- Six skills (market-quotes, economic-data, fund-research, institutional-holdings, market-news, finance-cost-estimate), six commands (quote, economy, fund-check, holdings, market-news-brief, market-brief) and the market-brief-writer agent.
- Data only: no investment advice, no buy, sell or hold calls, no price targets, no trading and no account connections. Every quote shows its own time, currency and fetch time, and that it may be delayed.
- Every paid skill names the Actor as the plugin author's paid Actor, shows the estimate and waits for a yes before the first paid run in a conversation.
- Actor inputs, outputs, prices and READMEs were read from the public Apify API on 2026-12-31. No Actor was run through the plugin before release, and installs were not tried in any app.
