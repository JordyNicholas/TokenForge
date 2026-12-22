# TokenForge

**AI Coding FinOps for teams that need Detect → Fix → Prove on metered coding-agent context waste.**

Heuristic scan · provider adapters · VS Code Context Guard · React Prove dashboard · MCP stdio

[![CI](https://github.com/JordyNicholas/TokenForge/actions/workflows/ci.yml/badge.svg)](https://github.com/JordyNicholas/TokenForge/actions/workflows/ci.yml)
[![Node.js 22](https://img.shields.io/badge/node-22-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![npm workspaces](https://img.shields.io/badge/npm-workspaces-CB3837?logo=npm&logoColor=white)](package.json)

## Overview

TokenForge is a local **AI Coding FinOps** toolkit. It scores high-cost, low-value IDE and repo context (lockfiles, generated trees, fat configs, idle tabs, bloated instruction files), writes **provider-native** lean instructions and exclusion candidates, and shows estimated tokens/$ on a dashboard that managers can load from on-disk JSON.

Detect and Prove are provider-agnostic. Fix uses pluggable adapters (`copilot`, `cursor`, `claude`, `gemini`, `generic`). Surfaces do not call each other: they share the Token Risk JSON contract on disk (`.tokenforge/scan-report.json`, `.tokenforge/last-scan.json`). There is **no hosted API, database, or message bus**.

This repo does **not** intercept any vendor Chat/Agent private context pipeline. Default scan is **heuristic-only** (no AI, no network). Optional `--mode hybrid` enriches a bounded candidate set (at most 30 files, 32 KiB read each). Token estimates are `ceil(bytes / 4)`, not billed usage. The pitch “~30%” is a dashboard scenario (`realizedWasteShare = 0.3` on the noisy fixture), not a production SLA. Packages are `private` at version `0.0.0` and are not published to npm.

## System Design

Ports and adapters (hexagonal). `packages/risk-core` is the kernel: token estimate, risk score, and shared types. It must not import VS Code, React, CLI frameworks, or vendor SDKs. Scoring ignores `provider`; that field only records which Fix adapter produced (or will produce) policy files.

| Port | Role |
| --- | --- |
| Token Risk JSON (`https://tokenforge.dev/schema/risk-event/v5`) | Integration contract. Findings, totals, optional hybrid fields. |
| Provider adapter (`packages/policy-adapters`) | Fix-out. Same findings → vendor instruction / exclusion files. |
| Context adapter (`packages/context-adapters`) | IDE Shield. Ignore-file merge or advisory session-shield. |
| LLM enricher (`packages/enrichers`) | Optional Detect enrichment. Heuristic math stays authoritative. |
| UsageProvider (CLI) | Prove usage in. `fixture`, `copilot`, `cursor`, `claude`. |

```mermaid
flowchart TB
  subgraph surfaces [Delivery surfaces]
    EXT["VS Code extension<br/>Context Guard"]
    CLI["tokenforge CLI"]
    MCP["MCP stdio"]
    DASH["React dashboard<br/>Tokens Saved"]
  end

  subgraph kernel [Shared kernel]
    CORE["packages/risk-core<br/>estimate + score + types"]
  end

  subgraph adapters [Edge adapters]
    POL["policy-adapters"]
    CTX["context-adapters"]
    LLM["enrichers"]
    USE["UsageProvider"]
  end

  subgraph disk [On-disk contract]
    JSON[".tokenforge/*.json"]
  end

  MCP --> CLI
  EXT --> CORE
  CLI --> CORE
  DASH --> CORE
  EXT --> CTX
  CLI --> POL
  CLI --> LLM
  CLI --> USE
  EXT --> JSON
  CLI --> JSON
  JSON --> DASH
```

Design choices that show up in the code:

- **File contract, not RPC.** Extension / CLI / dashboard never import each other. They pass JSON under `.tokenforge/`.
- **Heuristic first.** `--mode hybrid` is opt-in. External backends (`anthropic`, `codex`, `claude-code`, `cursor-cli`, `gemini-cli`) require `--allow-external`. `noop` and `ollama` stay local.
- **Managed instruction sections.** Apply merges `<!-- tokenforge:begin -->` … `<!-- tokenforge:end -->`. User text outside the markers is kept. Default byte budget is 4,096 (heuristic) or 8,192 (hybrid).
- **Honest Shield tiers.** Cursor `full` (`.cursorignore` / `.cursorindexingignore`); Copilot / Gemini `partial` (`.copilotignore` / `.geminiignore`); Claude `advisory` (`.tokenforge/session-shield.json` only).
- **Org apply is local staging.** `org-apply` does not push Copilot/Cursor/Claude org APIs. Copilot returns `manual`; Cursor and Claude return `unsupported`.
- **Idle rules.** Focused tabs 10 minutes, background tabs 5 minutes (`INACTIVE_MS` / `BACKGROUND_INACTIVE_MS`, matching extension defaults).

Full write-up: [`docs/design/SOLUTION_DESIGN.md`](docs/design/SOLUTION_DESIGN.md).

## Tech Stack

Verified from root and workspace `package.json` files, `.github/workflows/ci.yml`, and adapter packages.

| Layer | Technology |
| --- | --- |
| Runtime | Node.js 22 (CI pin), npm workspaces, TypeScript 5.9 (`tsconfig.base.json`: ES2022, strict) |
| Kernel | `@tokenforge/risk-core` — estimate, classify, score, Token Risk types/schema constants |
| Fix / Detect adapters | `@tokenforge/policy-adapters`, `@tokenforge/context-adapters`, `@tokenforge/enrichers` (undici for HTTP) |
| CLI | `@tokenforge/cli` — TypeScript via `tsx` (`cli/bin/tokenforge.mjs`), no `dist/` compile step |
| MCP | `@modelcontextprotocol/sdk` stdio server (`tokenforge mcp`) |
| Dashboard | React 19, Vite 7, MUI 9, React Router 7 (`@tokenforge/dashboard`) |
| Extension | VS Code Extension API `^1.85.0`, esbuild bundle (`tokenforge-context-guard`) |
| Quality | Vitest 3 (workspace `npm test`), Cypress 15 (dashboard nightly, not the PR gate), `tsc --noEmit` |

## Highlights

- **One kernel, three surfaces.** Extension Detect, CLI Detect/Fix, dashboard Prove all consume `risk-core` and the v5 JSON schema at [`docs/schemas/risk-event.schema.json`](docs/schemas/risk-event.schema.json).
- **Pinned noisy-app totals.** Heuristic scan of `fixtures/noisy-app` writes `savedPercent` **99.8%** (`beforeTokens` 455959, `afterTokens` 733, `savedTokens` 455226). Negative control `fixtures/lean-app` exits **3** with `savedTokens` 0. Golden files: [`fixtures/expected/`](fixtures/expected/).
- **Five Fix adapters.** `copilot` → `.github/copilot-instructions.md`; `cursor` → `.cursor/rules/tokenforge.mdc`; `claude` → `CLAUDE.md`; `gemini` → `GEMINI.md`; `generic` → `.github/tokenforge-instructions.md`.
- **MCP for agents.** `tokenforge mcp` exposes `tokenforge_scan` and `tokenforge_apply` over stdio. Same honesty gate as `--allow-external`.
- **Prove without a billing API.** Dashboard cost knobs are editable assumptions. Live usage adapters (`usage-pull` / `usage-sync`) are opt-in and take `GITHUB_TOKEN`, `CURSOR_API_KEY`, or `ANTHROPIC_ADMIN_API_KEY`.

## Quick Start

Prerequisites: **Node.js 22** and npm. From the repository root:

```bash
npm ci
```

The CLI runs TypeScript in-place (`node ./cli/bin/tokenforge.mjs`). There is no CLI compile step. Optional: `npm link -w @tokenforge/cli` to put `tokenforge` on `PATH`.

Scan the noisy demo fixture (heuristic, offline):

```bash
npm run tokenforge -- scan fixtures/noisy-app
```

Captured from this environment:

```text
PATH                      REASON              TOKENS  ACTION
------------------------  ------------------  ------  --------
package-lock.json         high_risk_filetype  200561  excluded
config/app-settings.json  oversized            89447  excluded
dist/bundle.js            high_risk_filetype   84338  excluded
config/legacy-export.xml  oversized            45815  excluded
dist/bundle.js.map        high_risk_filetype   35065  excluded

beforeTokens  455959
afterTokens      733
savedTokens   455226
savedPercent  99.8%
files 10  findings 5
wrote …/fixtures/noisy-app/.tokenforge/scan-report.json
```

Machine totals (`--json`). Exit **0** when `savedTokens > 0`, **3** when a scan completes with nothing to save, **2** for usage errors, **1** for runtime errors:

```bash
npm run tokenforge -- scan fixtures/noisy-app --json
```

```json
{
  "beforeTokens": 455959,
  "afterTokens": 733,
  "savedTokens": 455226,
  "savedPercent": 99.8
}
```

`lean-app` is the precision control (`savedTokens` 0, exit 3). That 99.8% is an exclusion ratio on a padded lockfile / `dist/` fixture, not billed savings. Dashboard assumptions convert tokens → $; the pitch ~30% multiplies this fixture by `realizedWasteShare = 0.3`.

Preview Fix without writing files (apply default provider is **copilot**):

```bash
npm run tokenforge -- apply fixtures/noisy-app --dry-run
```

```text
enforcement: Shield partial (partial)
summary: 2 create
dry-run; instruction files use a managed TokenForge section (user text outside markers kept):
  create  .github/copilot-instructions.md
  create  .github/tokenforge-copilot-exclusion-candidates.yml
```

Root shortcuts `tokenforge:scan` / `:apply` / `:init` are hardcoded to `fixtures/noisy-app`. For any other path or hybrid flags, use `npm run tokenforge -- <command> …`.

One-shot Detect → Prove on the fixture (stages `dashboard/public/last-scan.json`, starts Vite if needed, opens `/board/combined?src=/last-scan.json`):

```bash
npm run tokenforge:prove -- scan fixtures/noisy-app
```

Operator walkthroughs: [`docs/runbooks/QUICKSTART.md`](docs/runbooks/QUICKSTART.md) · [`docs/runbooks/DEMO_RUNBOOK.md`](docs/runbooks/DEMO_RUNBOOK.md).

## Usage

```text
tokenforge <command> [path] [options]
npm run tokenforge -- <command> [path] [options]
```

| Command | What it does |
| --- | --- |
| `scan [path]` | Score the tree → `.tokenforge/scan-report.json` |
| `apply [path]` | Write adapter instruction section + exclusion candidates |
| `init [path]` | Bootstrap `.tokenforge/`, scan, then apply (`--skip-apply` for scan only) |
| `discover [path]` | Missed savings vs on-disk exclusions |
| `pilot [path]` | Scan → apply → Prove-ready artifacts |
| `prove-report [path]` | Markdown Prove report from local `.tokenforge/` |
| `honor-smoke [path]` | Cursor Soft/Hard host-honor checklist |
| `drift [path]` | CI check that the managed instruction section is still present |
| `promote-shield [path]` | Merge ignore candidates into shield files (never silent) |
| `org-seed [path]` | Roll up scan JSON files → business-unit seed |
| `prove-pack [path]` | Roll up Detect + Prove artifacts → org prove-pack JSON |
| `inbox-init [dir]` / `inbox-validate [dir]` | EM inbox scaffold and roster checks |
| `stage-dashboard [path]` | Copy prove artifacts into `dashboard/public` |
| `remap-usage` | Rename vendor team labels in UsageMetrics JSON |
| `org-pack <seed>` | Aggregate a multi-team seed into `.tokenforge/org-policy/` |
| `org-apply [path]` | Stage org exclusion candidates (`--org` required) |
| `usage-pull` / `usage-sync [path]` | Fetch billed usage into UsageMetrics JSON |
| `mcp` | Start the MCP server on stdio |
| `help [command]` | Overview or per-command help |

Common flags: `--provider copilot\|cursor\|claude\|gemini\|generic`, `--team`, `--repo`, `--dry-run`, `--json`, `-h`. Scan/init: `--mode heuristic\|hybrid` (default heuristic), `--llm <spec>`, `--allow-external`, `--llm-timeout <s>`, `--active-paths-file <path>`.

```bash
npm run tokenforge -- init . --provider cursor
npm run tokenforge -- scan . --mode hybrid --llm ollama:qwen2.5-coder:7b
npm run tokenforge -- scan . --mode hybrid --llm cursor-cli --allow-external
npm run tokenforge -- apply . --provider copilot --dry-run
npm run tokenforge -- drift . --provider claude
npm run tokenforge -- help hybrid
```

`--active-paths-file` takes a JSON array or a last-scan report. Listed paths stay in the report but are downgraded to `kept` so Fix never proposes excluding an open editor tab. The extension writes open tabs into `activePaths`; the CLI does not auto-detect them.

### Provider adapters (Fix)

Scan default `--provider` is **generic**. Apply / init default is **copilot**.

| `--provider` | Instruction file | Exclusion / ignore candidates |
| --- | --- | --- |
| `copilot` | `.github/copilot-instructions.md` | `.github/tokenforge-copilot-exclusion-candidates.yml` |
| `cursor` | `.cursor/rules/tokenforge.mdc` | `.cursor/tokenforge-exclusion-candidates.yml`, `.cursor/tokenforge-cursorignore-candidates` |
| `claude` | `CLAUDE.md` | `.claude/tokenforge-exclusion-candidates.yml` |
| `gemini` | `GEMINI.md` | `.gemini/tokenforge-exclusion-candidates.yml` |
| `generic` | `.github/tokenforge-instructions.md` | `.github/tokenforge-exclusions.yml` |

`promote-shield` merges candidates into `.cursorignore` / `.cursorindexingignore`, `.copilotignore`, or `.geminiignore`. Claude promote writes advisory `.tokenforge/session-shield.json`. TokenForge never silently overwrites an existing ignore file.

### Dashboard (Prove)

```bash
npm run tokenforge:dashboard
```

Vite dev server on **5173**. Routes under `/board/:layerId` (`combined` / `heuristic` / `llm`): Overview, Variance, Heatmap, Findings, Assumptions, Glossary. Home redirects to `/board/combined`. Load a scan via Source or boot query:

| Query | Artifact |
| --- | --- |
| `?src=` | scan-report / last-scan / seed JSON |
| `?session=` | `session-stats.json` |
| `?pack=` | org prove-pack JSON |
| `?usage=` / `?afterUsage=` | billed usage snapshots |
| `?markers=` | Fix change markers |
| `?discover=` | discover-latest JSON |

Demo seed: [`dashboard/public/demo-seed.json`](dashboard/public/demo-seed.json). Offline; cost knobs are not a vendor billing API.

```bash
npm run tokenforge:dashboard:build
npm run tokenforge:dashboard:preview
```

### VS Code extension (Context Guard)

```bash
npm run tokenforge:extension
```

Builds `extension/dist/extension.js`. Launch **Run Extension** (F5) from this repo, or:

```bash
code --extensionDevelopmentPath=/path/to/TokenForge/extension --disable-extensions --disable-workspace-trust /path/to/workspace
```

Activity bar **TokenForge**: **Overview** (webview) + **Open tabs**. Shield / Allow / Unshield, auto-export `.tokenforge/last-scan.json`, optional `session-stats.json` Prove handoff. After a rebuild, quit the Extension Development Host fully — Reload Window does not pick up a new bundle. Product notes: [`docs/design/EXTENSION_PRODUCT.md`](docs/design/EXTENSION_PRODUCT.md) · [`docs/adapters/EXTENSION_CONTEXT_GUARD.md`](docs/adapters/EXTENSION_CONTEXT_GUARD.md).

The extension package is `private` at `0.0.0`. This README does not claim a Marketplace listing.

### Agents / MCP

```bash
npm run tokenforge -- mcp
```

Stdio MCP server. Tools: `tokenforge_scan`, `tokenforge_apply`. Cursor / Claude Code config:

```json
{
  "mcpServers": {
    "tokenforge": {
      "command": "tokenforge",
      "args": ["mcp"]
    }
  }
}
```

From this repo without a global link, set `command` to `node` and `args` to `["/absolute/path/to/cli/bin/tokenforge.mjs", "mcp"]`. Setup: [`docs/adapters/AGENT_MCP_SETUP.md`](docs/adapters/AGENT_MCP_SETUP.md).

## Configuration

No `.env.example` is shipped. Hybrid and usage features read process environment:

| Variable | Used by | Role |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | `--llm anthropic` | Messages API for hybrid enrich |
| `ANTHROPIC_ADMIN_API_KEY` / `ANTHROPIC_ADMIN_KEY` | `--usage-provider claude` | Console Admin usage/cost |
| `GITHUB_TOKEN` / `GH_TOKEN` / `GITHUB_COPILOT_USAGE_TOKEN` | `--usage-provider copilot` | Org billing + Copilot metrics |
| `CURSOR_API_KEY` / `CURSOR_ORG_API_KEY` | `--usage-provider cursor`, `--llm cursor-cli` | Org usage and/or Cursor CLI |
| `TOKENFORGE_INBOX` | CLI inbox hint | EM inbox root for scan drop path |
| `TOKENFORGE_DASHBOARD_PORT` | `scripts/prove-scan.sh` | Dashboard port (default `5173`) |
| `TOKENFORGE_OLLAMA_TIMEOUT_MS` | `--llm ollama` | Per-batch timeout (default 900s) |
| `TOKENFORGE_CODEX_PATH` / `_TIMEOUT_MS` | `--llm codex` | Codex executable / timeout |
| `TOKENFORGE_CLAUDE_CODE_PATH` / `_TIMEOUT_MS` | `--llm claude-code` | Claude Code executable / timeout |
| `TOKENFORGE_GEMINI_CLI_PATH` / `_TIMEOUT_MS` | `--llm gemini-cli` | Gemini CLI executable / timeout |
| `TOKENFORGE_CURSOR_CLI_PATH` / `_TIMEOUT_MS` | `--llm cursor-cli` | Cursor `agent` executable / timeout |
| `TOKENFORGE_ANTHROPIC_TIMEOUT_MS` | `--llm anthropic` | Per-batch timeout fallback |
| `TOKENFORGE_DEBUG_USAGE` | Copilot usage adapter | Set `1` for debug logs |

Ollama default endpoint: `http://127.0.0.1:11434` (`--llm-endpoint` overrides). Preflight: `curl -s http://127.0.0.1:11434/api/tags`.

Extension settings live under `tokenforge.*` in [`extension/package.json`](extension/package.json) (`contextProvider`, idle minutes, `llmEnrichment`, `allowExternalLlm`, `dashboardBaseUrl`, `inboxPath`, …). Workspace-only: `autoFilterHighRisk`, `durableFilterDecisions`, `llmEnrichment`, `allowExternalLlm`.

Hybrid backends: [`docs/adapters/LLM_ENRICHER_SETUP.md`](docs/adapters/LLM_ENRICHER_SETUP.md).

## Project Structure

npm workspaces: `packages/*`, `cli`, `dashboard`, `extension`. `fixtures/*` are **not** workspaces.

```text
TokenForge/
├── packages/risk-core/          # kernel: estimate, classify, score, types
├── packages/policy-adapters/    # Fix: copilot, cursor, claude, gemini, generic
├── packages/context-adapters/   # IDE Shield ignore / session-shield
├── packages/enrichers/          # hybrid LLM backends
├── cli/                         # tokenforge commands + MCP + usage providers
├── dashboard/                   # React Tokens Saved UI
├── extension/                   # VS Code Context Guard
├── fixtures/                    # synthetic scan targets + golden totals
├── docs/                        # product, design, adapters, runbooks, schemas
├── scripts/                     # prove-scan, pilot-pack, presentation helpers
└── .github/workflows/           # ci.yml, prove-monthly.yml, Cypress nightly
```

Fixture catalog: [`fixtures/README.md`](fixtures/README.md).

## Development and Testing

Same three steps as [`.github/workflows/ci.yml`](.github/workflows/ci.yml) (`typecheck` + `test` + `build`, then `vsce package` for the extension):

```bash
npm ci
npm run typecheck
npm test
npm run build
```

CI is **deterministic only**. Do not add `tokenforge scan --mode hybrid` or `--active-paths-file` to the PR gate. Cypress dashboard E2E runs on a nightly workflow, not on every PR.

```bash
npm run test -w @tokenforge/dashboard
npm run e2e:run:overview -w @tokenforge/dashboard   # local Cypress; needs the Vite server
npm run package:vsix -w tokenforge-context-guard
```

Manual E2E (LLM / Extension Development Host): [`docs/testing/`](docs/testing/). Collaborator rules: [`AGENTS.md`](AGENTS.md).

**Monthly Prove:** [`.github/workflows/prove-monthly.yml`](.github/workflows/prove-monthly.yml) runs scheduled + manual `usage-sync` (optional heuristic scan) and uploads `.tokenforge/` artifacts — no surprise commits. Operator guide: [`docs/runbooks/prove-monthly.md`](docs/runbooks/prove-monthly.md).

## Status and limitations

Workspace version is **0.0.0**. There are no GitHub Releases. This is a local toolkit, not a hosted SaaS.

Known limits in this cut:

- No interception of any agent/LLM private context pipeline.
- Token math is `ceil(bytes / 4)`, not a tokenizer and not an invoice.
- Default scan never calls a model. Hybrid enrichment is bounded and opt-in; it is excluded from CI.
- `org-apply` stages files. Copilot org exclusions still need the admin UI; Cursor/Claude org push APIs are unsupported here.
- Dashboard “~30%” is an assumptions scenario on `dashboard/public/demo-seed.json`, not a measured production reduction.
- Extension is built from source in this monorepo (`private`, `0.0.0`).
- No root `LICENSE` file; GitHub reports no SPDX license.

Epic/story map: [`docs/delivery/BOARD.md`](docs/delivery/BOARD.md). Board: [TokenForge — Hackathon Board](https://github.com/users/JordyNicholas/projects/2).

## Documentation

Index: [`docs/README.md`](docs/README.md).

| Document | What it is |
| --- | --- |
| [`docs/product/CONCEPT_BRIEF.md`](docs/product/CONCEPT_BRIEF.md) | Locked one-pager (not Auto Memory) |
| [`docs/design/SOLUTION_DESIGN.md`](docs/design/SOLUTION_DESIGN.md) | Stack, ports & adapters, JSON contract |
| [`docs/design/HYBRID_SCAN_DESIGN.md`](docs/design/HYBRID_SCAN_DESIGN.md) | Heuristic + optional LLM enrichment |
| [`docs/design/USAGE_RECONCILIATION_PLAN.md`](docs/design/USAGE_RECONCILIATION_PLAN.md) | Estimate vs billed usage |
| [`docs/adapters/EXTENSION_CONTEXT_GUARD.md`](docs/adapters/EXTENSION_CONTEXT_GUARD.md) | VS Code Detect UX |
| [`docs/adapters/LLM_ENRICHER_SETUP.md`](docs/adapters/LLM_ENRICHER_SETUP.md) | `--mode hybrid` backends |
| [`docs/adapters/AGENT_MCP_SETUP.md`](docs/adapters/AGENT_MCP_SETUP.md) | `tokenforge mcp` |
| [`docs/runbooks/QUICKSTART.md`](docs/runbooks/QUICKSTART.md) | First-time `init` |
| [`docs/runbooks/DEMO_RUNBOOK.md`](docs/runbooks/DEMO_RUNBOOK.md) | ≤5 min live demo |
| [`docs/runbooks/PILOT_RUNBOOK.md`](docs/runbooks/PILOT_RUNBOOK.md) | One-team estimate vs imported bill |
| [`docs/runbooks/EM_TEAM_PROVE.md`](docs/runbooks/EM_TEAM_PROVE.md) | EM inbox / prove-pack |
| [`docs/schemas/README.md`](docs/schemas/README.md) | JSON contracts |
| [`docs/delivery/PROJECT_PR_WORKFLOW.md`](docs/delivery/PROJECT_PR_WORKFLOW.md) | Issues ↔ PRs ↔ board |
| [`AGENTS.md`](AGENTS.md) | Agent / collaborator guide |

## Contributing

There is no `CONTRIBUTING.md`. Delivery rules live in [`AGENTS.md`](AGENTS.md) and [`docs/delivery/PROJECT_PR_WORKFLOW.md`](docs/delivery/PROJECT_PR_WORKFLOW.md):

- Map the change to an **existing Issue**.
- Branch `TF#<n>-slug` (automation also accepts `TOKENFORGE#<n>`).
- PR body includes `Closes #<n>`.
- Run `npm run typecheck && npm test` before push. CI is a backstop.

Issues: [github.com/JordyNicholas/TokenForge/issues](https://github.com/JordyNicholas/TokenForge/issues).

## License

This repository has **no `LICENSE` file**. GitHub metadata reports no SPDX license. All rights reserved by the copyright holder unless a license is added.
