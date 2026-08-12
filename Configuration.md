# Configuration (environment variables)

**Authoritative reference:** `agentic-orchestration-tool/.env.example` — every variable is documented inline with defaults and behavior.

**Load order:** `python-dotenv` loads `.env` from the tool directory when you start `main.py` (see `main.py`).

## Categories (summary)

| Category examples | Notes |
|-------------------|------|
| **OpenAI** | `OPENAI_API_KEY`, `OPENAI_MODEL_NAME`, `OPENAI_BASE_URL` (compatible servers) |
| **Anthropic** | `ANTHROPIC_API_KEY`, `ANTHROPIC_BASE_URL` |
| **Hugging Face** | `HF_TOKEN`, `HUGGINGFACE_API_BASE` |
| **Ollama** | `OLLAMA_HOST`, router model envs |
| **Dynamic planner** | `AGENTIC_PLANNER_MODEL`, `AGENTIC_PLANNER_USE_LITELLM`, `AGENTIC_PLANNER_MAX_STEPS`, JSON mode, repair retry, 429 retries, context window truncation |
| **Sessions** | `AGENTIC_ORCHESTRATOR_*` |
| **VRAM / hardware** | `AGENTIC_ASSUME_VRAM_GB`, `AGENTIC_MAX_VRAM_FRACTION`, `AGENTIC_MAX_VRAM_GB`, disable filters |
| **MCP** | `AGENTIC_EXTRA_MCP_PROVIDERS_PATH`, `HOME_ASSISTANT_*`, `BRAVE_SEARCH_*`, `TAVILY_API_KEY`, `EXA_API_KEY`, `AGENTIC_MCP_FETCH_ENABLED`, `AGENTIC_MCP_MEMORY_MCP_ENABLED`, `FILESYSTEM_MCP_ALLOWED_DIRECTORY`, goal-match toggles |
| **Agent skills** | `AGENTIC_AGENT_SKILLS_CATALOG`, `AGENTIC_EXTRA_AGENT_SKILLS_PATH`, `AGENTIC_SKILLS_MAX_CHARS_PER_TASK`, `AGENTIC_DISABLE_SKILL_GOAL_MATCH`, `AGENTIC_STRICT_SKILL_IDS` |
| **RAG sources** | `AGENTIC_EXTRA_RAG_SOURCES_PATH`, `AGENTIC_RAG_INJECT_MAX_TOKENS` — see [[RAG-sources]] |
| **Execution backend** | `AGENTIC_EXECUTION_BACKEND`, `AGENTIC_SUBPROCESS_WORKERS`, `AGENTIC_RUN_STORE_PATH` | See [[Dual-execution-framework]], [[Kubernetes-execution-upgrade]] |
| **Progress / step context** | `AGENTIC_PROGRESS`, `AGENTIC_STEP_CONTEXT_*` |
| **Learning & KB** | `AGENTIC_LEARNING*`, `AGENTIC_KB*` (attachment fingerprints: `attachment_fingerprint`; legacy `mcp_fingerprint` alias); user harness: `AGENTIC_USER_HARNESS_RECORD_STATS`, `AGENTIC_USER_HARNESS_FEED_PLANNER` |
| **Cloud anonymization** | `AGENTIC_ANONYMIZE_CLOUD` (default `1`), `AGENTIC_CLOUD_PROVIDER_TYPES` (default `openai,anthropic,huggingface`), `AGENTIC_ANONYMIZE_PATTERNS_PATH` / `AGENTIC_EXTRA_ANONYMIZE_PATTERNS_PATH` — scrub PII/secrets before cloud LLM egress; YAML custom regexes; privacy/offline goals force local providers |
| **Answer cache** | `AGENTIC_ANSWER_CACHE` |
| **Iterative mode** | `AGENTIC_DYNAMIC_ITERATIVE_*`, controller-related vars |
| **Iterative stdout behavior** | `AGENTIC_DYNAMIC_ITER_STREAM_STEPS` |
| **Attachments / uploads** | `AGENTIC_ATTACHMENTS_ALLOW_ABSOLUTE` (advanced escape hatch; defaults keep paths under tool upload directory) |
| **Extra catalogs** | `AGENTIC_EXTRA_AGENT_PROVIDERS_PATH`, `AGENTIC_EXTRA_MCP_PROVIDERS_PATH`, `AGENTIC_EXTRA_AGENT_SKILLS_PATH`, `AGENTIC_EXTRA_AGENT_HARNESS_DIRS` |
| **Artifacts** | `AGENTIC_VERIFY`, output dirs |

## Execution backend

| Variable | Default | Meaning |
|----------|---------|---------|
| `AGENTIC_EXECUTION_BACKEND` | `inprocess` | `inprocess` (CrewAI in-process), `subprocess`, or `kubernetes` (stub). Aliases: `crewai`, `k8s`. |
| `AGENTIC_SUBPROCESS_WORKERS` | `0` | When `1` and backend is `subprocess`, run each step via `python main.py --execute-step`. Otherwise subprocess backend falls back to in-process CrewAI. |
| `AGENTIC_RUN_STORE_PATH` | _(unset)_ | Mounted directory for distributed step handoffs: `{path}/{run_id}/{step_id}/result.json`. Used by subprocess workers today; same path on a PVC for K8s Jobs. When unset, each run uses a temp directory. |
| `AGENTIC_K8S_ALLOW_STDIO_MCPS` | `0` | K8s mode only: when `1`, allow stdio MCP ids if sidecars exist (K4). K3 MVP keeps `0`. See [[Kubernetes-execution-upgrade#mcp-compatibility-matrix-k8s-mode]]. |

See [[Dual-execution-framework]] for architecture and phased rollout. See [[Kubernetes-execution-upgrade]] for PVC layout on cluster.

## Notable runtime toggles

- `AGENTIC_ANSWER_CACHE=1` (default): same-goal replay in the same orchestrator session, with explicit "reply no to re-run" flow.
- `AGENTIC_DYNAMIC_ITER_STREAM_STEPS=1`: emit each iterative round output to stdout instead of only the final synthesis.
- `AGENTIC_OLLAMA_PULL_PROGRESS_STDERR=1` (default): keep normalized Ollama pull progress lines visible on stderr for web activity/progress UI.
- `AGENTIC_AUTO_ENSURE_RUNTIME=1` (default): ensure Python `.venv` + `requirements.txt`, and for Ollama agents install/serve/pull models (not only `selfcontained: true`). Set `0` for legacy behaviour.
- `AGENTIC_AUTO_ENSURE_OLLAMA_IN_K8S=1`: allow Ollama auto-ensure inside kubernetes workers (off by default; host Ollama + `host.k3s.internal` is the Jetson path).
- `AGENTIC_ANONYMIZE_CLOUD=1` (default): redact emails, phones, SSN-like patterns, API keys, and card-like digit runs before cloud planner/agent calls; also scrub attachment excerpts and session/KB writes. Set `0` to disable. Cloud types: `AGENTIC_CLOUD_PROVIDER_TYPES` (comma list). Goals that ask for offline/private/ollama-only drop those cloud types from the planner catalog and require a non-cloud `AGENTIC_PLANNER_MODEL`.
- Custom regex scrubbers: `config/anonymize_patterns.yaml` (or `AGENTIC_ANONYMIZE_PATTERNS_PATH`) plus optional `AGENTIC_EXTRA_ANONYMIZE_PATTERNS_PATH`. Each entry has `id`, `pattern`, optional `replacement` / `flags` / `enabled`. Applied after built-ins. See `config/anonymize_patterns_examples.yaml`.
- **Tier 3:** `AGENTIC_ANONYMIZE_REVERSIBLE=1` (default) unique recoverable tokens; `AGENTIC_ANONYMIZE_NER=0` optional Presidio (`requirements-anonymize.txt`); `AGENTIC_ANONYMIZE_TOOL_RESULTS=1` scrub fetch_url / step handoff; `AGENTIC_ANONYMIZE_VISION_LOCAL=1` prefer local vision for video synopsis.

## Engine API daemon (`python -m orchestration.serve`)

Optional warm FastAPI + WebSocket process (<img src="assets/ao-mark.svg" alt="AO" width="16" height="16" style="vertical-align:-3px" /> Reach clients). Extras: `requirements-serve.txt`. See [[Engine-daemon-plan]], [[Reach-and-mTLS]].

| Variable | Default | Meaning |
|----------|---------|---------|
| `AGENTIC_SERVE_HOST` | `127.0.0.1` | Bind address. Edge templates use `0.0.0.0` for hostPort **8765**. |
| `AGENTIC_SERVE_PORT` | `8765` | Engine port (NodePort alternate **30765**). Web UI stays **30487**. |
| `AGENTIC_JETSON_ENABLE_ENGINE` | `1` | `jetson-deploy.sh` applies the engine Deployment when unset/`1`. |
| `AGENTIC_SERVE_SESSION_OVERLAY` | _(unset)_ | `1` — ephemeral `session_overlay_register` for Reach `client.*` agents. |
| `AGENTIC_SERVE_MCP_TUNNEL` | _(unset)_ | `1` — reverse MCP tunnel over the session WebSocket. |
| `AGENTIC_SERVE_TLS_CERTFILE` | _(unset)_ | Server cert PEM → enables HTTPS/WSS. |
| `AGENTIC_SERVE_TLS_KEYFILE` | _(unset)_ | Server key PEM. |
| `AGENTIC_SERVE_TLS_CA_FILE` | _(unset)_ | Client CA PEM → request client certs; app enforces on protected routes. |
| `AGENTIC_SERVE_TLS_REQUIRE_CLIENT_CERT` | _(on if CA set)_ | `1` require client cert except enroll/CA/health/ping. |
| `AGENTIC_REQUIRE_IDENTITY` | _(unset)_ | `1` reject missing identity (headers or mTLS cert). |
| `CREWAI_TESTING` / `CREWAI_TRACING_ENABLED` | engine sets `true` / `false` | Avoid interactive CrewAI prompts in headless pods. |

CLI: `python -m orchestration.serve.mtls init-ca|issue-server|mint-token|print-ca`.  
APIs: `GET /api/v1/mtls/ca`, `POST /api/v1/mtls/enroll`. Numeric `--san` values are **IP SANs** (for Dart dial-by-IP).

## Web server (`agentic-orchestration-web/.env`)

| Variable | Role |
|----------|------|
| `AGENTIC_TOOL_ROOT` | Path to folder containing `main.py` |
| `AGENTIC_PYTHON` | Python executable (defaults to tool `.venv` when present) |
| `AGENTIC_WEB_HOST` | Bind address (`0.0.0.0` for LAN) |
| `AGENTIC_WEB_PORT` | Default `3847` |
| `AGENTIC_ORCHESTRATE_API_KEY` | Optional env shared-secret fallback for `POST /api/v1/orchestrate` (OpenClaw). Prefer minted API tokens. Falls back to `AGENTIC_CHAT_COMPLETIONS_API_KEY` when unset. |
| `AGENTIC_CHAT_COMPLETIONS_API_KEY` | Optional env shared-secret fallback for chat-completions / responses proxies and orchestrate. Prefer minted API tokens (`ao_…`). |
| `AGENTIC_API_TOKENS_DIR` | Directory for hashed API token registry, usage ledger, and assigned first-party UI secrets (`ao-web`, `ao-chat`). See [[Web-UI#api-access-tokens]]. |

See `agentic-orchestration-web/README.md` and [[Web-UI]].

## Security

Never commit `.env` or tokens. `.env` files are gitignored by convention.

## Related

- [[MCP-providers]] — required env per integration; [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) cross-reference
- [[RAG-sources]] — retrieval corpora (`sqlite-fts`, `embedding`, `hybrid` shipped; known gaps on that page)
- [[Reach-and-mTLS]] — engine TLS, enroll, Reach client
- [[Engine-daemon-plan]] — daemon slices and edge URLs
- [[Agent-skills-roadmap]] — procedural skill catalog env vars and attachment semantics
- [[Agent-skills]] — shipped skill inventory
- [[CLI-reference]]
- Root `README.md` — summary table

### Impartial QA (v1.19+)

- Opt-in gate: `AGENTIC_IMPARTIAL_QA=1` after `--dynamic` / `--dynamic-iterative` finalization.
- Combines harness assertions, `evaluate_run_quality` (optional rubric), and faithfulness review; see tool `.env.example`.

<!-- BEGIN:ENV-VAR-INDEX -->

## Environment variable index

Stable anchors for the Admin UI (`#VARIABLE_NAME`). Definitions are summarized from `agentic-orchestration-tool/.env.example` and code defaults. Authoritative detail remains in `.env.example`.

<a id="AGENTIC_AGENT_PROVIDERS_CATALOG"></a>
### `AGENTIC_AGENT_PROVIDERS_CATALOG`

Optional: use a slim catalog (e.g. cloud-only) instead of the full config/agent_providers tree. Jetson gateway calling OpenAI + Claude only: Jetson / edge: local Ollama only (see config/agent_providers_jetson/README.md)

<a id="AGENTIC_ANONYMIZE_CLOUD"></a>
### `AGENTIC_ANONYMIZE_CLOUD`

When on (default), scrub emails/phones/SSNs/API keys/card-like digit runs before sending text to cloud planner/agent models (openai/anthropic/huggingface). Local Ollama skips scrub. Privacy/offline/"use ollama" wording also drops cloud providers from the planner catalog and re…

<a id="AGENTIC_ANSWER_CACHE"></a>
### `AGENTIC_ANSWER_CACHE`

Smoke: scripts/smoke_impartial_qa.sh (offline; AGENTIC_SMOKE_IMPARTIAL_LIVE=1 for a real judge) Answer cache (dynamic / dynamic-iterative) If the same goal is asked again within the same orchestrator session, return the last finalized answer immediately and ask for confirmatio…

<a id="AGENTIC_ASSUME_GPU"></a>
### `AGENTIC_ASSUME_GPU`

Assume GPU available. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_ASSUME_TPU"></a>
### `AGENTIC_ASSUME_TPU`

Assume TPU available. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_ASSUME_VRAM_GB"></a>
### `AGENTIC_ASSUME_VRAM_GB`

Assume VRAM (GiB). Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_AUTO_ENSURE_OLLAMA_IN_K8S"></a>
### `AGENTIC_AUTO_ENSURE_OLLAMA_IN_K8S`

On kubernetes, Ollama auto-ensure stays gated by selfcontained unless:

<a id="AGENTIC_AUTO_ENSURE_RUNTIME"></a>
### `AGENTIC_AUTO_ENSURE_RUNTIME`

Auto-install runtimes for selected agents (default on): - Python .venv + requirements.txt when missing - Ollama binary (winget/brew/Linux install.sh) + serve + model pull when an Ollama agent is used Set to 0 to keep legacy behaviour (only selfcontained: true Ollama agents ins…

<a id="AGENTIC_AVAILABLE_ARCHITECTURES"></a>
### `AGENTIC_AVAILABLE_ARCHITECTURES`

- Optional per-provider `hardware.architecture` in catalog YAML (cpu/gpu/tpu). - Optional per-provider min_vram_gb, plus Ollama model heuristics when unset. VRAM: nvidia-smi, else macOS AMD/Intel (system_profiler), else Linux amdgpu. set AGENTIC_ASSUME_VRAM_GB=8 (or AGENTIC_VR…

<a id="AGENTIC_CHAT_COMPLETIONS_API_KEY"></a>
### `AGENTIC_CHAT_COMPLETIONS_API_KEY`

Chat completions API key. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_DEAL_AUTH"></a>
### `AGENTIC_DEAL_AUTH`

Deal membership (the only authorization the engine owns) from __orchestrator_deals__/members.json. Implied by AGENTIC_REQUIRE_IDENTITY=1; set to 1 to enforce without it. Local mode is permissive, and in server mode an empty members file denies every deal-scoped request.

<a id="AGENTIC_DISABLE_HARDWARE_FILTER"></a>
### `AGENTIC_DISABLE_HARDWARE_FILTER`

Disable hardware filter. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_DYNAMIC_ITERATIVE_MAX_ROUNDS"></a>
### `AGENTIC_DYNAMIC_ITERATIVE_MAX_ROUNDS`

CLI defaults (also caps web UI when set): AGENTIC_DYNAMIC_ITERATIVE_ROUNDS=4

<a id="AGENTIC_DYNAMIC_ITERATIVE_MIN_ROUNDS"></a>
### `AGENTIC_DYNAMIC_ITERATIVE_MIN_ROUNDS`

Min iterative rounds. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_DYNAMIC_ITERATIVE_ROUNDS"></a>
### `AGENTIC_DYNAMIC_ITERATIVE_ROUNDS`

Iterative rounds. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_EDGE_PLATFORM"></a>
### `AGENTIC_EDGE_PLATFORM`

Edge platform. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_EXECUTION_BACKEND"></a>
### `AGENTIC_EXECUTION_BACKEND`

Dual execution backend (in-process CrewAI is the default; zero regression for existing runs).

<a id="AGENTIC_EXTRA_AGENT_PROVIDERS_CATALOG_DIRS"></a>
### `AGENTIC_EXTRA_AGENT_PROVIDERS_CATALOG_DIRS`

Merge extra agent-provider YAML directories into the dynamic planner catalog (same layout as config/agent_providers/). Use distinct provider ids in overlays. Path list uses os.pathsep.

<a id="AGENTIC_EXTRA_MCP_PROVIDERS_PATH"></a>
### `AGENTIC_EXTRA_MCP_PROVIDERS_PATH`

MCP catalog already supports AGENTIC_EXTRA_MCP_PROVIDERS_PATH (see below); add a healthcare MCP dir the same way.

<a id="AGENTIC_FINAL_QA"></a>
### `AGENTIC_FINAL_QA`

Final answer QA (hallucinations / unverified claims): extra LLM pass after --dynamic or after --dynamic-iterative synthesis; report is printed to stderr (visible in the web UI activity log).

<a id="AGENTIC_IMPARTIAL_QA"></a>
### `AGENTIC_IMPARTIAL_QA`

itself as skipped and never fails a run.

<a id="AGENTIC_IMPARTIAL_QA_FAIL"></a>
### `AGENTIC_IMPARTIAL_QA_FAIL`

review folded into a single report. Nothing is re-executed. Report goes to stderr and to __orchestrator_sessions__/impartial_qa/<slug>-<timestamp>.json. Runs after --dynamic / --dynamic-iterative finalization, after --society, and after a routed static workflow (`main.py "goal…

<a id="AGENTIC_ITERATIVE_CONTROLLER_MODEL"></a>
### `AGENTIC_ITERATIVE_CONTROLLER_MODEL`

Iterative dynamic controller (when you run --dynamic-iterative --dynamic-iterative-auto)

<a id="AGENTIC_JETSON_ENABLE_ENGINE"></a>
### `AGENTIC_JETSON_ENABLE_ENGINE`

Enable engine on deploy. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_JETSON_ENABLE_OLLAMA"></a>
### `AGENTIC_JETSON_ENABLE_OLLAMA`

When `1` (or `AGENTIC_OLLAMA_MODE=managed_k8s`), `jetson-deploy.sh` applies `scripts/jetson-enable-ollama.sh` (in-cluster `agentic-ollama`). See [[#ollama-ownership]].

<a id="AGENTIC_OLLAMA_MODE"></a>
### `AGENTIC_OLLAMA_MODE`

Ollama ownership: `auto` \| `external` \| `managed_process` \| `managed_k8s`. See [[#ollama-ownership]].

<a id="AGENTIC_K8S_ALLOW_STDIO_MCPS"></a>
### `AGENTIC_K8S_ALLOW_STDIO_MCPS`

Kubernetes backend: MCP policy K0.6 / K4 — native HTTP MCPs by default; stdio via sidecar/gateway.

<a id="AGENTIC_K8S_DELEGATION_ENABLED"></a>
### `AGENTIC_K8S_DELEGATION_ENABLED`

K5 delegation RPC: worker k8s_delegate_task tool + delegation-broker Deployment

<a id="AGENTIC_K8S_NAMESPACE"></a>
### `AGENTIC_K8S_NAMESPACE`

Coordinator image for in-cluster web + orchestrator (K3.7 — build from monorepo root): docker build -f docker/Dockerfile.coordinator -t agentic-orchestrator-coordinator:local .. See deploy/k8s/coordinator/ and docker/README.coordinator.md

<a id="AGENTIC_K8S_WARM_POOL_ENABLED"></a>
### `AGENTIC_K8S_WARM_POOL_ENABLED`

K5 warm pool: dequeue steps from run-store PVC instead of one-shot Jobs (no sidecar steps)

<a id="AGENTIC_K8S_WORKER_IMAGE"></a>
### `AGENTIC_K8S_WORKER_IMAGE`

Worker container image for K8s Jobs (build: docker/Dockerfile.worker — see docker/README.worker.md).

<a id="AGENTIC_K8S_WORKER_STDIO_MCPS"></a>
### `AGENTIC_K8S_WORKER_STDIO_MCPS`

Stdio MCPs that run inside the worker container (default fetch_url; filesystem_local needs Node in worker image)

<a id="AGENTIC_KB"></a>
### `AGENTIC_KB`

Local knowledge base (aggregates outputs across runs) Stores finalized outputs into __orchestrator_kb__/kb.sqlite3 (gitignored) and retrieves relevant snippets to include in the planner prompt.

<a id="AGENTIC_KB_MAX_HITS"></a>
### `AGENTIC_KB_MAX_HITS`

KB max hits. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_LEARNING"></a>
### `AGENTIC_LEARNING`

Writes under __orchestrator_learning__/ (gitignored): - stats.json (aggregates) - traces.jsonl (decision traces) - pending_ratings.jsonl (web UI votes, consumed on next planner run)

<a id="AGENTIC_LEARNING_EVAL"></a>
### `AGENTIC_LEARNING_EVAL`

Learning eval. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_LOG_FORMAT"></a>
### `AGENTIC_LOG_FORMAT`

K5 structured logs for Loki/Datadog (coordinator + warm pool); workers also honor this in emit_log

<a id="AGENTIC_MAX_VRAM_FRACTION"></a>
### `AGENTIC_MAX_VRAM_FRACTION`

If borderline models are too slow, cap the effective VRAM used by the filter: - Treat your GPU as only 70% of its VRAM:

<a id="AGENTIC_MAX_VRAM_GB"></a>
### `AGENTIC_MAX_VRAM_GB`

- Or cap to an absolute value in GiB:

<a id="AGENTIC_MCP_FETCH_ENABLED"></a>
### `AGENTIC_MCP_FETCH_ENABLED`

Official URL fetch MCP (config/mcp_providers/fetch_url.yaml): pip install mcp-server-fetch into this venv, then:

<a id="AGENTIC_MCP_MEDIA_ENABLED"></a>
### `AGENTIC_MCP_MEDIA_ENABLED`

First-party media MCP (config/mcp_providers/media_understand.yaml + audio/video aliases): image describe, audio transcribe (faster-whisper recommended), video frame analysis.

<a id="AGENTIC_MCP_MEMORY_MCP_ENABLED"></a>
### `AGENTIC_MCP_MEMORY_MCP_ENABLED`

Official MCP in-memory knowledge graph (config/mcp_providers/memory_knowledge_graph.yaml): requires Node/npx; opt-in:

<a id="AGENTIC_OLLAMA_KEEPALIVE"></a>
### `AGENTIC_OLLAMA_KEEPALIVE`

Required concurrent set (e.g. meeting SE + BizDev): plan_resident_models(..., required_ids=[...]) returns fit=false with a clear reason when VRAM cannot hold them. Providers that share the same Ollama model tag only charge VRAM once. Keep models warm for the daemon (engine lif…

<a id="AGENTIC_OLLAMA_KEEPALIVE_INTERVAL_MS"></a>
### `AGENTIC_OLLAMA_KEEPALIVE_INTERVAL_MS`

(-1 keep-forever is sent as a JSON number; the string "-1" fails on Ollama 0.21+)

<a id="AGENTIC_OLLAMA_KEEPALIVE_MODEL"></a>
### `AGENTIC_OLLAMA_KEEPALIVE_MODEL`

Keepalive model. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_OLLAMA_KEEPALIVE_MODELS"></a>
### `AGENTIC_OLLAMA_KEEPALIVE_MODELS`

Or several tags (comma-separated) for a resident meeting set:

<a id="AGENTIC_OLLAMA_KEEP_ALIVE"></a>
### `AGENTIC_OLLAMA_KEEP_ALIVE`

When products use LLM meeting split (direct-agent responseFormat json_object), include the router model tag here too — same tag as meeting agents charges VRAM once.

<a id="AGENTIC_OLLAMA_NUM_PARALLEL"></a>
### `AGENTIC_OLLAMA_NUM_PARALLEL`

Concurrent Ollama generations (two tagged direct-agent calls on one serve). When Agentic Orchestration starts `ollama serve`, it sets OLLAMA_NUM_PARALLEL from AGENTIC_OLLAMA_NUM_PARALLEL, else OLLAMA_NUM_PARALLEL, else defaults to 2. For a user-managed Ollama, export the var yourself before `oll…

<a id="AGENTIC_OPENAI_PROXY_DYNAMIC_AGENT_PROVIDER_IDS"></a>
### `AGENTIC_OPENAI_PROXY_DYNAMIC_AGENT_PROVIDER_IDS`

Proxy dynamic provider IDs. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_ORCHESTRATE_API_KEY"></a>
### `AGENTIC_ORCHESTRATE_API_KEY`

Orchestrate API key. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_ORCHESTRATOR_CONTEXT_FILE"></a>
### `AGENTIC_ORCHESTRATOR_CONTEXT_FILE`

Or point at a markdown/text file (UTF-8). When both are set, the file is used if it can be read.

<a id="AGENTIC_ORCHESTRATOR_DEFAULT_SESSION"></a>
### `AGENTIC_ORCHESTRATOR_DEFAULT_SESSION`

Dynamic runs always persist planner + crew excerpt JSON under __orchestrator_sessions__/ (gitignored). With no --orchestrator-session and no AGENTIC_ORCHESTRATOR_SESSION, the file is `<slug>.json` where slug defaults to "default" (override slug via AGENTIC_ORCHESTRATOR_DEFAULT…

<a id="AGENTIC_ORCHESTRATOR_EXCERPT_CHARS"></a>
### `AGENTIC_ORCHESTRATOR_EXCERPT_CHARS`

Crew excerpt chars. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_ORCHESTRATOR_MAX_PLANNER_TURNS"></a>
### `AGENTIC_ORCHESTRATOR_MAX_PLANNER_TURNS`

Cap stored planner user/assistant pairs (default 12). Crew output excerpt length default 15000. Each assistant turn includes the planner JSON plus a snapshot of resolved agent providers/tasks.

<a id="AGENTIC_ORCHESTRATOR_SESSION"></a>
### `AGENTIC_ORCHESTRATOR_SESSION`

Same as CLI --orchestrator-session NAME when set:

<a id="AGENTIC_PLANNER_429_RETRIES"></a>
### `AGENTIC_PLANNER_429_RETRIES`

OpenAI 429 handling: - Retry/backoff count for transient 429s

<a id="AGENTIC_PLANNER_CONTEXT_TURNS"></a>
### `AGENTIC_PLANNER_CONTEXT_TURNS`

- If 429 includes "Request too large ... TPM", the tool auto-shrinks the planner context and retries: keep only the last N non-system messages and truncate long ones.

<a id="AGENTIC_PLANNER_JSON_MODE"></a>
### `AGENTIC_PLANNER_JSON_MODE`

Set to 0/false if your server does not support response_format json_object.

<a id="AGENTIC_PLANNER_MAX_STEPS"></a>
### `AGENTIC_PLANNER_MAX_STEPS`

Max plan steps. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_PLANNER_MESSAGE_CHARS"></a>
### `AGENTIC_PLANNER_MESSAGE_CHARS`

Message chars. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_PLANNER_MODEL"></a>
### `AGENTIC_PLANNER_MODEL`

- Anthropic: anthropic/claude-3-5-sonnet-20241022 - HuggingFace: huggingface/meta-llama/Llama-3.3-70B-Instruct - Ollama: ollama/llama3.2 If you omit the "<provider>/" prefix, "openai/" is assumed.

<a id="AGENTIC_PLANNER_REPAIR_RETRY"></a>
### `AGENTIC_PLANNER_REPAIR_RETRY`

If the planner returns invalid JSON (e.g., empty steps), retry once with a repair instruction.

<a id="AGENTIC_PLANNER_TIMEOUT_SEC"></a>
### `AGENTIC_PLANNER_TIMEOUT_SEC`

Planner timeout (s). Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_PLANNER_USE_LITELLM"></a>
### `AGENTIC_PLANNER_USE_LITELLM`

Set to 0 to force the legacy direct OpenAI HTTP call (requires OPENAI_API_KEY).

<a id="AGENTIC_REQUIRE_IDENTITY"></a>
### `AGENTIC_REQUIRE_IDENTITY`

Identity: the engine never authenticates anyone. Local mode (no headers) resolves to an implicit local user. Server mode puts an identity-terminating proxy in front and forwards headers; set

<a id="AGENTIC_RUN_STORE_BACKEND"></a>
### `AGENTIC_RUN_STORE_BACKEND`

Run store backend for step *results*: filesystem (default) | s3 | redis. Step *specs* always stay on AGENTIC_RUN_STORE_PATH (local dir or PVC) because subprocess workers and K8s Jobs are handed a file path for --execute-step; only results move off disk. Optional clients: pip i…

<a id="AGENTIC_RUN_STORE_PATH"></a>
### `AGENTIC_RUN_STORE_PATH`

Shared run store for distributed step handoffs: {AGENTIC_RUN_STORE_PATH}/{run_id}/{step_id}/result.json Set to a mounted path (e.g. /run/store on a PVC) for subprocess workers or K8s Jobs sharing one volume. When unset, each run uses a temp directory (local dev default).

<a id="AGENTIC_SERVE_HOST"></a>
### `AGENTIC_SERVE_HOST`

can skip it. Without the extras the daemon exits with a message naming that file. pip install -r requirements-serve.txt Bind loopback by default; network binding is an explicit opt-in and, in server mode, the port must be reachable ONLY via the identity-terminating proxy (priv…

<a id="AGENTIC_SERVE_MCP_TUNNEL"></a>
### `AGENTIC_SERVE_MCP_TUNNEL`

MCP tunnel. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_SERVE_PORT"></a>
### `AGENTIC_SERVE_PORT`

Engine bind port. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_SERVE_SESSION_OVERLAY"></a>
### `AGENTIC_SERVE_SESSION_OVERLAY`

Ephemeral per-connection agent/MCP overlays + reverse MCP tunnel (shared Jetson / Warpgate):

<a id="AGENTIC_SERVE_TLS_CA_FILE"></a>
### `AGENTIC_SERVE_TLS_CA_FILE`

TLS client CA. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_SERVE_TLS_CERTFILE"></a>
### `AGENTIC_SERVE_TLS_CERTFILE`

Optional TLS / mTLS for Reach (direct engine access):

<a id="AGENTIC_SERVE_TLS_KEYFILE"></a>
### `AGENTIC_SERVE_TLS_KEYFILE`

TLS key file. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_SERVE_TLS_REQUIRE_CLIENT_CERT"></a>
### `AGENTIC_SERVE_TLS_REQUIRE_CLIENT_CERT`

Require client cert. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_SPEECH_ADVERTISE_STT_URL"></a>
### `AGENTIC_SPEECH_ADVERTISE_STT_URL`

Speech STT advertise URL. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_SPEECH_ADVERTISE_TTS_URL"></a>
### `AGENTIC_SPEECH_ADVERTISE_TTS_URL`

Speech TTS advertise URL. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_SPEECH_ENABLED"></a>
### `AGENTIC_SPEECH_ENABLED`

Optional STT/TTS sidecars (see speech/README.md). Default off — hello omits "speech".

<a id="AGENTIC_SPEECH_TOKEN"></a>
### `AGENTIC_SPEECH_TOKEN`

Speech token. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_STEP_CONTEXT_CHARS"></a>
### `AGENTIC_STEP_CONTEXT_CHARS`

Step context chars. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_STEP_CONTEXT_INJECT"></a>
### `AGENTIC_STEP_CONTEXT_INJECT`

Step-to-step continuity: inject previous step output into the next task description. Disable if you prefer strict separation or you hit context-length issues.

<a id="AGENTIC_SUBPROCESS_WORKERS"></a>
### `AGENTIC_SUBPROCESS_WORKERS`

Subprocess backend: set to 1 to run each workflow step via `python main.py --execute-step` workers. When unset or 0, subprocess backend falls back to in-process CrewAI (safe default).

<a id="AGENTIC_VRAM_GB"></a>
### `AGENTIC_VRAM_GB`

spawn-per-message CLI and the daemon both write __orchestrator_kb__/kb.sqlite3. Concurrent resident models (plan a set that stays loaded without VRAM thrash). AGENTIC_VRAM_GB is an explicit budget — useful on unified-memory boards where nvidia-smi is absent or misleading. Unkn…

<a id="AGENTIC_WEB_DEFAULT_AUTO_ITER"></a>
### `AGENTIC_WEB_DEFAULT_AUTO_ITER`

Web default auto-iter. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_WEB_DEFAULT_ITERATIVE_MAX_ROUNDS"></a>
### `AGENTIC_WEB_DEFAULT_ITERATIVE_MAX_ROUNDS`

Web default max rounds. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_WEB_DEFAULT_ITERATIVE_ROUNDS"></a>
### `AGENTIC_WEB_DEFAULT_ITERATIVE_ROUNDS`

Web default iterative rounds. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_WEB_DEFAULT_RUN_MODE"></a>
### `AGENTIC_WEB_DEFAULT_RUN_MODE`

Web default run mode. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_WEB_HOST"></a>
### `AGENTIC_WEB_HOST`

Web bind host. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_WEB_PLANNER_GREET"></a>
### `AGENTIC_WEB_PLANNER_GREET`

Planner greeting. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_WEB_PORT"></a>
### `AGENTIC_WEB_PORT`

Web bind port. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_WEB_SESSION_ID_HEADER"></a>
### `AGENTIC_WEB_SESSION_ID_HEADER`

Session id headers. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_WEB_USER_NAME_HEADER"></a>
### `AGENTIC_WEB_USER_NAME_HEADER`

User name headers. Documented in `.env.example` and related wiki pages.

<a id="AGENTIC_WEB_WELCOME_MESSAGE"></a>
### `AGENTIC_WEB_WELCOME_MESSAGE`

Welcome message. Documented in `.env.example` and related wiki pages.

<a id="ANTHROPIC_API_KEY"></a>
### `ANTHROPIC_API_KEY`

Do not set OLLAMA_HOST / OLLAMA_API_BASE in .env when using k8s — jetson-sync-k8s-secret.sh injects host.k3s.internal for both (LiteLLM planner needs OLLAMA_API_BASE).

<a id="ANTHROPIC_BASE_URL"></a>
### `ANTHROPIC_BASE_URL`

Optional custom API base (proxy / region endpoint). Also accepted: ANTHROPIC_API_URL.

<a id="BRAVE_SEARCH_API_KEY"></a>
### `BRAVE_SEARCH_API_KEY`

Brave Search API key. Documented in `.env.example` and related wiki pages.

<a id="EXA_API_KEY"></a>
### `EXA_API_KEY`

Exa search MCP (config/mcp_providers/search_exa.yaml) — https://dashboard.exa.ai/api-keys

<a id="FILESYSTEM_MCP_ALLOWED_DIRECTORY"></a>
### `FILESYSTEM_MCP_ALLOWED_DIRECTORY`

Official MCP filesystem server (config/mcp_providers/filesystem_local.yaml): absolute directory the model may access:

<a id="HF_TOKEN"></a>
### `HF_TOKEN`

Hugging Face Hub (type: huggingface — LiteLLM). Prefer HF_TOKEN.

<a id="HOME_ASSISTANT_TOKEN"></a>
### `HOME_ASSISTANT_TOKEN`

Home Assistant token. Documented in `.env.example` and related wiki pages.

<a id="HOME_ASSISTANT_URL"></a>
### `HOME_ASSISTANT_URL`

Home Assistant MCP catalog entry: config/mcp_providers/home_assistant.yaml https://www.home-assistant.io/integrations/mcp_server/ — base URL without trailing slash; create a long-lived access token under Profile → Security.

<a id="HUGGINGFACE_API_BASE"></a>
### `HUGGINGFACE_API_BASE`

Optional Inference Endpoint / custom API base:

<a id="HUGGINGFACE_API_KEY"></a>
### `HUGGINGFACE_API_KEY`

Alternative name also supported by the tooling:

<a id="JETSTREAM_API_KEY"></a>
### `JETSTREAM_API_KEY`

JetStream API key. Documented in `.env.example` and related wiki pages.

<a id="JETSTREAM_BASE_URL"></a>
### `JETSTREAM_BASE_URL`

JetStream base URL. Documented in `.env.example` and related wiki pages.

<a id="OLLAMA_API_BASE"></a>
### `OLLAMA_API_BASE`

Ollama API base URL used by planner / Keepalive / Topology probes. In-cluster managed mode: `http://agentic-ollama:11434`. External/host: e.g. `http://host.k3s.internal:11434`. See [[#ollama-ownership]].

<a id="OLLAMA_HOST"></a>
### `OLLAMA_HOST`

Ollama URL (used by workflow router and Ollama providers). Prefer `OLLAMA_API_BASE` for AO; keep in sync when both are set.

<a id="ollama-ownership"></a>
### Ollama ownership

AO treats Ollama as an HTTP service. Who **owns** the process is controlled by `AGENTIC_OLLAMA_MODE`:

| Mode | Meaning | Admin Control restart |
|------|---------|------------------------|
| `auto` (default) | Healthy `OLLAMA_API_BASE` / `OLLAMA_HOST` → **external**; else on Kubernetes → **managed_k8s**; else spawn child **managed_process** | Only when owned |
| `external` | Bring-your-own: configured URL only (never spawn) | Disabled |
| `managed_process` | AO owns a child `ollama serve` (standalone) | Restarts the child |
| `managed_k8s` | AO owns Deployment `agentic-ollama` | Restarts that Deployment |

**Bring your own Ollama:** point `OLLAMA_API_BASE` at any reachable server and leave `auto` or set `external`.

**In-cluster Ollama:** `bash agentic-orchestration-tool/scripts/jetson-enable-ollama.sh` (or `AGENTIC_OLLAMA_MODE=managed_k8s` / `AGENTIC_JETSON_ENABLE_OLLAMA=1` before deploy). Topology shows the workload under Kubernetes expand — see [[Topology-dashboard#k8s-ollama]].

<a id="OPENAI_API_KEY"></a>
### `OPENAI_API_KEY`

Repo layout: workflow YAML → config/workflows/*.yaml; --dynamic defs → config/agent_providers/*.yaml

<a id="OPENAI_BASE_URL"></a>
### `OPENAI_BASE_URL`

Optional: OpenAI-compatible local server (LM Studio, vLLM, Ollama /v1, etc.). If unset, cloud OpenAI is used. `/v1` is appended when missing.

<a id="OPENAI_MODEL_NAME"></a>
### `OPENAI_MODEL_NAME`

OpenAI model name. Documented in `.env.example` and related wiki pages.

<a id="ROUTER_OLLAMA_MODEL"></a>
### `ROUTER_OLLAMA_MODEL`

Model id for routing when you pass a TASK on the CLI (must be pulled in Ollama)

<a id="TAVILY_API_KEY"></a>
### `TAVILY_API_KEY`

Optional: web search MCP servers (entries are automatically hidden unless required env vars are set). These are templates: you must run/host an MCP server and point the *_MCP_URL at it.

<a id="VLLM_API_KEY"></a>
### `VLLM_API_KEY`

vLLM API key. Documented in `.env.example` and related wiki pages.

<a id="VLLM_BASE_URL"></a>
### `VLLM_BASE_URL`

TPU-serving OpenAI-compatible endpoints for provider types: - type: vllm -> VLLM_BASE_URL (or YAML vllm_base_url/base_url) - type: jetstream -> JETSTREAM_BASE_URL (or YAML jetstream_base_url/base_url)

<a id="AGENTIC_AGENT_SKILLS_CATALOG"></a>
### `AGENTIC_AGENT_SKILLS_CATALOG`

Agent skills catalog (procedural instructions injected into task descriptions): --agent-skills-catalog default: config/agent_skills

<a id="AGENTIC_ANONYMIZE_NER"></a>
### `AGENTIC_ANONYMIZE_NER`

Optional Presidio NER pass (PERSON/LOCATION/NRP/...) after the regex scrub. Soft dependency — install `pip install -r requirements-anonymize.txt` (+ `python -m spacy download en_core_web_lg`) and enable, or a stderr warning is printed once and the pass is skipped.

<a id="AGENTIC_ANONYMIZE_PATTERNS_PATH"></a>
### `AGENTIC_ANONYMIZE_PATTERNS_PATH`

Custom regex scrubbers (YAML). Default file: config/anonymize_patterns.yaml See config/anonymize_patterns_examples.yaml for sample EMP-/TKT- rules.

<a id="AGENTIC_ANONYMIZE_REVERSIBLE"></a>
### `AGENTIC_ANONYMIZE_REVERSIBLE`

Cloud anonymization Tier 3 (reversible tokens, optional NER, tool-result scrub, vision) Reversible token maps: placeholders become unique per value, e.g. [EMAIL:1], [PERSON:2], recoverable via restore_tokens() from a session TokenMap (ContextVar + optional JSON under __orchest…

<a id="AGENTIC_ANONYMIZE_TOOL_RESULTS"></a>
### `AGENTIC_ANONYMIZE_TOOL_RESULTS`

Scrub tool-call output (fetched pages, prior step handoff) before it flows into later steps.

<a id="AGENTIC_ANONYMIZE_VISION_LOCAL"></a>
### `AGENTIC_ANONYMIZE_VISION_LOCAL`

Prefer a local Ollama vision model over a cloud one for video-frame synopsis when anonymization is on; if the local model fails, skip the synopsis rather than send frames to the cloud. Set 0 to allow cloud vision as before.

<a id="AGENTIC_CREDENTIAL_SKIP_SUMMARY_AT"></a>
### `AGENTIC_CREDENTIAL_SKIP_SUMMARY_AT`

Credential filter (dynamic/static catalog): summarize skips into one stderr line when many (default >= 8).

<a id="AGENTIC_CREWAI_MCP_TOOLS_LIST_HOTFIX"></a>
### `AGENTIC_CREWAI_MCP_TOOLS_LIST_HOTFIX`

stays silent; set AGENTIC_OLLAMA_SERVE_DEBUG=INFO only if you need serve logs. When verbose is off, `ollama pull` still streams normalized `(progress) ollama pull: ...` lines on stderr for the web UI pinned bar. Set AGENTIC_OLLAMA_PULL_PROGRESS_STDERR=0 to suppress them. CrewA…

<a id="AGENTIC_CREW_MANAGER_MODEL"></a>
### `AGENTIC_CREW_MANAGER_MODEL`

Manager model for `process: hierarchical` crews (config/workflows/workflow_society_hierarchical_panel.yaml).

<a id="AGENTIC_DIRECT_AGENT_CONTEXT_CHARS"></a>
### `AGENTIC_DIRECT_AGENT_CONTEXT_CHARS`

Direct-agent fast path: cap on caller-supplied context in the prompt.

<a id="AGENTIC_DISABLE_MCP_GOAL_MATCH"></a>
### `AGENTIC_DISABLE_MCP_GOAL_MATCH`

Dynamic: disable heuristic MCP selection from user goal text (default on when catalog is non-empty).

<a id="AGENTIC_DISABLE_MCP_TOOL_HINT"></a>
### `AGENTIC_DISABLE_MCP_TOOL_HINT`

Agents with MCP tools: skip appended backstory hint about flat tool arguments (not recommended).

<a id="AGENTIC_DISABLE_SKILL_GOAL_MATCH"></a>
### `AGENTIC_DISABLE_SKILL_GOAL_MATCH`

Disable keyword auto-attach of skills when the planner omits skill_ids (default off).

<a id="AGENTIC_DOMAIN_PROVIDER_MATCH_MIN"></a>
### `AGENTIC_DOMAIN_PROVIDER_MATCH_MIN`

Dynamic planner: when user text lexically matches specialist provider hints much better than general-purpose entries (YAML `general_purpose: true` or AGENTIC_GENERAL_PURPOSE_AGENT_IDS), omit those general providers from the planner catalog so domain agents win by default.

<a id="AGENTIC_DYNAMIC_ITER_STREAM_STEPS"></a>
### `AGENTIC_DYNAMIC_ITER_STREAM_STEPS`

Dynamic-iterative: stream each intermediate crew answer to stdout (default off). When off, only the final synthesis is printed to stdout (or the last round if --dynamic-iterative-no-synthesize).

<a id="AGENTIC_EXEC_FALLBACK_REPLACE_ANY_HF"></a>
### `AGENTIC_EXEC_FALLBACK_REPLACE_ANY_HF`

Crew execution: after LiteLLM/Hugging Face rejects a planned HF model at runtime (e.g. model_not_supported), rebuild the workflow once and retry. Fallback catalog id per HF agent: YAML exec_fallback_provider / execution_fallback_provider_id, else AGENTIC_EXEC_FALLBACK_PROVIDER…

<a id="AGENTIC_EXTRA_AGENT_HARNESS_DIRS"></a>
### `AGENTIC_EXTRA_AGENT_HARNESS_DIRS`

User agent harness (domain scenario packs — see wiki User-agent-harnesses) os.pathsep-separated roots; each subdir with harness.yaml is one pack (basename = pack folder name).

<a id="AGENTIC_EXTRA_AGENT_PROVIDERS_PATH"></a>
### `AGENTIC_EXTRA_AGENT_PROVIDERS_PATH`

Optional: directories (os.pathsep-separated) scanned for extra AgentProvider classes. Prefer AGENTIC_EXTRA_AGENT_PROVIDERS_PATH; AGENTIC_EXTRA_PROVIDERS_PATH is still read if unset. Windows example: AGENTIC_EXTRA_AGENT_PROVIDERS_PATH=D:\my-agent-providers Unix example: AGENTIC…

<a id="AGENTIC_EXTRA_AGENT_SKILLS_PATH"></a>
### `AGENTIC_EXTRA_AGENT_SKILLS_PATH`

Optional extra skill YAML directories (os.pathsep-separated), merged with --agent-skills-catalog.

<a id="AGENTIC_EXTRA_RAG_SOURCES_PATH"></a>
### `AGENTIC_EXTRA_RAG_SOURCES_PATH`

RAG sources catalog (retrieval corpora; sqlite-fts shipped, embedding/hybrid planned): --rag-sources-catalog default: config/rag_sources

<a id="AGENTIC_GENERAL_PURPOSE_AGENT_IDS"></a>
### `AGENTIC_GENERAL_PURPOSE_AGENT_IDS`

Optional extra comma-separated ids treated as general-purpose:

<a id="AGENTIC_HARNESS_TIER"></a>
### `AGENTIC_HARNESS_TIER`

Platform agent harness (per-catalog verification — see wiki Agent-harness-roadmap)

<a id="AGENTIC_IMPARTIAL_QA_FAITHFULNESS"></a>
### `AGENTIC_IMPARTIAL_QA_FAITHFULNESS`

[{"type":"min_chars","value":400},{"type":"bullet_count","min":3}]

<a id="AGENTIC_IMPARTIAL_QA_MIN_SCORE"></a>
### `AGENTIC_IMPARTIAL_QA_MIN_SCORE`

# artifacts are saved — this is the hard gate

<a id="AGENTIC_IMPARTIAL_QA_MODEL"></a>
### `AGENTIC_IMPARTIAL_QA_MODEL`

# report failed too; set 0 to opt out

<a id="AGENTIC_K8S_FILESTORE_NETWORK"></a>
### `AGENTIC_K8S_FILESTORE_NETWORK`

GKE Filestore only (VPC network name + tier for StorageClass):

<a id="AGENTIC_K8S_MCP_FETCH_URL"></a>
### `AGENTIC_K8S_MCP_FETCH_URL`

Cluster HTTP gateways for stdio MCPs (runtime rewrite to streamable_http — see deploy/k8s/mcp-sidecars/):

<a id="AGENTIC_K8S_MCP_FILESYSTEM_DIR"></a>
### `AGENTIC_K8S_MCP_FILESYSTEM_DIR`

K8s filesystem sandbox on the run-store PVC (default subdir mcp-fs-workspace):

<a id="AGENTIC_K8S_POD_SIDECAR_MCPS"></a>
### `AGENTIC_K8S_POD_SIDECAR_MCPS`

In-pod supergateway sidecars (comma-separated MCP ids): filesystem_local (fetch_url uses worker stdio by default)

<a id="AGENTIC_K8S_RUN_STORE_HOST_PATH"></a>
### `AGENTIC_K8S_RUN_STORE_HOST_PATH`

Host path bind-mounted into kind nodes (hostpath volume only; defaults to AGENTIC_RUN_STORE_PATH):

<a id="AGENTIC_K8S_RUN_STORE_VOLUME"></a>
### `AGENTIC_K8S_RUN_STORE_VOLUME`

Run-store volume backend for deploy/k8s manifests (scripts/k8s-apply-run-store.*): hostpath — kind local bind mount (recommended with scripts/k8s-kind-up.ps1 + D:\run) nfs — in-cluster NFS for kind/local filestore — GKE Filestore CSI (ReadWriteMany)

<a id="AGENTIC_K8S_SUPERGATEWAY_STATEFUL"></a>
### `AGENTIC_K8S_SUPERGATEWAY_STATEFUL`

Set to 0 to disable worker-native stdio MCPs

<a id="AGENTIC_K8S_WORKER_RESOURCES"></a>
### `AGENTIC_K8S_WORKER_RESOURCES`

Optional worker Job scheduling/resources (K4.5):

<a id="AGENTIC_LATENCY_CI"></a>
### `AGENTIC_LATENCY_CI`

Latency budgets for the direct-agent path (excluded from the default pytest run):

<a id="AGENTIC_MEDIA_WHISPER_MODEL"></a>
### `AGENTIC_MEDIA_WHISPER_MODEL`

Optional: pip install faster-whisper (and ffmpeg on PATH for video)

<a id="AGENTIC_ORCHESTRATOR_CONTEXT"></a>
### `AGENTIC_ORCHESTRATOR_CONTEXT`

Vertical / industry overlays (optional) Append free-text domain rules to the dynamic planner, iterative controller, learning evaluator, and faithfulness QA system prompts (e.g. healthcare compliance tone, no patient-specific advice).

<a id="AGENTIC_PLANNER_REMAP_ANY_UNKNOWN_ID"></a>
### `AGENTIC_PLANNER_REMAP_ANY_UNKNOWN_ID`

Optionally remap ANY unknown planner id instead of failing (risky if ids are typo'd):

<a id="AGENTIC_PLANNER_STRICT_PROVIDER_IDS"></a>
### `AGENTIC_PLANNER_STRICT_PROVIDER_IDS`

Planner may still output gpt_research/claude_research after suppression; remap → best lexical specialist (default). Disable that safety remap:

<a id="AGENTIC_PROGRESS"></a>
### `AGENTIC_PROGRESS`

Non-verbose run progress lines (Web UI can surface these in the activity bar) Set to 0/false to disable.

<a id="AGENTIC_RAG_INJECT_MAX_TOKENS"></a>
### `AGENTIC_RAG_INJECT_MAX_TOKENS`

Global inject-mode token budget across all granted RAG sources (default 6000; ~chars/4).

<a id="AGENTIC_RUN_STORE_REDIS_TTL_SECONDS"></a>
### `AGENTIC_RUN_STORE_REDIS_TTL_SECONDS`

Optional expiry for result keys (unset = keep forever):

<a id="AGENTIC_RUN_STORE_REDIS_URL"></a>
### `AGENTIC_RUN_STORE_REDIS_URL`

Redis results ({prefix}:run:{run_id}:step:{step_id}:result):

<a id="AGENTIC_RUN_STORE_S3_BUCKET"></a>
### `AGENTIC_RUN_STORE_S3_BUCKET`

S3 / MinIO results ({prefix}/{run_id}/{step_id}/result.json):

<a id="AGENTIC_RUN_STORE_S3_ENDPOINT"></a>
### `AGENTIC_RUN_STORE_S3_ENDPOINT`

Set an endpoint for MinIO / Ceph RGW; leave unset for AWS S3:

<a id="AGENTIC_RUN_STORE_S3_REGION"></a>
### `AGENTIC_RUN_STORE_S3_REGION`

Credentials fall back to the standard AWS_* vars when the aliases are unset:

<a id="AGENTIC_RUN_STORE_USER_NAMESPACE"></a>
### `AGENTIC_RUN_STORE_USER_NAMESPACE`

Shared run roots become {AGENTIC_RUN_STORE_PATH}/users/<user_id>/<run_id>/:

<a id="AGENTIC_SERVE_MAX_CONCURRENT_RUNS"></a>
### `AGENTIC_SERVE_MAX_CONCURRENT_RUNS`

(init CA: python -m orchestration.serve.mtls init-ca && issue-server && mint-token) Cap on question-tagged concurrent runs per WebSocket connection (untagged chat stays one-at-a-time):

<a id="AGENTIC_SESSION_USER_NAMESPACE"></a>
### `AGENTIC_SESSION_USER_NAMESPACE`

User dimension (all opt-in, dual-read — legacy paths are never orphaned): Sessions move to __orchestrator_sessions__/users/<user_id>/<slug>.json; an existing legacy <slug>.json still wins, and reads fall back to it when the namespaced file is absent.

<a id="AGENTIC_SKILLS_MAX_CHARS_PER_TASK"></a>
### `AGENTIC_SKILLS_MAX_CHARS_PER_TASK`

Max injected skill markdown chars per task (default 24000).

<a id="AGENTIC_SOCIETY_BLACKBOARD_CHARS"></a>
### `AGENTIC_SOCIETY_BLACKBOARD_CHARS`

Blackboard excerpt: the controller's input, and each member's turn context when the K6.2 message tools are off (AGENTIC_SOCIETY_MESSAGE_TOOLS=0).

<a id="AGENTIC_SOCIETY_CONTROLLER"></a>
### `AGENTIC_SOCIETY_CONTROLLER`

Controller LLM between rounds (stops early on convergence). Set 0 to rely on stop_when + max_turns.

<a id="AGENTIC_SOCIETY_CONTROLLER_MODEL"></a>
### `AGENTIC_SOCIETY_CONTROLLER_MODEL`

Falls back to AGENTIC_ITERATIVE_CONTROLLER_MODEL, then AGENTIC_PLANNER_MODEL.

<a id="AGENTIC_SOCIETY_DELEGATE"></a>
### `AGENTIC_SOCIETY_DELEGATE`

Allow the inline delegate_task tool outside society runs (societies enable it per member).

<a id="AGENTIC_SOCIETY_MAX_TURNS"></a>
### `AGENTIC_SOCIETY_MAX_TURNS`

Jetson / edge tracked overrides: config/env.jetson (apply via scripts/jetson-apply-env.sh) The controller will also attempt to estimate remaining rounds; it improves as more rounds complete. Agent societies (K6.1–K6.2) — python main.py --society CHARTER.yaml --goal "..." Budge…

<a id="AGENTIC_SOCIETY_MESSAGE_CHARS"></a>
### `AGENTIC_SOCIETY_MESSAGE_CHARS`

Per-message content cap on the bus.

<a id="AGENTIC_SOCIETY_MESSAGE_SUMMARY_CHARS"></a>
### `AGENTIC_SOCIETY_MESSAGE_SUMMARY_CHARS`

Per-message excerpt length inside that digest (full posts stay readable via society_read_thread).

<a id="AGENTIC_SOCIETY_MESSAGE_SUMMARY_N"></a>
### `AGENTIC_SOCIETY_MESSAGE_SUMMARY_N`

How many recent messages are digested into each member's turn description.

<a id="AGENTIC_SOCIETY_MESSAGE_TOOLS"></a>
### `AGENTIC_SOCIETY_MESSAGE_TOOLS`

Message bus (K6.2) — threaded messages under <session>/messages/ plus the society_post / society_read_thread / society_list_agents tools. On by default; 0 falls back to the K6.1 behavior (full blackboard excerpt in every turn description, no message tools).

<a id="AGENTIC_SOCIETY_REQUIRE_CAPABLE"></a>
### `AGENTIC_SOCIETY_REQUIRE_CAPABLE`

Members must carry `society_capable: true` in the agent catalog. Set 0 to seat any entry.

<a id="AGENTIC_SOCIETY_SESSION"></a>
### `AGENTIC_SOCIETY_SESSION`

Session directory name under __orchestrator_sessions__/societies/ (default: charter society id).

<a id="AGENTIC_STRICT_SKILL_IDS"></a>
### `AGENTIC_STRICT_SKILL_IDS`

Fail dynamic runs when the planner references unknown skill ids (default: warn and drop).

<a id="AGENTIC_VERIFY"></a>
### `AGENTIC_VERIFY`

After saving extracted files, run npm install/test/build under the output tree (default on). Set to 0, false, no, or off to skip (same effect as CLI --no-verify).

<a id="AGENTIC_VIDEO_EXTRACT_FRAMES"></a>
### `AGENTIC_VIDEO_EXTRACT_FRAMES`

Video attachments (--dynamic-attachments manifest): ffmpeg samples JPEG frames + optional LiteLLM synopsis. Requires `ffmpeg` and `ffprobe` on PATH (or set AGENTIC_VIDEO_FFMPEG / AGENTIC_VIDEO_FFPROBE).

<a id="AGENTIC_VIDEO_VISION_MAX_FRAMES"></a>
### `AGENTIC_VIDEO_VISION_MAX_FRAMES`

Max frames passed to the vision model (subset of extracted frames).

<a id="AGENTIC_VIDEO_VISION_MODEL"></a>
### `AGENTIC_VIDEO_VISION_MODEL`

Defaults to AGENTIC_PLANNER_MODEL when unset (use a vision-capable model, e.g. openai/gpt-4o-mini or ollama/llava).

<a id="AGENTIC_WEB_HOST_METRICS_PUSH_MS"></a>
### `AGENTIC_WEB_HOST_METRICS_PUSH_MS`

Host metrics push interval after a `host_metrics_subscribe` frame (also used by the Node server):

<a id="BARGO_API_KEY"></a>
### `BARGO_API_KEY`

Bargo Congress Trades MCP (config/mcp_providers/bargo_congress.yaml): https://www.bargo.ai/free-apis/congress Get a free key at https://www.bargo.ai/free-apis/dash

<a id="CREWAI_TESTING"></a>
### `CREWAI_TESTING`

Headless pods: skip CrewAI "view execution traces?" stdin (blocks direct_agent ~20s).

<a id="XQUIK_API_KEY"></a>
### `XQUIK_API_KEY`

Xquik remote MCP (config/mcp_providers/xquik.yaml): https://docs.xquik.com/mcp/overview

<!-- END:ENV-VAR-INDEX -->
