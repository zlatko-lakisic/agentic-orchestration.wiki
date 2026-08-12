# Agentic Orchestration — Wiki home

<p align="center">
  <img src="assets/ao-logo-horizontal.svg" alt="Agentic Orchestration" width="360" />
</p>

This wiki mirrors the **agentic-orchestration** monorepo: a YAML-driven, model-agnostic **CrewAI** orchestration layer with optional **MCP** tools, dynamic planning, browser UI, sessions, learning, and a local knowledge base.

![Agentic orchestration overview](assets/1.png)

## Who this is for

- Teams who want to **wire existing models, MCP servers, and APIs** into multi-step agent workflows **without** writing a new orchestration framework.
- Developers evaluating **proof-of-concept** setups using **catalogs** (`config/agent_providers/`, `config/mcp_providers/`) and **environment variables**.

## Wiki map

| Topic | Page |
|--------|------|
| Repository layout, components, data directories | [[Architecture]] |
| Deployed Kubernetes / edge k3s component map | [[System-architecture]] |
| Docker Compose, k3s / edge, Ollama deployment modes | [[Infrastructure]] · [[Ollama]] |
| Dual execution framework (CrewAI + pluggable backends) | [[Dual-execution-framework]] |
| K8s execution upgrade roadmap (pod-per-step, phased) | [[Kubernetes-execution-upgrade]] |
| Engine API daemon (Reach clients — warm FastAPI sidecar) | [[Engine-daemon-plan]] |
| **<img src="assets/ao-mark.svg" alt="AO" width="16" height="16" style="vertical-align:-3px" /> Reach + engine mTLS** (enroll, client certs, edge URLs) | [[Reach-and-mTLS]] |
| Agent societies roadmap (K6 — multi-agent autonomy, blackboard, delegation) | [[Agent-societies-roadmap]] |
| Full list of shipped **agent provider** YAML templates | [[Agent-provider-catalog]] |
| Platform agent harness (catalog health, CI tiers) | [[Agent-harness-roadmap]] |
| User-developed harness packs (per-agent scenarios, rubrics) | [[User-agent-harnesses]] |
| Shipped **MCP** catalog (HA, search, Exa, fetch, memory, filesystem, …) | [[MCP-providers]] |
| **RAG sources** (sqlite-fts, embedding, hybrid) | [[RAG-sources]] |
| **Agent skills** (procedural playbooks — shipped) | [[Agent-skills]] · [[Agent-skills-roadmap]] |
| Static workflows, router mode, `meta` blocks | [[Workflows-and-router]] |
| `--dynamic`, `--dynamic-iterative`, planner, controller | [[Dynamic-planning]] |
| Sessions, learning loop, KB, answer cache | [[Sessions-learning-and-knowledge-base]] |
| Environment variables (authoritative: `.env.example`) | [[Configuration]] |
| Ollama ownership (external / child process / k8s) | [[Ollama]] |
| Unit tests, GitHub Actions CI, test tiers | [[Testing-and-CI]] |
| Versioning, changelog, GitHub Releases | [[Releases]] |
| WebSocket UI, `AGENTIC_*` web env, scripts | [[Web-UI]] |
| Admin **Topology** live graph (component stubs) | [[Topology-dashboard]] |
| **External integrations** (OpenClaw and future hosts) | [[External-integrations]] |
| CLI flags and modes | [[CLI-reference]] |
| Dependencies, upstream projects, licenses | [[Third-party-projects]] |
| How to publish docs to **GitHub Pages** | [[GitHub-Pages-publish]] (GitLab Wiki publish is deprecated) |

## Recent project updates reflected here

- **v1.29.0** — Engine TLS/mTLS + Reach enrollment (`init-ca` / `mint-token` / `POST /api/v1/mtls/enroll`). Direct Reach↔engine trust (not via the security gateway / Web UI proxy). See [[Reach-and-mTLS]], [[Engine-daemon-plan]], [[Configuration]].
- **<img src="assets/ao-mark.svg" alt="AO" width="16" height="16" style="vertical-align:-3px" /> Reach v0.4.0** — Dart SDK `ReachMtlsConfig` + `ReachMtlsEnroller`; pin git ref `v0.4.0`.
- **Edge hosts** — ARM edge `https://172.16.90.20:8765` and NVR `https://10.0.10.16:8765` (mTLS required). Web UI remains `:30487`. Server certs use **IP SANs** for dial-by-IP clients (Dart).
- **v1.28.x** — Speech sidecars + hello advertisement; direct_agent empty-answer / MCP recovery fixes. See [[Releases]].
- **v1.27.x** — Session overlay + MCP tunnel for Reach; overlay Ollama ensure; edge `env.host`. See [[Engine-daemon-plan]].
- **v1.26.1** — Catalog VRAM filter uses AMD/Intel detection (not nvidia-only); engine `/health` exposes `hardware` snapshot. See [[Configuration]], [[Releases]].
- **v1.26.0** — AMD/Intel GPU metrics (macOS system_profiler+IORegistry, Linux amdgpu sysfs) alongside nvidia-smi. See [[Configuration]], [[Releases]].
- **v1.25.1** — macOS host metrics: Mach CPU + vm_stat memory (Intel/Apple Silicon); Linux MemAvailable-missing no longer lies at 100%. See [[Configuration]], [[Releases]].
- **Engine API daemon on ARM edge / NVR** — engine hostPort **8765**; web UI NodePort **30487**. See [[Engine-daemon-plan]], [[Infrastructure]], [[Reach-and-mTLS]].
- **v1.22.0** — Impartial QA advisory default-on; society + static hooks; faithfulness high-risk fails report. See [[Configuration]], [[Releases]].
- **v1.21.0** — Agent societies K6.2: message bus, society_* tools, moderator_picks/reactive protocols. See [[Agent-societies-roadmap]], [[Releases]].
- **v1.20.0** — S3/Redis run-store backends for step results (`AGENTIC_RUN_STORE_BACKEND`). See [[Kubernetes-execution-upgrade]], [[Configuration]], [[Releases]].
- **v1.19.0** — Unified impartial QA gate (`AGENTIC_IMPARTIAL_QA`) for finished dynamic deliverables. See [[Configuration]], [[Releases]].
- **v1.18.0** — Agent societies Phase 0 + K6.1 lite (charter YAML, round-robin runtime, delegate_task, edge smoke). See [[Agent-societies-roadmap]], [[Releases]].
- **v1.17.0** — Cloud anonymization Tier 3 (reversible tokens, optional Presidio NER, tool-result scrub, local vision preference). See [[Configuration]], [[Releases]].
- **v1.16.0** — Cloud anonymization Tier 1+2 (regex scrub, custom YAML patterns, local-only enforcement); edge hotfix mounts; nokogiri/DOMPurify bumps. See [[Configuration]], [[Releases]].
- **v1.15.0** — RAG **embedding** + **hybrid** backends (LiteLLM + local SQLite vector index; RRF merge). See [[RAG-sources]], [[Dynamic-planning]], [[Releases]].
- **v1.14.0** — Bargo Congress Trades MCP (`BARGO_API_KEY`); edge OpenClaw MCP hostPath sync + tool-leak harness; OpenAI streaming for OpenClaw ≥ 2026.7; OpenClaw MCP API smoke. See [[External-integrations]], [[MCP-providers]], [[Releases]].
- **v1.13.1** — CodeQL security fixes (crew log XSS hardening, fetch_url HTML tag filter). See [[Releases]] and [SECURITY.md](https://github.com/zlatko-lakisic/agentic-orchestration/blob/main/SECURITY.md).
- **v1.13.0 (GHCR / OpenClaw / bootstrap)** — public multi-arch container images on GHCR; edge pull via `AGENTIC_USE_GHCR=1`; runtime auto-ensure for venv/Ollama; OpenClaw and the shared orchestrate bridge. See [[External-integrations]], [[Infrastructure]], [[Web-UI]], [[Configuration]], [[Releases]].
- **v1.12.0** — Xquik MCP, media grounding harness, skill-echo stripping, HA vision plain-text fix. See [[MCP-providers]] and [[Releases]].
- **v1.11.0** — upload preview UI, audio uploads, media understanding MCPs. See [[Web-UI]] and [[MCP-providers]].
- **v1.10.0 (web / edge)** — security-gateway / legacy proxy session headers, host metrics over WebSocket, welcome message transcript persistence, composer lock during greet, edge NodePort-only networking. See [[Web-UI]] and [[Releases]].
- **v1.9.0 (web)** — tab-scoped sessions, PWA install, planner greeting, crew log sequence diagram, simple-chat path on edge.
- **Platform agent harness (v1.4.0)** — tiered per-catalog verification; CLI `--harness-agent` / `--harness-batch`; CI L0/L1; see [[Agent-harness-roadmap]].
- Dynamic runs now support file attachments via manifest (`--dynamic-attachments`), including web upload flow.
- Dynamic planner can be constrained to selected provider IDs (`--dynamic-agent-provider-ids`).
- Iterative mode supports optional per-round stdout streaming (`AGENTIC_DYNAMIC_ITER_STREAM_STEPS`).
- Web UI improved markdown rendering pipeline and exposes process health metadata (`/api/ping`).
- `--example healthcare|logistics` overlay flow is now documented in CLI references.
- **Agent skills** catalog shipped (`config/agent_skills/`, planner `skill_ids`, worker re-resolve). See [[Agent-skills]].

## Example vertical visuals

Healthcare vertical:

![Healthcare vertical banner](https://raw.githubusercontent.com/zlatko-lakisic/agentic-orchestration/main/examples/verticals/healthcare/banner.png)

Logistics vertical:

![Logistics vertical banner](https://raw.githubusercontent.com/zlatko-lakisic/agentic-orchestration/main/examples/verticals/logistics/banner.png)

## Source of truth in Git

The canonical codebase paths are:

- **Tool:** `agentic-orchestration-tool/` (`main.py`, `orchestration/`, `config/`)
- **Web:** `agentic-orchestration-web/`
- **Root:** `README.md`, `LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES.md`

When the wiki and repo diverge, prefer the **repository** for filenames, line-accurate behavior, and the latest YAML.

## Quick links (in the main repository)

- Root: `README.md`
- Tool: `agentic-orchestration-tool/README.md`
- Web: `agentic-orchestration-web/README.md`
- Environment template: `agentic-orchestration-tool/.env.example`
- Third-party list: `THIRD_PARTY_NOTICES.md`
- Community MCP index: [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — see [[MCP-providers]] for how our YAML maps to example entries there.
