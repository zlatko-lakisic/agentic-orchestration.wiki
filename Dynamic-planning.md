# Dynamic planning

Dynamic modes turn a **natural-language goal** into a **JSON plan** (steps with agent provider ids and optional MCP ids), build an ephemeral CrewAI workflow, and execute it.

## Modes

| Flag | Behavior |
|------|----------|
| `--dynamic` | Single planning pass → full multi-step run (sequential execution of planned steps). |
| `--dynamic-iterative` | One step per round; replan between steps using session context; optional synthesis at end. |

Both require a **TASK** string on the CLI (or equivalent from the web UI).

## Planner backend

The planner uses **LiteLLM** when enabled so you can point **`AGENTIC_PLANNER_MODEL`** at OpenAI-, Anthropic-, Ollama-, HF-style ids (see `.env.example`). JSON repair / retry and rate-limit behavior are controlled via `AGENTIC_PLANNER_*` variables.

## Domain-aware provider choice

The planner system prompt instructs the model to read the user goal for **domain cues** (e.g. irrigation, lawn, soil moisture, weather/precipitation data, gardening, plant disease, agronomy). When cues are clear, it should **prefer** catalog entries whose `planner_hint` / `role` / `goal` match that domain over generic assistants—including when the output is structured JSON. If there are no topical signals, or no entry fits, selection behaves as before (best overall fit). This is LLM guidance, not a hard router; use **`--dynamic-agent-provider-ids`** (see Restricting planner provider choices below) for deterministic limits.

## Iterative options

| Flag / env | Purpose |
|------------|---------|
| `--dynamic-iterative-rounds` / `AGENTIC_DYNAMIC_ITERATIVE_ROUNDS` | Max step rounds before synthesis (default 4). |
| `--dynamic-iterative-auto` | After each round a small **controller** decides continue vs stop. |
| `--dynamic-iterative-max-rounds` / `AGENTIC_DYNAMIC_ITERATIVE_MAX_ROUNDS` | Hard cap with auto (default 8). |
| `--dynamic-iterative-min-rounds` / `AGENTIC_DYNAMIC_ITERATIVE_MIN_ROUNDS` | Minimum rounds before auto may stop. |
| `--dynamic-iterative-no-synthesize` | Skip final synthesis. |
| `AGENTIC_DYNAMIC_ITER_STREAM_STEPS` | When truthy, prints each iterative round output to stdout; otherwise stdout stays focused on final synthesis. |

## Attachments-aware dynamic runs

Dynamic modes can include uploaded files via **`--dynamic-attachments MANIFEST.JSON`**.

- The manifest lists file path/name/mime/size entries.
- The planner receives an attachment context block so it can route work based on file type and contents.
- Relative/absolute manifest paths are validated; file paths must stay under `<tool>/_web_uploads/` unless `AGENTIC_ATTACHMENTS_ALLOW_ABSOLUTE=1`.
- `TASK` may be omitted when attachments are present (the tool applies a default goal to analyze attached files).

## Restricting planner provider choices

Use **`--dynamic-agent-provider-ids ID1,ID2,...`** to constrain planner selection to specific provider IDs from the catalog.

- Works for both `--dynamic` and `--dynamic-iterative`.
- Empty value keeps normal auto-selection from the full filtered catalog.

## MCP in plans

The planner can attach MCP provider **ids** per step when the MCP catalog (see [[MCP-providers]]) exposes `planner_hint` and credentials are present. Per-task MCP sets are resolved at runtime.

## Sessions

Use **`--orchestrator-session NAME`** (or env `AGENTIC_ORCHESTRATOR_SESSION`) so planner history and crew excerpts persist under `__orchestrator_sessions__/`. **`--orchestrator-session-reset`** clears the session file for that run.

Dynamic and iterative runs also support **same-goal answer cache** (`AGENTIC_ANSWER_CACHE=1`): if the same goal repeats in the same session, the last final answer is returned immediately with a confirmation prompt.

See [[Sessions-learning-and-knowledge-base]].

## Catalogs

- Agent templates: `--agent-providers-catalog` (default `config/agent_providers`).
- MCP templates: `--mcp-providers-catalog` (default `config/mcp_providers`).

## Learning and KB

When enabled, post-run **eval** and **learning stats** feed the next planner; **KB** snippets may be injected for similar goals. See [[Sessions-learning-and-knowledge-base]].

## Related

- [[CLI-reference]]
- [[Configuration]]
- [[Agent-provider-catalog]]
