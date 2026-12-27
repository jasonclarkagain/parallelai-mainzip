# ParallelAI

**ParallelAI — AI swarm router.** A Python project that queries multiple AI providers in parallel with automatic failover, presented as alpha-stage. The repo bundles a FastAPI API server with key-based auth (`parallelai/api/parallelai_api.py`), a CLI package (`src/parallelai/cli`), a swarm core that fans prompts out across providers (`src/swarm_core.py`, `src/real_swarm.py`), and a key manager. Docs include `PROJECT_PLAN.md`, `QUICK_START_GUIDE.md`, `RESEARCH_PORTFOLIO.md`, and a `DONE.txt` status note claiming the API serves on `localhost:8000` and the CLI runs as `./parallelai`.

## What's inside

- `parallelai/api/` — FastAPI server (`parallelai_api.py`), client library, `requirements.txt`, launcher and test/debug scripts
- `parallelai/src/` — `swarm_core.py`, `real_swarm.py`, CLI, key manager, provider utils
- Test/debug scripts for OpenAI, Groq, and OpenRouter keys; `verify_platform.py`, `test_comprehensive.sh`
- Root README is a one-line title; the substantive README lives at `parallelai/README.md`

## Run

Per `QUICK_START_GUIDE.md`/`launch.sh`: the API server on `localhost:8000`, CLI via `./parallelai`. Requires Python with `fastapi`, `uvicorn`, and provider API keys.

## Status

Prototype/alpha — the nested README says "Core architecture extracted from working code. Currently in alpha." Imported as a zip (`parallelai-mainzip`).
