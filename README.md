# Trading Analyst V2 Cockpit

Visual-first operator dashboard for news-driven automated trading — built for Antigravity.

## Quick start

1. Open this repo in **Antigravity** (or Cursor)
2. Paste the full contents of [`ANTIGRAVITY_PROMPT.md`](./ANTIGRAVITY_PROMPT.md) as your build prompt
3. Run local dev (target port **8001** to match QuantPulse reference)

## What this builds

- **Simulator** — paste headlines when market is closed; see full gate trace for 5 books + Fixed/Volatility + Latency + ATR
- **Settings reset** — re-initialize portfolio baseline from the front end (no backend approval)
- **Visual cockpit** — SL↔TP path bars, latency timeline, guardrail tracks (not spreadsheets)

## Related repos

- Backend: [trading-signal-data-ingestion](https://github.com/j2itamah/trading-signal-data-ingestion)
- Public dashboard: [trading-dashboard/v2-preview](https://j2itamah.github.io/trading-dashboard/v2-preview/)
