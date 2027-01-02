# Morningstar contract

What to send to, and read from, `morningstar-fund-etf-scraper`. Paths in this file are relative to the `fund-research` skill folder. Field names are the Actor's own, read from its schemas on 2026-12-31 and compared with its README and its runs on 2027-01-02. Prices are in `../market-quotes/references/price-table.md`. What may be said is in `../market-quotes/references/finance-rules.md`.

One fund costs about USD 0.02, three about USD 0.03 and ten about USD 0.07. Name the funds before the run, and send a cap equal to their number.

The fund's quote page shows the same figures for free: `https://www.morningstar.com/etfs/arcx/vti/quote` for an ETF on NYSE Arca (`arcx`) or Nasdaq (`xnas`), `https://www.morningstar.com/funds/xnas/vfiax/quote` for a mutual fund.

## ETFs by ticker

```json
{
  "identifiers": ["VTI", "QQQ"],
  "securityType": "etf",
  "maxResults": 2
}
```

## Mutual funds by ticker

```json
{
  "identifiers": ["VFIAX"],
  "securityType": "mutual-fund",
  "maxResults": 1
}
```

## One exact quote page

```json
{
  "startUrls": [{ "url": "https://www.morningstar.com/etfs/arcx/spy/quote" }],
  "maxResults": 1
}
```

- `identifiers`: US tickers. ETF tickers are tried on NYSE Arca, Nasdaq, Cboe BZX and NYSE until a page exists. Mutual funds use the Nasdaq fund pages.
- `securityType`: `etf` (the default) or `mutual-fund`. It applies to every identifier in the run, so ETFs and mutual funds are two runs, each with its own start fee. To save a start fee, send the funds of one kind as Morningstar quote URLs that the user pastes.
- `startUrls`: use a quote page address the user pasted, or the documented SPY one. It is the most reliable input. Never send search, screener or fund-family pages: they follow links to many funds, each one charged, and that mode was not tested recently.
- `maxResults` (default 10, maximum 100): the number of funds named.
- Never send an empty input. What it does is not documented.

## Output fields to read

| Field | Meaning |
|---|---|
| `name`, `ticker`, `securityId` | the fund; `isin` is normally null, because the page no longer shows it |
| `securityType` | `etf` or `mutual-fund` |
| `category` | Morningstar Category, for example "Large Blend" |
| `starRating` | Morningstar's star rating, 1 to 5; null for funds Morningstar does not rate, such as many commodity, bitcoin, leveraged and money market funds |
| `sustainabilityRating` | Morningstar's sustainability rating, 1 to 5, when public |
| `price`, `currency`, `asOf` | last market price of an ETF or NAV of a mutual fund, its currency and the time of that price |
| `expenseRatio` | expense ratio, in percent: 0.03 means 0.03 percent. ETF pages show the adjusted ratio, mutual fund pages the net ratio |
| `yield` | trailing 12-month distribution yield, in percent |
| `assets` | in the listed currency: net assets of the ETF share class for ETFs, size of the whole fund over all share classes for mutual funds |
| `performance.day1` | one-day return, in percent |
| `url`, `scrapedAt` | quote page, fetch time |

- `medalistRating` is for subscribers and is normally null. Do not show it as "not rated".
- Longer returns, holdings and analyst reports are not on the quote page.
- A null field was not returned. It does not mean that the page lacks it. Never fill it from memory.
- Compare fees and assets only between funds of the same `category`, or say that the categories differ. Between an ETF and a mutual fund, say that the page measures assets and the expense ratio differently. A star rating is Morningstar's own measure; it is not advice.
- A fee example is allowed as plain arithmetic: 0.03 percent of USD 10,000 is USD 3 a year. Label it as calculated.

## When it returns less

- A ticker with no quote page is listed in `SUMMARY.notFound` and is not charged. Check `securityType` first: a mutual fund ticker sent as `etf` is not found.
- Morningstar sometimes answers with a bot check. The Actor retries once from another network and does not solve the check. The run then ends as `Partial`, or as failed when nothing was delivered. Only delivered records are charged, plus the start fee.

Summary record: `SUMMARY` (records, charged events, blocked flag, `notFound`, warnings). A page without any fund figure is not saved and not charged. In runs on 2027-01-02, two funds took 23 seconds and eight ETFs 97 seconds.
