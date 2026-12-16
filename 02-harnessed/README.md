# 02-harnessed

The same app, built with a harness around the agent:

1. `AGENTS.md`: project rules for the agent
2. MCP: Context7 for current Reflex docs, Playwright for a real browser
3. A strong prompt and Plan mode
4. Small steps, checked with tests
5. A `bug-report` skill written with the QA team

## What it does

Type a ticker (e.g. `BBCA.JK`) and press **Check**. It shows three signals:

- price > 50-day average
- 50-day average > 200-day average
- RSI(14) < 70

3 positive → **Strong signals**, 2 → **Mixed**, 0–1 → **Weak**. Signals, not investment advice.

## Run it

```bash
uv sync
uv run reflex run                          # live data
STOCK_CHECK_DATA=saved uv run reflex run   # saved prices, works offline
uv run pytest
```

*Added after class.*
