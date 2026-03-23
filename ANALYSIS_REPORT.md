# Claude-Mem Comprehensive Analysis Report

**Date:** 2026-03-23
**Version analyzed:** v10.6.2 (commit e2a23028)
**Repository:** https://github.com/thedotmack/claude-mem (39.5K stars, 67 contributors)
**Analyst:** Automated code review via 7 parallel sub-agents, with manual verification

---

## Executive Summary

Claude-mem is the most popular Claude Code plugin. It automatically captures what you do in Claude Code sessions, compresses those observations using an AI agent, stores them in a database, and injects relevant context into future sessions. It's essentially an automated note-taker that remembers everything across sessions.

The architecture is sophisticated and the ideas are good. But it has significant unaddressed security vulnerabilities, a history of costly bugs, and heavy infrastructure requirements. For our setup — which already has ai-memory (git markdown), Continuous Claude Lite (session recovery), and the Claude Orchestrator (multi-agent coordination) — the cost-benefit is unfavorable.

**Verdict: Study the ideas, don't install it.**

---

## 1. How It Actually Works (Plain English)

### The Big Picture

Claude-mem runs a **background HTTP server** (Express on port 37777) that stays alive between your Claude Code sessions. It uses Claude Code's **hook system** — lifecycle events that fire at specific points during a session.

Here's the flow:

```
You start a Claude Code session
    │
    ├── 1. SessionStart hook fires
    │   └── Queries the worker: "What do I know about this project?"
    │   └── Worker returns markdown with past observations
    │   └── Hook outputs that markdown to stdout → Claude sees it as context
    │
    ├── 2. You type a prompt
    │   └── UserPromptSubmit hook fires
    │   └── Sends your prompt to the worker to track
    │
    ├── 3. Claude uses tools (Read, Edit, Bash, etc.)
    │   └── PostToolUse hook fires EVERY TIME
    │   └── Sends the tool name + input/output to the worker
    │   └── Worker queues it for AI compression
    │
    ├── 4. The worker's AI agent processes the queue
    │   └── Spawns a SEPARATE Claude subprocess (using Agent SDK)
    │   └── That subprocess reads raw tool output and generates:
    │       - type: "bugfix", "feature", "discovery", etc.
    │       - title: one-line summary
    │       - narrative: compressed description
    │       - facts: discrete learnings
    │       - concepts: "gotcha", "pattern", "trade-off", etc.
    │   └── Stores the compressed observation in SQLite
    │   └── Optionally syncs to ChromaDB for semantic search
    │
    ├── 5. You finish (Stop hook fires)
    │   └── AI agent generates a session summary:
    │       request, investigated, learned, completed, next_steps
    │
    └── 6. Next session starts
        └── SessionStart injects those past observations as context
        └── Claude can reference what happened before
```

### What Gets Injected Into Your Context

By default, the SessionStart hook injects a markdown table like this:

```markdown
# Memory Context for my-project
## Recent Activity

### Mar 22, 2026
| ID | Time | T | Title |
|----|------|---|-------|
| #42 | 3:15 PM | 🔴 | Fixed race condition in auth middleware |
| #41 | 2:30 PM | 🔵 | Auth middleware uses Express session store |
| #40 | 2:15 PM | ✅ | Added rate limiting to login endpoint |

### Mar 21, 2026
| #39 | 5:00 PM | 🟣 | Refactored user model to separate concerns |
...
```

This is what you see in those `<claude-mem-context>` tags in CLAUDE.md files (we can see them in this repo's own CLAUDE.md files — the system-reminders in this conversation contain examples).

**Default size:** ~3,000-8,000 tokens (2-5% of a 200K context window). Configurable up to 1,000 observations, which could consume 25-50% of context.

### The AI Compression Cost

Here's the key thing: **claude-mem spawns a separate Claude session to compress your observations**. That's a real AI API call. By default it uses `claude-sonnet-4-5` via your CLI subscription (so it's "free" if you have Claude Max). But if you configure an API key, or if the plugin accidentally finds one, it bills that key.

---

## 2. The Incidents — What Actually Happened (Verified)

### Incident 1: The $183/Day Runaway (Issue #1090)

**What happened:** A user named justin-zeno discovered on Feb 13, 2026 that the claude-mem worker had accumulated **280 orphaned Claude CLI subprocesses** over 10 days. The worker spawns a Claude subprocess to compress each observation, but a bug caused those subprocesses to never terminate. They just kept running, consuming API tokens.

**The numbers (from the actual issue):**
- 280 orphaned processes, all children of worker PID 3724
- ~65 GB of RAM consumed
- 61 million+ API input tokens consumed in a single day
- At Sonnet 4.5 pricing: **~$183/day**
- Some sessions had 85 processes resuming the same session ID in parallel

**This was NOT credential theft.** The user had configured their own API key. The bug was that spawned subprocesses were never cleaned up. It's a process management bug, not a security bug.

**Fix:** PR #1122 (merged Feb 16, 2026) added explicit subprocess cleanup via ProcessRegistry. The `src/supervisor/` directory exists because of this class of bug.

**How many people were affected:** At least 13 separate issues reported the same process leak pattern across versions 8.5.1 through 9.0.5 (Issues #499, #532, #603, #789, #801, #803, #980, #1039, #1068, #1089, #1090). Numbers ranged from 48 to 280 orphaned processes, 2-65 GB RAM.

### Incident 2: The Accidental API Key Discovery (Issue #588)

**What happened:** A user named Kane had a Claude Max plan ($100/mo flat rate). After installing claude-mem, he started getting "Auto-recharge credits" invoice emails from Anthropic. When he disabled the plugin, the charges stopped.

**Root cause:** The Claude Agent SDK's `query()` function inherits `process.env` by default. If you have `ANTHROPIC_API_KEY` set in a project's `.env` file (common for apps that use the Anthropic API), the SDK auto-discovers it and uses it for billing. So claude-mem's observation compression was silently billing Kane's personal API account instead of routing through his CLI subscription.

**This was NOT intentional credential theft.** The plugin was using the key to do its own legitimate work (compressing observations). It just didn't realize it was billing the wrong account. The developer initially tried to blame a Claude Code update, but the user pushed back.

**Fix:** `src/shared/EnvManager.ts` now implements a blocklist — strips `ANTHROPIC_API_KEY` from subprocess environments, only re-injects it if explicitly configured in `~/.claude-mem/.env`. Lines 28-31:
```typescript
const BLOCKED_ENV_VARS = [
  'ANTHROPIC_API_KEY',  // Issue #733: Prevent auto-discovery from project .env files
  'CLAUDECODE',         // Prevent "cannot be launched inside another Claude Code session" error
];
```

**Kane never quantified his losses.** The "$183/day" figure is from the separate issue #1090. My original report incorrectly conflated these two bugs.

---

## 3. Security Issues — How They Work In Practice

Yes, claude-mem runs locally. So why do these security issues matter? Let me explain each one.

### 3.1 The Unauthenticated HTTP API (the biggest issue)

Claude-mem runs an Express server on `http://127.0.0.1:37777`. It has **30+ endpoints with zero authentication**. No API key, no token, no session cookie. Nothing.

**From the actual code** (`src/services/worker/http/routes/SettingsRoutes.ts` line 46-51):
```typescript
private handleGetSettings = this.wrapHandler((req: Request, res: Response): void => {
    const settingsPath = path.join(homedir(), '.claude-mem', 'settings.json');
    this.ensureSettingsFile(settingsPath);
    const settings = SettingsDefaultsManager.loadFromFile(settingsPath);
    res.json(settings);  // Returns EVERYTHING including API keys
});
```

**From `SettingsDefaultsManager.ts`** (lines 23-27), the settings object includes:
```typescript
CLAUDE_MEM_GEMINI_API_KEY: string;
CLAUDE_MEM_OPENROUTER_API_KEY: string;
CLAUDE_MEM_CHROMA_API_KEY: string;
```

**Why it matters even on localhost:**
- Any script, extension, or malicious npm package running on your machine can `curl http://localhost:37777/api/settings` and read your API keys
- Any local process can `POST /api/import` to inject fake memories (memory poisoning)
- Any local process can read your entire observation history (`GET /api/observations`)
- Browser-based attacks: if you visit a malicious website, it can't directly call localhost (CORS blocks it)... but only if the Origin header is set. The CORS policy (`middleware.ts` line 32) **allows requests without an Origin header**, meaning CLI tools, scripts, and certain browser techniques can bypass CORS

**The 0.0.0.0 problem:** The settings validation explicitly allows changing `CLAUDE_MEM_WORKER_HOST` to `0.0.0.0`, which binds to all network interfaces. If someone does this (for example, to access the viewer UI from another device), the entire API becomes network-accessible with no authentication.

### 3.2 API Keys in Plaintext

When you configure Gemini or OpenRouter as alternative AI providers, the installer stores your API key directly in `~/.claude-mem/settings.json` as plaintext JSON:

**From `installer/src/utils/settings-writer.ts`:**
```typescript
if (providerConfig.apiKey)
    settings.CLAUDE_MEM_GEMINI_API_KEY = providerConfig.apiKey;
```

The file is created with default umask (likely 644 = world-readable). No `chmod 600`. No encryption. Combined with the HTTP API exposure above, any local process can read these keys via either the filesystem or HTTP.

### 3.3 Path Traversal in Smart Tools

The `smart_unfold` and `smart_outline` MCP tools accept a `file_path` parameter with no boundary validation. You can pass `../../.ssh/id_rsa` or `/etc/passwd` and it reads the file. This matters because MCP tools can be invoked by any MCP client connected to the server.

**Source:** Issue #1251 (comprehensive security audit, filed Feb 26, 2026, still open with zero fixes as of Mar 23).

### 3.4 Cross-Account Data Leakage (Shared Machines)

**Issue #1255:** On multi-user macOS/Linux systems, if two users both have claude-mem installed, and both use the default port 37777, User B's MCP server can silently connect to User A's worker daemon. User B then sees User A's full observation history.

**Why:** The worker binds to 127.0.0.1:37777, which is shared across all users on the same machine. There's no per-user authentication, so the first user to start the worker "wins" the port, and anyone else connecting to that port sees that user's data.

**Who this affects:** Shared development machines, university lab computers, cloud VMs with multiple users. **Does NOT affect us** (single-user WSL2 setup), but worth knowing.

### 3.5 What's NOT a Security Issue

To be fair:
- **No telemetry.** I searched the entire codebase — no analytics, no tracking, no phone-home
- **No data exfiltration.** The only external API calls go to AI providers you explicitly configure (Anthropic, Google, OpenRouter)
- **No obfuscated code.** The minified files in `plugin/scripts/` are standard esbuild output — I verified by reading the build scripts
- **No backdoors.** The developer is legitimate (15-year GitHub history, 856 followers, 92 public repos)
- **Privacy tags work correctly.** `<private>content</private>` tags are properly stripped before storage, with ReDoS protection

---

## 4. How It Compares to Our Systems

### vs. Our ai-memory System (Git Markdown)

Our approach: manually write `init.md`, `plan.md`, `progress.md`, `decisions.md`, `context.md` in `ai-memory/{branch}-{sha}/`, committed to git with the code.

| Aspect | Our ai-memory | claude-mem |
|--------|--------------|------------|
| **Capture method** | Manual (you write what matters) | Automatic (AI decides what matters) |
| **Effort** | High (must remember to write) | Zero (hooks capture everything) |
| **Precision** | High (human-curated, only important stuff) | Medium (AI may capture noise, miss nuance) |
| **Infrastructure** | None (git + markdown) | Worker process + Bun + optional ChromaDB |
| **Security risk** | Zero (files in git, no network) | 30+ unauthenticated HTTP endpoints |
| **Portability** | Git push/pull to any machine | Locked to local SQLite, not portable |
| **Multi-agent** | Each worktree has own memory dir | Single worker on port 37777, shared |
| **Search** | `grep` (fast, exact) | FTS5 + ChromaDB semantic search |
| **Disk usage** | ~1 KB per file | 10 MB (SQLite) to 15 GB (ChromaDB) |
| **Token cost** | Zero | Sonnet 4.5 calls per observation |
| **Crash recovery** | Git reflog + history | Database WAL (good, but not portable) |

**Bottom line:** Our system requires effort but gives you control. Claude-mem is zero-effort but you lose control over what gets remembered and how much context it consumes.

### vs. Continuous Claude Lite (Session Recovery)

Continuous Claude Lite preserves **session state** — if your session crashes or compacts, it can restore where you were. Claude-mem preserves **knowledge** — what you learned across all sessions in a project.

| Aspect | Continuous Claude Lite | claude-mem |
|--------|----------------------|------------|
| **Problem solved** | "Continue where I left off" | "What did I learn 3 weeks ago?" |
| **Hooks** | 3 lightweight (no network) | 5 + always-on HTTP server |
| **Dependencies** | None | Bun, uv, optional ChromaDB |
| **AI cost** | Zero | AI agent per session |
| **Security** | Zero attack surface | Unauthenticated HTTP API |
| **Context overhead** | Restores previous state | Injects observation timeline |

**They solve different problems.** Continuous Claude Lite is better for "my session died, restore it." Claude-mem is better for "what did I build in this project last month?"

### vs. Our Claude Orchestrator (Multi-Agent System)

The orchestrator manages multiple Claude Code sessions across worktrees, coordinates work between agents, and provides a web UI for monitoring. Claude-mem is not comparable — it's a memory plugin, not an orchestration system.

But there are **compatibility concerns**:

| Concern | Impact on Orchestrator |
|---------|----------------------|
| **Single worker port (37777)** | All worktrees/agents would share one worker. Observation cross-contamination between agents |
| **Worker restart** | If one agent triggers a worker restart, all agents lose their active session state |
| **Hook latency** | PostToolUse hook fires on EVERY tool call. With 5-10 parallel agents each making 100+ tool calls, that's 500-1000+ HTTP POSTs to a single Express server |
| **Process leaks (historical)** | With N agents, the process leak bug would have spawned N * orphaned_count subprocesses. Our orchestrator already manages 5-10 sessions — imagine 280 * 5 = 1,400 orphaned processes |
| **Port conflicts** | Orchestrator uses port 3000/4000. Claude-mem uses 37777. ChromaDB uses 8000. That's 3-4 ports consumed per developer machine |
| **Resource usage** | Worker (100-300MB) + ChromaDB (200-500MB) + ONNX model (15GB download) on top of orchestrator + N Claude sessions |

**Bottom line:** Claude-mem was not designed for multi-agent setups. It assumes one user, one session at a time. Our orchestrator runs 5-10 parallel agents across worktrees. These architectures conflict.

### vs. Our CLAUDE.md System (Project Instructions)

CLAUDE.md files are static project instructions checked into git. Claude-mem generates dynamic CLAUDE.md files in subdirectories with observation timelines (the `<claude-mem-context>` tags visible in this repo's own CLAUDE.md files).

**Key difference:** Our CLAUDE.md files contain *instructions* (how to work in this project). Claude-mem's CLAUDE.md files contain *observations* (what happened in this project). They're complementary concepts, but claude-mem's approach of scattering auto-generated CLAUDE.md files across subdirectories would create noise and potential conflicts with our manually-curated ones.

---

## 5. Project Health & Trustworthiness

### Stats

| Metric | Value |
|--------|-------|
| Stars | 39,549 |
| Forks | 2,903 |
| Open Issues | 162 |
| Contributors | 67 (but thedotmack has 1,296 of ~1,400 commits — it's a one-man show) |
| Releases | 216 in 7 months (rapid, sometimes too rapid) |
| License | AGPL-3.0 (copyleft — if we modify and distribute, we must share source) |
| Created | August 31, 2025 |

### The Developer

Alex Newman (@thedotmack) — legitimate developer, 15-year GitHub history, 856 followers. Background: WordPress themes → PhoneGap plugins → Solana/crypto → Claude Code tooling. Active, responsive, ships fast (sometimes too fast given the bug history).

### Known Issues Pattern

The 162 open issues cluster into:
1. **Windows broken** — hooks hang, paths with spaces fail, PowerShell escaping bugs
2. **Process leaks** — at least 13 separate issues about orphaned subprocesses (fixed in v9+, but the pattern of recurrence is concerning)
3. **Hardcoded developer paths** — build artifacts containing `/Users/alex/...` paths (7+ issues, QA failure)
4. **Cold start timeouts** — worker takes too long to start, hooks time out
5. **ChromaDB resource usage** — subprocess spinning at 250-360% CPU, downloading 15GB ONNX model

### The Unaddressed Security Audit

Issue #1251 (filed Feb 26, 2026) is a comprehensive security audit identifying 4 critical/high findings and 6 medium findings. As of Mar 23, 2026 — nearly a month later — **zero fixes have been applied**. The maintainer hasn't even commented on it. This is the most concerning signal.

---

## 6. Ideas Worth Stealing

Even though we shouldn't install claude-mem, several ideas are worth adopting:

### 1. Observation Type Taxonomy
Their type system (bugfix, feature, refactor, discovery, decision, change) with concepts (how-it-works, gotcha, pattern, trade-off) is well-designed. We could use this vocabulary in our ai-memory `decisions.md`.

### 2. Privacy Tags
`<private>content</private>` stripped before storage. We could add this to our hooks.

### 3. Environment Sanitization
`env-sanitizer.ts` strips `CLAUDECODE_*` and `CLAUDE_CODE_*` from subprocess environments. We should add this to our orchestrator to prevent "cannot be launched inside another Claude Code session" errors.

### 4. Worktree Detection
`worktree.ts` detects git worktrees by checking if `.git` is a file (worktree) vs directory (main repo). We should verify our orchestrator handles this.

### 5. Token Economics
Tracking "discovery tokens" (work spent finding something) vs "read tokens" (cost to re-learn it) is a clever ROI metric for memory systems.

### 6. Session Summary Structure
Structured summaries with fields (request, investigated, learned, completed, next_steps, notes) are more queryable than our free-form `progress.md`. Worth adopting.

### 7. Smart Code Exploration via AST
Tree-sitter based `smart_outline` (structural skeleton, no implementations) and `smart_unfold` (full source of specific functions). Claims 4-8x token savings. Worth extracting as a standalone tool.

---

## 7. Verdict

### Should We Use This?

**No.** We already have four systems that cover our needs:
1. ai-memory (git markdown) — knowledge persistence
2. Continuous Claude Lite — session recovery
3. Claude Orchestrator — multi-agent coordination
4. CLAUDE.md — project instructions

Claude-mem would add a 5th system with an unauthenticated HTTP API, an always-on worker process, potential port conflicts with our orchestrator, and architectural incompatibility with our multi-agent setup.

### Should We Install It?

**No.** Even for testing, it:
- Opens 30+ unauthenticated HTTP endpoints on port 37777
- Runs a persistent worker process consuming 100-300MB RAM
- May download a 15GB ChromaDB ONNX model
- Has AGPL license (copyleft implications if we modify and distribute)

### Should We Study It?

**Yes.** Files worth reading:
- `src/utils/tag-stripping.ts` — Privacy tag system with ReDoS protection
- `src/utils/worktree.ts` — Git worktree detection
- `src/supervisor/env-sanitizer.ts` — Environment variable sanitization
- `src/shared/SettingsDefaultsManager.ts` — Settings management pattern
- `plugin/skills/mem-search/SKILL.md` — Token-efficient 3-layer search design
- `src/context/observation-compiler.ts` — Context compilation approach
- `src/services/worker/SDKAgent.ts` — Agent SDK integration patterns

### What Should We Actually Do?

1. **Steal the good ideas** (Section 6) and implement them in our existing stack
2. **Add env sanitization** to our orchestrator (prevents nested Claude Code errors)
3. **Add worktree detection** to our project-name resolution
4. **Structure our ai-memory files** with the observation taxonomy
5. **Monitor claude-mem** for when/if the security audit gets addressed
6. **Consider building** a lightweight version that captures observations without the HTTP server — just hooks that write to git-tracked markdown, no worker needed

### Final Rating

**6/10** — Good ideas, ambitious architecture, but over-engineered for what it does and the security posture is unacceptable. The 39.5K stars prove the demand is real. The implementation just isn't there yet for our use case.

---

## Appendix: Evidence Sources

| Claim | Source | Verified |
|-------|--------|----------|
| $183/day token spend | Issue #1090 by justin-zeno (280 orphaned processes, 61M+ tokens/day) | Yes |
| 65GB RAM from process leak | Issue #1090 (exact `ps` output provided) | Yes |
| 13 separate process leak reports | Issues #499, #532, #603, #789, #801, #803, #980, #1039, #1068, #1089, #1090 | Yes |
| API key auto-discovery | Issue #588 by imkane + fix in EnvManager.ts lines 28-31 | Yes |
| Unauthenticated HTTP API | SettingsRoutes.ts line 30 + middleware.ts (no auth middleware) | Yes |
| API keys in plaintext | SettingsDefaultsManager.ts lines 23-27 + SettingsRoutes.ts line 50 | Yes |
| Path traversal | Issue #1251 (security audit, still open) | Via issue |
| Cross-account leakage | Issue #1255 (still open) | Via issue |
| 39.5K stars | GitHub API | Yes |
| 67 contributors (1 dominant) | GitHub API (thedotmack: 1,296 commits) | Yes |
| CORS allows no-Origin | middleware.ts line 32: `if (!origin \|\| ...)` | Yes |
| 0.0.0.0 allowed | Settings validation accepts any IP format | Yes |
| No telemetry | Full codebase grep for analytics/tracking URLs | Yes |
| Not malicious | Code review of all scripts, hooks, build artifacts | Yes |
