# pdata Prediction Markets, plugin for Claude

Current odds, rules, history and results for public events from 14 prediction-market
venues, including Polymarket, Kalshi and Manifold, read through
[pdata.world](https://pdata.world)'s hosted MCP server.

This repository holds only the plugin: a skill, the connector address, an icon and
this page. It contains no code.

## What it does

- Finds the event behind a plain question, such as "chance of a US recession in 2027".
- Gives the current price with its venue, its time in UTC and a link to check it.
- Warns when a price comes from a thin or one-sided market.
- Reads order books on Polymarket and Kalshi, and past trades there, on Polymarket US
  and on Hyperliquid.

## What it does not do

- No trading, no wallet, no account and no key. Every tool is read-only.
- No bookmaker lines and no private matters.
- The plugin stores nothing. The server logs requests, as described in the
  [privacy policy](https://pdata.world/privacy).

## Try it

- "What are the odds of a Fed rate cut in January?"
- "Who is favoured to win the 2028 US presidential election, and who says so?"
- "Where do Polymarket and Kalshi disagree most today?"

## Links

- [Guide for assistants](https://pdata.world/agents)
- [Terms](https://pdata.world/terms). Each venue's terms apply to its source data.
- [Python client and examples](https://github.com/noskillcoding/pdata-client)
- Support: support@pdata.world

MIT licence.
