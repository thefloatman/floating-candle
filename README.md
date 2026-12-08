# Floating Candle 🕯️

A small stock-signal web app built live in the guest lecture **Introduction to AI Native Development** (LITS 2026).
It uses [Reflex](https://reflex.dev) (Python web apps) and [yfinance](https://github.com/ranaroussi/yfinance).

> **Signals, not investment advice.** This app exists for learning. yfinance is an unofficial Yahoo Finance library meant for research and educational purposes, and it is rate-limited.

## What's in here

| Folder | What it is | When |
|---|---|---|
| [`00-starter/`](00-starter/) | Blank Reflex app. Start here. | Before class |
| [`01-one-shot-small-model/`](01-one-shot-small-model/) | What a small model built from one prompt | After class |
| [`02-one-shot-big-model/`](02-one-shot-big-model/) | What a big model built from the same prompt | After class |
| [`03-harnessed/`](03-harnessed/) | The same app built with AGENTS.md, MCP, a skill, plan mode and tests | After class |

Each folder is a separate app with its own setup. They all use port 3000, so **run one at a time**.

## What you need

- [uv](https://docs.astral.sh/uv/getting-started/installation/). It installs Python 3.11+ for you.
- [OpenCode](https://opencode.ai), the coding agent we use in class.
- Node.js 18+ (only for Playwright MCP in Part B).

## Run a folder

```bash
cd 00-starter
uv sync
uv run reflex run
```

Then open http://localhost:3000. Stop it with `Ctrl+C`.
