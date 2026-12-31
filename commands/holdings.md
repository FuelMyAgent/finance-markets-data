---
name: holdings
description: Show what an investment manager reported in its SEC Form 13F filing, or compare two quarters
argument-hint: <manager name or CIK> [quarter end, e.g. 2026-09-30]
---

Show 13F holdings using the `institutional-holdings` skill from this plugin for: $ARGUMENTS

Work out the manager (a CIK is safer than a name) and the quarter. Send the manager, `maxFilings: 1` and `maxItems` in every run; without a manager the Actor reads Berkshire Hathaway. For a comparison, run each quarter on its own. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Say "at most", because only rows found are charged. Then run, wait, read the dataset, the `OUTPUT` record and the status message, check that the filer is the right one and that the weights add up to about 100 percent, add up rows of one security, and present the largest positions with the report period, the filing date, the filing link, the note that a 13F is a delayed quarterly report, the fetch time and the Apify cost line. Never say the manager holds, bought or sold something now. If no manager is given, ask for one.
