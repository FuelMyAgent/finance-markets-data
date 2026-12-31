---
name: quote
description: Show the latest price or the price history of stocks, ETFs, indices or crypto, with the price time, currency and fetch time
argument-hint: <ticker or name> [more tickers] [range, e.g. 1y]
---

Look up market prices using the `market-quotes` skill from this plugin for: $ARGUMENTS

Work out the symbols and whether the user wants the latest price, past prices or a crypto market scan. Use Yahoo Finance for stocks, ETFs, indices, US dollar crypto prices and all price history, and Phemex for bid and ask, 24-hour change, funding rates and open interest. If only a company name is given and its ticker is not certain, plan a symbol search first. Send every symbol and a cap; for history, set the cap above the number of bars. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for the run to finish, read the dataset, the summary record and the status message, and present the price with its own time, currency and fetch time, the note that it may be delayed, "Data only, not investment advice." and the Apify cost line. Never advise buying, selling or holding. If no instrument is given, ask for one.
