---
name: market-brief
description: Build a market brief for a watchlist (quotes, economic figures, headlines, and funds or 13F holdings when asked) and save it as Markdown and CSV
argument-hint: <tickers or topic> [with funds] [with holdings of <manager>] [budget in USD]
---

Build a market brief for: $ARGUMENTS

Plan the parts with this plugin's skills: quotes for the watchlist with the `market-quotes` skill, consumer prices for 13 months and the latest two values of four other series with the `economic-data` skill, and headlines with the `market-news` skill (5 MarketWatch top stories, 10 Seeking Alpha articles on the tickers). Add funds with the `fund-research` skill (about USD 0.23 for one; currently ratings only) or a manager's filing with the `institutional-holdings` skill (at most about USD 0.46) only when the user asks. Show the run plan as a table (part, Actor, rows, runs, estimated cost) with the total, say that the Actors are paid Actors published by this plugin's author and billed to the user's Apify account, and wait for a yes; the yes covers exactly those runs up to that total, and never exceed the budget the user gives. The standard brief for 5 tickers is about USD 0.35. After the runs finish, write `market-brief-<subject>-<YYYY-MM-DD>.md` (summary, quotes, economy, headlines, optional funds and holdings, what was not covered, price and fetch times, Apify cost) and `market-data-<subject>-<YYYY-MM-DD>.csv` in the working folder, or as downloadable files in chat. It is data only: no advice, no price targets, no signals. Finish with the key figures and the file paths. For an unattended brief, hand the approved plan and budget to the `market-brief-writer` agent. If no tickers or topic are given, ask for them.
