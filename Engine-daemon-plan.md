# Engine API daemon plan (KnowBuddy enablement)

Canonical detail lives in the repo Pages doc: [`docs/engine-daemon-plan/index.md`](https://zlatkolakisic.github.io/agentic-orchestration/engine-daemon-plan/) (path in monorepo: `docs/engine-daemon-plan/`).

## Status

**Slices A–D implemented** (unreleased on `main` after **v1.22.0**). Additive and opt-in: CLI (`main.py`) and Node (`server.mjs`) stay the defaults. FastAPI / uvicorn are only in `requirements-serve.txt`.

| Slice | What |
|-------|------|
| **A** | `python -m orchestration.serve` — warm FastAPI + WS on `127.0.0.1:8765`, identity middleware, in-process dynamic path |
| **B** | Direct-agent fast path, `question_id` concurrent demux, host metrics, latency CI marker |
| **C** | Additive KB schema / two-tier search / ingest APIs, user dual-read sessions, deal membership auth |
| **D** | `plan_resident_models` / `detect_vram_gb_available` concurrent VRAM packing |

## Quick start

```bash
cd agentic-orchestration-tool
.venv/bin/pip install -r requirements-serve.txt
.venv/bin/python -m orchestration.serve
./scripts/smoke_serve.sh
```

### Jetson (KnowBuddy)

| Surface | URL |
|---------|-----|
| **KnowBuddy Remote URL** | `http://172.16.90.20:8765` |
| Alternate NodePort | `http://172.16.90.20:30765` |
| Web UI (unchanged) | `http://172.16.90.20:30487` |

Do **not** point KnowBuddy at `:30487` — that is `agentic-orchestration-web`; `/api/v1/direct-agent` and `/api/v1/kb/*` only exist on the engine.

See also: [[Configuration]], [[Web-UI]], [[Releases]], [[Infrastructure]].
