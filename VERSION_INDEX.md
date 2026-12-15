# pre-atlas Version Index

The monorepo. Everything started here. Updated 2026-12-15.

---

## The Repo

- **Repo**: `lionestenzol/pre-atlas`
- **Branch**: `main` + `ccr-fb348ebb-u3kwe5` (session branch)
- **Latest commit**: `c47ab11` (Dec 15 2026)
- **What it is**: A personal behavioral governance system built as a federated
  monorepo. 2,236 files, 13,074 symbols, 186 test files. Ingests 5 life
  signals (sleep, open loops, assets shipped, deep work, money delta), routes
  through 6 deterministic modes, enforces execution discipline through
  conversation analysis, cron-driven governance, and a CLI.

---

## Services (21 active + retired)

| Service | Path | Language | What it does |
|---|---|---|---|
| **delta-kernel** | `services/delta-kernel/` | TypeScript | Core kernel: routing, lattice, droplist, artifact schema, daemon |
| **delta-scp** | `services/delta-scp/` | TypeScript | Repo → symbolic JSON compression (origin of standalone Delta-SCP) |
| **droplist** | `services/droplist/` | Python | Cognitive holding bay: capture, triage, review, morning queue, CLI + UI + daemon + desktop |
| **aegis-fabric** | `services/aegis-fabric/` | TypeScript | Gateway + kernel + shared packages |
| **canvas-engine** | `services/canvas-engine/` | TypeScript | Sandbox template, smoke tests |
| **atlas-map-api** | `services/atlas-map-api/` | Python | Map API + MCP server |
| **search-stack** | `services/search-stack/` | Python | Search API + MCP server |
| **memory-hub** | `services/memory-hub/` | Python | Memory persistence server |
| **cognitive-sensor** | `services/cognitive-sensor/` | Python | Signal detection |
| **cortex** | `services/cortex/` | Python | Central processing |
| **openclaw** | `services/openclaw/` | Python | Claw operations |
| **optogon** | `services/optogon/` | Python | Decision framework |
| **perception** | `services/perception/` | Python | Signal perception |
| **triangulation** | `services/triangulation/` | Python | Cross-reference |
| **crucix** | `services/crucix/` | — | — |
| **fest-tools** | `services/fest-tools/` | Python | Festival tools CLI + MCP |
| **fleet-api** | `services/fleet-api/` | — | Fleet management API |
| **sourcegraph-scip** | `services/sourcegraph-scip/` | — | SCIP indexing |
| **uasc-executor** | `services/uasc-executor/` | — | UASC execution |
| **ws-gateway** | `services/ws-gateway/` | TypeScript | WebSocket gateway |

Retired: `_retired/mirofish/`, `_retired/mosaic-dashboard/`, `_retired/mosaic-orchestrator/`

---

## Apps (8)

| App | Path | Language | What it does |
|---|---|---|---|
| **lattice** | `apps/lattice/` | HTML/JS | System map (Cytoscape.js), Pane editor, wall panels |
| **atlas-tray** | `apps/atlas-tray/` | TypeScript (Tauri) | Desktop tray app |
| **code-converter** | `apps/code-converter/` | Python | Code format converter |
| **delta-scp-web** | `apps/delta-scp-web/` | React (Vite) | Delta-SCP web UI |
| **hydra** | `apps/hydra/` | — | — |
| **inpact** | `apps/inpact/` | — | — |
| **webos-333** | `apps/webos-333/` | — | — |

Retired: `_retired/ai-exec-pipeline/`, `_retired/blueprint-generator/`, `_retired/canvas-demo/`

---

## Tools (25)

| Tool | Path | What it does |
|---|---|---|
| **code-recon** | `tools/code-recon/` | Search ladder (origin of standalone Code-Recon) |
| **atlas-cli** | `tools/atlas-cli/` | Main CLI (`atlas` command) |
| **atlas-audit** | `tools/atlas-audit/` | Audit tooling |
| **autopilot** | `tools/autopilot/` | Autonomous operation |
| **bearings** | `tools/bearings/` | Orientation tool |
| **binre** | `tools/binre/` | Binary analysis |
| **codex-partner** | `tools/codex-partner/` | Codex integration |
| **deepwiki** | `tools/deepwiki/` | Wiki tool |
| **delta-scp-demo** | `tools/delta-scp-demo/` | SCP demo |
| **fest-reconcile** | `tools/fest-reconcile/` | Festival reconciliation |
| **groundwork-cli** | `tools/groundwork-cli/` | Foundation tool |
| **lattice** | `tools/lattice/` | Lattice operations |
| **lolbas-enrich** | `tools/lolbas-enrich/` | LOLBAS enrichment |
| **mcp-portable** | `tools/mcp-portable/` | Portable MCP |
| **mini-ship** | `tools/mini-ship/` | Minimal shipping |
| **optogon-audit** | `tools/optogon-audit/` | Optogon audit |
| **registry-gen** | `tools/registry-gen/` | Registry generator |
| **reminders** | `tools/reminders/` | Reminder system |
| **repo-inventory** | `tools/repo-inventory/` | Repository inventory |
| **repomix** | `tools/repomix/` | Repo mixing |
| **seam** | `tools/seam/` | Integration seams |
| **sigil** | `tools/sigil/` | Symbol operations |
| **st3gg** | `tools/st3gg/` | — |
| **anatomy-extension** | `tools/anatomy-extension/` | Anatomy extension |
| **anatomy-rewrite** | `tools/anatomy-rewrite/` | Anatomy rewrite |

---

## Other Top-Level

| Path | What |
|---|---|
| `docs/` | System documentation |
| `doctrine/` | Governance doctrine, festival scripts |
| `research/` + `_research/` | Research documents |
| `contracts/` | Service contracts |
| `specs/` | Specifications |
| `festivals/` | Festival definitions |
| `experiments/` | Experimental branches |
| `anatomy/` | System anatomy |
| `capsules/` | Capsule definitions |
| `audit/` | Audit artifacts (includes `system-map-standalone.html`) |
| `scorecards/` | Scorecards |
| `scripts/` | Build and utility scripts |
| `migrations/` | Data migrations |
| `1010/` | — |

---

## What split out

Two subsystems were extracted into their own repos (Nov 2026):

| Subsystem | Origin in pre-atlas | Standalone repo |
|---|---|---|
| **Delta-SCP** | `services/delta-scp/` | `lionestenzol/delta-scp` |
| **Code-Recon** | `tools/code-recon/` | `lionestenzol/code-recon` |

The originals remain inside pre-atlas. The standalone repos are the active
versions.

---

## Lineage

```
pre-atlas (the monorepo, Jun 2026 →)
├── services/
│   ├── delta-kernel    (core)
│   ├── droplist        (cognitive capture)
│   ├── delta-scp       (compression, → standalone repo)
│   └── 18 more services
├── apps/
│   ├── lattice         (system map + pane + walls)
│   └── 7 more apps
├── tools/
│   ├── code-recon      (search ladder, → standalone repo)
│   ├── atlas-cli       (main CLI)
│   └── 23 more tools
├── doctrine/           (governance)
├── contracts/          (service contracts)
└── specs/              (specifications)
```
