# Kubernetes execution upgrade roadmap

Living document for evolving **Agentic Orchestration** from in-process CrewAI `kickoff()` to optional **Kubernetes-backed step execution** (pod-per-step / pod-per-agent), while keeping the planner, catalogs, sessions, learning, and web UI.

**Status:** Draft / planning — no implementation yet.

**Related:** [[Architecture]], [[Infrastructure]], [[Dynamic-planning]], [[MCP-providers]], [[Configuration]], [[Sessions-learning-and-knowledge-base]]

---

## Goals

| Goal | Notes |
|------|--------|
| **Optional K8s execution** | Local in-process mode remains the default for dev; K8s is opt-in. |
| **Preserve orchestration brain** | Planner, YAML catalogs, session/KB/learning, artifact pipeline stay central. |
| **Isolate agents per step** | Each planned step can run in its own pod with secrets, resources, and crash isolation. |
| **Minimize CrewAI loss** | Prefer **mini-Crew per pod** (1 agent, 1 task) so MCP tool loops and provider code reuse stay intact. |
| **Incremental delivery** | Each phase ships value; no big-bang rewrite. |

## Non-goals (initial phases)

- Replacing the dynamic planner with a K8s-native workflow engine (Argo, Temporal, etc.).
- In-run CrewAI delegation / hierarchical manager agents (not used today; defer unless needed).
- Multi-tenant hardening beyond what Compose/K8s secrets already imply.

---

## Terminology

| Term | Meaning in this doc |
|------|---------------------|
| **Coordinator** | Process that owns the step loop: spawn workers, hand off outputs, retries, sessions. Today this logic lives in `main.py` + `runner.py`. |
| **Worker** | Ephemeral pod/Job that executes **one** planned step and writes results to shared storage. |
| **Crew run** | One user goal → one plan → N sequential steps. Maps to a K8s **Job** graph or coordinator-managed Job chain, **not** a K8s Node. |
| **Run store** | PVC, object store, or Redis namespace holding step inputs/outputs for a single `run_id`. |

---

## Current vs target architecture

### Today

```
Web UI → spawn python main.py
         → Planner (optional) → WorkflowConfig
         → build_workflow() → Crew.kickoff() in one process
         → sessions / KB / artifacts
```

Key modules: `orchestration/runner.py`, `orchestration/dynamic_planner.py`, `agent_providers/*`, `orchestration/mcp_providers_catalog.py`.

### Target (K8s mode)

```
Web UI → Coordinator (Deployment)
         → Planner → WorkflowConfig / step specs
         → for each step: K8s Job (worker pod)
         → run store (handoff prior output)
         → sessions / KB / artifacts (unchanged)
```

```mermaid
flowchart TB
  subgraph coordinator [Orchestrator Deployment]
    Web[Web UI]
    Planner[Dynamic Planner]
    Coord[Step Coordinator]
    Store[(Run Store)]
  end

  subgraph workers [Per-step Jobs]
    W1[Worker: step_1]
    W2[Worker: step_2]
    Wn[Worker: step_n]
  end

  Web --> Planner
  Planner --> Coord
  Coord -->|spawn| W1
  W1 -->|output| Store
  Coord -->|spawn| W2
  W2 -->|output| Store
  Coord -->|spawn| Wn
  Wn -->|output| Store
  Coord --> Store
  Coord --> Web
```

---

## What we keep vs change

| Component | Keep? | Change |
|-----------|-------|--------|
| Dynamic planner | ✅ | May filter MCP catalog in K8s mode |
| Agent provider YAML + factory | ✅ | Workers call same `build_agent()` |
| MCP catalog resolution | ✅ | Prefer HTTP MCPs; stdio → sidecar or cluster service |
| `runner.py` sequential inject logic | ✅ | Move inject into coordinator (pure function) |
| `execution_fallback.py` | ✅ | Coordinator retries Job after HF fallback |
| Session / learning / KB | ✅ | Add K8s run metadata to session JSON |
| `crew.kickoff()` whole crew | ❌ (K8s mode) | Replaced by coordinator step loop |
| Web spawn single process | ⚠️ | Coordinator still spawns or embeds tool; workers separate |

---

## Recommended execution strategy

**Option A — Mini-Crew per pod (recommended)**

Each worker runs a new CLI mode, e.g. `--execute-step`, that:

1. Loads one step spec (JSON).
2. Builds 1 `Agent`, 1 `Task`, 1 `Crew` (single task).
3. Calls `kickoff()`.
4. Writes `result.json` + artifacts to the run store.

**Option B — Custom agent loop (defer)**

Replace CrewAI in workers with LiteLLM + MCP SDK. Only consider if CrewAI coupling becomes painful.

---

## Losses and mitigations

Use this table when prioritizing work. Each row maps to phase tasks below.

| Loss | Mitigation | Primary phase |
|------|------------|---------------|
| In-memory step handoffs | Coordinator + run store; port `_inject_previous_output_into_next_task` | 1, 3 |
| Stdio MCP subprocesses | HTTP MCPs first; sidecars for fetch/filesystem; catalog filter in K8s mode | 3, 4 |
| HF → Ollama execution fallback | Coordinator catches worker failure; reuse `workflow_config_after_hf_litellm_fallback`; respawn Job | 3 |
| Provider recovery retry | Structured worker failure + coordinator retry once | 3 |
| CrewAI MCP tool loop | Mini-Crew per pod (Option A) | 2 |
| LLM provider abstraction | Same `AgentProvider` code inside worker image | 2 |
| CrewOutput / artifacts | Worker `result.json` contract; thin adapter in coordinator | 1, 2 |
| Delegation / hierarchical | Don't replicate initially; planner already orchestrates | — |
| CrewAI ecosystem upgrades | Pin worker image; `ExecutionBackend` interface | 2, 5 |
| Step latency / cold start | Warm pool (optional); image pre-pull; slim worker image | 4, 5 |
| Cross-pod debuggability | `run_id`/`step_id` logging; session run record; Loki/ELK | 3 |

---

## Phased roadmap

Track progress by checking boxes as work completes.

### Phase 0 — Design lock (no K8s required)

**Objective:** Agree on contracts so phases 1–3 can proceed in parallel later.

- [ ] **0.1** Review and approve step spec JSON schema (below).
- [ ] **0.2** Review worker `result.json` contract (below).
- [ ] **0.3** Choose run store for v1: `PVC` | `S3/MinIO` | `Redis` (record decision in [Decision log](#decision-log)).
- [ ] **0.4** Define `ExecutionBackend` protocol sketch (`InProcess` vs `Kubernetes`).
- [ ] **0.5** Document env flag: `AGENTIC_EXECUTION_BACKEND=inprocess|kubernetes` (default `inprocess`).
- [ ] **0.6** K8s MCP compatibility matrix signed off ([MCP matrix](#mcp-compatibility-matrix-k8s-mode)).

**Exit criteria:** Schema + contracts merged in wiki; no open blocking decisions for Phase 1.

---

### Phase 1 — Step spec + run store (local only)

**Objective:** Extract sequential orchestration from `crew.kickoff()` into a coordinator loop that still runs in-process but uses the same step contract workers will use later.

**Code touchpoints:**

- `orchestration/runner.py` — factor step inject + ordering
- `orchestration/config_loader.py` — `WorkflowConfig` → step specs
- New: `orchestration/execution_backend.py` (protocol + in-process impl)
- New: `orchestration/run_store.py` (abstract + filesystem impl for dev)

**Tasks:**

- [ ] **1.1** Implement `StepSpec` / `StepResult` dataclasses aligned with schema below.
- [ ] **1.2** Implement `build_step_specs(config: WorkflowConfig) -> list[StepSpec]`.
- [ ] **1.3** Port prior-output injection to `prepare_step_description(step, prior_output)`.
- [ ] **1.4** Implement filesystem run store: `{run_id}/{step_id}/result.json`.
- [ ] **1.5** Implement `InProcessExecutionBackend`: loop steps, call existing `build_workflow` single-step or mini-crew path.
- [ ] **1.6** Adapter for `output_artifacts.py` to consume `StepResult` / `result.json`.
- [ ] **1.7** Unit tests: inject logic, store round-trip, multi-step handoff.

**Exit criteria:** `--dynamic` run completes via `InProcessExecutionBackend` with identical stdout/artifacts to today (behind feature flag).

---

### Phase 2 — Worker entrypoint (mini-Crew per pod)

**Objective:** Worker image can execute one step from a spec file and write results.

**Code touchpoints:**

- `main.py` — add `--execute-step PATH` (and `--run-id`, `--step-id`)
- `agent_providers/*` — unchanged
- `orchestration/crewai_mcp_hotfix.py` — loaded in worker

**Tasks:**

- [ ] **2.1** CLI: `--execute-step` loads JSON, builds one agent/task/crew, kickoff, writes `result.json`.
- [ ] **2.2** Worker writes stderr/stdout logs with `run_id` and `step_id` prefixes.
- [ ] **2.3** Dockerfile: `orchestrator-worker` image (tool venv + config mounts).
- [ ] **2.4** Local smoke test: coordinator calls worker via `subprocess` + shared temp dir (pre-K8s).
- [ ] **2.5** Document required Secrets → env mapping (same names as `.env.example`).

**Exit criteria:** One step runs in an isolated subprocess/container with MCP tools (HTTP MCP at minimum).

---

### Phase 3 — Kubernetes coordinator backend

**Objective:** Coordinator creates Jobs per step, waits for completion, handles retries.

**Code touchpoints:**

- New: `orchestration/k8s_execution_backend.py`
- `main.py` / `run_built_workflow` — select backend from env
- `orchestration/orchestrator_session.py` — store pod names, exit codes, timing
- `agentic-orchestration-web/server.mjs` — progress lines from coordinator (unchanged format)

**Tasks:**

- [ ] **3.1** K8s client (official Python client or lightweight wrapper).
- [ ] **3.2** Job template: labels `run_id`, `step_id`, `agent_provider_id`; TTL after finish.
- [ ] **3.3** Mount run store volume on coordinator + worker Jobs.
- [ ] **3.4** Wire HF execution fallback: failed Job → parse stderr → rebuild config → new Job.
- [ ] **3.5** Wire provider recovery: one retry per step on recoverable errors.
- [ ] **3.6** Session JSON extension: `k8s_run: { jobs: [...] }` per crew run.
- [ ] **3.7** Compose/K8s manifest for coordinator Deployment (see [[Infrastructure]]).
- [ ] **3.8** Integration test on kind/minikube: 2-step dynamic plan.

**Exit criteria:** Full dynamic run on kind with HTTP MCPs; session records Job metadata; web UI shows `(progress)` lines.

---

### Phase 4 — MCP sidecars and catalog policy

**Objective:** Stdio MCPs work in K8s or are cleanly excluded from planner catalog.

**Tasks:**

- [ ] **4.1** Sidecar pattern doc + example manifest for `fetch_url` (stdio → local sidecar).
- [ ] **4.2** Optional cluster Deployments for fetch/filesystem MCP as HTTP gateways.
- [ ] **4.3** When `AGENTIC_EXECUTION_BACKEND=kubernetes`, filter planner MCP catalog to compatible entries (or mark `k8s_compatible: true` in YAML).
- [ ] **4.4** Image pre-pull DaemonSet or documented node prep for worker image.
- [ ] **4.5** Resource requests/limits per provider type (GPU nodeSelector for heavy local models).

**Exit criteria:** At least one stdio MCP works via sidecar; planner never assigns broken MCP combos in K8s mode.

---

### Phase 5 — Operational polish (optional)

**Objective:** Production readiness for longer-running collaboration.

- [ ] **5.1** Warm pool: idle worker pods + coordinator dispatch (reduce cold start).
- [ ] **5.2** Centralized logging contract (run_id correlation) for Loki/Datadog.
- [ ] **5.3** Pin CrewAI in worker image; document upgrade runbook.
- [ ] **5.4** Load test: N concurrent crew runs, measure step latency p50/p95.
- [ ] **5.5** Future: delegation RPC (coordinator spawns child Job on worker request) — only if product needs it.

---

## Step spec JSON schema (draft v0.1)

Written by coordinator, consumed by worker `--execute-step`.

```json
{
  "schema_version": "0.1",
  "run_id": "uuid",
  "step_id": "step_2",
  "step_index": 1,
  "workflow_name": "dynamic-plan-2025-06-26",
  "topic": "User goal text",
  "task": {
    "description": "Full task description after prior-output injection",
    "expected_output": "What success looks like"
  },
  "agent_provider": {
    "id": "gpt_research",
    "type": "openai",
    "role": "Research Analyst",
    "goal": "...",
    "backstory": "...",
    "model": "gpt-4o-mini",
    "verbose": true,
    "allow_delegation": false,
    "openai_base_url": "",
    "ollama_host": ""
  },
  "mcp_providers": [
    { "id": "search_brave", "resolved": { "streamable_http": { "url": "..." } } }
  ],
  "prior_output": "Text from previous step, or empty string",
  "inputs": {
    "topic": "User goal text"
  },
  "paths": {
    "run_store": "/run/store",
    "artifacts_dir": "/run/store/artifacts"
  }
}
```

**Rules:**

- `prior_output` is already merged into `task.description` by coordinator (same as today’s inject marker); worker may ignore duplicate.
- `agent_provider` is the resolved catalog entry (post credential filter), not a live object.
- `mcp_providers[].resolved` matches output of `resolve_workflow_mcp_refs()`.

---

## Worker result contract (draft v0.1)

Written to `{run_store}/{step_id}/result.json`.

```json
{
  "schema_version": "0.1",
  "run_id": "uuid",
  "step_id": "step_2",
  "exit_code": 0,
  "result_text": "Final agent output as string",
  "result_format": "plain",
  "error": null,
  "recoverable": false,
  "recovery_hint": null,
  "artifacts": [
    { "relative_path": "artifacts/report.md", "mime": "text/markdown" }
  ],
  "timing": {
    "started_at": "ISO-8601",
    "finished_at": "ISO-8601"
  },
  "k8s": {
    "pod_name": "step-2-abc123",
    "node_name": "worker-7"
  }
}
```

**On failure:**

```json
{
  "exit_code": 1,
  "error": "LiteLLM HuggingFaceException: ...",
  "recoverable": true,
  "recovery_hint": "hf_litellm_fallback"
}
```

Coordinator maps `recovery_hint` to existing Python (`execution_fallback`, `recover_from_workflow_error`).

---

## ExecutionBackend interface (sketch)

```python
class ExecutionBackend(Protocol):
    def execute_workflow(
        self,
        config: WorkflowConfig,
        *,
        run_id: str,
        built: BuiltWorkflow | None = None,
    ) -> WorkflowExecutionResult: ...
```

| Implementation | When |
|----------------|------|
| `InProcessExecutionBackend` | Default; current behavior |
| `KubernetesExecutionBackend` | `AGENTIC_EXECUTION_BACKEND=kubernetes` |
| `SubprocessExecutionBackend` | Phase 2 local dev without K8s |

---

## MCP compatibility matrix (K8s mode)

| MCP id | Transport today | K8s v1 | K8s v2+ |
|--------|-----------------|--------|---------|
| `search_brave` | streamable_http | ✅ native | ✅ |
| `search_tavily` | streamable_http | ✅ native | ✅ |
| `search_exa` | stdio | ⚠️ sidecar | ✅ sidecar |
| `fetch_url` | stdio | ⚠️ sidecar | ✅ sidecar or Deployment |
| `filesystem_local` | stdio | ⚠️ PVC + sidecar | ✅ |
| `memory_knowledge_graph` | stdio | ⚠️ sidecar | ✅ |
| `home_assistant` | streamable_http | ✅ native | ✅ |

**Planner rule (proposed):** In K8s mode, omit MCPs without a checked ✅ unless `AGENTIC_K8S_ALLOW_STDIO_MCPS=1` and sidecar template exists.

---

## Environment variables (proposed)

Add to `.env.example` when implementing:

| Variable | Default | Purpose |
|----------|---------|---------|
| `AGENTIC_EXECUTION_BACKEND` | `inprocess` | `inprocess` \| `kubernetes` \| `subprocess` |
| `AGENTIC_K8S_NAMESPACE` | `agentic-orchestration` | Job namespace |
| `AGENTIC_K8S_WORKER_IMAGE` | — | Worker container image |
| `AGENTIC_K8S_RUN_STORE_PVC` | — | PVC name for run handoffs |
| `AGENTIC_K8S_JOB_TTL_SECONDS` | `3600` | Finished Job TTL |
| `AGENTIC_K8S_ALLOW_STDIO_MCPS` | `0` | Allow stdio MCPs with sidecars |
| `AGENTIC_K8S_GPU_NODE_SELECTOR` | — | Optional JSON for GPU steps |

Existing variables (`AGENTIC_STEP_CONTEXT_CHARS`, `AGENTIC_PROGRESS`, provider API keys) unchanged.

---

## Testing strategy

| Phase | Tests |
|-------|--------|
| 1 | Unit: inject, store, step spec builder |
| 2 | Container: single `--execute-step` with mock LLM or Ollama |
| 3 | kind/minikube: 2-step plan, failure + HF fallback |
| 4 | Sidecar MCP smoke test |
| 5 | Load + log correlation |

**Regression bar:** In-process mode (`AGENTIC_EXECUTION_BACKEND=inprocess`) must pass existing behavior for `--dynamic` and static workflows after each phase.

---

## Decision log

Record decisions here as the project proceeds.

| Date | Decision | Rationale |
|------|----------|-----------|
| 2025-06-26 | Adopt mini-Crew per pod (Option A) | Preserves MCP loop and provider code; matches current sequential usage |
| 2025-06-26 | Coordinator owns step loop, not whole-crew kickoff | Aligns with existing planner-as-brain architecture |
| | Run store v1: _TBD_ | |
| | K8s Job vs Pod-only vs Argo Workflow: _TBD_ | Job recommended for built-in retry/TTL |

---

## Open questions

1. **One Job per step vs one Job with init containers per step?** — Per-step Jobs simplify isolation and match sequential semantics; init-chain is faster but weaker isolation.
2. **Coordinator in web pod vs separate Deployment?** — Start embedded in existing orchestration container; split later if needed.
3. **Iterative dynamic mode:** replan between steps — coordinator must refresh step specs mid-run; confirm session/planner API.
4. **GPU scheduling:** derive from provider YAML `min_vram_gb` or separate scheduling profile id?
5. **Multi-tenant:** namespace per tenant vs label isolation?

---

## Suggested work order (when pairing)

1. Phase 0 review session — lock schemas.
2. Phase 1 in a feature branch — no K8s cluster needed.
3. Phase 2 Dockerfile + local subprocess worker.
4. Phase 3 kind cluster + first end-to-end demo.
5. Phase 4 MCP sidecar for one stdio server.
6. Phase 5 as production hardening.

---

## Wiki maintenance

When implementation lands:

- Update [[Infrastructure]] with K8s Deployment/Job manifests and networking.
- Update [[Architecture]] execution diagram.
- Update [[Configuration]] with new env vars.
- Add checkbox progress to this page.
