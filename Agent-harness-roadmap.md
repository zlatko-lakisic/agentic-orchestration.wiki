# Agent harness roadmap (platform / catalog verification)

Living document for **platform-owned harness probes** on every entry in the [[Agent-provider-catalog]] — turning the catalog from a static registry into a **verified inventory** of agents that are configured, reachable, and minimally competent in the current environment.

**Status:** **Not started** — design and phased implementation plan only (2026-06).

**Distinct from:** [[User-agent-harnesses]] — domain scenario packs teams develop separately for the agents *they* deploy. This page covers generic tiers (L0–L3), shared profiles, and CI for the shipped catalog.

**Related:** [[User-agent-harnesses]], [[Agent-provider-catalog]], [[Testing-and-CI]], [[Architecture]], [[Dynamic-planning]], [[Sessions-learning-and-knowledge-base]], [[Dual-execution-framework]], [[Kubernetes-execution-upgrade]]

---

## Problem statement

Today an agent in `config/agent_providers/` is mostly **declared**, not **verified**:

| What works today | Gap |
|------------------|-----|
| YAML loads; credential filter drops entries without API keys | No per-id validation beyond catalog merge |
| Planner can select any credentialed provider | Broken model names or unreachable backends fail only at run time |
| `AgentProvider.health_check()` runs inside `build_workflow` | No standalone probe; no batch report across the catalog |
| `tests/test_live_llm_smoke.py` exercises full workflows | Workflow-level smoke, not per-agent isolation |
| `evaluate_run_quality` judges whole dynamic runs | Not role-specific capability checks per provider |

With **140+ shipped agent templates** (and growing via vertical overlays), manual smoke-testing each id does not scale.

---

## What a harness achieves

A **harness** is an isolated, repeatable probe for one `agent_provider_id` that answers:

1. Is the YAML valid and runnable?
2. Can we reach the backend (`health_check`)?
3. Does the agent complete a canonical single-task prompt with usable output?
4. (Optional) Does it meet role-specific capability rubrics?

### Outcomes

- **Catch catalog rot early** — typos in model names, missing env vars, unreachable Ollama/HF endpoints surface in CI or a one-liner, not mid-conversation in the [[Web-UI]].
- **Safe catalog growth** — add many YAMLs without hand-testing each; shared **profiles** avoid 140+ bespoke test files.
- **Environment-aware selection** — laptop vs K8s vs Jetson may expose different agents; harness reports which ids pass *here*.
- **Faster debugging** — isolate “is this agent broken?” from planner, MCP, or workflow issues.
- **CI gates without full E2E cost** — cheap tiers on every PR; live LLM smoke nightly on credentialed subsets.
- **Learning loop hook (later)** — rolling harness pass rates can feed planner context and [[Sessions-learning-and-knowledge-base]] stats.

### What it does not replace

- Full workflow tests (`workflow_filesystem_smoke`, dynamic planning, kind e2e) — see [[Testing-and-CI]].
- Proof that an agent is *best* for a task — only that it is *alive and minimally competent* on a representative prompt.
- Multi-agent coordination or MCP combination testing (unless combo harnesses are added later).

---

## Design principle: tiered harness

Do **not** run 140+ live LLM calls on every PR. Use tiers:

| Tier | Name | What it checks | Cost | CI default |
|------|------|----------------|------|------------|
| **L0** | Static | YAML schema, required fields, credential presence, hardware/VRAM hints | Free | Every PR |
| **L1** | Connectivity | `validate_config` → `initialize` → `health_check` | Cheap (no LLM) | Every PR (subset or all credentialed) |
| **L2** | Smoke | Single-task kickoff with canned prompt + deterministic assertions | 1 LLM call / agent | Nightly / manual |
| **L3** | Capability | Profile scenarios + rubric / LLM judge | Several calls | Manual / release gate |

---

## Reuse existing primitives

```mermaid
flowchart LR
  subgraph existing["Existing primitives"]
    YAML["config/agent_providers/*.yaml"]
    AP["AgentProvider lifecycle"]
    ES["execute_step_from_spec_file"]
    BW["build_workflow + kickoff"]
    HC["health_check per type"]
    CR["catalog_credentials filter"]
  end

  subgraph harness["New harness layer"]
    HR["orchestration/agent_harness.py"]
    HT["config/agent_harnesses/*.yaml"]
    CLI["main.py --harness-agent"]
    OUT["harness_runs/*.json"]
  end

  YAML --> HR
  AP --> HR
  ES --> HR
  BW --> HR
  HC --> HR
  CR --> HR
  HT --> HR
  HR --> OUT
  CLI --> HR
```

| Building block | Harness use |
|----------------|-------------|
| `agent_providers/base.py` | L1: `validate_config`, `initialize`, `health_check` |
| `orchestration/runner.py` | L2+: `build_workflow` with one task (same path as production) |
| `orchestration/execute_step.py` | L2+ on subprocess/K8s worker backends |
| `orchestration/catalog_credentials.py` | Skip agents without keys before live tiers |
| `orchestration/dynamic_planner.evaluate_run_quality` | Optional L3 scorer |

**Invariant:** harness execution goes through the same `build_workflow` / `execute_step` paths — no second runner.

---

## Harness profiles (shared templates)

Most agents map to a small set of **profiles**. Define templates once under `config/agent_harnesses/`:

```yaml
# config/agent_harnesses/research.yaml
id: research
smoke:
  topic: "Harness smoke"
  description: >
    In exactly 3 bullet points, compare REST vs GraphQL for a simple CRUD API.
    Keep each bullet under 25 words.
  expected_output: "Three concise bullets comparing REST and GraphQL."
assertions:
  - type: min_chars
    value: 80
  - type: bullet_count
    min: 2
```

### Built-in profiles (initial set)

| Profile | Typical mapping | Example agents |
|---------|-----------------|----------------|
| `general` | default / `general_purpose: true` | `ollama_llama3`, `gpt_research` |
| `research` | Research Analyst roles | `gpt_research`, `claude_research` |
| `write` | Technical Writer roles | `gpt_write`, `claude_write` |
| `reason` | Staff Engineer / reasoning hints | `gpt_reason`, `claude_reason` |
| `coding` | coder models / `*_coder_*` ids | `ollama_qwen2_5_coder` |
| `vision` | vision/VLM entries | `hf_*_vision*`, `ollama_llama3_2_vision` |
| `domain` | vertical specialists | `hf_garden_*`, `examples/verticals/*` |

### Optional per-agent YAML fields (Phase 2)

```yaml
harness_profile: research   # default: inferred from role / id heuristics
harness:
  skip_live: false            # true for huge models never auto-smoked in CI
  smoke_override:
    description: "..."        # rare per-agent prompt override
```

**Inference rule:** explicit `harness_profile` → else role keyword match → else `general`.

---

## Core module: `orchestration/agent_harness.py`

```python
@dataclass
class HarnessResult:
    provider_id: str
    tier: str
    status: Literal["pass", "fail", "skip"]
    duration_ms: int
    error: str | None
    output_excerpt: str | None
    assertion_results: list[dict]
    eval: dict | None  # optional L3

def run_harness(
    provider_entry: dict,
    *,
    tier: Literal["static", "connectivity", "smoke", "capability"],
    profile_loader: HarnessProfileLoader,
    backend: str = "inprocess",
) -> HarnessResult: ...
```

| Tier | Implementation |
|------|----------------|
| **L0 static** | Load YAML; `agent_provider_from_dict`; no network |
| **L1 connectivity** | L0 + `initialize()` + `health_check()` |
| **L2 smoke** | One-task `WorkflowConfig` from profile; kickoff; deterministic assertions (`min_chars`, `bullet_count`, regex, JSON parse) |
| **L3 capability** | L2 + `evaluate_run_quality` with profile rubric, or structured output validation |

### Deterministic assertions (L2, start small)

- `min_chars` / `max_chars`
- `bullet_count` (min)
- `contains_any` / `regex`
- `json_parse` (for structured reason/coding profiles)

LLM-as-judge only at **L3**.

---

## CLI and batch runner

Add to `main.py`:

```bash
# Single agent
python main.py --harness-agent gpt_research --harness-tier smoke

# Batch
python main.py --harness-batch --harness-tier connectivity --harness-filter "ollama_*"
python main.py --harness-batch --harness-tier smoke --harness-max-agents 5
```

| Flag / env | Purpose |
|------------|---------|
| `--harness-json` | Machine-readable report for CI |
| `--harness-fail-fast` | Stop on first failure |
| `--harness-profile` | Force profile (debug) |
| `AGENTIC_HARNESS_TIER` | Default tier |
| `AGENTIC_HARNESS_EVAL=0` | Skip LLM judge on L3 |

PowerShell helper (parallel to `run-tests.ps1`):

```powershell
.\scripts\run-agent-harness.ps1 -Tier connectivity -Filter "gpt_*"
```

---

## Results store

Write reports under `harness_runs/` (gitignored):

```json
{
  "provider_id": "ollama_llama3",
  "tier": "smoke",
  "status": "pass",
  "profile": "general",
  "timestamp": "2026-06-29T12:00:00Z",
  "assertions": [{"name": "min_chars", "pass": true}],
  "eval": {"score": 0.82}
}
```

**Phase 4:** merge rolling pass rates into session `stats.json` / learning summary so the planner can deprioritize agents failing smoke in the current deployment.

---

## CI integration

Extend [[Testing-and-CI]] with a new marker `@pytest.mark.agent_harness` (like `live_llm` — excluded from default pytest).

| Job | Scope | Tier |
|-----|-------|------|
| `agent-harness-static` | Full catalog | L0 |
| `agent-harness-connectivity` | Agents with CI secrets (e.g. `gpt_*`) | L1 |
| `agent-harness-smoke-nightly` | Credential-filtered subset, concurrency cap | L2 |
| Manual | MCP + agent combos | Integration (existing workflow smokes) |

Updated quick tier table for [[Testing-and-CI]]:

| Tier | When | Needs API keys? | Runs in CI? |
|------|------|-----------------|-------------|
| **Agent harness L0** | Every commit / MR | No | ✅ Planned |
| **Agent harness L1** | Every commit / MR (credentialed subset) | Sometimes | ✅ Planned |
| **Agent harness L2+** | Nightly / manual | Yes | ❌ By default |

---

## Phased implementation

### Phase 1 — Foundation

- [ ] `config/agent_harnesses/{general,research,write,reason,coding}.yaml`
- [ ] `orchestration/agent_harness.py` (L0–L2)
- [ ] CLI `--harness-agent` / `--harness-batch`
- [ ] Unit tests with mocked kickoff
- [ ] L0 in CI for entire catalog

**Exit criteria:** `python main.py --harness-agent gpt_research --harness-tier smoke` works locally; `--harness-batch --harness-tier static` passes in CI.

### Phase 2 — Catalog metadata

- [ ] Optional `harness_profile` / `harness.skip_live` on reference agents (`gpt_*`, `claude_*`, select `ollama_*`)
- [ ] Profile inference helper
- [ ] [[Agent-provider-catalog]] docs + catalog generator column

### Phase 3 — L3 capability + reporting

- [ ] Rubric-aware eval per profile
- [ ] `scripts/harness-report.py` aggregation
- [ ] Nightly GitHub Actions workflow

### Phase 4 — Operational polish

- [ ] K8s harness via `execute_step` + subprocess backend (worker image + agent)
- [ ] Harness stats in planner / learning context
- [ ] Optional `AgentProvider.run_harness_probe()` for custom `provider_class` implementations

---

## Anti-patterns (do not do)

- **140+ unique smoke YAMLs** — use profiles + rare overrides.
- **Full dynamic planning per agent** — harness is isolated single-task.
- **Block PR CI on L2 for all Ollama models** — credential and hardware gating required.
- **Duplicate execution logic** — always `build_workflow` / `execute_step`.
- **Domain-specific scenario libraries in core** — belongs in [[User-agent-harnesses]] packs, not platform profiles.

---

## Open decisions

| Topic | Options | Recommendation |
|-------|---------|----------------|
| Profile inference | Heuristic vs explicit only | Explicit `harness_profile` for vertical specialists; heuristic for bulk catalog |
| Ollama `selfcontained: true` | L1 may pull models (slow) | `harness.tier_connectivity_only: true` or skip L1 in CI for selfcontained entries |
| Vision harness | Needs fixture image | Separate `vision` profile + `tests/fixtures/` image; use [[Dynamic-planning]] attachment path when implemented |
| Assertion library | Grow over time | Ship 4–5 deterministic checks in Phase 1 |

---

## Wiki maintenance

When implementation lands, update:

- This page — phase checkboxes and status line
- [[User-agent-harnesses]] — keep platform vs user scope distinct
- [[Testing-and-CI]] — marker table, CI jobs, local commands
- [[Agent-provider-catalog]] — `harness_profile` field in YAML shape table
- [[CLI-reference]] — harness flags
- Root `CHANGELOG.md` on first shipped phase
