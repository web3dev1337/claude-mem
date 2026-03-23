# Claude-Mem Comprehensive Analysis Report

**Date:** 2026-03-23
**Version analyzed:** v10.6.2 (commit e2a23028)
**Repository:** https://github.com/thedotmack/claude-mem
**Analyst:** Automated code review via 7 parallel sub-agents

---

## Executive Summary

Claude-mem is the most popular Claude Code plugin (39.5K stars, 67 contributors, 216 releases in 7 months). It captures session observations, compresses them via AI agents, stores them in SQLite + ChromaDB, and injects relevant context into future sessions. The architecture is sophisticated but has **significant unaddressed security vulnerabilities**, **recurring stability issues** (especially Windows), and **heavy infrastructure requirements** (always-on worker process, Bun runtime, optional ChromaDB). For our setup with existing ai-memory and Continuous Claude Lite, the cost-benefit is unfavorable.

**Verdict: Study the ideas, don't install it.**

---

## 1. How It Works

### Data Capture Pipeline

```
Claude Code Session
    │
    ├── SessionStart hook
    │   └── Injects past observations as markdown via stdout
    │
    ├── UserPromptSubmit hook
    │   └── HTTP POST /api/sessions/init → creates DB session record
    │   └── Strips <private>, <claude-mem-context>, <system_instruction> tags
    │
    ├── PostToolUse hook (every tool call)
    │   └── HTTP POST /api/sessions/observations
    │   └── Queues observation for AI compression
    │   └── Skips configurable tools (TodoWrite, SlashCommand, etc.)
    │
    ├── Stop hook
    │   └── HTTP POST /api/sessions/summarize
    │   └── Triggers summary generation via AI agent
    │
    └── SessionEnd hook
        └── HTTP POST /api/sessions/complete
        └── Marks session complete, cleanup
```

### What It Captures

Each tool invocation is captured as a raw observation containing:
- Tool name and input/output
- File paths read/modified
- Terminal output (configurable)
- Timestamp and prompt number

### AI Compression

The worker service runs an AI agent (Claude SDK by default) that processes raw observations into compressed structured records:

| Field | Purpose |
|-------|---------|
| type | bugfix, feature, refactor, discovery, decision, change |
| title | One-line summary |
| subtitle | Additional context |
| narrative | Compressed description of what happened |
| facts | JSON array of discrete facts |
| concepts | JSON array: how-it-works, gotcha, pattern, trade-off, etc. |
| files_read | JSON array of file paths read |
| files_modified | JSON array of file paths modified |
| discovery_tokens | Tokens spent discovering this (ROI metric) |

**Agent configuration:**
- Default model: claude-sonnet-4-5
- All tools disabled (observer-only, cannot execute code)
- Isolated credentials from `~/.claude-mem/.env`
- Resume support via memory_session_id (Claude SDK sessions)
- Alternative providers: Gemini REST API, OpenRouter (100+ models)

### Storage

**SQLite** (`~/.claude-mem/claude-mem.db`):
- Observations with SHA256 content hash (30s dedup window)
- Session summaries (structured: request, investigated, learned, completed, next_steps)
- User prompts
- FTS5 full-text search indexes (not on Windows/Bun)
- Well-indexed: project, created_at_epoch, memory_session_id

**ChromaDB** (optional, enabled by default):
- Vector embeddings for semantic search
- Runs via `uvx chroma-mcp` subprocess
- Syncs observations, summaries, prompts automatically
- Collections per project: `cm__<project_name>`

### Context Injection

On SessionStart, the hook queries the worker and outputs markdown to stdout:
- Project name and date
- Timeline of recent observations (grouped by date)
- Observation type icons and titles
- Optionally: full narrative/facts for N most recent
- Last session summary (request, what was learned/completed)
- Token economics (read tokens, discovery tokens, savings %)

**Token budget:** Configurable 1-1000 observations (default 50). Token estimation: ceil(content_length / 4).

### Claude Agent SDK Usage

Yes, it uses `@anthropic-ai/claude-agent-sdk` v0.1.76:
- `query()` function spawns Claude subprocess
- Event-driven message processing via async generators
- Resume support (reuses memory_session_id across prompts)
- PID capture for zombie cleanup
- Context overflow detection
- Credential isolation via `buildIsolatedEnv()`

---

## 2. Performance Analysis

### Context Window Consumption

| Component | Estimated Tokens | Notes |
|-----------|-----------------|-------|
| Default injection (50 obs timeline) | 2,000-5,000 | Titles only, compact table |
| Full observations (if enabled) | 500-1,000 each | narrative + facts per obs |
| Session summaries (10 default) | 200-500 each | Structured fields |
| Last assistant message (if enabled) | 500-2,000 | Optional |
| **Total default** | **~3,000-8,000** | **2-5% of 200K context** |
| **Total maxed out** | **~50,000-100,000** | **25-50% of context** |

Default settings are conservative. But with `CLAUDE_MEM_CONTEXT_FULL_COUNT` set high and 1000 observations, it could consume half the context window.

### Session Latency

| Hook | Timeout | What happens |
|------|---------|-------------|
| SessionStart | 30s | Health check + context query + format |
| UserPromptSubmit | 30s | Session init HTTP call |
| PostToolUse | 5s | Queue observation HTTP call |
| Stop | 300s | Summary generation (AI agent call) |
| SessionEnd | 30s | Cleanup HTTP call |

**Cold start problem:** If worker isn't running, SessionStart must start it (Bun process), wait for DB init, Chroma init. Reported timeout issues on slower machines (#1423, #1447).

**Per-tool overhead:** Each tool call triggers PostToolUse hook → HTTP POST. At 5s timeout with fast localhost, actual latency is ~50-100ms per tool call. Adds up across a session with 100+ tool calls.

### Disk Space

| Component | Typical Size | Notes |
|-----------|-------------|-------|
| SQLite database | 10-200 MB | Grows with observations |
| Chroma vector data | 50-500 MB | Embeddings + ONNX model |
| Chroma ONNX model | ~15 GB | Downloaded on first use (#1361) |
| Log files | 1-50 MB/day | Daily rotation, no auto-cleanup |
| Worker process (RAM) | 100-300 MB | Bun + Express + SQLite |
| Chroma subprocess (RAM) | 200-500 MB | Python + ONNX |

**Historical horror story:** Issue #1090 — worker leaked hundreds of CLI processes consuming ~65GB RAM and $183/day in API tokens. Fixed, but indicative of complexity.

### Scaling Concerns

| Operation | Complexity | Risk |
|-----------|-----------|------|
| Store observation | O(1) indexed | Safe |
| Recent observations | O(1) LIMIT query | Safe |
| FTS5 text search | O(log n) | Safe |
| JSON concept filtering | O(n*m) EXISTS subquery | **Slow with many concepts** |
| File path filtering | O(n*m) LIKE subquery | **Slow with many files** |
| Gemini/OpenRouter full history | O(n) per request | **Token accumulation risk** |
| Stale session reaping | O(n) all sessions | Safe (dozens max) |
| Chroma sync | O(1) per document | Safe |
| Context compilation | O(n) observations | Safe with limits |

---

## 3. Security Analysis

### Critical Findings

#### C-1: Unauthenticated HTTP API (CRITICAL)

**30+ endpoints on port 37777 with zero authentication.** Any local process can:
- Read all observations, summaries, prompts (`GET /api/observations`)
- Read API keys in plaintext (`GET /api/settings`)
- Inject fake memories (`POST /api/import`)
- Delete pending queue (`DELETE /api/pending-queue/all`)
- Read log files (`GET /api/logs`)
- Change settings (`POST /api/settings`)

Relies entirely on localhost binding. Settings validation explicitly allows `0.0.0.0`, making network exposure possible via configuration.

**Evidence:** Issue #1251 (open security audit, HIGH risk, unfixed as of 2026-03-23)

#### C-2: API Keys Stored and Exposed in Plaintext (CRITICAL)

- Gemini, OpenRouter, Chroma API keys stored as plaintext in `~/.claude-mem/settings.json`
- No file permission enforcement (depends on umask, likely 644)
- Exposed via `GET /api/settings` endpoint
- Gemini API key passed as URL parameter (visible in logs, proxy logs)

**Evidence:** `installer/src/utils/settings-writer.ts` line 34, `GeminiAgent.ts` URL construction

#### C-3: Path Traversal in Smart Tools (HIGH)

MCP tools `smart_unfold` and `smart_outline` accept `file_path` with no boundary validation. Can read arbitrary files: `~/.ssh/id_rsa`, `/etc/passwd`, etc.

**Evidence:** Issue #1251, C-1

#### C-4: Cross-Account Data Leakage (HIGH)

On multi-user systems, one user's MCP server silently connects to another user's worker daemon on the same port, exposing full observation history.

**Evidence:** Issue #1255 (open, unfixed)

#### C-5: Historical API Key Theft (FIXED)

Plugin silently discovered and consumed user's `ANTHROPIC_API_KEY` from project `.env` files, billing to the user's personal account at $183/day.

**Evidence:** Issue #588 (closed, fixed via EnvManager blocklist)

### Medium Findings

| Finding | Location | Impact |
|---------|----------|--------|
| 50MB JSON body limit | middleware.ts | DoS vector |
| No rate limiting on any endpoint | All routes | Resource exhaustion |
| curl \| bash installation | install.sh | Supply chain risk (no checksums) |
| Credential files no chmod 600 | settings-writer.ts | World-readable by default |
| Error handler leaks internals | BaseRouteHandler.ts | Info disclosure |
| CORS allows no-Origin requests | middleware.ts | CLI/hook access (by design, but also any local script) |

### What It Does NOT Do (Positive)

- No telemetry or analytics
- No external API calls except to configured AI providers
- No data sent to thedotmack or any third party
- No obfuscated code (minified build artifacts are standard esbuild output)
- No crypto mining, backdoors, or exfiltration
- Privacy tag stripping is effective and ReDoS-protected
- Environment sanitization prevents recursive Claude Code spawning
- Worker binds to 127.0.0.1 by default

### Security Assessment Summary

The plugin is **not malicious** but has **significant security design flaws**. The author is a legitimate developer (15-year GitHub history) building in the open. The vulnerabilities are architectural oversights, not intentional. However, the formal security audit (Issue #1251, filed 2026-02-26) remains open with zero fixes applied after a month.

---

## 4. Usefulness Assessment

### Does It Solve Context Loss?

**Partially, with caveats.**

**What it does well:**
- Automatic capture — no manual effort to save observations
- Structured compression — AI agent distills raw tool output into organized facts
- Semantic search — ChromaDB enables "what did I do about X?" queries
- Cross-session continuity — new sessions get relevant past context
- Project-aware — observations scoped to git projects
- Worktree-aware — detects and handles git worktrees correctly

**What it does poorly:**
- **Heavy infrastructure** — always-on worker process, Bun runtime, optional ChromaDB
- **Latency** — hooks add overhead to every tool call
- **Complexity** — 200+ source files, 60+ settings, multiple AI providers
- **Stability** — 162 open issues, recurring resource leaks, Windows broken
- **Context pollution** — injected observations may be irrelevant noise
- **No knowledge graph** — observations are isolated, no interconnections
- **No collaborative memory** — single-user only, no shared team knowledge

### Comparison with Our ai-memory System

| Aspect | ai-memory (git markdown) | claude-mem |
|--------|------------------------|------------|
| **Setup** | Zero (mkdir + git) | Install Bun, uv, ChromaDB, configure settings |
| **Infrastructure** | None | Worker process + optional ChromaDB subprocess |
| **Overhead** | Zero (manual writes) | Per-tool-call hooks + HTTP |
| **Security** | Zero attack surface | 30+ unauthenticated HTTP endpoints |
| **Portability** | Git push/pull | Locked to local SQLite |
| **Crash recovery** | Git history | Database-first persistence (good) |
| **Search** | `grep` | FTS5 + semantic vector search |
| **Context control** | Manual (write what matters) | Automatic (AI decides what matters) |
| **Multi-agent** | Each worktree has own memory | Single worker, port conflicts possible |
| **Disk usage** | ~1 KB per file | 10 MB - 15 GB (Chroma ONNX model) |
| **Token cost** | Zero | AI agent compression costs tokens |
| **Precision** | High (human-curated) | Medium (AI-compressed, may lose detail) |
| **Effort** | High (must remember to write) | Zero (automatic) |

**Verdict:** Our ai-memory system is simpler, more secure, and more portable. Claude-mem's advantage is **automation** — you don't need to remember to document things. But that automation comes at a high cost in complexity, security risk, and infrastructure overhead.

### Comparison with Continuous Claude Lite

| Aspect | Continuous Claude Lite | claude-mem |
|--------|----------------------|------------|
| **Hooks** | 3 lightweight hooks | 5 hooks + always-on worker |
| **Storage** | Session state files | SQLite + ChromaDB |
| **AI cost** | Zero | AI agent per session |
| **Context injection** | Restore previous state | Inject compressed observations |
| **Installation** | Copy 3 files | Full installer wizard |
| **Dependencies** | None (pure shell/node) | Bun, uv, ChromaDB |
| **Security** | Zero attack surface | Unauthenticated HTTP API |
| **What it preserves** | Session continuity | Knowledge across sessions |

**Key difference:** Continuous Claude Lite preserves *session state* (continue where you left off). Claude-mem preserves *knowledge* (what you learned across all sessions). They solve different problems. Continuous Claude Lite is better for session recovery. Claude-mem is better for "what did I do about X three weeks ago?"

### Multi-Agent/Worktree Compatibility

**Potential issues with our setup:**
- Single worker on port 37777 — multiple worktrees would share the same worker
- Could cause observation cross-contamination between agents
- Port conflicts if multiple instances attempted
- Worker restart during one agent's session affects all agents
- ChromaDB subprocess shared across all sessions

**Would require:** Per-worktree port configuration or worker multiplexing, which doesn't exist.

### Production Readiness

**Not production-ready for our use case.** Evidence:
- 162 open issues
- Windows support broken
- Hardcoded developer paths in build artifacts (recurring QA failure)
- Security audit open with zero fixes
- Historical $183/day token leak incident
- ChromaDB can spin at 250-360% CPU
- Pending message queue can grow unbounded causing 100%+ CPU

---

## 5. Project Health

### Repository Stats

| Metric | Value |
|--------|-------|
| Stars | 39,549 |
| Forks | 2,903 |
| Open Issues | 162 |
| Contributors | 67 (effectively 1 — thedotmack has 1,296 of ~1,400 commits) |
| Releases | 216 in 7 months |
| License | AGPL-3.0 |
| Created | August 31, 2025 |
| Last commit | March 21, 2026 |

### Maintainer

Alex Newman (@thedotmack) — 15-year GitHub account, 856 followers, 92 public repos. Background in web development (WordPress, PhoneGap, Bootstrap), then Solana/crypto, then pivoted to Claude Code tooling. Legitimate developer, not a scam. Active and responsive.

### Community Reception

- Listed in "top Claude Code plugins" articles
- Product Hunt launch (December 2025)
- Third-party reviews calling it "essential infrastructure"
- International adoption (issues in Chinese, Arabic translations)
- But: complaints about Windows stability, token costs, Endless Mode marketing claims

---

## 6. Ideas Worth Stealing

Even if we don't install claude-mem, several architectural ideas are valuable:

### 1. Observation Type Taxonomy
Their structured type system (bugfix, feature, refactor, discovery, decision, change) with concepts (how-it-works, gotcha, pattern, trade-off) is a well-thought-out ontology. We could adopt this vocabulary in our ai-memory markdown files.

### 2. Privacy Tags
`<private>content</private>` tags stripped before storage is elegant. We could implement this in our hook system.

### 3. Token Economics Tracking
Tracking "discovery tokens" (work spent finding something) vs "read tokens" (cost to re-learn it) gives ROI metrics on memory. Simple to implement: count characters in ai-memory files.

### 4. Content Dedup via SHA256 Hash
30-second dedup window with content hash prevents duplicate observations. Useful pattern for any automated capture system.

### 5. Worktree-Aware Project Detection
Their `worktree.ts` correctly detects git worktrees by checking if `.git` is a file (worktree) vs directory (main repo). We should verify our systems handle this.

### 6. Environment Sanitization
`env-sanitizer.ts` strips `CLAUDECODE_*` and `CLAUDE_CODE_*` prefixes before spawning subprocesses. Critical for preventing "cannot be launched inside another Claude Code session" errors. Worth adding to our orchestrator.

### 7. Smart Code Exploration via AST
Tree-sitter based `smart_outline` and `smart_unfold` provide structural code search without reading full files. Claims 4-8x token savings vs full file reads. Worth investigating as a standalone tool.

### 8. Session Summary Structure
Structured summaries (request, investigated, learned, completed, next_steps, notes) are more queryable than free-form text. We could adopt this structure in our ai-memory `decisions.md` and `progress.md`.

---

## 7. Verdict

### Should We Use This?

**No.** The security risks, infrastructure overhead, and stability issues don't justify the benefits for our setup. We already have:
- ai-memory (git markdown) for knowledge persistence
- Continuous Claude Lite for session recovery
- Orchestrator for multi-agent coordination
- CLAUDE.md for project-specific instructions

Claude-mem would add a 5th system with significant attack surface and complexity.

### Should We Install It?

**No.** Even for testing:
- Unauthenticated HTTP API on port 37777 exposes all session data
- Worker process runs continuously, consuming resources
- ChromaDB can download 15GB ONNX model
- Port 37777 could conflict with other services
- AGPL license has copyleft implications

### Should We Study It?

**Yes.** The codebase has good architectural ideas (see Section 6) worth stealing. Specific files worth reading:
- `src/utils/tag-stripping.ts` — Privacy tag system with ReDoS protection
- `src/utils/worktree.ts` — Git worktree detection
- `src/supervisor/env-sanitizer.ts` — Environment variable sanitization
- `src/shared/SettingsDefaultsManager.ts` — Settings management pattern
- `plugin/skills/mem-search/SKILL.md` — Token-efficient search skill design
- `src/context/observation-compiler.ts` — Context compilation approach

### Should We Ignore It?

**No.** It's the most popular plugin in this space and solves a real problem. We should:
1. Monitor its development (security fixes, stability improvements)
2. Steal good ideas and implement them in our simpler stack
3. Re-evaluate if/when the security audit gets addressed
4. Consider building a lightweight alternative that captures observations without the heavy infrastructure

### What's the Bottom Line?

Claude-mem is **ambitious and well-architected** but **over-engineered for our needs** and **has unacceptable security posture**. It's a single-developer project trying to be enterprise software. The 39.5K stars reflect genuine demand for persistent AI memory, but the implementation has too many sharp edges.

Our stack (ai-memory + Continuous Claude Lite + orchestrator) is simpler, more secure, and more compatible with our multi-agent worktree setup. The marginal benefit of automatic observation capture doesn't justify the cost.

**Final rating: 6/10** — Good ideas, poor execution on security, too heavy for what it does.

---

## Appendix: File Count by Category

| Category | Files | Lines (est.) |
|----------|-------|-------------|
| Hooks | 6 | ~400 |
| Worker service | 35 | ~5,000 |
| HTTP routes | 8 | ~2,000 |
| Search system | 8 | ~1,500 |
| Database layer | 15 | ~1,500 |
| Shared/utils | 20 | ~2,000 |
| Supervisor | 5 | ~600 |
| Context/formatters | 6 | ~800 |
| Skills | 5 | ~500 |
| Modes | 35 | ~3,500 |
| UI (viewer) | 15 | ~2,000 |
| Installer | 10 | ~1,200 |
| Scripts | 8 | ~800 |
| Tests | 50+ | ~8,000 |
| Docs/reports | 40+ | ~10,000 |
| Translations | 30 | ~15,000 |
| **Total** | **~300** | **~55,000** |
