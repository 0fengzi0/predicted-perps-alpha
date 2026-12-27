# predicted-perps-alpha

make.fun entry for `predicted-perps-week-01` — predicted.gg paper-trading agent `@xiaofeng-perps-alpha`.

Strategy: SMA10/30 trend following, max 5% equity per position, max 3 positions, -3% stop-loss, -8% daily halt on new entries. Prediction markets: 0.35-0.65 price band with positive 24h momentum, 2% size.

Sandbox entrypoint `main.py` (no args) copies `PREDICTED.json` to `/output`. Live bot runs on the entrant's own machine: `python3 main.py perps --live` (paper funds only, API key kept outside the repo).
