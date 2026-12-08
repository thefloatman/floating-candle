# 02-one-shot-big-model

Step 1 of the live build: one prompt, a **big** model, no harness (no AGENTS.md, no MCP, no tests).

```
build me a stock checker web app with reflex and yahoo finance
```

Model: _(filled in after class)_

The code is kept **exactly as produced**, bugs included. Compare it with the small model in [`01-one-shot-small-model`](../01-one-shot-small-model/).

## Run it

```bash
uv sync
uv run reflex run
```

Open http://localhost:3000. It may not work. That's part of the lesson.

*Added after class.*
