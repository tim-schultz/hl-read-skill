---
name: hyperliquid-market-info
description: >
  Look up order book depth and open interest for any market on the Hyperliquid DEX.
  Use when the user asks about order books, liquidity, depth, resting orders, open
  interest, positioning, or OI for a Hyperliquid perpetual or spot market.
allowed-tools:
  - Bash
---

# Hyperliquid Order Book & Open Interest

This skill answers two questions about Hyperliquid DEX markets using the `hl` CLI:

1. **What does the order book look like?** — resting limit orders, liquidity, spread, and depth
2. **What is the open interest?** — total outstanding perpetual positions in a market

Always pass `--json` to every `hl` command for reliable, parseable output.

---

## 1. Order Book

Use this when the user asks about an order book, liquidity, depth, spread, resting orders, or bid/ask levels for a specific coin.

### Command

```bash
hl asset book <COIN> --json
```

- `<COIN>` — coin symbol (e.g. `BTC`, `ETH`, `SOL`)

### What it returns

The L2 order book with up to 10 price levels per side. The JSON contains two arrays — **bids** and **asks**. Each level has:

| Field | Description |
|-------|-------------|
| `px`  | Price at this level |
| `sz`  | Total size (quantity) of resting orders at this price |
| `n`   | Number of individual orders at this price |

### What the order book tells you

The order book shows **current resting limit orders** — the liquidity available to trade against right now. It does NOT show total market positioning (that's open interest) or filled orders.

Key things to derive and present:
- **Spread** — difference between the best (lowest) ask and best (highest) bid
- **Depth** — cumulative size available at or better than a given price level
- **Bid/ask imbalance** — compare total bid size vs total ask size to indicate short-term directional bias

### How to present results

- Clearly separate bids and asks
- Show the spread prominently
- Note any significant size imbalance between sides
- Format prices with appropriate decimal precision

---

## 2. Open Interest

Use this when the user asks about open interest, OI, total positioning, or how much size is open in a market.

### Command

There is no standalone open interest command. Open interest is a field returned by the markets list. **This command requires the background server to be running.** Start it first if needed:

```bash
hl server start
```

Then query:

```bash
hl markets ls --perp-only --json
```

Then filter the JSON output for the target coin and read its `openInterest` field. If you get "Error: Server not running", run `hl server start` and wait a few seconds before retrying.

### What it returns

The `hl markets ls` output is a JSON array. Each entry has:

| Field | Description |
|-------|-------------|
| `coin` | Asset symbol (e.g. BTC, ETH) |
| `openInterest` | Total notional value (USD) of all outstanding perpetual contracts |
| `funding` | Current funding rate |
| `volume24h` | 24-hour notional trading volume |
| `price` | Current mark price |

### What open interest tells you

Open interest is the **total notional value of all outstanding long and short positions** in a perpetual market. It is only available for perpetual markets — spot markets do not have open interest.

- Rising OI + rising price = new longs entering (bullish conviction)
- Rising OI + falling price = new shorts entering (bearish conviction)
- Falling OI = positions closing (reduced conviction either way)

### How to present results

- Always show OI alongside funding rate and 24h volume for context
- Format large values with thousand separators (e.g. $1,234,567,890)
- Note that open interest is perps-only — if the user asks about a spot market, explain this

---

## Important differences between order book and open interest

| | Order Book | Open Interest |
|---|---|---|
| **What it shows** | Resting limit orders (unfilled) | All open positions (filled) |
| **Scope** | Top 10 price levels per side | Entire market |
| **Represents** | Available liquidity | Total positioning |
| **Market types** | Perps and spot | Perps only |
| **Command** | `hl asset book <COIN> --json` | `hl markets ls --perp-only --json` |
| **Requires server** | No | Yes (`hl server start` first) |

---

## Prerequisites

The `hl` CLI (hyperliquid-cli) must be installed globally via npm:

```bash
npm install -g hyperliquid-cli
```

Requires **Node.js >= 18**. If a command fails with "command not found", install it first using the command above.

---

## General rules

1. Always use `--json` on every `hl` command.
2. Never use `-w` or `--watch` — it streams continuously and will not return.
3. If a coin symbol is ambiguous, try the most common interpretation first (e.g. "bitcoin" = BTC).
4. Append `--testnet` to any command to query the Hyperliquid testnet instead of mainnet.
5. Parse JSON output and present it in a clear, formatted way — tables for structured data, bullet points for summaries.
