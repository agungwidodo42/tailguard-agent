# TailGuard Agent

Safety-first screener for Solana long-tail liquidity pools, built for the Superteam × CoinGecko **Long Tail** hackathon (Trading & Financial Markets track).

Most long-tail pools are traps: thin liquidity, wash volume, live mint authority, or a few wallets holding most of the supply. TailGuard turns CoinGecko onchain data into an explained **Watch / Caution / Avoid** decision with red flags, a decision log, and paper-allocation guardrails — before a trader apes.

## Screenshots

![TailGuard live Solana pool screening](screenshots/01-hero-live-pools.png)

![Pool verdicts with red flags](screenshots/02-pool-verdicts-red-flags.png)

![Agent shortlist and action plan](screenshots/03-agent-shortlist.png)

## What it does

- Loads real Solana pools by default from CoinGecko's public GeckoTerminal API — no key needed to see live data.
- Optional CoinGecko Pro/Analyst mode: paste your own key to unlock Megafilter screening (pages 1–3, deduplicated) and Solana wallet balance lookup. The key is validated with `/ping`, kept only in `sessionStorage`, and never hardcoded or committed.
- Transparent 5-factor TailGuard score: liquidity depth (30), turnover quality (20), pool age (20), price stability (15), GT Score (15). Extreme turnover is penalized as possible wash churn, not rewarded.
- Safety caps: a live mint or freeze authority, or top-10 holders above 50%, caps the verdict at **Caution** — a Watch pool cannot hide a live mint.
- Filters for minimum liquidity, minimum 24h volume, maximum pool age, and risk appetite; search and sort by score, liquidity, volume, or newest.
- Agent shortlist with action plan, rescan comparison against the previous scan, and an exportable decision digest.
- Decision log saved locally with copy/download export.
- $1,000 paper allocation simulator with a 40% per-pool cap, entry-price P&L tracking, and explicit Avoid-pool warnings. No trade execution.
- Solscan, GeckoTerminal, and Jupiter deep links plus copy-mint on every pool.
- Read-only Solana wallet lookup by public address. No signature, deposit, or transaction.

## How CoinGecko API is used

CoinGecko data is the core of the product, in two layers:

**Default live mode (no key)** — CoinGecko's public GeckoTerminal API (`https://api.geckoterminal.com/api/v2`):

- `GET /networks/solana/trending_pools` — trending Solana pools shown on load.
- `GET /networks/solana/new_pools` — newly created Solana pools.
- `GET /networks/solana/tokens/{address}/info` — GT Score, holder distribution, mint/freeze authority for safety caps.

**Pro/Analyst mode (visitor's own key)** — CoinGecko Pro API (`https://pro-api.coingecko.com/api/v3`, `x-cg-pro-api-key` header):

- `GET /ping` — validates the key before Pro mode activates; invalid keys revert to the public feed with a clear error.
- `GET /onchain/pools/megafilter` — Solana pool screening by liquidity, volume, age, and checks.
- `GET /onchain/networks/solana/trending_pools` and `/new_pools` — Pro trending/new pool feeds.
- `GET /onchain/networks/solana/tokens/{address}/info` — token safety details.
- `GET /onchain/wallets/{address}/balances?networks=solana` — read-only Solana wallet balances.

If the live feed is unreachable, the app falls back to clearly labelled illustrative sample pools; sample data is never presented as live market data.

Data by CoinGecko.

## How Solana is used

- Every screened pool, token, and wallet balance is Solana onchain data (`network = solana`).
- Safety checks are Solana-specific: mint authority, freeze authority, and holder concentration can cap a verdict.
- Deep links open the token on Solscan, the pool on GeckoTerminal, and the pair on Jupiter (link only — TailGuard never executes trades).
- Wallet lookup reads Solana holdings by public address without connecting or signing.

## Run it

Open `index.html` in a browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
```

Live Solana pools load immediately. Paste a CoinGecko Pro/Analyst API key in the Pro card to enable Megafilter screening and wallet lookup.

## Environment and key safety

No build step and no server are required. See `.env.example` for the developer-only variable name. Never commit a real API key: the deployed static app embeds no key, and each visitor's key stays in their own browser session.

## Honest scope

- Informational research tool only. Not financial advice.
- No trade execution, custody, deposits, or profit promises.
- Scores are transparent heuristics over CoinGecko data, not guarantees of safety. Always verify contracts and liquidity before trading.

## Roadmap

- OHLCV sparklines and pool trade history in token detail.
- Holder concentration trends and top-trader PnL signals.
- Shareable decision cards and watchlist alerts.
- Optional server-side key proxy with caching for shared Pro access.
