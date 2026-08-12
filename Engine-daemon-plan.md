# Engine API daemon plan (Reach client enablement)

Canonical detail lives in the repo Pages doc: [`docs/engine-daemon-plan/index.md`](https://zlatkolakisic.github.io/agentic-orchestration/engine-daemon-plan/) (path in monorepo: `docs/engine-daemon-plan/`).

## Status

**Slices A–D shipped** (from **v1.23.0**). **Session overlay + MCP tunnel** (**v1.27+**). **Speech hello advertisement** (**v1.28+**). **Engine TLS / mTLS + Reach enrollment** (**v1.29.0**).

Additive and opt-in: CLI (`main.py`) and Node (`server.mjs`) stay available. FastAPI / uvicorn / cryptography are in `requirements-serve.txt`.

| Slice | What |
|-------|------|
| **A** | `python -m orchestration.serve` — warm FastAPI + WS, identity middleware, in-process dynamic path |
| **B** | Direct-agent fast path, `question_id` concurrent demux, host metrics, latency CI marker |
| **C** | Additive KB schema / two-tier search / ingest APIs, user dual-read sessions, deal membership auth |
| **D** | `plan_resident_models` / concurrent VRAM packing |
| **Overlay** | `AGENTIC_SERVE_SESSION_OVERLAY` + `AGENTIC_SERVE_MCP_TUNNEL` for Reach `client.*` agents |
| **mTLS** | Optional TLS; client CA + enroll API for Reach — see [[Reach-and-mTLS]] |

## Quick start (local cleartext)

```bash
cd agentic-orchestration-tool
.venv/bin/pip install -r requirements-serve.txt
.venv/bin/python -m orchestration.serve
./scripts/smoke_serve.sh
```

## Edge deployments

| Surface | ARM edge (`172.16.90.20`) | x86/x64 (`10.0.10.16`) |
|---------|--------------|-----------------|
| **Engine (mTLS)** | `https://172.16.90.20:8765` | `https://10.0.10.16:8765` |
| Alternate NodePort | `30765` | `30765` |
| Web UI | `http://172.16.90.20:30487` | `http://10.0.10.16:30487` |

Cleartext `http://…:8765` is disabled when TLS env is set. Reach clients must use **https** + client cert (or enroll first). Do **not** point them at `:30487`.

Deploy: `git pull` on `/var/projects/agentic-orchestration`, then `bash agentic-orchestration-tool/scripts/jetson-deploy.sh`.

mTLS operator steps: [[Reach-and-mTLS]].

See also: [[Configuration]], [[Infrastructure]], [[Releases]], [[Web-UI]].
