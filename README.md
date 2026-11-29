<div align="center">

# Option Obelisk

**Options analysis for the desktop. Every number comes from a deterministic pricing engine.**

[![CI](https://github.com/flankyr/option-obelisk/actions/workflows/ci.yml/badge.svg)](https://github.com/flankyr/option-obelisk/actions/workflows/ci.yml)
![Platform](https://img.shields.io/badge/platform-Windows-blue)
![Stack](https://img.shields.io/badge/stack-Electron%20%7C%20React%20%7C%20Node%20%7C%20Python-6b46c1)

![Option Obelisk home screen](docs/screenshots/v1.5.1/v151-home.png)

</div>

## What it does

Option Obelisk scans option chains, prices each trade from first principles, and lays
out the trade-offs so you can make the call yourself. It covers the full workflow,
from finding a trade to reviewing it after it closes.

| Module | What it does |
|---|---|
| **Screener** | Scans every expiration × every eligible strategy in one pass. Applies liquidity gates and ranks the candidates. |
| **Trade Analyzer** | Black-Scholes and American pricing, Greeks, breakevens, probability of profit, payoff diagrams |
| **Optimal Strategies** | Compares the top candidates side by side, with max loss always shown next to max profit |
| **Asset Screener** | ETF and index-component discovery with expense, AUM, IV, volatility and performance filters |
| **Sandbox** | Paper trading with simulated fills and a running P&L |
| **Position Log** | Trade journal with CAD/USD dual display at historical exchange rates |

### Design principles

- **No black-box numbers.** Pricing, Greeks, IV and probabilities all come from a tested math engine (Python and SciPy). No number is estimated.
- **Data is timestamped.** Stale quotes are flagged, never hidden.
- **Liquidity gates.** Contracts with volume < 50, open interest < 100 or spread > 5% are filtered out.
- **Bad input degrades gracefully.** Validation happens at every layer, and nothing fails silently.

## Architecture

```
┌──────────────────────────┐   IPC   ┌───────────────────────┐  HTTP (loopback)  ┌──────────────────────┐
│ Electron shell           │◄───────►│ React + Vite +        │◄─────────────────►│ Express API          │
│ (main + preload bridge)  │         │ Tailwind + Zustand    │                   │ detect · calculate · │
└──────────────────────────┘         └───────────────────────┘                   │ recommend · data     │
                                                                                 └──────────┬───────────┘
                                                                                            │ subprocess
                                                                                 ┌──────────▼───────────┐
                                                                                 │ Python math engine   │
                                                                                 │ BSM · American · IV  │
                                                                                 │ smile · distribution │
                                                                                 │ optimizer · sizing   │
                                                                                 └──────────────────────┘
```

The backend only listens on `127.0.0.1`. For a deeper look, see
[`docs/architecture.md`](docs/architecture.md), [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md)
and [`docs/api-schema.md`](docs/api-schema.md).

## Install

Download `Option-Obelisk-Setup-<version>.exe` from [Releases](../../releases) and run it.
The installer is per-user, so it needs no admin rights, and it bundles everything (no Python or Node required).

> The binary isn't code-signed yet, so Windows SmartScreen will warn on first launch.
> Choose **More info → Run anyway**.

## Build from source

Prerequisites: Node.js ≥ 18, Python ≥ 3.11.

```powershell
# Math engine
cd backend/math
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt

# Backend (http://127.0.0.1:3001)
cd ..; npm install; npm run dev

# Frontend (http://localhost:5173)
cd ../frontend; npm install; npm run dev

# Desktop shell against the dev server
cd ../electron; npm install
$env:VITE_DEV_SERVER_URL = "http://localhost:5173"; npm start
```

Health check: `irm http://localhost:3001/health` → `{ "status": "ok", "mathEngine": "ok", ... }`

To build the installer: `frontend: npm run build` → `backend: npm run build:math` → `electron: npm run dist`.
Full steps are in [`docs/RELEASING.md`](docs/RELEASING.md).

## Testing

```powershell
cd backend/math; .venv\Scripts\python.exe -m pytest -q   # math engine
cd backend; npm test                                     # API and services
cd frontend; npx tsc --noEmit -p .                       # type check
```

CI runs all three suites on Windows for every pull request.

## Roadmap

v2 rebuilds the edge model on top of the existing pricing core. The full plan is in [`docs/ROADMAP-v2.md`](docs/ROADMAP-v2.md).

- [x] Data platform with a pluggable provider interface and a daily chain archive
- [x] Pricing core v2: dividends, American exercise, per-contract IV, volatility smile
- [x] Implied distribution, realized-vol forecast, volatility risk premium
- [x] Strategy optimizer and Kelly/stress-based sizing
- [x] Backtesting simulator and Research tab
- [ ] Code signing, auto-update, public release

## Credits

Designed, developed and maintained by **[Usmaan Aslam](https://github.com/flankyr)**:
product direction, architecture, trading methodology, review and release.

Built with AI assistance. Much of the implementation was written with
[Claude Code](https://claude.com/claude-code) working on feature branches.
Every change went through review, the test suites and CI before merging.

## License

[MIT](LICENSE) © 2026 Usmaan Aslam

## Disclaimer

Option Obelisk is an analysis tool, not financial advice. Options trading involves
substantial risk of loss. Verify every trade with your broker before placing it.

