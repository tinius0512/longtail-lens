# LongTail Lens — Solana Ecosystem Anomaly Radar

A static, single-page analytics dashboard built for the **Superteam Earn "Long Tail"**
hackathon, Analytics track. It scores long-tail Solana ecosystem tokens for abnormal
behaviour using **CoinGecko market data**, and reads those signals against **live
Solana mainnet health** fetched from public RPC — so a token spike can be judged in
network context, not in isolation.

## Run it

No build step, no dependencies. Serve the folder with any static server
(opening `index.html` via `file://` also works in most browsers, but a local
server avoids CORS quirks):

```bash
cd superteam-longtail
python3 -m http.server 8000
# then open http://localhost:8000
```

## Optional: CoinGecko demo API key

The public CoinGecko endpoint works without a key but is rate-limited. For higher
limits, get a free **Demo API key** from CoinGecko and paste it into the
"CoinGecko demo API key" field in the page header. The key is stored only in your
browser's `localStorage` and sent as the `x-cg-demo-api-key` header. It is never
committed to this repo — see `.env.example` for the variable names a server-side
deployment would use. (A static page cannot read a `.env` file; that file documents
the configuration surface only.)

## How CoinGecko API is used

One request drives the whole market view:

```
GET https://api.coingecko.com/api/v3/coins/markets
    ?vs_currency=usd
    &category=solana-ecosystem
    &order=market_cap_desc
    &per_page=100&page=1
    &sparkline=true
    &price_change_percentage=24h,7d
```

From each row the app uses: `current_price`, `market_cap`, `market_cap_rank`,
`total_volume`, `price_change_percentage_24h`,
`price_change_percentage_7d_in_currency`, `ath_change_percentage`, and the 7-day
`sparkline_in_7d.price` series (rendered as inline SVG sparklines).

### Analytics derived from CoinGecko data

- **Long-tail segment** — the top 10 tokens by market cap are excluded by default,
  so SOL and other majors don't drown out tail behaviour (toggle in the UI).
- **Turnover (Vol/MCap)** — 24h volume ÷ market cap, used as a *liquidity proxy*.
  CoinGecko's markets endpoint does not expose DEX pool depth, so the UI labels it
  a proxy and never claims it is true liquidity.
- **Anomaly score (0–100)** =
  `40·min(|24h move|/20%, 1) + 25·min(turnover/0.50, 1) +
   20·min(|7d − 24h move|/30%, 1) + 15·min(|distance from ATH|/90%, 1)`.
  It blends move size, trading intensity, trend breaks, and drawdown depth.
- **Flags** — 🚀 surge (≥ +15%/24h), 🩸 crash (≤ −15%), 🔥 high turnover (≥ 0.35),
  🧊 thin trading (< 0.01), 🕳️ deep drawdown (≥ 85% below ATH), ↩️ trend break.
- **Insight cards** — highest anomaly with a volume-confirmation caveat, most
  intensely traded token, breadth (advancers + median move), thin-trading count.
- **Scatter plot** — log market cap vs 24h move, dot size = turnover (pure SVG,
  no chart library).

## How Solana is used

The app calls the **Solana public mainnet RPC** (`https://api.mainnet-beta.solana.com`)
directly from the browser via JSON-RPC:

| Method | What it shows |
| --- | --- |
| `getEpochInfo` | Current epoch, slot index, epoch progress % |
| `getSlot` | Latest slot height |
| `getHealth` | Node health status |
| `getSupply` | Circulating vs total SOL supply |
| `getVoteAccounts` | Active vs delinquent validator vote accounts |

This is substantive chain integration, not decoration: the network panel lets a
reader check whether validator delinquency or epoch-boundary effects coincide with
market anomalies before trusting fast settlement. Calls use `Promise.allSettled`,
so partial RPC failure degrades to partial data with a note instead of breaking
the page. The RPC URL is configurable in `CONFIG.solanaRpc` in `index.html`
(point it at your own endpoint for production rate limits).

## Graceful degradation

- CoinGecko unreachable / rate-limited (HTTP 429) → a banner explains the failure
  and the dashboard renders with **clearly labelled sample data** (fictional
  "Sample …" tokens) so every analytic view still works. Sample data is never
  presented as live.
- Solana RPC unreachable → network panel shows an unavailable message; market
  analytics keep working.
- Status badges in the header always show which sources are live.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The entire app (HTML + CSS + vanilla JS, SVG charts, no dependencies) |
| `README.md` | This file |
| `.env.example` | Configuration template (no real secrets) |

## Data sources & attribution

- Market data: [CoinGecko API](https://www.coingecko.com/en/api) —
  "Data provided by CoinGecko".
- Network data: Solana mainnet via public RPC `api.mainnet-beta.solana.com`.

## Disclaimer

For research and hackathon demonstration only. Anomaly scores highlight tokens to
investigate; they are not buy/sell signals and this is not financial advice.
