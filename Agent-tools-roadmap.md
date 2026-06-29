# Agent tools roadmap (in-process tool catalog)

Living document for adding **YAML-defined, agent-agnostic in-process tools** — file creation, image/video generation, vision reading, and similar capabilities — parallel to the existing [[MCP-providers]] catalog.

**Status:** **Not started** — design and phased implementation plan only (2026-06).

**Chosen approach:** **Option A** — native tools flow through `AgentProvider.build_agent(tools=..., mcps=...)`. Agents do not own tool definitions; catalogs and per-task attachment do (same model as MCP ids today).

**Related:** [[Architecture]], [[MCP-providers]], [[Agent-provider-catalog]], [[Dynamic-planning]], [[Kubernetes-execution-upgrade]], [[Configuration]]

---

## Problem statement

Today the orchestrator exposes tools in three separate ways, none of which match “declare a tool in YAML, attach it to a step, any agent can call it”:

| Capability | Today | Gap |
|------------|-------|-----|
| File read/write | MCP `filesystem_local` (external subprocess) | Not in-process; K8s stdio policy; separate from `__output__/` artifacts |
| File creation | Post-run parsing in `output_artifacts.py` | Not agent-callable during the run |
| Image/video reading | Attachment preprocessing (`attachments.py`, `video_vision_synopsis.py`) | Runs **before** the crew, not as mid-task tools |
| Image/video generation | Nothing | No catalog entry, no agent-callable tool |

[[MCP-providers]] answers “wire an external MCP server.” This roadmap answers “wire **in-process** CrewAI `BaseTool` instances from a **YAML catalog**,” independent of [[Agent-provider-catalog]] entries.

---

## Target architecture (Option A)

```mermaid
flowchart TB
    subgraph yaml [YAML catalogs]
        AT["config/agent_tools/*.yaml"]
        WF["workflow.agent_tools / task.agent_tools"]
        Plan["planner: agent_tool_ids"]
    end
    subgraph catalog [agent_tools_catalog.py]
        Load["load + merge + credential filter"]
        Resolve["resolve_workflow_tool_refs()"]
        Factory["instantiate_tools(entry, run_context)"]
    end
    subgraph runner [runner.build_workflow]
        FP["fingerprint: provider_id + mcp_fp + tool_fp"]
        BA["ap.build_agent(mcps=..., tools=...)"]
    end
    subgraph providers [All AgentProvider subclasses]
        Agent["Agent(tools=[...], mcps=[...])"]
    end
    AT --> Load
    WF --> Resolve
    Plan --> Resolve
    Load --> Resolve --> Factory --> BA
    BA --> Agent
```

**Invariant:** one cached `Agent` per `(agent_provider_id, mcp_fingerprint, tool_fingerprint)` — the same caching rule as MCP today, extended for native tools.

### Three catalogs, one attachment model

```
agentic-orchestration-tool/config/
├── agent_providers/    # WHO runs (LLM backend, role, goal)
├── mcp_providers/        # EXTERNAL tools via MCP protocol
└── agent_tools/          # NEW — IN-PROCESS CrewAI tools (YAML catalog)
```

| Catalog | Runtime | Best for |
|---------|---------|----------|
| `mcp_providers` | External MCP server (stdio / streamable HTTP) | Community servers, Home Assistant, search APIs |
| `agent_tools` (proposed) | In-process `crewai.tools.BaseTool` | Artifacts, media, orchestrator sandbox |
| `agent_providers` | CrewAI `Agent` + LLM | Model/backend selection only |

A single task can attach **both** MCP ids and agent-tool ids.

---

## YAML schema (catalog entry)

One file per catalog entry under `config/agent_tools/` (mirrors MCP metadata fields):

```yaml
id: file_write
description: >-
  Write UTF-8 text files into the run artifacts directory (reports, code, configs).
capabilities: Create/overwrite files under a sandboxed artifacts root.
good_for: "save this as…", export markdown/code, persist structured output.
planner_hint: Attach when the user wants deliverable files on disk, not just chat text.
user_goal_keywords:
  - write file
  - save report
  - export

required_env: []   # or gate with AGENTIC_FILE_TOOLS_ENABLED=1

impl:
  module: orchestration.agent_tools.file_tools
  factory: build_tools          # (config, run_context) -> list[BaseTool]

config:
  base_dir: "${AGENTIC_ARTIFACTS_DIR}"
  allowed_extensions: [".md", ".txt", ".json", ".yaml", ".py", ".html", ".css", ".js"]
```

**Key rule:** YAML is catalog + config; Python modules implement `BaseTool` subclasses. YAML never contains agent definitions.

A single catalog `id` may expose **multiple** CrewAI tools (one factory returns a list), analogous to one MCP server exposing many tools.

### Planned environment variables

| Variable | Purpose |
|----------|---------|
| `AGENTIC_EXTRA_AGENT_TOOLS_PATH` | Extra catalog directories (`;` on Windows, `:` on Unix) — same pattern as `AGENTIC_EXTRA_MCP_PROVIDERS_PATH` |
| `AGENTIC_AGENT_TOOLS_CATALOG` | Default catalog path override (CLI `--agent-tools-catalog` preferred) |

---

## Workflow and planner attachment

### Static workflow YAML

```yaml
workflow:
  agent_tools: []   # workflow default (like mcp_providers)

  tasks:
    - id: deliver_assets
      agent_provider_id: openai_gpt4o_mini
      agent_tools:
        - file_write
        - image_generate
        - media_vision
      mcp_providers:
        - search_tavily
```

### Dynamic planner JSON

```json
{
  "agent_tool_ids": ["file_write", "image_generate"],
  "mcp_provider_ids": ["search_tavily"],
  "steps": [
    {
      "agent_provider_id": "openai_gpt4o_mini",
      "agent_tool_ids": ["media_vision"]
    }
  ]
}
```

Semantics mirror `mcp_provider_ids`: top-level default, per-step override, `[]` to force none.

---

## Core types and provider contract

### `RunContext`

Frozen dataclass passed to tool factories (new module `orchestration/agent_tools_context.py`):

```python
@dataclass(frozen=True)
class RunContext:
    run_id: str
    step_id: str
    topic: str
    artifacts_dir: Path      # sandbox for file_write / generated media
    run_store_path: str
    workflow_name: str
```

### Extended `build_agent` signature

All `AgentProvider` subclasses gain an optional `tools` parameter:

```python
def build_agent(
    self,
    *,
    mcps: Sequence[Any] | None = None,
    tools: Sequence[Any] | None = None,
    role_suffix: str | None = None,
) -> Agent:
    ...
```

Shared helper `crew_agent_kwargs()` in `agent_providers/base.py` centralizes `Agent(tools=..., mcps=...)` wiring so all seven built-in providers stay consistent. Custom providers under `AGENTIC_EXTRA_AGENT_PROVIDERS_PATH` must forward `tools=` to CrewAI.

---

## Implementation phases

### Phase 0 — Contracts (no behavior change)

| Task | Location |
|------|----------|
| `RunContext` + `ToolFactory` protocol | `orchestration/agent_tools_context.py` |
| Extend `AgentProvider.build_agent(..., tools=...)` | `agent_providers/base.py` |
| `crew_agent_kwargs()` helper | `agent_providers/base.py` |
| Update all built-in providers to accept `tools=None` | `agent_providers/*_provider.py` |

**Exit criteria:** providers compile; no runtime change.

---

### Phase 1 — Catalog loader

**New file:** `orchestration/agent_tools_catalog.py` (mirror `mcp_providers_catalog.py`)

| Function | MCP analogue |
|----------|----------------|
| `load_agent_tools_catalog(path)` | `load_mcp_providers_catalog` |
| `load_agent_tools_catalog_merged(primary)` | `load_mcp_providers_catalog_merged` |
| `filter_tool_entries_by_api_credentials` | `filter_mcp_entries_by_api_credentials` |
| `resolve_workflow_tool_refs(raw_ids, catalog)` | `resolve_workflow_mcp_refs` |
| `tools_list_fingerprint(resolved)` | `mcps_list_fingerprint` |
| `agent_tools_catalog_for_planner_prompt(entries)` | `mcp_catalog_for_planner_prompt` |
| `instantiate_tools(catalog_entry, *, run_context)` | *(new)* |

**Exit criteria:** unit tests load YAML, resolve ids, filter credentials, call a stub factory.

---

### Phase 2 — Workflow config surface

**`orchestration/config_loader.py`:**

- `TaskDefinition.agent_tools: list[str] | None` — `None` inherits workflow default
- `WorkflowConfig.agent_tools: list[str]` — default `[]`
- `raw_tool_spec_for_task(task, config) -> list[str]`

**Exit criteria:** existing workflows unaffected; new YAML fields parse correctly.

---

### Phase 3 — Provider layer (Option A core)

Every built-in provider passes `tools` into `crewai.Agent`:

- `crewai_provider.py`, `openai_provider.py`, `anthropic_provider.py`, `ollama_provider.py`, `vllm_provider.py`, `jetstream_provider.py`, `huggingface_provider.py`

Optional `augment_backstory_for_agent_tools()` if local models mis-call native tools (lighter than the MCP hint).

**Exit criteria:** integration test builds an agent with a dummy `BaseTool` via `build_agent`.

---

### Phase 4 — Runner wiring

**`orchestration/runner.py` — extend `build_workflow`:**

- `agent_tools_catalog_path: Path | None`
- `run_context: RunContext | None`
- `task_tool_overrides: dict[str, list[BaseTool]] | None` (worker path)

Resolve per-task tools → instantiate via catalog → pass to `build_agent`. Agent cache key becomes `(apid, mcp_fp, tool_fp)`.

**Tools-unsupported fallback:** mirror MCP — retry `build_agent` with `tools=None` if the model rejects tool calling.

**Exit criteria:** in-process workflow with `agent_tools: [stub_tool]` invokes the tool during kickoff.

---

### Phase 5 — Distributed execution (K8s / subprocess workers)

Workers carry **catalog ids** in `StepSpec`, not pickled `BaseTool` objects.

| Change | File |
|--------|------|
| `StepSpec.agent_tools: list[dict]` | `orchestration/backends/base.py` |
| `resolve_task_tool_maps()` | `orchestration/workflow_materializer.py` |
| Re-instantiate tools from spec + `RunContext` | `orchestration/execute_step.py` |

**Exit criteria:** K8s/subprocess worker runs a step with `file_write`; artifact appears under run store.

---

### Phase 6 — Dynamic planner

**`orchestration/dynamic_planner.py`:**

1. Load agent tools catalog alongside MCP catalog.
2. Planner system prompt block (mirror MCP block).
3. Parse `agent_tool_ids` in plan JSON → `WorkflowConfig` / `TaskDefinition`.
4. Optional keyword relevance pruning (copy MCP goal-matching patterns).
5. `learning_store.py`: `agent_tool_fingerprint_from_ids()` parallel to MCP fingerprint.

**Exit criteria:** `--dynamic` attaches `file_write` when the user asks to save a report.

---

### Phase 7 — CLI and configuration

**`main.py`:**

```text
--agent-tools-catalog   default: config/agent_tools
```

Thread `agent_tools_catalog_path` through every call site that already passes `mcp_catalog_path`.

Update [[CLI-reference]] and [[Configuration]] when implemented.

**Exit criteria:** `python main.py --agent-tools-catalog config/agent_tools ...` loads the catalog.

---

### Phase 8 — Shipped tool implementations

**New package:** `orchestration/agent_tools/`

| Catalog `id` | Module | CrewAI tools | Notes |
|--------------|--------|--------------|-------|
| `file_write` | `file_tools.py` | `write_text_file` | Sandboxed under `RunContext.artifacts_dir` |
| `file_read` | `file_tools.py` | `read_text_file` | Same sandbox |
| `media_vision` | `vision_tools.py` | `read_image`, `describe_video` | Reuse `video_vision_synopsis.py`, `video_frames.py` |
| `image_generate` | `image_gen_tools.py` | `generate_image` | OpenAI Images or configurable API |
| `video_generate` | `video_gen_tools.py` | `generate_video` | Env-gated provider stub |

**Sandbox rules (file tools):** reject `..` and paths outside `artifacts_dir`; align with `output_artifacts.py` conventions.

**Exit criteria:** smoke workflow `workflow_agent_tools_smoke.yaml` writes a file and reads an image.

---

### Phase 9 — Coexistence with special tools

**K8s delegation** (`k8s_delegate_task` in `k8s_delegation_tool.py`) remains **post-attach** initially — runtime/env-specific, not catalog YAML. After `build_workflow`, `attach_k8s_delegation_tool` appends to `agent.tools` (same as today).

Long-term: optional catalog entry with `impl.factory` gated by `AGENTIC_K8S_DELEGATION_ENABLED`.

**MCP + native tools on the same task:** supported via `Agent(tools=[...], mcps=[...])`.

---

### Phase 10 — Tests

| Test file | Coverage |
|-----------|----------|
| `tests/test_agent_tools_catalog.py` | load, merge, env sub, credentials, resolve, fingerprint |
| `tests/test_agent_tools_runner.py` | `build_workflow` attaches tools via `build_agent` |
| `tests/test_agent_tools_planner.py` | plan JSON → `agent_tools` on tasks |
| `tests/test_agent_tools_materializer.py` | `StepSpec.agent_tools` serialization |
| `tests/test_file_tools.py` | sandbox write/read |
| Extend `tests/test_backend_inprocess_regression.py` | no regression when catalog empty |

---

## Delivery slices

| Slice | Phases | User-visible outcome |
|-------|--------|----------------------|
| **A1 — skeleton** | 0, 1, 2, 3, 4, 7 | Catalog loads; stub tool works in-process |
| **A2 — static workflows** | 8 (file_write/read) | YAML workflows attach file tools |
| **A3 — dynamic** | 6 | Planner picks tools from catalog |
| **A4 — cluster** | 5 | K8s workers get tools |
| **A5 — media** | 8 (vision, image_gen) | Full media toolchain |

```mermaid
flowchart LR
    P0[Phase 0 Contracts] --> P1[Phase 1 Catalog]
    P0 --> P3[Phase 3 Providers]
    P1 --> P2[Phase 2 Config]
    P1 --> P4[Phase 4 Runner]
    P2 --> P4
    P3 --> P4
    P4 --> P5[Phase 5 Workers]
    P1 --> P6[Phase 6 Planner]
    P2 --> P6
    P4 --> P7[Phase 7 CLI]
    P1 --> P8[Phase 8 Implementations]
    P4 --> P8
    P8 --> P10[Phase 10 Tests]
    P5 --> P10
    P6 --> P10
```

**Recommended first PR:** slice **A1** (Phases 0–4 + 7 + one `echo_tool` smoke test) before file/vision implementations.

---

## Key design decisions

1. **Tools enter via `build_agent(tools=...)`, not post-mutation** — except K8s delegation (Phase 9 exception).
2. **Cache key includes tool fingerprint** — different tool sets produce different `Agent` instances.
3. **Workers carry catalog ids, not tool objects** — reinstantiate on the worker with `RunContext`.
4. **Factories are importable Python** — YAML declares `impl.module` + `impl.factory`; no executable code in YAML.
5. **Credential gating matches MCP** — `required_env` / `required_env_any` before the planner sees an entry.
6. **Planner metadata parity with MCP** — `description`, `planner_hint`, `user_goal_keywords` for relevance matching.

---

## Out of scope for v1

- Inline tool definitions in workflow YAML (catalog ids only)
- Pickled `BaseTool` in `StepSpec`
- Auto-discovery of `@tool` decorators without catalog YAML
- Video generation beyond an env-gated stub until a provider is chosen

---

## What you can do today (before this ships)

- **Files:** enable MCP `filesystem_local` ([[MCP-providers]]) — closest analog, external subprocess.
- **Images/videos as input:** `--dynamic-attachments` — vision synopsis injected into context, not tool-called.
- **Files as output:** post-run artifact extraction from agent text (`output_artifacts.py`).

None of the above gives agents mid-run `generate_image` / `write_file` tools from a YAML catalog.

---

## See also

- [[MCP-providers]] — external tool integrations (complementary catalog)
- [[Agent-skills-roadmap]] — procedural knowledge catalog (complementary; skills reference tools in prose)
- [[Agent-societies-roadmap]] — future society tools (`society_post`, in-process `delegate_task`) may use the same catalog pattern
- [[Kubernetes-execution-upgrade]] — worker `StepSpec` contract extended in Phase 5 here
- Tool README (when implemented): `agentic-orchestration-tool/README.md` § Agent tools catalog
