# Topology dashboard

Live Admin **Topology** view of the current deployment — Application, AO Reach, and Agentic Orchestration bands. Components appear only when the system reports them; uninstrumented health stays `unknown`, and edges without telemetry say **no data**.

Related: [[System-architecture]], [[Reach-and-mTLS]], [[Engine-daemon-plan]], [[Web-UI]], [[Dynamic-planning]], [[Admin-page-design-handoff]].

---

## Bands

### Application

Client-reported presence via Reach sessions, **grouped by required `appId`** (e.g. `knowbuddy`, `comstar`). Apps appear as **minimized panels left-to-right** with instance count; use the chevron to expand one panel (others grey out; only that app’s Client UI / Domain overlays / Local tools are shown). Empty / waiting when no Reach client has registered a session overlay.

### AO Reach

`ao_reach` SDK surface: session bridge, overlay packing, local MCP host, speech client, mTLS enroller. Node modals show **Owned by app** when connected products currently use that Reach component.

### Agentic Orchestration

Engine edge APIs, planner, catalogs, model backends, execution, and platform. Modals label **Owned by app** when session overlays (agents, skills, tunnel MCPs, speech sidecars, harness/planner path) are active for those products. Agents / MCP / Skills cluster modals also list the live `client.*` ids each connected `appId` registered.

---

## Components

<a id="topology-node"></a>
### Generic node

A live topology component reported by the current deployment.

<a id="app"></a>
### App (`appId`)

Header for one Reach product identity. Sublabel is how many connected instances (sessions) advertise that `appId`.

<a id="ui"></a>
### Client UI

Client or kiosk UI that connected through AO Reach. AO sees only what the session advertised — not the product’s internal screens.

<a id="overlay-source"></a>
### Overlay source

Domain overlays the client advertised for this session (plant knowledge, vertical packs, and similar).

<a id="local-tools"></a>
### Local tools

MCP tools hosted on the client device and reverse-tunneled into the engine via Reach.

<a id="openclaw"></a>
### OpenClaw

OpenClaw host that talks to the Web UI and **bypasses** the Reach band and engine. Drawn on the right margin as a bypass edge.

<a id="session-bridge"></a>
### Session bridge

Reach `SessionBridge` carrying the authenticated client session to the engine.

<a id="overlay-packer"></a>
### Overlay packer

Packs client overlays before they hit the engine session-overlay API.

<a id="local-mcp-host"></a>
### Local MCP host

Client-side MCP host. The engine’s `mcp_tunnel` calls **back up** into this host (reverse tunnel).

<a id="speech-client"></a>
### Speech client

Reach speech client for STT/TTS against advertised speech sidecars.

<a id="mtls-enroller"></a>
### mTLS enroller

Issues and renews client certificates for Reach↔engine mTLS. See [[Reach-and-mTLS]].

<a id="engine"></a>
### Engine

Engine daemon (`python -m orchestration.serve`) — session overlay, MCP tunnel, direct agent, speech hello, and mTLS enroll. Typically hostPort **8765**. See [[Engine-daemon-plan]].

<a id="endpoint"></a>
### Endpoint

A concrete engine or speech HTTP endpoint on the edge rank (overlay, tunnel, direct agent, speech, enroll).

<a id="endpoint-session-overlay"></a>
### session_overlay

Engine API that applies Reach session overlays for a run.

<a id="endpoint-mcp-tunnel"></a>
### mcp_tunnel

Reverse tunnel endpoint that calls back into the client MCP host.

<a id="endpoint-direct-agent"></a>
### direct_agent

Direct-agent chat path that skips full dynamic planning for simple turns.

<a id="endpoint-hello-speech"></a>
### hello.speech

Advertises speech (STT/TTS) capability to Reach clients.

<a id="endpoint-mtls-enrol"></a>
### mTLS enrol

mTLS enrollment endpoint for Reach client certificates.

<a id="speech-stt"></a>
### Speech STT

Speech-to-text sidecar serving transcription requests.

<a id="speech-tts"></a>
### Speech TTS

Text-to-speech sidecar serving synthesis requests.

<a id="web-ui"></a>
### Web UI

Coordinator Web UI and Admin console (NodePort **30487**). Serves chat, Admin Topology, and host metrics. See [[Web-UI]].

<a id="planner"></a>
### Planner / Runner

Dynamic planner / runner that turns goals into CrewAI steps. See [[Dynamic-planning]].

<a id="catalog"></a>
### Catalog cluster

Resolved agent, MCP, or skills catalog cluster used by planning (aggregated — not one node per entry). The modal also lists **Reach session overlays by app** — which `client.*` ids each connected `appId` currently registered.

<a id="catalog-agents"></a>
### Agents catalog

Cluster of agent-provider catalog entries available to the planner. Live Reach overlays are grouped by `appId` in the modal. See [[Agent-provider-catalog]].

<a id="catalog-mcp"></a>
### MCP catalog

Cluster of MCP provider catalog entries available to the planner. Live Reach tunnel/MCP overlays are grouped by `appId` in the modal. See [[MCP-providers]].

<a id="catalog-skills"></a>
### Skills catalog

Cluster of agent-skill playbooks the planner may attach to tasks. See [[Agent-skills]].

<a id="model-backend"></a>
### Model backends

Model backend registry that selects local or remote LLM runtimes.

<a id="models-backends"></a>
### Models / backends

Resolved model-backend catalog used to pick LLM runtimes.

<a id="model-runtime"></a>
### Model runtime

A concrete model runtime such as Ollama or a remote provider.

<a id="models-ollama"></a>
### Ollama

Local Ollama runtime for on-box model inference.

<a id="models-remote"></a>
### Remote LLMs

Remote LLM providers (OpenAI, Anthropic, …) when credentials exist.

<a id="execution-backend"></a>
### Execution backend

Execution backend that runs steps (in-process, Kubernetes, or warm pool). See [[Dual-execution-framework]], [[Kubernetes-execution-upgrade]].

<a id="worker"></a>
### Workers

Worker pods or processes currently available to run steps.

<a id="mcp-sidecar"></a>
### MCP sidecar

MCP sidecar containers attached to workers for tool execution.

<a id="platform"></a>
### Platform

Cluster / host platform layer (k3s node, Jetson, or NVR). See [[Infrastructure]], [[System-architecture]].

<a id="storage"></a>
### Storage / GPU

Persistent volumes, GPU weights, and host metrics mounts.

---

## Edges

<a id="topology-edge"></a>
### Generic edge

A structural link between two topology components.

<a id="edge-request"></a>
### Request edge

A request/response call path between two components.

<a id="edge-stream"></a>
### Stream edge

A streaming path (WebSocket or chunked) between components.

<a id="edge-reverse-tunnel"></a>
### Reverse tunnel

Engine calling back up into a Reach-hosted local MCP host — drawn upward with a distinct dash.

<a id="edge-advertisement"></a>
### Advertisement

Capability advertisement (not request traffic).

<a id="edge-bypass"></a>
### Bypass

OpenClaw path that skips Reach and hits the Web UI directly, routed on the right margin.
