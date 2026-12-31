---
name: fund-check
description: Look up Morningstar's star and sustainability ratings for US ETFs or mutual funds (about USD 0.23 for one fund; fees and other fields are currently not returned)
argument-hint: <fund ticker> [more tickers]
---

Look up funds using the `fund-research` skill from this plugin for: $ARGUMENTS

Work out the tickers and whether each is an ETF or a mutual fund. This is the plugin's costliest source: about USD 0.23 for one fund, USD 0.39 for two and USD 0.55 for three. If the user wants only a price, offer the `market-quotes` skill instead. While the contract's known fault stands, the Actor returns no expense ratio, category, yield, assets or price: for those, do not run it, say why, and link the fund's free Morningstar page. Send the tickers, `securityType` and `maxResults` equal to the number of funds. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the dataset, the `SUMMARY` record and the status message, and present one row per fund with the as-of date, the fetch time, a note when the categories differ, "Data only, not investment advice." and the Apify cost line. Never recommend a fund. If no fund is named, ask for one.
