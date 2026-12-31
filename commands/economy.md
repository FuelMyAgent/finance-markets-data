---
name: economy
description: Show economic figures from FRED (US series) or the IMF World Economic Outlook (by country and year) with units, date and source
argument-hint: <figure or FRED series ID> [country] [period]
---

Get economic figures using the `economic-data` skill from this plugin for: $ARGUMENTS

Work out the figure, the country and the period. Use FRED for US monthly, weekly, daily or quarterly values, and the IMF for yearly figures, country comparisons and projections. Take series and indicator codes from the skill's contract. Always send the codes, the dates, the newest-first order for FRED, and the caps, since a FRED run at its defaults can write 1,000 rows. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the dataset, the `OUTPUT` record and the status message, check that the returned title is the figure asked for, and present the value with its unit, period, source and update time, IMF projections marked as projections, calculated changes labelled as calculated, the fetch time and the Apify cost line. Make no forecast. If no figure is given, ask for one.
