# Releases

**agentic-orchestration** uses [Semantic Versioning](https://semver.org/) and [Keep a Changelog](https://keepachangelog.com/).

| Artifact | Location |
|----------|----------|
| Current published version | `VERSION` (repo root) |
| Release notes | `CHANGELOG.md` |
| How to release | `RELEASING.md` |
| GitHub Release automation | `.github/workflows/release.yml` (on push tag `v*.*.*`) |

## Version policy

| Bump | Use when |
|------|----------|
| **Major** | Breaking changes (config, CLI, workflow YAML incompatibility) |
| **Minor** | New backward-compatible features |
| **Patch** | Bug fixes, dependency updates, docs-only |

**First release:** from `0.0.0`, minor → `0.1.0`, major → `1.0.0`.

## Creating a release

1. Accumulate changes under `## [Unreleased]` in `CHANGELOG.md`.
2. Run from repo root:

   ```bash
   python scripts/release.py minor --dry-run   # preview
   python scripts/release.py minor             # bump VERSION + finalize changelog
   ```

3. Commit, tag, push:

   ```bash
   git add VERSION CHANGELOG.md
   git commit -m "Release v0.1.0"
   git tag -a v0.1.0 -m "Release v0.1.0"
   git push github main
   git push github v0.1.0
   ```

4. GitHub Actions creates the Release with notes from the matching `CHANGELOG` section.
5. **GHCR images** — `.github/workflows/publish-images.yml` builds `linux/amd64` + `linux/arm64` and pushes coordinator/worker tags (`vX.Y.Z`, `latest`).
6. **Docs** — update this wiki, then `cd docs && python scripts/sync_from_wiki.py` and push `main` so GitHub Pages refreshes.

## Published versions (recent)

| Version | Date | Highlights |
|---------|------|------------|
| **1.29.0** | 2026-08-07 | Engine TLS/mTLS + Reach enrollment (`mtls` CLI, `/api/v1/mtls/*`); cert identity. See [[Reach-and-mTLS]] |
| **1.28.1** | 2026-08-04 | direct_agent empty-answer / MCP recovery; voice harness; k8s client.* MCP policy |
| **1.28.0** | 2026-08-03 | Speech sidecars + WS `hello.speech` for Reach SpeechClient |
| **1.27.0** | 2026-07-30 | Session overlay + MCP tunnel (Reach); follow-on 1.27.x edge/overlay fixes |
| **1.26.1** | 2026-07-30 | Catalog VRAM filtering uses AMD/Intel VRAM; `/health` `hardware` snapshot |
| **1.26.0** | 2026-07-30 | AMD/Intel GPU metrics (macOS IORegistry + system_profiler; Linux amdgpu sysfs) alongside nvidia-smi |
| **1.25.1** | 2026-07-30 | macOS host metrics (Mach CPU + vm_stat RAM, Intel/Apple Silicon); Linux MemAvailable-missing → usedPercent null |
| **1.25.0** | 2026-07-30 | Direct-agent JSON mode (`responseFormat` / `jsonSchema`) |
| **1.24.5** | 2026-07-30 | Windows Ollama teardown verification; Ollama shutdown e2e |
| **1.24.4** | 2026-07-30 | Windows: platform-started Ollama dies with the orchestrator (Job Object) |
| **1.24.3** | 2026-07-30 | Host metrics GPU/VRAM block; Windows CPU/RAM sampling |
| **1.24.2** | 2026-07-30 | Windows host metrics base (GetSystemTimes / GlobalMemoryStatusEx) |
| **1.24.1** | 2026-07-30 | Patch after 1.24.0 |
| **1.24.0** | 2026-07-30 | Ollama serve lifecycle for local sidecar |
| **1.23.0** | 2026-07-29 | Engine API daemon (slices A–D): warm FastAPI sidecar, identity, direct-agent, KB two-tier/deals, resident-model planning. See [[Engine-daemon-plan]] |
| **1.22.0** | 2026-07-29 | Impartial QA deepen: advisory default-on, society/static hooks, faithfulness fail-by-default |
| **1.21.0** | 2026-07-29 | Societies K6.2: threaded message bus, society_post/read/list, moderator_picks + reactive protocols |
| **1.20.0** | 2026-07-29 | S3/MinIO + Redis run-store backends for step results; specs stay on PVC; per-step Job retry already shipped |
| **1.19.0** | 2026-07-29 | Unified impartial QA gate: assertions + evaluate_run_quality + faithfulness behind AGENTIC_IMPARTIAL_QA |
| **1.18.0** | 2026-07-29 | Agent societies Phase 0 + K6.1 lite: charter schema/ADR, round-robin society runtime, in-process delegate_task, edge research-panel smoke |
| **1.17.0** | 2026-07-29 | Cloud anonymization Tier 3: reversible tokens, optional Presidio NER, tool-result scrub, local vision preference |
| **1.16.0** | 2026-07-29 | Cloud anonymization Tier 1+2 (regex scrub + custom YAML patterns + local-only enforcement); edge hotfix mounts; nokogiri/DOMPurify Dependabot bumps |
| **1.15.0** | 2026-07-22 | RAG embedding + hybrid backends (LiteLLM + local SQLite vector index; RRF merge) |
| **1.14.0** | 2026-07-21 | Bargo Congress Trades MCP; OpenClaw MCP hostPath + leak harness; OpenAI streaming for OpenClaw ≥ 2026.7; edge OpenClaw MCP smoke |
| **1.13.1** | 2026-07-16 | CodeQL fixes: DOM-safe crew log sequence diagram; robust HTML script/style stripping in fetch_url |
| **1.13.0** | 2026-07-16 | GHCR multi-arch images + edge pull, runtime auto-bootstrap, OpenClaw `/api/v1/orchestrate`, edge secret dedupe fix |
| **1.12.0** | 2026-07-15 | Xquik MCP, media grounding harness, skill-echo stripping, HA vision / edge ConfigMap fixes |
| **1.11.0** | 2026-07-08 | Upload preview UI, audio uploads, media understanding MCPs |
| **1.10.0** | 2026-07-06 | Security-gateway / legacy proxy session headers, WebSocket host metrics, welcome transcript persistence, edge NodePort networking |
| **1.9.0** | 2026-07-05 | Tab-scoped web sessions, PWA, planner greet, crew log diagram, simple-chat path |
| **1.8.0** | 2026-07-03 | Host metrics modal, crew log timestamps, edge env template |

Full history: `CHANGELOG.md` in the main repository. Companion client: **<img src="assets/ao-mark.svg" alt="AO" width="16" height="16" style="vertical-align:-3px" /> Reach v0.4.0** (mTLS) — [[Reach-and-mTLS]].

**Images:** `ghcr.io/zlatko-lakisic/agentic-orchestrator-coordinator:vX.Y.Z` and `…/agentic-orchestrator-worker:vX.Y.Z` (see [[Infrastructure]]).

## Agent-assisted releases

In Cursor, say **“create a new release”** — the agent will ask **major or minor** (or patch for hotfixes), run the checklist in `RELEASING.md`, and ask before pushing.

See also: [[Testing-and-CI]], [[Home]]
