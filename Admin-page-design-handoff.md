# <img src="assets/ao-mark.svg" alt="AO" width="18" height="18" style="vertical-align:-3px" /> Administration Page — Design Handoff

> **Audience:** Claude (or any designer/implementer) building an **Administration** surface for Agentic Orchestration.  
> **Date:** 2026-08-07  
> **Status:** Inventory + IA brief (not an implementation spec).  
> **Authoritative config source:** `agentic-orchestration-tool/.env.example` (inline comments).  
> **Related packages:** `agentic-orchestration` (monorepo), `agentic-orchestration-reach`, `agentic-orchestration-openclaw`.

---

## 0. How to use this document

1. Treat this as the **product + config inventory** for an Admin UI — not as permission to invent new backend APIs without checking the repos.
2. Today there is **no Administration page**. The Web UI only has **per-run settings** (mode, rounds, performance toggles, agent picker). Everything else is env / YAML / kubectl / CLI.
3. Prefer **grouped admin sections** over dumping 200+ env vars. Many vars are operator-only (K8s internals, smoke tests, latency CI) and should be **Advanced / hidden**, not first-class form fields.
4. Secrets (`*_API_KEY`, `*_TOKEN`, TLS keys) must be **write-only / masked** in any UI; never echo back full values.
5. Distinguish three config planes:
   - **Process env** (tool `.env` + web `.env` + edge `config/env.jetson` merge)
   - **YAML catalogs** (agents, MCP, skills, RAG, workflows, harnesses, societies)
   - **Runtime state** (sessions, KB SQLite, learning stats, deals membership, mTLS CA material)

---

## 1. Product overview

**Agentic Orchestration** is a **model-agnostic multi-agent orchestration engine** on CrewAI, plus a Node WebSocket chat UI, optional FastAPI **engine daemon**, Kubernetes execution, and client connectors (OpenClaw, <img src="assets/ao-mark.svg" alt="AO" width="16" height="16" style="vertical-align:-3px" /> Reach).

Thesis: get closer to general task processing by modeling a **coordinator loop** (plan → execute step → replan) with catalogs, tools (MCP), memory (sessions/KB/learning), and impartial QA — not by betting on one vendor model.

### Packages / surfaces

| Surface | Package / repo | Port (typical) | Role |
|---------|----------------|----------------|------|
| **Orchestration CLI** | `agentic-orchestration-tool/` (`main.py`) | n/a | Dynamic/iterative/society/static workflows |
| **Web chat UI** | `agentic-orchestration-web/` | `3847` local; edge NodePort **30487** | Browser chat over WebSocket; spawns Python CLI per message (or uses engine) |
| **Engine daemon** | `python -m orchestration.serve` | **8765** (NodePort **30765**) | Warm FastAPI + WS for <img src="assets/ao-mark.svg" alt="AO" width="16" height="16" style="vertical-align:-3px" /> Reach clients; KB APIs; direct-agent; mTLS |
| **<img src="assets/ao-mark.svg" alt="AO" width="16" height="16" style="vertical-align:-3px" /> Reach** | `agentic-orchestration-reach` | client SDK | Session overlays (`client.*` agents) + reverse MCP tunnel + optional speech/mTLS |
| **OpenClaw plugin** | `agentic-orchestration-openclaw` | host plugin | `POST /api/v1/orchestrate` bridge; MCP catalog sync to Agentic Orchestration |
| **K8s stack** | `deploy/k8s/` | — | Coordinator, warm-pool, delegation broker, run-store PVC, MCP gateways |
| **Vertical overlays** | `examples/verticals/` | healthcare **3850**, logistics **3851** | Domain context + extra agent/MCP YAML |

### Trust / identity model (critical for Admin)

- The engine **does not authenticate users itself**. Identity comes from:
  - Proxy headers (security gateway / reverse proxy): `X-Agentic-User-Name`, `X-Agentic-Session-Id` / `X-Warpgate-Session-Id` (security-gateway / legacy proxy session header)
  - Or **mTLS client cert** (Reach → engine)
- `AGENTIC_REQUIRE_IDENTITY=1` fails closed if identity missing.
- **Deal auth** (`AGENTIC_DEAL_AUTH` / implied by require-identity): membership in `__orchestrator_deals__/members.json` with roles `viewer` < `editor` < `owner`.
- Web UI must not be exposed to the public Internet without an identity-terminating proxy.

---

## 2. Existing UI (what Admin is *not*)

Current Web UI (`agentic-orchestration-web/public/index.html` + `app.js`) is a **chat app** with a **Run settings** rail/sheet:

| Control | Purpose |
|---------|---------|
| Mode | `dynamic` vs `dynamic-iterative` |
| Iterative rounds / Max rounds | Caps for iterative loop |
| Auto-adjust iterations | Controller-driven early stop |
| Skip final synthesis | No synthesis pass |
| Reset session on next send | Clear orchestrator session |
| Show crew log | Verbose crew stderr / diagram |
| Performance: reset session on simple chat | Clear bloated history for short prompts |
| Performance: limit planner session context | Cap planner turns / excerpts |
| Performance: skip faithfulness QA | Skip `AGENTIC_FINAL_QA` path for that run |
| Performance: skip learning eval | Skip `AGENTIC_LEARNING_EVAL` for that run |
| Agent picker | Optional constrain planner to selected catalog IDs |
| Attachments | Images/audio/video/docs → `_web_uploads/` |
| Ratings | Helpful / Not helpful → learning loop |
| Host metrics modal | CPU / mem / GPU (jtop on ARM edge) |

**Admin should be a separate route/page** (e.g. `/admin`) for operators — not mixed into Run settings.

---

## 3. Feature inventory (product capabilities)

Use this as the **feature checklist** for Admin “Overview / Status” and for deciding which toggles matter.

### 3.1 Planning & execution

| Feature | Entry points | Notes |
|---------|--------------|-------|
| **Dynamic planning** | `--dynamic`, Web mode Dynamic | LiteLLM planner → JSON plan → steps |
| **Iterative dynamic** | `--dynamic-iterative`, Web default often iterative | One step/round; replan; optional auto-controller |
| **Static workflows** | `config/workflows/*.yaml`, router `main.py "goal"` | Fixed crews; no LLM plan |
| **Router** | `ROUTER_OLLAMA_MODEL` + task text | Picks matching workflow YAML |
| **Execution backends** | `AGENTIC_EXECUTION_BACKEND` | `inprocess` (default), `subprocess`, `kubernetes` |
| **Step context inject** | `AGENTIC_STEP_CONTEXT_*` | Prior step output into next task |
| **Answer cache** | `AGENTIC_ANSWER_CACHE` | Same-goal replay in-session |
| **Domain provider suppression** | `AGENTIC_DOMAIN_PROVIDER_*` | Prefer specialists over general_purpose |
| **HF exec fallback** | `AGENTIC_EXEC_FALLBACK_*` | Swap failed HF tasks to local vision/etc. |

### 3.2 Catalogs

| Catalog | Path | Count / notes |
|---------|------|----------------|
| **Agent providers** | `config/agent_providers/` (~183 YAML) | Types: `openai`, `anthropic`, `ollama`, `huggingface`, `vllm`, `jetstream` |
| **Edge slim catalog** | `config/agent_providers_jetson/` | Edge local-Ollama subset |
| **MCP providers** | `config/mcp_providers/` | 12 shipped (search, HA, fetch, FS, memory, media, Bargo, Xquik, …) |
| **Agent skills** | `config/agent_skills/` | Procedural playbooks (not tools) |
| **RAG sources** | `config/rag_sources/` | `sqlite-fts` / `embedding` / `hybrid` |
| **Platform harnesses** | `config/agent_harnesses/` | L0–L3 profiles: general, research, write, vision, voice, coding, reason |
| **User harness packs** | `examples/verticals/.../harnesses/` | Domain scenarios |
| **Workflows** | `config/workflows/` | brainstorm, web_dev, healthcare brief, society hierarchical, smoke tests |
| **Society charters** | schema `config/schemas/society_charter.schema.json` | Multi-agent societies |

### 3.3 Memory, learning, QA

| Feature | Env / storage | Notes |
|---------|---------------|-------|
| **Sessions** | `__orchestrator_sessions__/` | Planner turns + crew excerpts |
| **Knowledge base** | `__orchestrator_kb__/kb.sqlite3` | FTS (+ optional embedding indexes); deal/user scopes on engine |
| **Learning loop** | `__orchestrator_learning__/` | stats, traces, pending ratings |
| **Faithfulness QA** | `AGENTIC_FINAL_QA` | Hallucination review (stderr) |
| **Impartial QA gate** | `AGENTIC_IMPARTIAL_QA*` | Unified advisory (default on) / hard fail opt-in |
| **Cloud anonymization** | `AGENTIC_ANONYMIZE_*` | Scrub PII before cloud LLM egress; Tier 3 reversible tokens + optional NER |

### 3.4 Tools & media

| Feature | Notes |
|---------|-------|
| **MCP per step** | Credential-gated; goal-match; K8s transport matrix |
| **Skills injection** | Task description or backstory |
| **RAG inject / tool** | Citations `[rag:id#chunk]`; grounding check |
| **Attachments** | `--dynamic-attachments`; video frame extract + vision synopsis |
| **Media MCP** | `media_understand`, audio transcribe, video analyze |
| **Speech sidecars** | Optional STT `:8090` / TTS `:8091` advertised on engine `hello` |

### 3.5 Multi-agent societies

| Feature | Notes |
|---------|-------|
| **Societies** | `--society CHARTER.yaml` — turns, blackboard, controller, message bus, `delegate_task` |
| **Hierarchical crew** | `workflow_society_hierarchical_panel.yaml` + `AGENTIC_CREW_MANAGER_MODEL` |

### 3.6 Deploy / edge / clients

| Feature | Notes |
|---------|-------|
| **K8s coordinator** | Web + planner in-cluster |
| **Warm pool** | Reuse workers from PVC queue (`AGENTIC_K8S_WARM_POOL_ENABLED`) |
| **Delegation broker** | `k8s_delegate_task` child Jobs (`AGENTIC_K8S_DELEGATION_ENABLED`) |
| **Edge deploy** | `jetson-deploy.sh`; NodePort 30487 web; optional engine 8765 |
| **OpenClaw** | Orchestrate bridge + MCP sync hostPath |
| **<img src="assets/ao-mark.svg" alt="AO" width="16" height="16" style="vertical-align:-3px" /> Reach clients** | Engine WS overlays + MCP tunnel + mTLS enroll |
| **Verticals** | Healthcare, logistics overlays |

### 3.7 Harness / verification

| Feature | Notes |
|---------|-------|
| **Platform harness** | `--harness-agent` / `--harness-batch` tiers static→capability |
| **User harness** | `--harness-dir`, `--user-harness-run-all` |
| **Artifact verify** | `AGENTIC_VERIFY` — npm install/test/build under `__output__/` |

---

## 4. Suggested Admin information architecture

Propose these **primary sections** (tabs or left nav). Map features → UI; bury deep ops under Advanced.

```
Admin
├── Overview / Health
├── Credentials & providers          # API keys, Ollama, HF, TPU endpoints
├── Planner & run defaults           # model, rounds, sessions, answer cache
├── Catalogs                         # agents / MCP / skills / RAG / workflows (browse + enable paths)
├── Execution & infrastructure       # backend, run-store, K8s, warm pool, engine
├── Memory & quality                 # KB, learning, QA, anonymization
├── Security & identity              # headers, require-identity, deals, mTLS, API keys for bridges
├── Integrations                     # OpenClaw, Reach, speech, Home Assistant, search MCPs
├── Verticals & overlays             # healthcare/logistics context paths
└── Advanced / Raw env               # escape hatch: search + edit remaining vars
```

### 4.1 Overview / Health (read-mostly)

**Show:**

- Process identity: `GET /api/ping` (web and/or engine) — instance id, pid
- Session headers resolved: `GET /api/session`
- Host metrics: `GET /api/host-metrics` (CPU/mem/GPU/jtop)
- Engine health: `GET /health` on `:8765`
- Catalog counts: agents / MCP / skills / RAG loaded (from `GET /api/agent-providers` + filesystem)
- Active feature flags summary: execution backend, KB on/off, learning, anonymize, impartial QA, session overlay, MCP tunnel, TLS
- Ports: web `AGENTIC_WEB_PORT` / 30487, engine 8765 / 30765
- One-writer warning: Node CLI spawn vs engine must not both write `kb.sqlite3`

**Actions (ops-aware, confirm dialogs):**

- Restart coordinator / engine (document as kubectl — may be out of band for v1 Admin)
- “Apply edge env merge” is deploy-script territory — link docs, don’t reimplement blindly

### 4.2 Credentials & providers

**Purpose:** Make models runnable.

| Field group | Vars | UI type | Notes |
|-------------|------|---------|-------|
| OpenAI | `OPENAI_API_KEY`, `OPENAI_MODEL_NAME`, `OPENAI_BASE_URL` | secret + text | Compatible servers OK |
| Anthropic | `ANTHROPIC_API_KEY`, `ANTHROPIC_BASE_URL` | secret + text | |
| Hugging Face | `HF_TOKEN` / `HUGGINGFACE_API_KEY`, `HUGGINGFACE_API_BASE` | secret + text | |
| Ollama | `AGENTIC_OLLAMA_MODE`, `OLLAMA_API_BASE`, `OLLAMA_HOST`, `ROUTER_OLLAMA_MODEL` | ownership + URL | Modes: external / managed_process / managed_k8s — [[Ollama]] |
| vLLM / JetStream | `VLLM_BASE_URL`, `VLLM_API_KEY`, `JETSTREAM_BASE_URL`, `JETSTREAM_API_KEY` | URL + secret | TPU endpoints |
| Keepalive | `AGENTIC_OLLAMA_KEEPALIVE*`, `AGENTIC_OLLAMA_KEEP_ALIVE`, `AGENTIC_OLLAMA_NUM_PARALLEL` | toggles | Warm resident models |
| Auto-ensure | `AGENTIC_AUTO_ENSURE_RUNTIME`, `AGENTIC_AUTO_ENSURE_OLLAMA_IN_K8S` | toggles | Install/pull models |

**Catalog selection:**

- `AGENTIC_AGENT_PROVIDERS_CATALOG` (e.g. edge slim vs full)
- `AGENTIC_EXTRA_AGENT_PROVIDERS_CATALOG_DIRS`
- `AGENTIC_OPENAI_PROXY_DYNAMIC_AGENT_PROVIDER_IDS` (comma IDs for OpenAI-proxy / constrained dynamic)

### 4.3 Planner & run defaults

| Control | Vars / behavior | Default |
|---------|-----------------|---------|
| Planner model | `AGENTIC_PLANNER_MODEL` | often unset → openai default; edge `ollama/llama3.2:3b` |
| Use LiteLLM | `AGENTIC_PLANNER_USE_LITELLM` | `1` |
| Max plan steps | `AGENTIC_PLANNER_MAX_STEPS` | `8` |
| JSON mode | `AGENTIC_PLANNER_JSON_MODE` | `1` |
| Repair retry | `AGENTIC_PLANNER_REPAIR_RETRY` | `1` |
| 429 retries / context trim | `AGENTIC_PLANNER_429_RETRIES`, `CONTEXT_TURNS`, `MESSAGE_CHARS` | |
| Timeout / debug | `AGENTIC_PLANNER_TIMEOUT_SEC`, `DEBUG`, `PROGRESS_LOG` | |
| Iterative rounds | `AGENTIC_DYNAMIC_ITERATIVE_ROUNDS/MAX/MIN` | 4 / 8 / 1 (edge 2/3/1) |
| Controller model | `AGENTIC_ITERATIVE_CONTROLLER_MODEL` | |
| Stream iterative steps | `AGENTIC_DYNAMIC_ITER_STREAM_STEPS` | off |
| Answer cache | `AGENTIC_ANSWER_CACHE` | on |
| Progress lines | `AGENTIC_PROGRESS` | on |
| Step context | `AGENTIC_STEP_CONTEXT_INJECT`, `CHARS` | on / 4000 |
| Session slug | `AGENTIC_ORCHESTRATOR_SESSION`, `DEFAULT_SESSION` | `default` |
| Session caps | `MAX_PLANNER_TURNS`, `EXCERPT_CHARS`, `TASK_*_CHARS` | |
| Web UI defaults | `AGENTIC_WEB_DEFAULT_*` | seeds hello `uiDefaults` |
| Planner greeting | `AGENTIC_WEB_PLANNER_GREET`, `WELCOME_MESSAGE` | on |
| Domain suppression | `DOMAIN_PROVIDER_MATCH_MIN`, `DISABLE_*`, `GENERAL_PURPOSE_AGENT_IDS` | |
| Strict planner IDs | `PLANNER_STRICT_PROVIDER_IDS`, `REMAP_ANY_UNKNOWN_ID`, `SINGLE_AGENT_LLM` | |

### 4.4 Catalogs (browse + paths)

Admin should **list** catalog entries (id, type, enabled/credential-gated, planner_hint) and allow editing **overlay paths**, not necessarily full YAML authoring in v1.

#### Agent provider YAML fields (schema-ish)

```yaml
id: gpt_reason                 # required — plan references
type: openai                   # openai|anthropic|ollama|huggingface|vllm|jetstream
model: gpt-4o
role / goal / backstory
planner_hint / good_for
harness_profile: reason
min_vram_gb: 0
hardware:
  architecture: [cpu, gpu]     # optional
general_purpose: true          # optional — domain suppression
society_capable: true          # optional — societies
selfcontained: true            # optional — Ollama auto-ensure
exec_fallback_provider: ...    # optional HF fallback
verbose / allow_delegation
```

#### MCP providers (shipped)

| id | Transport | Required env / enable |
|----|-----------|------------------------|
| `search_brave` | streamable_http | `BRAVE_SEARCH_API_KEY`, `BRAVE_SEARCH_MCP_URL` |
| `search_tavily` | streamable_http | `TAVILY_API_KEY`, `TAVILY_MCP_URL` |
| `search_exa` | stdio (npx) | `EXA_API_KEY` |
| `home_assistant` | streamable_http | `HOME_ASSISTANT_URL`, `HOME_ASSISTANT_TOKEN` |
| `fetch_url` | stdio | `AGENTIC_MCP_FETCH_ENABLED=1` |
| `filesystem_local` | stdio | `FILESYSTEM_MCP_ALLOWED_DIRECTORY` |
| `memory_knowledge_graph` | stdio | `AGENTIC_MCP_MEMORY_MCP_ENABLED=1` |
| `media_understand` | stdio | `AGENTIC_MCP_MEDIA_ENABLED=1` |
| `media_audio_transcribe` | stdio | media enabled + whisper |
| `media_video_analyze` | stdio | media enabled |
| `bargo_congress` | (catalog) | `BARGO_API_KEY` |
| `xquik` | (catalog) | `XQUIK_API_KEY` |
| OpenClaw synced | e.g. `openclaw_filesystem` | hostPath + `AGENTIC_EXTRA_MCP_PROVIDERS_PATH` |
| Plant knowledge (edge) | HTTP | `PLANT_KNOWLEDGE_MCP_URL`, `AGENTIC_K8S_EXTRA_HTTP_MCPS` |

MCP YAML typically: `id`, `description`, `capabilities`, `good_for`, `planner_hint`, `user_goal_keywords`, transport block (`streamable_http` / stdio command).

#### Skills

Shipped: `echo_skill`, `echo_backstory_skill`, `release_process`, `pr_review` (+ edge extras e.g. irrigation).

Env: `AGENTIC_AGENT_SKILLS_CATALOG`, `EXTRA_AGENT_SKILLS_PATH`, `SKILLS_MAX_CHARS_PER_TASK`, `DISABLE_SKILL_GOAL_MATCH`, `STRICT_SKILL_IDS`.

#### RAG

| Field | Notes |
|-------|-------|
| `id` | Planner `rag_ids` |
| `backend` | `sqlite-fts` \| `embedding` \| `hybrid` |
| `mode` | `inject` \| `tool` |
| `path` / `provider` / `index` / `top_k` / `max_tokens` | |
| Global | `AGENTIC_RAG_INJECT_MAX_TOKENS` (6000), `EXTRA_RAG_SOURCES_PATH`, embed batch/max docs |

Default source: `orchestrator_kb` (sqlite-fts over KB).

#### Workflows (shipped)

`workflow.yaml`, `workflow_brainstorm.yaml`, `workflow_web_dev.yaml`, `workflow_healthcare_commercial_brief.yaml`, `workflow_society_hierarchical_panel.yaml`, smoke tests (fetch/filesystem/skills).

### 4.5 Execution & infrastructure

| Control | Vars | Meaning |
|---------|------|---------|
| Backend | `AGENTIC_EXECUTION_BACKEND` | `inprocess` \| `subprocess` \| `kubernetes` |
| Subprocess workers | `AGENTIC_SUBPROCESS_WORKERS` | `1` = real `--execute-step` workers |
| Run store path | `AGENTIC_RUN_STORE_PATH` | Shared step handoffs |
| Run store backend | `AGENTIC_RUN_STORE_BACKEND` | `filesystem` \| `s3` \| `redis` + S3/Redis vars |
| User namespaces | `AGENTIC_SESSION_USER_NAMESPACE`, `RUN_STORE_USER_NAMESPACE` | Opt-in multi-user paths |
| K8s namespace/PVC | `AGENTIC_K8S_NAMESPACE`, `RUN_STORE_PVC`, `MOUNT`, `VOLUME`, `HOST_PATH` | |
| Worker image/resources | `WORKER_IMAGE`, `WORKER_RESOURCES`, Job TTL/timeout | |
| Env secret | `AGENTIC_K8S_ENV_SECRET` | `agentic-orchestrator-env` |
| Stdio MCP policy | `ALLOW_STDIO_MCPS`, `WORKER_STDIO_MCPS`, `POD_SIDECAR_MCPS`, gateway URLs | |
| Warm pool | `AGENTIC_K8S_WARM_POOL_ENABLED`, `AGENTIC_WARM_POOL_OLLAMA_PREWARM` | |
| Delegation | `AGENTIC_K8S_DELEGATION_ENABLED`, timeout | edge sets `0` |
| GPU scheduling | `GPU_NODE_SELECTOR`, `GPU_PROVIDER_IDS` | |
| Log format | `AGENTIC_LOG_FORMAT` | `text` \| JSON for Loki |
| Hardware filter | `ASSUME_GPU/TPU/VRAM`, `AVAILABLE_ARCHITECTURES`, `MAX_VRAM_*`, `DISABLE_HARDWARE_FILTER`, `VRAM_HEURISTICS` | |
| Resident models | `AGENTIC_VRAM_GB`, `RESIDENT_HEADROOM_GB`, `MAX_RESIDENT_MODELS` | Engine packing |
| Edge platform | `AGENTIC_EDGE_PLATFORM=jetson`, `AGENTIC_OLLAMA_RUNTIME` | Detection / heuristics |
| Engine enable | `AGENTIC_JETSON_ENABLE_ENGINE` | Deploy script toggle |
| Engine bind | `AGENTIC_SERVE_HOST/PORT/LOG_LEVEL`, `MAX_CONCURRENT_RUNS` | |
| Session overlay | `SERVE_SESSION_OVERLAY*`, `SERVE_MCP_TUNNEL` | Reach |
| Host metrics | `WEB_HOST_METRICS_PUSH_MS`, `HOST_METRICS_PROC_ROOT`, `JETSON_JTOP_METRICS_PATH` | |

**Web process vars** (`agentic-orchestration-web/.env`):

| Var | Role |
|-----|------|
| `AGENTIC_WEB_HOST` / `PORT` | Bind (default port 3847) |
| `AGENTIC_TOOL_ROOT` / `PYTHON` | Path to tool + interpreter |
| `AGENTIC_WEB_KILL_PORT` | Aggressive stop on Linux |
| `AGENTIC_WEB_PERSIST_UPLOADS` | Keep `_web_uploads` |
| OpenAI-proxy caps | `OPENAI_PROXY_MAX_*_BYTES`, `FETCH_MEDIA_URLS`, session reset |
| Bridge keys | `AGENTIC_ORCHESTRATE_API_KEY`, `AGENTIC_CHAT_COMPLETIONS_API_KEY` |
| Prose | Server sets `AGENTIC_WEB_PROSE_DELIVERABLE=1` for chat runs |

### 4.6 Memory & quality

| Area | Vars | Default / note |
|------|------|----------------|
| KB | `AGENTIC_KB`, `KB_MAX_HITS`, `SNIPPET_CHARS`, `DOC_CHARS` | on / 4 / 600 / 20000 |
| Learning | `AGENTIC_LEARNING`, `LEARNING_EVAL`, `EVAL_MODEL`, goal/output chars | |
| Final QA | `AGENTIC_FINAL_QA`, `QA_MODEL`, chars | edge: off |
| Impartial QA | `IMPARTIAL_QA`, `FAIL`, `MIN_SCORE`, `EVAL`, rubric/assertions files, faithfulness* | on, advisory |
| Anonymize | `ANONYMIZE_CLOUD`, `CLOUD_PROVIDER_TYPES`, pattern paths | on |
| Tier 3 | `REVERSIBLE`, `NER`, `NER_ENTITIES`, `TOOL_RESULTS`, `VISION_LOCAL/MODEL` | |
| Harness feed | `HARNESS_*`, `USER_HARNESS_*` | |
| Video pipeline | `AGENTIC_VIDEO_*` | frames + synopsis |
| Media models | `MEDIA_WHISPER_MODEL`, `MEDIA_VISION_MODEL` | |
| Attachments absolute | `AGENTIC_ATTACHMENTS_ALLOW_ABSOLUTE` | dangerous escape hatch |
| Verify artifacts | `AGENTIC_VERIFY` | |

**Engine KB APIs** (deal-scoped when auth on):

- `POST /api/v1/kb/ingest`
- `POST /api/v1/kb/upsert`
- `GET /api/v1/kb/search?q=&dealId=`
- `DELETE /api/v1/kb/scope/{deal_id}`

Admin could expose KB search / ingest / deal wipe for operators.

### 4.7 Security & identity

| Control | Vars / location | Notes |
|---------|-----------------|-------|
| Require identity | `AGENTIC_REQUIRE_IDENTITY` | 401 / WS 1008 |
| User header names | `AGENTIC_WEB_USER_NAME_HEADER` | comma list |
| Session header names | `AGENTIC_WEB_SESSION_ID_HEADER` | |
| Deal auth | `AGENTIC_DEAL_AUTH` + `__orchestrator_deals__/members.json` | roles viewer/editor/owner |
| Orchestrate API key | `AGENTIC_ORCHESTRATE_API_KEY` | OpenClaw / bridge |
| Chat completions key | `AGENTIC_CHAT_COMPLETIONS_API_KEY` | fallback |
| Engine TLS | `SERVE_TLS_CERTFILE/KEYFILE/CA_FILE`, `REQUIRE_CLIENT_CERT` | Reach mTLS |
| mTLS ops | CLI `python -m orchestration.serve.mtls` | `init-ca`, `issue-server`, `mint-token`, `print-ca` |
| mTLS APIs | `GET /api/v1/mtls/ca`, `POST /api/v1/mtls/enroll` | public enroll |
| Material dir | `__orchestrator_mtls__/ca/` | gitignored |
| CrewAI headless | `CREWAI_TESTING=true`, `CREWAI_TRACING_ENABLED=false` | avoid stdin prompts |
| Filesystem sandbox | `FILESYSTEM_MCP_ALLOWED_DIRECTORY` | absolute allowed root |
| MCP goal match | `DISABLE_MCP_GOAL_MATCH`, tool hint disable | |

**Admin UX for deals:** list members, add/remove user↔deal↔role.  
**Admin UX for mTLS:** show CA fingerprint, mint enroll token (TTL), list issued clients if stored, never download server key via browser without strong auth.

### 4.8 Integrations

| Integration | Config | Admin needs |
|-------------|--------|-------------|
| **OpenClaw** | Plugin config + `ORCHESTRATE_API_KEY`; MCP path `/openclaw/mcp-providers` | Base URL to web `:30487`; show sync path status |
| **<img src="assets/ao-mark.svg" alt="AO" width="16" height="16" style="vertical-align:-3px" /> Reach** | Overlay + tunnel + optional mTLS/speech | Engine URL `:8765` not web port; overlay TTL/limits |
| **Speech** | `AGENTIC_SPEECH_*` | Enable + advertise STT/TTS URLs + token |
| **Home Assistant** | URL + token | Test connection |
| **Search MCPs** | Tavily/Brave/Exa keys + URLs | |
| **Direct agent** | `AGENTIC_DIRECT_AGENT_CONTEXT_CHARS` | Engine `POST /api/v1/direct-agent` |
| **Societies** | `AGENTIC_SOCIETY_*` | Defaults for charters |

### 4.9 Verticals & overlays

| Control | Vars |
|---------|------|
| Inline context | `AGENTIC_ORCHESTRATOR_CONTEXT` |
| Context file | `AGENTIC_ORCHESTRATOR_CONTEXT_FILE` |
| Extra agent dirs | `AGENTIC_EXTRA_AGENT_PROVIDERS_CATALOG_DIRS` |
| Extra MCP path | `AGENTIC_EXTRA_MCP_PROVIDERS_PATH` |
| Extra skills | `AGENTIC_EXTRA_AGENT_SKILLS_PATH` |
| Extra harness dirs | `AGENTIC_EXTRA_AGENT_HARNESS_DIRS` |
| Healthcare MCP tools | `AGENTIC_MCP_HEALTHCARE_TOOLS_ENABLED` |
| CLI `--example` | `healthcare`, `logistics`, `society_research_panel` |

### 4.10 Societies (dedicated subsection or Advanced)

| Var | Default | Meaning |
|-----|---------|---------|
| `AGENTIC_SOCIETY_MAX_TURNS` | 12 | Ceiling 200 |
| `AGENTIC_SOCIETY_MAX_DELEGATIONS` | 3 | Ceiling 50 |
| `AGENTIC_SOCIETY_REQUIRE_CAPABLE` | 1 | Require `society_capable` |
| `AGENTIC_SOCIETY_CONTROLLER` | 1 | Mid-run controller LLM |
| `AGENTIC_SOCIETY_CONTROLLER_MODEL` | unset | Fallback chain |
| `AGENTIC_SOCIETY_CONTROLLER_EXCERPT_CHARS` | 12000 | |
| `AGENTIC_SOCIETY_BLACKBOARD_CHARS` | 12000 | |
| `AGENTIC_SOCIETY_MESSAGE_TOOLS` | 1 | K6.2 bus tools |
| `AGENTIC_SOCIETY_MESSAGE_SUMMARY_N/CHARS` | 8 / 700 | |
| `AGENTIC_SOCIETY_MESSAGE_CHARS` | 8000 | |
| `AGENTIC_SOCIETY_SESSION` | charter id | |
| `AGENTIC_SOCIETY_DELEGATE` | 0 | Outside societies |
| `AGENTIC_SOCIETY_DELEGATE_RESULT_CHARS` | 6000 | |
| `AGENTIC_CREW_MANAGER_MODEL` | OPENAI model | Hierarchical process |

---

## 5. Complete env var catalog (by Admin section)

> Defaults below are from docs / `.env.example` comments. Unset often means “use code default.” Always re-check `.env.example` when implementing.

### 5.1 LLM credentials & endpoints

| Variable | Typical default | What it does |
|----------|-----------------|--------------|
| `OPENAI_API_KEY` | required for OpenAI agents | Cloud OpenAI / compatible |
| `OPENAI_MODEL_NAME` | `gpt-4o-mini` | Default OpenAI model name |
| `OPENAI_BASE_URL` | unset → cloud | OpenAI-compatible base (`/v1` appended) |
| `ANTHROPIC_API_KEY` | unset | Claude providers |
| `ANTHROPIC_BASE_URL` | Anthropic cloud | Proxy/region |
| `HF_TOKEN` / `HUGGINGFACE_API_KEY` | unset | Hub Inference |
| `HUGGINGFACE_API_BASE` | unset | Custom endpoint |
| `OLLAMA_HOST` | `http://127.0.0.1:11434` | Ollama HTTP (or `http://agentic-ollama:11434` when managed_k8s) |
| `OLLAMA_API_BASE` | same intent as above | LiteLLM planner Ollama base — pin for ownership mode ([[Ollama]]) |
| `OLLAMA_NUM_PARALLEL` | 2 when Agentic Orchestration starts serve | Concurrent generations |
| `ROUTER_OLLAMA_MODEL` | `llama3.2` | Static workflow router |
| `VLLM_BASE_URL` / `VLLM_API_KEY` | unset | TPU vLLM |
| `JETSTREAM_BASE_URL` / `JETSTREAM_API_KEY` | unset | TPU JetStream |

### 5.2 Planner

| Variable | Default | What it does |
|----------|---------|--------------|
| `AGENTIC_PLANNER_MODEL` | openai-ish default | LiteLLM model id (`openai/…`, `ollama/…`, …) |
| `AGENTIC_PLANNER_USE_LITELLM` | `1` | `0` = legacy OpenAI HTTP |
| `AGENTIC_PLANNER_MAX_STEPS` | `8` | Cap steps in plan |
| `AGENTIC_PLANNER_JSON_MODE` | `1` | `response_format` json |
| `AGENTIC_PLANNER_REPAIR_RETRY` | `1` | Retry invalid JSON once |
| `AGENTIC_PLANNER_429_RETRIES` | `2` | Backoff on 429 |
| `AGENTIC_PLANNER_CONTEXT_TURNS` | `6` | Shrink context on TPM |
| `AGENTIC_PLANNER_MESSAGE_CHARS` | `8000` | Truncate long messages |
| `AGENTIC_PLANNER_TIMEOUT_SEC` | unset | LiteLLM timeout |
| `AGENTIC_PLANNER_DEBUG` | off | Dump raw planner text |
| `AGENTIC_PLANNER_DEBUG_CHARS` | `6000` | |
| `AGENTIC_PLANNER_PROGRESS_LOG` | on | Stderr before LLM call |
| `AGENTIC_PLANNER_STRICT_PROVIDER_IDS` | off | No remap safety net |
| `AGENTIC_PLANNER_REMAP_ANY_UNKNOWN_ID` | off | Remap unknown ids (risky) |
| `AGENTIC_PLANNER_SINGLE_AGENT_LLM` | off | Force LLM even for 1 agent |
| `AGENTIC_DOMAIN_PROVIDER_MATCH_MIN` | `4` | Lexical specialist threshold |
| `AGENTIC_DISABLE_DOMAIN_PROVIDER_SUPPRESSION` | off | Keep general agents |
| `AGENTIC_GENERAL_PURPOSE_AGENT_IDS` | unset | Extra general ids |
| `AGENTIC_EXEC_FALLBACK_PROVIDER_ID` | `ollama_llava` | HF failure fallback |
| `AGENTIC_EXEC_FALLBACK_REPLACE_ANY_HF` | `0` | Replace all HF tasks |

### 5.3 Sessions / iterative / answer cache

| Variable | Default | What it does |
|----------|---------|--------------|
| `AGENTIC_ORCHESTRATOR_SESSION` | unset | Session slug |
| `AGENTIC_ORCHESTRATOR_DEFAULT_SESSION` | `default` | Slug when unset |
| `AGENTIC_ORCHESTRATOR_MAX_PLANNER_TURNS` | `12` | Stored turn pairs |
| `AGENTIC_ORCHESTRATOR_EXCERPT_CHARS` | `15000` | Crew excerpt length |
| `AGENTIC_ORCHESTRATOR_TASK_DESC_CHARS` | `500` | Snapshot trim |
| `AGENTIC_ORCHESTRATOR_TASK_OUTPUT_CHARS` | `320` | Snapshot trim |
| `AGENTIC_SESSION_USER_NAMESPACE` | `0` | `users/<id>/` sessions |
| `AGENTIC_DYNAMIC_ITERATIVE_ROUNDS` | `4` | Target rounds |
| `AGENTIC_DYNAMIC_ITERATIVE_MAX_ROUNDS` | `8` | Auto max |
| `AGENTIC_DYNAMIC_ITERATIVE_MIN_ROUNDS` | `1` | Auto min |
| `AGENTIC_ITERATIVE_CONTROLLER_MODEL` | unset | Auto-controller LLM |
| `AGENTIC_ITERATIVE_CONTROLLER_EXCERPT_CHARS` | `12000` | |
| `AGENTIC_DYNAMIC_ITER_STREAM_STEPS` | off | Print each round |
| `AGENTIC_ANSWER_CACHE` | `1` | Same-goal replay |
| `AGENTIC_STEP_CONTEXT_INJECT` | `1` | Prior step → next |
| `AGENTIC_STEP_CONTEXT_CHARS` | `4000` | |
| `AGENTIC_PROGRESS` | `1` | Progress stderr |

### 5.4 Hardware / VRAM

| Variable | Default | What it does |
|----------|---------|--------------|
| `AGENTIC_AVAILABLE_ARCHITECTURES` | detected | `cpu,gpu,tpu` override |
| `AGENTIC_ASSUME_GPU` / `ASSUME_TPU` | off | Force availability |
| `AGENTIC_ASSUME_VRAM_GB` / `AGENTIC_VRAM_GB` | detected | Budget override |
| `AGENTIC_MAX_VRAM_FRACTION` | unset | Fraction of VRAM |
| `AGENTIC_MAX_VRAM_GB` | unset | Absolute cap |
| `AGENTIC_DISABLE_HARDWARE_FILTER` | off | Never drop by VRAM |
| `AGENTIC_VRAM_HEURISTICS` | on | Ollama size heuristics |
| `AGENTIC_HARDWARE_FILTER_QUIET` | off | Silence exclusion log |
| `AGENTIC_RESIDENT_HEADROOM_GB` | `1` | Packing reserve |
| `AGENTIC_MAX_RESIDENT_MODELS` | `4` | Cap (max 32) |
| `AGENTIC_CREDENTIAL_SKIP_SUMMARY_AT` | `8` | Summarize skips |
| `AGENTIC_CREDENTIAL_SKIP_VERBOSE` | off | Per-provider skip lines |

### 5.5 Execution / run store / K8s

| Variable | Default | What it does |
|----------|---------|--------------|
| `AGENTIC_EXECUTION_BACKEND` | `inprocess` | Backend selector |
| `AGENTIC_SUBPROCESS_WORKERS` | `0` | Real subprocess steps |
| `AGENTIC_RUN_STORE_PATH` | temp | Shared volume path |
| `AGENTIC_RUN_STORE_BACKEND` | `filesystem` | Results backend |
| `AGENTIC_RUN_STORE_S3_*` | — | Bucket/prefix/endpoint/creds |
| `AGENTIC_RUN_STORE_REDIS_*` | URL localhost | Redis results + TTL |
| `AGENTIC_RUN_STORE_USER_NAMESPACE` | `0` | Per-user run roots |
| `AGENTIC_K8S_*` | see §4.5 | Full cluster policy set |
| `AGENTIC_LOG_FORMAT` | `text` | Structured logs |

### 5.6 Engine / Reach / speech / TLS

| Variable | Default | What it does |
|----------|---------|--------------|
| `AGENTIC_SERVE_HOST` | `127.0.0.1` | Bind (edge `0.0.0.0`) |
| `AGENTIC_SERVE_PORT` | `8765` | Engine port |
| `AGENTIC_SERVE_LOG_LEVEL` | `info` | uvicorn |
| `AGENTIC_SERVE_MAX_CONCURRENT_RUNS` | `8` | Cap 64 |
| `AGENTIC_SERVE_SESSION_OVERLAY` | unset | Enable overlays |
| `AGENTIC_SERVE_MCP_TUNNEL` | unset | Reverse MCP tunnel |
| `AGENTIC_SERVE_SESSION_OVERLAY_ENSURE_OLLAMA` | on w/ overlay | Pull missing models |
| `AGENTIC_SERVE_SESSION_OVERLAY_TTL_S` | `3600` | Idle TTL 30–86400 |
| `AGENTIC_SERVE_SESSION_OVERLAY_MAX_BYTES` | `524288` | Payload cap |
| `AGENTIC_SERVE_SESSION_OVERLAY_MAX_ENTRIES` | `64` | Entry cap |
| `AGENTIC_SERVE_TLS_*` | unset | Cert/key/CA/require |
| `AGENTIC_JETSON_ENABLE_ENGINE` | `1` | Deploy applies engine |
| `AGENTIC_SPEECH_ENABLED` | `0` | Advertise speech on hello |
| `AGENTIC_SPEECH_ADVERTISE_STT/TTS_URL` | — | Client-facing URLs |
| `AGENTIC_SPEECH_STT/TTS_URL` | localhost | Sidecar local URLs |
| `AGENTIC_SPEECH_TOKEN` | unset | Shared bearer |
| `AGENTIC_DIRECT_AGENT_CONTEXT_CHARS` | `20000` | Direct-agent context cap |
| `AGENTIC_REQUIRE_IDENTITY` | unset | Fail closed |
| `AGENTIC_DEAL_AUTH` | unset | Membership enforcement |
| `CREWAI_TESTING` / `TRACING_ENABLED` | engine true/false | Headless |

### 5.7 MCP / skills / RAG / media

| Variable | Default | What it does |
|----------|---------|--------------|
| `AGENTIC_EXTRA_MCP_PROVIDERS_PATH` | unset | Extra MCP YAML dirs |
| `AGENTIC_MCP_FETCH_ENABLED` | off | Official fetch MCP |
| `AGENTIC_MCP_MEMORY_MCP_ENABLED` | off | Memory graph MCP |
| `AGENTIC_MCP_MEDIA_ENABLED` | off | Media understand |
| `AGENTIC_MEDIA_WHISPER_MODEL` | `base` | faster-whisper |
| `AGENTIC_MEDIA_VISION_MODEL` | planner/video | Vision for media MCP |
| `FILESYSTEM_MCP_ALLOWED_DIRECTORY` | unset | FS MCP root |
| `HOME_ASSISTANT_URL/TOKEN` | unset | HA MCP |
| `TAVILY_*` / `BRAVE_SEARCH_*` / `EXA_API_KEY` / `XQUIK_API_KEY` / `BARGO_API_KEY` | unset | Search MCPs |
| `AGENTIC_DISABLE_MCP_GOAL_MATCH` | off | No heuristic MCP attach |
| `AGENTIC_DISABLE_MCP_TOOL_HINT` | off | Skip backstory tool hint |
| `AGENTIC_AGENT_SKILLS_CATALOG` | `config/agent_skills` | Skills root |
| `AGENTIC_EXTRA_AGENT_SKILLS_PATH` | unset | Merge skills |
| `AGENTIC_SKILLS_MAX_CHARS_PER_TASK` | `24000` | Inject budget |
| `AGENTIC_DISABLE_SKILL_GOAL_MATCH` | `0` | |
| `AGENTIC_STRICT_SKILL_IDS` | `0` | Fail on unknown skill ids |
| `AGENTIC_EXTRA_RAG_SOURCES_PATH` | unset | Extra RAG YAML |
| `AGENTIC_RAG_INJECT_MAX_TOKENS` | `6000` | Global inject |
| `AGENTIC_RAG_EMBED_BATCH` | `16` | (docs) |
| `AGENTIC_RAG_EMBED_MAX_DOCS` | `2000` | (docs) |
| `AGENTIC_CREWAI_MCP_TOOLS_LIST_HOTFIX` | `0` | Mask empty discovery crash |

### 5.8 Learning / QA / anonymize / KB

| Variable | Default | What it does |
|----------|---------|--------------|
| `AGENTIC_LEARNING` | often on | Record stats/traces |
| `AGENTIC_LEARNING_EVAL` | on | LLM quality score |
| `AGENTIC_EVAL_MODEL` / goal/output chars | planner chain | |
| `AGENTIC_FINAL_QA` | on | Faithfulness pass |
| `AGENTIC_QA_*` | — | QA model/chars |
| `AGENTIC_IMPARTIAL_QA` | `1` | Unified gate master |
| `AGENTIC_IMPARTIAL_QA_FAIL` | `0` | Hard fail |
| `AGENTIC_IMPARTIAL_QA_MIN_SCORE` | `0.5` | |
| `AGENTIC_IMPARTIAL_QA_EVAL` | `1` | Judge on/off |
| `AGENTIC_IMPARTIAL_QA_RUBRIC(_FILE)` | unset | Rubric |
| `AGENTIC_IMPARTIAL_QA_ASSERTIONS_FILE` | unset | Assertion JSON |
| `AGENTIC_IMPARTIAL_QA_FAITHFULNESS` | `1` | Include faithfulness |
| `AGENTIC_IMPARTIAL_QA_FAITHFULNESS_FAIL` | `1` | High risk fails report |
| `AGENTIC_IMPARTIAL_QA_MODEL` | unset | Override reviewers |
| `AGENTIC_KB` | `1` | Persist/retrieve KB |
| `AGENTIC_KB_MAX_HITS` | `4` | |
| `AGENTIC_KB_SNIPPET_CHARS` | `600` | |
| `AGENTIC_KB_DOC_CHARS` | `20000` | |
| `AGENTIC_ANONYMIZE_CLOUD` | `1` | Scrub before cloud |
| `AGENTIC_CLOUD_PROVIDER_TYPES` | openai,anthropic,huggingface | |
| `AGENTIC_ANONYMIZE_PATTERNS_PATH` | `config/anonymize_patterns.yaml` | |
| `AGENTIC_EXTRA_ANONYMIZE_PATTERNS_PATH` | unset | |
| `AGENTIC_ANONYMIZE_REVERSIBLE` | `1` | Unique tokens |
| `AGENTIC_ANONYMIZE_NER` | `0` | Presidio |
| `AGENTIC_ANONYMIZE_NER_ENTITIES` | PERSON,LOCATION,NRP | |
| `AGENTIC_ANONYMIZE_TOOL_RESULTS` | `1` | Scrub tool output |
| `AGENTIC_ANONYMIZE_VISION_LOCAL` | `1` | Prefer local vision |
| `AGENTIC_ANONYMIZE_VISION_MODEL` | `ollama/llava` | |

### 5.9 Ollama keepalive / auto-ensure / video

| Variable | Default | What it does |
|----------|---------|--------------|
| `AGENTIC_AUTO_ENSURE_RUNTIME` | `1` | venv + ollama pull |
| `AGENTIC_AUTO_ENSURE_OLLAMA_IN_K8S` | off | Allow in-pod ensure |
| `AGENTIC_OLLAMA_KEEPALIVE` | off / edge on | Warm loop |
| `AGENTIC_OLLAMA_KEEPALIVE_MODEL(S)` | unset | Tags to keep |
| `AGENTIC_OLLAMA_KEEP_ALIVE` | `-1` forever | Ollama keep_alive |
| `AGENTIC_OLLAMA_KEEPALIVE_INTERVAL_MS` | `300000` | Ping interval |
| `AGENTIC_OLLAMA_NUM_PARALLEL` | → OLLAMA_NUM_PARALLEL | |
| `AGENTIC_OLLAMA_PULL_PROGRESS_STDERR` | on | Web progress bar |
| `AGENTIC_VIDEO_EXTRACT_FRAMES` | on | ffmpeg frames |
| `AGENTIC_VIDEO_MAX_FRAMES` | `16` | |
| `AGENTIC_VIDEO_FRAME_MAX_WIDTH` | `896` | |
| `AGENTIC_VIDEO_FRAME_CACHE` | on | |
| `AGENTIC_VIDEO_VISION_SYNOPSIS` | on | |
| `AGENTIC_VIDEO_VISION_MAX_FRAMES/TOKENS/MODEL` | 8 / 1200 / planner | |

### 5.10 Web UI / bridge

| Variable | Default | What it does |
|----------|---------|--------------|
| `AGENTIC_WEB_HOST` | code `127.0.0.1` | Bind |
| `AGENTIC_WEB_PORT` | `3847` | |
| `AGENTIC_TOOL_ROOT` | sibling tool | |
| `AGENTIC_PYTHON` | tool `.venv` | |
| `AGENTIC_WEB_DEFAULT_RUN_MODE` | unset | Seeds UI (`dynamic` on edge) |
| `AGENTIC_WEB_DEFAULT_AUTO_ITER` | unset | |
| `AGENTIC_WEB_DEFAULT_ITERATIVE_ROUNDS/MAX` | unset | |
| `AGENTIC_WEB_DEFAULT_RESET_SESSION_SIMPLE` | unset | Perf defaults |
| `AGENTIC_WEB_DEFAULT_LIMIT_PLANNER_HISTORY` | unset | |
| `AGENTIC_WEB_DEFAULT_SKIP_FINAL_QA` | unset | |
| `AGENTIC_WEB_DEFAULT_SKIP_LEARNING_EVAL` | unset | |
| `AGENTIC_WEB_PLANNER_MAX_TURNS` / `EXCERPT_CHARS` | unset | Per-run trim when checkbox on |
| `AGENTIC_WEB_PLANNER_GREET` | on | LLM welcome |
| `AGENTIC_WEB_WELCOME_MESSAGE` | static fallback | |
| `AGENTIC_WEB_USER_NAME_HEADER` | `X-Agentic-User-Name,X-User-Name` | |
| `AGENTIC_WEB_SESSION_ID_HEADER` | `X-Agentic-Session-Id,X-Warpgate-Session-Id` | |
| `AGENTIC_WEB_HOST_METRICS_PUSH_MS` | `2000` | |
| `AGENTIC_WEB_PERSIST_UPLOADS` | off (delete) | |
| `AGENTIC_WEB_KILL_PORT` | off | |
| `AGENTIC_WEB_PROSE_DELIVERABLE` | set by server | Prose answers |
| `AGENTIC_ORCHESTRATE_API_KEY` | unset | Bridge auth |
| `AGENTIC_CHAT_COMPLETIONS_API_KEY` | unset | Proxy + fallback |
| `AGENTIC_OPENAI_PROXY_*` | see web `.env.example` | Attachment caps, fetch URLs, session reset, provider id allowlist |

### 5.11 Societies / harness / overlays / misc

| Variable | Default | What it does |
|----------|---------|--------------|
| `AGENTIC_SOCIETY_*` | see §4.10 | Society runtime |
| `AGENTIC_CREW_MANAGER_MODEL` | OPENAI model | Hierarchical manager |
| `AGENTIC_HARNESS_*` | — | Platform harness |
| `AGENTIC_USER_HARNESS_*` / `EXTRA_AGENT_HARNESS_DIRS` | — | User packs |
| `AGENTIC_ORCHESTRATOR_CONTEXT(_FILE)` | unset | Vertical prompt append |
| `AGENTIC_EXTRA_AGENT_PROVIDERS_PATH` | unset | Extra Python providers |
| `AGENTIC_EXTRA_AGENT_PROVIDERS_CATALOG_DIRS` | unset | Extra YAML agent dirs |
| `AGENTIC_AGENT_PROVIDERS_CATALOG` | full tree | Alternate catalog root |
| `AGENTIC_VERIFY` | on | Post-artifact npm verify |
| `AGENTIC_ATTACHMENTS_ALLOW_ABSOLUTE` | off | Escape hatch |
| `AGENTIC_EDGE_PLATFORM` | unset / `jetson` | Edge heuristics |
| `AGENTIC_OLLAMA_RUNTIME` | `auto` | Edge runtime detect |
| `AGENTIC_LATENCY_*` | CI only | Direct-agent latency tests |
| `AGENTIC_HOST_METRICS_PROC_ROOT` | `/proc` | Metrics scope |
| `AGENTIC_JETSON_JTOP_METRICS_PATH` | unset | jtop JSON |

---

## 6. HTTP / WebSocket API surface (for Admin wiring)

### 6.1 Node web server (`agentic-orchestration-web`)

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/ping` | Instance metadata |
| GET | `/api/session` | Resolved userName + sessionId |
| GET | `/api/host-metrics` | CPU/mem/load/uptime (+ GPU on ARM edge) |
| GET | `/api/agent-providers` | Catalog metadata for picker |
| POST | `/api/v1/orchestrate` | OpenClaw / host bridge (API key) |
| POST | `/v1/chat/completions` | OpenAI-compatible proxy → orchestrate |
| POST | `/v1/responses` | OpenAI-compatible responses API |
| WS | `/` (chat) | Chat protocol: `hello`, `client_hello`, runs, ratings, host_metrics_subscribe |

### 6.2 Engine daemon (`orchestration.serve`)

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/health` | Liveness |
| GET | `/api/ping` | Same idea as web |
| GET | `/api/session` | Identity from headers/cert |
| GET | `/api/host-metrics` | Host metrics |
| POST | `/api/v1/direct-agent` | Fast single-agent path |
| POST | `/api/v1/kb/ingest` | KB ingest (deal-scoped) |
| POST | `/api/v1/kb/upsert` | KB upsert |
| GET | `/api/v1/kb/search` | KB search |
| DELETE | `/api/v1/kb/scope/{deal_id}` | Wipe deal scope |
| GET | `/api/v1/mtls/ca` | Public CA PEM |
| POST | `/api/v1/mtls/enroll` | Client cert enroll (token) |
| WS | `/ws` | Reach: overlays, tunnels, chat/runs, speech hello |

**There is no Admin CRUD API today.** Designing Admin implies either:

1. **v1:** document-driven UI that edits `.env` / secret + restarts (operator tool), or  
2. **v2:** new authenticated Admin API that reads/writes config safely.

Call this out explicitly in the design.

---

## 7. Runtime data directories (Admin “Data” panel)

| Path (under tool root) | Contents | Admin actions |
|------------------------|----------|---------------|
| `__orchestrator_sessions__/` | Session JSON (+ societies/, impartial_qa/, anon_maps/) | List / reset / delete session |
| `__orchestrator_learning__/` | stats.json, traces.jsonl, pending_ratings.jsonl | View stats; clear pending |
| `__orchestrator_kb__/kb.sqlite3` | Knowledge base | Search; note single-writer |
| `__orchestrator_deals__/members.json` | Deal membership | CRUD members/roles |
| `__orchestrator_mtls__/ca/` | CA, server cert, tokens | Mint enroll; rotate carefully |
| `_web_uploads/` | Chat uploads | Cleanup; persist toggle |
| `__output__/` | Extracted artifacts | Browse |

---

## 8. Edge / reference deployment profile

Tracked overrides: `agentic-orchestration-tool/config/env.jetson` (merged by `jetson-apply-env.sh`).

Highlights Admins should see as a **preset**:

- Slim catalog `config/agent_providers_jetson`
- Planner `ollama/llama3.2:3b`
- Low iterative rounds (2/3)
- Web default mode `dynamic` (not heavy iterative)
- Skip final QA + learning eval (latency)
- Impartial QA stays on but **cannot hard-fail**
- Delegation disabled
- Engine overlays + MCP tunnel on
- Media MCP + OpenClaw MCP paths mounted
- jtop metrics path
- Web NodePort **30487**; Engine **8765** / **30765**

Deploy workflow (git only on device): push → `git pull` → `jetson-deploy.sh`.

---

## 9. Design constraints & recommendations for Claude

### Must

1. Separate **Chat** vs **Admin**; gate Admin behind operator auth (proxy group / mTLS / local-only).
2. Group settings by operator mental model (§4), not by env var alphabetical dump.
3. Mark **restart required** vs **next-run** vs **live** (most env needs process restart; some UI defaults apply on next `hello`).
4. Never render secrets in cleartext after save; support “set / clear / leave unchanged.”
5. Warn when both web spawn-CLI and engine would write the same KB.
6. Document that Reach uses **engine :8765**, never web :30487.
7. Respect credential gating: MCP/agent cards should show “hidden until credentials set.”

### Should

1. Overview health cards first (ping, metrics, backend, catalogs loaded).
2. Presets: `Local laptop`, `ARM edge`, `Air-gapped K8s`, `Cloud-heavy`.
3. Catalog browser with search/filter by type / hardware / credential status.
4. Deal membership editor.
5. mTLS “mint enroll token” wizard with TTL + one-time display.
6. Diff view before writing `.env` / k8s secret.

### Could (later)

1. In-browser YAML editor for a single agent/MCP with schema validation.
2. Live kubectl rollout status.
3. Society charter builder.
4. Harness run launcher from Admin.
5. Anonymization pattern tester (sample text → scrubbed preview).

### Must not

1. Expose Admin without identity on LAN.
2. Allow editing tracked `env.jetson` from UI without explaining it merges into `.env` on deploy.
3. Claim features that are roadmap-only without labeling (check wiki roadmaps).
4. Put Run-settings controls (rounds for one chat) into Admin — those stay on Chat.

---

## 10. Wireframes (textual)

### Admin → Overview

```
[<img src="assets/ao-mark.svg" alt="AO" width="16" height="16" style="vertical-align:-3px" /> Admin]  Overview | Credentials | Planner | Catalogs | Execution | Memory | Security | Integrations

Status
  Web: healthy · pid 123 · :30487
  Engine: healthy · TLS on · overlays on · :8765
  Backend: kubernetes · warm-pool on · delegation off
  Catalogs: 12 agents (edge) · 14 MCP · 5 skills · 1 RAG
  Identity: optional · Deal auth: off

Host   CPU ████░░ 41%   MEM ████████ 78%   GPU ██░░ 22%  [Open metrics]
```

### Admin → Credentials

```
OpenAI     [••••••••] [Update]   Model [gpt-4o-mini]   Base URL [optional]
Anthropic  [••••••••] [Update]
HuggingFace[••••••••]
Ollama     Host [http://host.k3s.internal:11434]   Keepalive [x] models [llama3.2:3b]
Agent catalog directory: [config/agent_providers_jetson ▼]
Constrained provider IDs (proxy): [ollama_llama3_2_3b]
```

### Admin → Security

```
[ ] Require identity
User headers: [x-agentic-user-name, x-user-name]
Session headers: [x-agentic-session-id, x-warpgate-session-id]
[ ] Deal authorization
Members: deal "acme" — ada (owner) [Add member]
mTLS: CA present · Client cert required
  [Mint enroll token] TTL [86400] Client name [____]
Orchestrate API key: [••••]  (OpenClaw / bridge)
```

---

## 11. Source-of-truth file map

| Topic | Path |
|-------|------|
| All tool env comments | `agentic-orchestration-tool/.env.example` |
| Web env | `agentic-orchestration-web/.env.example` |
| Edge preset | `agentic-orchestration-tool/config/env.jetson` |
| Config docs | `docs/configuration/index.md` / wiki `Configuration.md` |
| Features summary | `docs/features/index.md` |
| Web UI | `docs/web-ui/index.md` / wiki `Web-UI.md` |
| System architecture | wiki `System-architecture.md` |
| Reach + mTLS | wiki `Reach-and-mTLS.md` |
| Engine plan | wiki `Engine-daemon-plan.md` |
| External integrations | `docs/external-integrations/index.md` |
| RAG | `docs/rag-catalog/index.md` |
| MCP | `docs/mcp-catalog/index.md` |
| Sessions/KB/learning | wiki `Sessions-learning-and-knowledge-base.md` |
| Dual execution | wiki `Dual-execution-framework.md` |
| K8s upgrade | wiki `Kubernetes-execution-upgrade.md` |
| Societies | wiki `Agent-societies-roadmap.md` |
| Security model | monorepo `SECURITY.md` |
| Reach SDK | `agentic-orchestration-reach/README.md` |
| OpenClaw plugin | `agentic-orchestration-openclaw/README.md` |
| Speech | `agentic-orchestration-tool/speech/README.md` |

---

## 12. Open questions for product (resolve before build)

1. **Persistence:** Does Admin write tool `.env`, web `.env`, k8s Secret `agentic-orchestrator-env`, or a new config store?
2. **AuthZ:** Who can open `/admin` — security gateway group, local-only, or mTLS admin cert?
3. **Scope v1:** Env toggles only, or also catalog YAML CRUD and deal/mTLS wizards?
4. **Multi-tenant:** Are deals first-class in Admin v1?
5. **Chat vs engine:** Single Admin for both processes, or engine-only Admin for Reach deployments?

---

## 13. One-paragraph brief for Claude

Build an **<img src="assets/ao-mark.svg" alt="AO" width="16" height="16" style="vertical-align:-3px" /> Administration** page separate from chat Run settings. Agentic Orchestration is a catalog-driven multi-agent orchestrator (CrewAI) with a Node WebSocket UI, optional FastAPI engine for Reach clients, Kubernetes warm-pool execution, OpenClaw bridge, sessions/KB/learning, MCP/skills/RAG, societies, and heavy env-based configuration. Inventory every capability and env var from `.env.example` / `env.jetson` / wiki Configuration; organize UI into Overview, Credentials, Planner defaults, Catalogs, Execution/K8s/Engine, Memory & QA, Security (identity, deals, mTLS, API keys), Integrations (OpenClaw, Reach, speech, HA), and Verticals. Today there is no Admin API — design must state how config is persisted and how secrets/restarts work. Do not conflate per-run chat toggles with operator configuration; do not point Reach clients at the web NodePort.

---

*End of handoff.*
