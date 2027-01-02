---
name: fund-check
description: Look up the Morningstar category, star rating, expense ratio, yield, assets and price of US ETFs or mutual funds (about USD 0.02 for one fund)
argument-hint: <fund ticker> [more tickers]
---

Look up funds using the `fund-research` skill from this plugin for: $ARGUMENTS

Work out the tickers and whether each is an ETF or a mutual fund. One fund costs about USD 0.02, three about USD 0.03 and ten about USD 0.07. If the user wants only a price, offer the `market-quotes` skill instead. Send the tickers, `securityType` and `maxResults` equal to the number of funds. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the dataset, the `SUMMARY` record and the status message, and present one row per fund with the as-of date, the fetch time, a note when the categories differ, "Data only, not investment advice." and the Apify cost line. Never recommend a fund. If no fund is named, ask for one.
