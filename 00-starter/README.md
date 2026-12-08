# 00-starter

A blank [Reflex](https://reflex.dev) app. This is where the live build starts.

## Run it

```bash
uv sync
uv run reflex run
```

Open http://localhost:3000. You should see "Welcome to Reflex!".

## How it was made

```bash
uv init --python 3.12
uv add reflex
uv run reflex init --template blank --name floating_candle
```

The page lives in `floating_candle/floating_candle.py`.
