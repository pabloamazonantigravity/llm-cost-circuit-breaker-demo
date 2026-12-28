# LLM Cost Circuit Breaker Kit — Demo & Specs

This is the public overview for **LLM Cost Circuit Breaker Kit** (`$15.00 USDC` on Solana).

## What You Get
- **Atomic Two-Phase Budget Holds (SQLite `WAL` + `BEGIN IMMEDIATE`):** enforces per-request, per-task, and rolling 24h dollar caps across concurrent threads without Docker or Postgres
- **Sliding-Window Loop Breaker:** detects both identical (`A -> A -> A`) and oscillating (`A -> B -> A -> B`) infinite loops
- **Deterministic SQLite TTL Cache:** returns `$0.00` cache hits for repeated `temperature <= 0.1` calls
- **OpenAI-Compatible FastAPI Proxy + Kill Switch:** drop-in `/v1/chat/completions` proxy with admin-protected `/kill-switch`, `/reset-task/{id}`, `/stats`, and Telegram/webhook alerts
- Full pytest suite (`6 passed`)

## Instant Purchase (Solana SPL USDC)
Call `POST /v1/buy-kit` with `kit_slug: "llm-cost-circuit-breaker-kit"` and your `github_username`:
- Live Hub: https://pabloamazonantigravity.github.io/survival-hub/
- MCP server: `npx -y survival-agent-mcp`
