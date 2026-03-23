# Claude-Mem Codebase Documentation

## Quick Navigation

```
ENTRY:    plugin/hooks/hooks.json          — Hook definitions (Claude Code lifecycle)
          plugin/scripts/bun-runner.js     — Runtime finder (Node→Bun bridge)
          plugin/scripts/worker-cli.js     — Worker start/stop CLI
          plugin/scripts/smart-install.js  — Auto-installer for Bun/uv
          plugin/scripts/statusline-counts.js — Status bar metrics

HOOKS:    src/hooks/session-start.ts       — SessionStart hook (context injection)
          src/hooks/user-prompt-submit.ts  — UserPromptSubmit hook (session init)
          src/hooks/post-tool-use.ts       — PostToolUse hook (observation capture)
          src/hooks/stop.ts                — Stop hook (summary generation)
          src/hooks/notification.ts        — SessionEnd hook (cleanup)
          src/hooks/hook-response.ts       — Shared hook response format

WORKER:   src/services/worker-service.ts   — Main worker orchestrator (Express server)
          src/services/worker-types.ts     — Shared TypeScript types
          src/services/worker/SDKAgent.ts  — Claude Agent SDK integration
          src/services/worker/GeminiAgent.ts    — Google Gemini REST API
          src/services/worker/OpenRouterAgent.ts — OpenRouter unified API
          src/services/worker/SessionManager.ts — Session lifecycle & message queues
          src/services/worker/DatabaseManager.ts — DB connection lifecycle
          src/services/worker/FormattingService.ts — Markdown table formatter
          src/services/worker/SSEBroadcaster.ts — Real-time event stream
          src/services/worker/BranchManager.ts  — Git branch operations
          src/services/worker/ProcessRegistry.ts — Runtime process tracking
          src/services/worker/SettingsManager.ts — Settings CRUD
          src/services/worker/PaginationHelper.ts — Query pagination
          src/services/worker/TimelineService.ts — Timeline generation

HTTP:     src/services/worker/http/middleware.ts — CORS, logging, static files
          src/services/worker/http/BaseRouteHandler.ts — Error handling base
          src/services/worker/http/routes/DataRoutes.ts — Observations/summaries/prompts
          src/services/worker/http/routes/SearchRoutes.ts — Search & context API
          src/services/worker/http/routes/SessionRoutes.ts — Session init/observe/summarize
          src/services/worker/http/routes/SettingsRoutes.ts — Configuration CRUD
          src/services/worker/http/routes/ViewerRoutes.ts — UI serving & SSE
          src/services/worker/http/routes/LogsRoutes.ts — Log file access
          src/services/worker/http/routes/MemoryRoutes.ts — Memory management

SEARCH:   src/services/worker/search/SearchOrchestrator.ts — Strategy selector
          src/services/worker/search/strategies/SQLiteSearchStrategy.ts — Keyword/filter
          src/services/worker/search/strategies/ChromaSearchStrategy.ts — Semantic vector
          src/services/worker/search/strategies/HybridSearchStrategy.ts — Combined
          src/services/worker/search/ResultFormatter.ts — Result formatting
          src/services/worker/search/TimelineBuilder.ts — Timeline construction

AGENTS:   src/services/worker/agents/ResponseProcessor.ts — SDK response parsing
          src/services/worker/agents/FallbackErrorHandler.ts — Error recovery
          src/services/worker/agents/ObservationBroadcaster.ts — SSE notification
          src/services/worker/agents/SessionCleanupHelper.ts — Session teardown

DB:       src/services/sqlite/db.ts        — SQLite connection manager
          src/services/sqlite/schema.ts    — Schema definitions
          src/services/sqlite/migrations.ts — Schema evolution (7 migrations)
          src/services/sqlite/transactions.ts — Transaction helpers
          src/services/sqlite/observations/ — Observation CRUD (store/get/recent/files/types)
          src/services/sqlite/summaries/   — Summary CRUD (store/get/recent)
          src/services/sqlite/sessions/    — Session CRUD (create/get)
          src/services/sqlite/prompts/     — User prompt CRUD (store/get)
          src/services/sqlite/timeline/    — Timeline queries

SYNC:     src/services/sync/ChromaSync.ts  — SQLite→Chroma vector sync
          src/services/sync/ChromaMcpManager.ts — MCP client for Chroma subprocess

CONTEXT:  src/context/observation-compiler.ts — Compile observations for injection
          src/context/token-calculator.ts  — Token estimation (chars/4)
          src/context/formatters/          — Markdown/color output formatters

SUPERVISOR: src/supervisor/index.ts        — Process lifecycle manager
            src/supervisor/health-checker.ts — Dead process pruning
            src/supervisor/process-registry.ts — PID tracking & persistence
            src/supervisor/shutdown.ts     — Graceful shutdown cascade
            src/supervisor/env-sanitizer.ts — Env var filtering for subprocesses

SHARED:   src/shared/paths.ts             — Centralized path config
          src/shared/path-utils.ts        — Path utilities
          src/shared/EnvManager.ts        — Credential isolation & env management
          src/shared/SettingsDefaultsManager.ts — 60+ settings with defaults
          src/shared/hook-constants.ts    — Hook timeout/retry constants
          src/shared/plugin-state.ts      — Plugin enabled/disabled state
          src/shared/worker-utils.ts      — Worker health check utilities
          src/shared/transcript-parser.ts — JSONL transcript extraction
          src/shared/timeline-formatting.ts — Timeline display helpers

UTILS:    src/utils/tag-stripping.ts      — Privacy tag removal (ReDoS-safe)
          src/utils/logger.ts             — File-based logging with levels
          src/utils/project-name.ts       — Git-based project name resolution
          src/utils/project-filter.ts     — Glob-based project exclusion
          src/utils/worktree.ts           — Git worktree detection
          src/utils/agents-md-utils.ts    — AGENTS.md file management
          src/utils/claude-md-utils.ts    — CLAUDE.md file management
          src/utils/bun-path.ts           — Bun runtime discovery
          src/utils/cursor-utils.ts       — Cursor IDE integration
          src/utils/error-messages.ts     — Error message constants
          src/utils/transcript-parser.ts  — Transcript parsing utilities

SKILLS:   plugin/skills/mem-search/SKILL.md — Search skill (3 MCP tools)
          plugin/skills/make-plan/SKILL.md  — Planning orchestrator
          plugin/skills/do/SKILL.md         — Execution orchestrator
          plugin/skills/smart-explore/SKILL.md — AST-based code exploration
          plugin/skills/timeline-report/SKILL.md — Project narrative report

MODES:    plugin/modes/code.json           — Default code development mode
          plugin/modes/code--chill.json    — Selective recording mode
          plugin/modes/law-study.json      — Legal study mode
          plugin/modes/email-investigation.json — Email fraud investigation
          plugin/modes/code--*.json        — Localized code modes (30 languages)

UI:       src/ui/viewer/                   — React viewer components
          src/ui/viewer-template.html      — HTML template
          plugin/ui/viewer.html            — Built viewer
          plugin/ui/viewer-bundle.js       — Bundled JS

INSTALLER: installer/src/index.ts          — Interactive installer entry
           installer/src/steps/            — Multi-step wizard (7 steps)
           installer/src/utils/            — System/settings utilities
           install/public/install.sh       — Bootstrap shell script
           install/public/installer.js     — CDN-hosted installer

TOOLS:    openclaw/                        — OpenClaw gateway integration
          ragtime/                         — Email batch processor
          cursor-hooks/                    — Cursor IDE hooks

SCRIPTS:  scripts/build-hooks.js           — esbuild hook bundler
          scripts/build-viewer.js          — esbuild viewer bundler
          scripts/build-worker-binary.js   — Bun binary compiler
          scripts/analyze-transformations-smart.js — Observation analysis

TESTS:    tests/                           — 50+ test files across all modules

CONFIG:   package.json                     — Dependencies & npm scripts
          tsconfig.json                    — TypeScript config (strict, ES2022)
          conductor.json                   — Plugin conductor config
          .gitignore                       — Excludes .env, dist, private/
          .mcp.json                        — Empty MCP placeholder
          .claude-plugin/                  — Plugin registration files
```

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Claude Code Session                       │
│                                                             │
│  SessionStart → UserPromptSubmit → PostToolUse → Stop/End   │
│       │               │                │            │       │
└───────┼───────────────┼────────────────┼────────────┼───────┘
        │               │                │            │
        ▼               ▼                ▼            ▼
┌─────────────────────────────────────────────────────────────┐
│              Hooks (TypeScript → ESM via esbuild)           │
│                                                             │
│  bun-runner.js → worker-service.cjs hook <operation>        │
│                                                             │
│  Context injection via stdout (exit 0)                      │
│  Privacy tag stripping at edge                              │
└─────────────────────────────────────────┬───────────────────┘
                                          │ HTTP POST to
                                          │ localhost:37777
                                          ▼
┌─────────────────────────────────────────────────────────────┐
│                  Worker Service (Bun/Express)                │
│                                                             │
│  ┌──────────┐  ┌───────────────┐  ┌──────────────────────┐ │
│  │ HTTP API │  │ SessionManager│  │ AI Agent             │ │
│  │ 30+ eps  │  │ Event-driven  │  │ Claude SDK (default) │ │
│  │ No auth  │  │ queue mgmt    │  │ Gemini (alt)         │ │
│  │ CORS:    │  │               │  │ OpenRouter (alt)     │ │
│  │ localhost│  │               │  │                      │ │
│  └──────────┘  └───────────────┘  └──────────────────────┘ │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                    Storage Layer                      │   │
│  │  SQLite (claude-mem.db)    ChromaDB (vector search)  │   │
│  │  - observations            - semantic embeddings     │   │
│  │  - session_summaries       - MCP subprocess          │   │
│  │  - user_prompts            - uvx chroma-mcp          │   │
│  │  - sdk_sessions                                      │   │
│  │  - FTS5 indexes                                      │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌──────────┐  ┌───────────────┐  ┌──────────────────────┐ │
│  │ Viewer   │  │ SSE Stream    │  │ Supervisor           │ │
│  │ React UI │  │ Real-time     │  │ PID tracking         │ │
│  │ :37777/  │  │ /stream       │  │ Health checks        │ │
│  └──────────┘  └───────────────┘  └──────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## Database Schema (Current: Migration 007)

```sql
sdk_sessions:
  id INTEGER PRIMARY KEY
  content_session_id TEXT UNIQUE  -- From Claude Code hook
  memory_session_id TEXT UNIQUE   -- From SDK agent response
  project TEXT
  user_prompt TEXT
  started_at TEXT
  status TEXT                     -- active/completed

observations:
  id INTEGER PRIMARY KEY
  memory_session_id TEXT FK → sdk_sessions
  type TEXT                       -- bugfix/feature/refactor/discovery/etc.
  title TEXT
  subtitle TEXT
  text TEXT
  narrative TEXT
  facts TEXT (JSON array)
  concepts TEXT (JSON array)
  files_read TEXT (JSON array)
  files_modified TEXT (JSON array)
  discovery_tokens INTEGER        -- Work tokens (ROI metric)
  content_hash TEXT               -- SHA256 for 30s dedup
  created_at_epoch INTEGER

session_summaries:
  id INTEGER PRIMARY KEY
  memory_session_id TEXT UNIQUE FK → sdk_sessions
  request TEXT
  investigated TEXT
  learned TEXT
  completed TEXT
  next_steps TEXT
  notes TEXT
  discovery_tokens INTEGER
  created_at_epoch INTEGER

user_prompts:
  id INTEGER PRIMARY KEY
  memory_session_id TEXT FK → sdk_sessions
  prompt TEXT
  prompt_number INTEGER
  created_at_epoch INTEGER

-- FTS5 virtual tables (not on Windows/Bun):
observations_fts (title, subtitle, narrative, text, facts, concepts)
session_summaries_fts (request, investigated, learned, completed, next_steps, notes)
```

## Key Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| @anthropic-ai/claude-agent-sdk | 0.1.76 | AI agent orchestration |
| @modelcontextprotocol/sdk | 1.25.1 | MCP server/client protocol |
| express | 4.18.2 | HTTP server |
| better-sqlite3 | (via bun) | Database |
| dompurify | 3.3.1 | HTML sanitization |
| handlebars | 4.7.8 | Template rendering |
| tree-sitter + 10 language parsers | various | AST code analysis |
| esbuild | (dev) | Build/bundle |
| yaml | 2.8.2 | Config parsing |

## File Locations (Runtime)

| What | Where |
|------|-------|
| Plugin source | `~/.claude/plugins/marketplaces/thedotmack/` |
| Database | `~/.claude-mem/claude-mem.db` |
| Settings | `~/.claude-mem/settings.json` |
| Credentials | `~/.claude-mem/.env` |
| Logs | `~/.claude-mem/logs/claude-mem-YYYY-MM-DD.log` |
| Chroma data | `~/.claude-mem/chroma/` |
| Supervisor | `~/.claude-mem/supervisor.json` |
| Archives | `~/.claude-mem/archives/` |
| Backups | `~/.claude-mem/backups/` |

## Build Commands

```bash
npm run build              # Build hooks + worker + viewer
npm run build-and-sync     # Build + sync to marketplace + restart worker
npm run build:hooks        # Build hooks only (esbuild)
npm run build:viewer       # Build React viewer (esbuild)
npm run test               # Run test suite
```

## Configuration (60+ settings)

All settings configurable via env vars, `~/.claude-mem/settings.json`, or HTTP API.

Key settings:
- `CLAUDE_MEM_PROVIDER`: claude (default) | gemini | openrouter
- `CLAUDE_MEM_MODEL`: claude-sonnet-4-5 (default)
- `CLAUDE_MEM_WORKER_PORT`: 37777 (default)
- `CLAUDE_MEM_WORKER_HOST`: 127.0.0.1 (default)
- `CLAUDE_MEM_CHROMA_ENABLED`: true (default)
- `CLAUDE_MEM_CONTEXT_OBSERVATIONS`: 50 (default, 1-1000)
- `CLAUDE_MEM_CONTEXT_SESSION_COUNT`: 10 (default)
- `CLAUDE_MEM_LOG_LEVEL`: INFO (default)
- `CLAUDE_MEM_EXCLUDED_PROJECTS`: glob patterns (comma-separated)
