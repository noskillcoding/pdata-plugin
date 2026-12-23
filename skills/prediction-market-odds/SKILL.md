---
name: prediction-market-odds
description: "Use for odds on future events: elections, central-bank rates, economic data, awards, prices. Covers Polymarket, Kalshi and 12 more venues through the pdata connector. Read-only."
metadata:
  author: pdata
---

# Prediction-market odds with pdata

pdata covers prediction-market odds, results, history and venue comparisons for
public events. Bookmaker lines, private matters and placing trades are out of scope.

## Answer a question about odds

1. Find the event with `search_suggest`. It takes a plain question or a name.
2. Read it with `get_event_brief`, which gives the current price, its time and its link.
3. Match the outcome to the question. Venue, year, outcome and resolution rules
   all matter, and each venue's price is reported separately.
4. Read `quote_tier` before giving the price, and say so when it is not `firm`.

Every figure comes with its venue, its time in UTC and the pdata page it was read
from (`pdata_url`).

## Other tools

- **Browse:** `list_events`, `list_markets`, `closing_soon` and `list_countries`.
- **Read in full:** `get_event` for all markets of an event, `get_market` for one
  market, `get_markets` for up to 50 at once. The first two also give the venue's
  own page as `venue_url`.
- **Compare:** `compare_pairs` for the same question on two venues. Read
  `resolution_diff` and both sets of rules before calling a gap a disagreement.
- **Over time:** `get_event_history` for prices and volume, `get_event_similar`
  for related events.
- **What moved:** `list_news_movers` and `news_movers_by_category`.
- **Overview:** `get_summary`, `get_status`, `map_heat` and `map_timeline`.

## Reading the numbers

- `probability` runs from 0 to 1. The news tools use 0 to 100.
- Volume is in US dollars on every venue except Manifold, which uses play money.
- `quote_tier` is one of `firm`, `indicative`, `thin`, `one_sided`, `stale`,
  `empty`, `unknown`, `untraded` or `settled`.
- For a closed market, `result` is the outcome. The last price is not.
- `data_as_of` is the time of the stored data, `as_of` the time of the answer.
