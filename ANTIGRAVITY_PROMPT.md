# Antigravity Prompt — Trading Analyst V2 Cockpit

**Repo:** https://github.com/j2itamah/trading-analyst-v2-cockpit  
**Paste everything below the line into Antigravity as your build prompt.**

---

## PROMPT START

Build **Trading Analyst V2 Cockpit** — a visual-first trading operations dashboard for a news-driven automated trading system.

Reference aesthetic: dark professional theme like QuantPulse (navy sidebar, blue accents, card grid, attention banner at top) BUT use the **visual language** from our existing light dashboard where it matters most: **SL↔TP path bars with sliding price dots**, horizontal progress tracks, and color-coded status pills — not dense tables or paragraphs.

This is the **operator cockpit**. The user watches news become trades, compares strategy books, proves latency/ATR/volatility capture, and resets the dashboard baseline themselves — **without opening backend tools**.

---

## WHAT THIS PRODUCT IS

**Trading Analyst V2** automates news-driven stock trading:

1. **News arrives** (RSS, press releases, headlines)
2. **System evaluates** sentiment, filters, and strategy gates
3. **Parallel strategy books** each decide whether to trade the same signal differently
4. Each qualifying trade gets **position sizing** (~10% of free cash), **entry**, **take profit**, **stop loss**
5. Two **target models** run on the same signal when eligible:
   - **Fixed** — simple ±2% TP/SL
   - **Volatility** — ATR-based dynamic TP/SL
6. Trades **open → mark → close**; dashboard is the single source of truth

**Five strategy books (roadmap):**
- News Only *(live baseline)*
- Trend Gate
- Trend Strict
- Mean Revert
- Full Confluence

**Secondary lane:** Crypto Lab — after-hours simulated crypto strategies (separate totals).

---

## TWO CRITICAL TIME-SAVERS (must build)

### 1. SIMULATOR — test news when market is CLOSED

**Problem:** Waiting for market open to prove the pipeline wastes build time. We need to paste a headline and instantly see whether the system would capture everything needed for all 5 books + Fixed + Volatility + Latency + ATR.

**Build a Simulator page** (like QuantPulse Simulator):

**Left card — Run Trade Simulation:**
- Text area: **News Headline / Article Text**
- Input: **Ticker (optional)**
- Dropdown: **Selected Gate** (News Only, Trend Gate, Trend Strict, Mean Revert, Full Confluence)
- Button: **Run Gate Analysis**

**Right card — Simulation Decision Trace** (visual step pipeline, not prose):

```
1. NLP Sentiment Extraction
   → Ticker, Sentiment, Relevance (chips)

2. Technical Indicators Math
   → Price, ATR(14), RSI(14), SMA 50, SMA 200, MACD Hist
   (show as mini metric grid + spark bars, not a wall of numbers)

3. Logic Gate Checklist
   → per-book pass/reject pills (5 books × pass/fail/reason)

4. Parallel Multi-Book Execution
   → which books would open Fixed sibling, Volatility sibling, or reject
   → latency fields captured? (news time, reference price, news→trade seconds)
   → ATR present for vol book? (yes/no + value)
```

**Why this saves time:** After hours and weekends, Jon can paste real headlines from the date range he cares about and verify the engine is **strong enough to consistently produce** all fields needed for official proof — without placing real trades or waiting for the bell.

**Simulator uses mock/fixture backend for v1** but output shape must match production JSON fields so it trains the same UI.

---

### 2. FRONT-END DASHBOARD RESET — Jon resets baseline himself

**Problem:** Baseline resets today require backend approval. Jon should reset the **official dashboard reporting window to zero** from Settings, like QuantPulse.

**Build Settings page** with:

**System Reset card:**
- Input: **Initial Capital Per Book ($)** — default 10000
- Button: **Re-Initialize Portfolio & Reset Baseline** (destructive, red/warning styling)
- Confirmation modal: "This resets the official display window to zero. Trade history is preserved. Type RESET to confirm."
- On confirm: call API (or mock) that sets new baseline timestamp, zeros official open/closed counts and P/L in dashboard view
- Show active baseline key + captured_at after reset

**Also on Settings:**
- Telegram notifications toggle + bot token + chat id + Test Connection
- Active RSS Scanner Gate dropdown
- Risk sizing sibling percentage
- QR / local URL for phone access (optional nice-to-have)

---

## CORE VISUAL LANGUAGE (reuse everywhere)

User loves **lines and bars over reading numbers**. Signature elements:

### SL ↔ TP Path Bar (hero visual)
- Horizontal pill: red zone (Stop Loss) | green zone (Take Profit)
- **Black dot with white ring** = current/entry price position on the track
- Labels: SL $X.XX | TP $X.XX
- On every trade row (compact) and trade modal (large)

### Latency timeline (conceptual visual)
- Three nodes: **News published → Trade placed** (and optional Signal received)
- Segment fill colored by speed (green <60s, gold slow, red stale)
- Chip on trade row: `Timing 12s · +0.4% before entry`

### Cash / Deployed split bar
- Green = free cash, blue = deployed capital

### Guardrail progress tracks
- Profit target (green fill), daily loss buffer (red fill), total loss cap

### Outcome bars
- Three segments: TP (green) | SL (red) | Time exit (blue)

### Status pills
- PASS green, WATCH gold, FAIL red, BUY/SELL, FIXED/VOLATILITY purple

---

## NAVIGATION (sidebar)

- Overview
- Operations
- Guardrails
- System Health
- Crypto Lab
- **Simulator** ← new, critical
- **Settings** ← reset lives here

Top attention banner: `Jon Action: … // Builder Action: …`

Top-right KPI strip: Total Multi-Book Value | Unrealized Open P&L | Total Cash Split

---

## PAGE SUMMARIES

### Overview
Equity hero, cash/deployed bar, KPI cards, Fixed vs Volatility comparison cards with outcome bars, prop guardrails summary, system capture health.

### Operations
Exit rule toggle (24hr Hold / Early Exit), strategy pills, Fixed vs Volatility model cards, trade list with **SL/TP path bar + latency chip + spend chip**, trade detail modal with news impact panel and latency timeline.

### Guardrails
Per-book profit target tracks, daily loss buffers, equity formula breakdown.

### System Health
Checklist rows: accounting, latency proof, ATR coverage, vol target realism, sizing audit, stock expansion gates. Visual aggregate bars for clean/watch/fail counts.

### Crypto Lab
Five sim accounts, strategy rules matrix, price history evidence (30m/1h/4h return bars), sim trades with same path bars as Operations.

### Simulator
(See time-saver #1 above)

### Settings
(See time-saver #2 above)

---

## KEY CONCEPTS TO REFLECT IN UI (not backend docs — show in UI)

**Latency** = proof the trade reacted to fresh news at a fair reference price. Show news→trade seconds and ref→entry move visually. Clean = publish time + reference price + timing in same day. Stale = too late. Invalid = entry price used as reference.

**ATR / Volatility** = dynamic TP/SL from Average True Range. Vol book rejects trades without ATR source (show reject tag, don't silently fall back to fixed).

**Fixed vs Volatility siblings** = same news signal can spawn two parallel trades with different target math — compare fairly on dashboard.

**Official baseline window** = dashboard can show zero since reset while history preserved in backend. User controls reset from Settings.

---

## TECH STACK

- React + TypeScript + Tailwind (or Antigravity default)
- Dark theme default (QuantPulse-style sidebar)
- Mock JSON fixtures for v1: trades, latency rows, books, simulator trace output, settings state
- Responsive: desktop-first, mobile sidebar collapse
- Local dev on port 8001 is fine

---

## MOCK DATA

Populate so every page looks alive:
- 2 live books (Fixed + Volatility) at $10k each
- 5 strategy books in simulator (some pass, some reject on same headline)
- Mix of clean latency rows and one watch row for realism
- System Health: mix PASS/WATCH
- Simulator example headline: "Company reports revenue for Q3, beating Wall Street expectations…" ticker AAPL

---

## DO NOT

- Build a generic admin CRUD panel
- Hide navigation behind hamburger-only on desktop — use visible sidebar
- Use entry price as latency reference in clean/proven states
- Require market open to use Simulator
- Require backend/SQL to reset baseline from Settings (UI triggers reset; mock API ok for v1)

---

## SUCCESS CRITERIA

Jon can:
1. **Paste news after hours** → see full decision trace for all 5 gates + fixed/vol/latency/ATR fields
2. **Reset dashboard to zero** from Settings without asking an agent
3. **Open any trade** → see SL/TP path bar and latency visually, not a spreadsheet
4. **Know system health** from System Health bars/pills in under 10 seconds

Build the full app shell with all pages, mock data wired, Simulator and Settings fully functional in UI (mock backend acceptable).

## PROMPT END
