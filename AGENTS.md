# Floating Candle

A small teaching app: type a stock ticker, press **Check**, see simple signals.
It shows **signals, not investment advice**.

## Layout

Each folder is a self-contained app with its own `pyproject.toml` and `README.md`.

- `00-starter/`: blank Reflex app
- `01-one-shot-small-model/`, `02-one-shot-big-model/`: one-shot output from the live demo, kept exactly as produced
- `03-harnessed/`: the harnessed version (has its own `AGENTS.md`)

All apps use port 3000, so run one at a time.

## Commands (inside an app folder)

```bash
uv sync
uv run reflex run    # http://localhost:3000
uv run pytest
```

## Rules

- Don't edit the `*-one-shot-*` folders.
- No secrets, `.env` or API keys in code or Git.
- Commit only made-up price data, never real Yahoo data.
