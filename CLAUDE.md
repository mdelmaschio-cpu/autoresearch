# CLAUDE.md — Autoresearch Codebase Guide

This file provides AI assistants with comprehensive context about the Autoresearch repository: what it is, how it's structured, how the core loop works, how to run and test it, and the conventions to follow when contributing.

---

## Overview

Autoresearch is an autonomous improvement engine built on top of AI coding agents (Claude Code, OpenCode, OpenAI Codex). It generalizes [Karpathy's autoresearch](https://github.com/karpathy/autoresearch) — a 630-line Python script that ran 100 ML experiments per night — into a multi-domain skill system that works on code, content, marketing, DevOps, sales, or any other domain with a measurable metric.

**Core philosophy:** Set a GOAL, define a METRIC, constrain SCOPE, let the agent LOOP — modify → verify → keep/discard → repeat. Every improvement stacks. Every failure auto-reverts. Git is memory.

**Current version:** 2.1.2

**Supported agents:**
- Claude Code — commands via `/autoresearch` and `/autoresearch:<subcommand>`
- OpenCode — commands via `/autoresearch_<subcommand>` (underscore naming)
- OpenAI Codex — commands via `$autoresearch <subcommand>` mention syntax

---

## Repository Structure

```
autoresearch/
├── .claude/                          <- CANONICAL SOURCE — edit here first
│   ├── commands/
│   │   ├── autoresearch.md           <- Core loop command (~110 lines, self-contained)
│   │   └── autoresearch/             <- 12 subcommand files (each self-contained)
│   │       ├── plan.md
│   │       ├── debug.md
│   │       ├── fix.md
│   │       ├── security.md
│   │       ├── ship.md
│   │       ├── scenario.md
│   │       ├── predict.md
│   │       ├── learn.md
│   │       ├── reason.md
│   │       ├── improve.md
│   │       ├── probe.md
│   │       └── evals.md
│   ├── skills/autoresearch/
│   │   ├── SKILL.md                  <- Thin routing table (41 lines)
│   │   └── references/
│   │       ├── security-checklist.md <- STRIDE + OWASP checklist
│   │       ├── predict-personas.md   <- 5 expert personas
│   │       └── reason-judge-protocol.md <- Adversarial refinement protocol
│   └── hooks/autoresearch/           <- 9 safety hooks (Node.js .cjs files)
├── .opencode/                        <- OpenCode port (generated via transform.sh)
│   ├── skills/autoresearch/
│   └── commands/                     <- 13 command files (autoresearch_*.md)
├── .agents/                          <- Codex port (generated via transform.sh)
│   └── skills/autoresearch/
├── claude-plugin/                    <- Distribution package for Claude Code plugin install
│   ├── skills/autoresearch/
│   └── commands/
├── plugins/                          <- Codex plugin metadata
│   └── openai.yaml
├── bin/
│   └── autoresearch                  <- Convenience wrapper CLI for Codex
├── scripts/
│   ├── install.sh                    <- Guided installer (3 platforms)
│   ├── transform.sh                  <- .claude/ -> .opencode/ + .agents/ sync
│   ├── release.sh                    <- Release automation
│   ├── release.md                    <- Release checklist
│   └── score-debug-fix.sh            <- Scoring utility for debug/fix runs
├── guide/                            <- Guides — one per command + advanced patterns
├── docs/                             <- Project docs (architecture, changelog, standards)
├── tests/                            <- Hook test suite
│   └── test-hooks.sh
├── context7.json                     <- Context7 integration config
├── AGENTS.md                         <- Agent-portable entry point (drop in any project)
├── COMPARISON.md                     <- Karpathy's vs Claude Autoresearch comparison
├── CONTEXT.md                        <- Domain glossary and concept definitions
├── CONTRIBUTING.md                   <- Contribution guide
└── README.md                         <- Full user-facing documentation
```

---

## Key Files & Directories

### Canonical Source: `.claude/`

All editing starts here. The `.opencode/` and `.agents/` directories are **generated** from `.claude/` by running `scripts/transform.sh`. Never edit generated files directly.

| File | Purpose |
|------|---------|
| `.claude/skills/autoresearch/SKILL.md` | Thin 41-line routing table: subcommand list, default iteration counts, universal flags. Loaded once per session. |
| `.claude/commands/autoresearch.md` | Core loop command — self-contained, ~110 lines. Implements the modify→verify→keep/discard cycle. |
| `.claude/commands/autoresearch/*.md` | One file per subcommand. Each is fully self-contained with YAML frontmatter, argument parsing, loop logic, and output spec. |
| `.claude/skills/autoresearch/references/` | Shared reference files loaded on-demand by specific commands. Not loaded unless the relevant command is invoked. |
| `.claude/hooks/autoresearch/` | 9 Node.js `.cjs` hook files that fire automatically on Claude Code events (PreToolUse, SessionStart, SessionEnd, etc.). |

### Distribution Packages

| Directory | Purpose |
|-----------|--------|
| `claude-plugin/` | Synced from `.claude/` during release. Used when installing via `/plugin marketplace add`. Do not edit directly. |
| `.opencode/` | Generated port for OpenCode. Generated by `scripts/transform.sh`. |
| `.agents/` | Generated port for Codex. Generated by `scripts/transform.sh`. |

### Scripts

| Script | Purpose |
|--------|---------|
| `scripts/install.sh` | Interactive guided installer. Flags: `--claude`, `--opencode`, `--codex`, `--global`. |
| `scripts/transform.sh` | Syncs `.claude/` to `.opencode/` and `.agents/`. Run after every change to `.claude/`. Flags: `--opencode`, `--codex` (default: both). |
| `scripts/release.sh` | Automates version bumps, tagging, and distribution sync. Usage: `./scripts/release.sh 2.2.0 --title "Feature Name"`. |
| `scripts/score-debug-fix.sh` | Scoring helper for evaluating debug/fix run quality. |

### AGENTS.md

`AGENTS.md` is a portable drop-in file designed to be copied to any project root so that any AI agent (not just Claude Code) can immediately use Autoresearch. It contains the full command surface, configuration contract, quick-start examples, and agent-specific invocation notes.

### CONTEXT.md

Domain glossary. Defines precise meanings for terms like Constraint, Finding, Hypothesis, Scenario, Insight, ICP, Guard, Saturation, Chain, Terminal Emitter, and loop shapes (metric loop, saturation loop, hypothesis loop, refinement loop, exploration loop, one-shot). Read this before modifying any loop protocol.

---

## How It Works

### The Core Loop

```
SETUP (one-time):
  1. Read all in-scope files to understand current state
  2. Extract or ask for: Goal, Scope, Metric, Verify command, Direction
  3. Run Verify on current state -> establish baseline (iteration #0)
  4. Log baseline to TSV results file
  5. Confirm config, begin loop

LOOP (N iterations or until goal met):
  1. Review git history + results TSV + current state
  2. Pick next change (based on what worked, what failed, what's untried)
  3. Make ONE focused change
  4. Git commit (before verification, with "experiment:" prefix)
  5. Run Verify command -> capture metric
  6. If improved -> keep. If worse -> git revert. If crashed -> fix or skip.
  7. If Guard defined -> run Guard; if Guard fails -> revert regardless of metric
  8. Log result to TSV (iteration, commit, metric, delta, status, description)
  9. Repeat
```

### 8 Critical Rules

1. **Bounded by default** — every command has a default iteration count; unlimited is opt-in via `Iterations: unlimited`
2. **Read before write** — understand full context before modifying
3. **One change per iteration** — atomic changes; if it breaks, you know why
4. **Mechanical verification only** — no subjective "looks good"; use metrics
5. **Automatic rollback** — failed changes revert instantly via `git revert`
6. **Simplicity wins** — equal results + less code = keep
7. **Git is memory** — experiments committed with `experiment:` prefix; agent reads `git log` + `git diff` before each iteration
8. **When stuck, think harder** — re-read, combine near-misses, try radical changes

### Configuration Fields

| Field | Required | Description |
|-------|----------|-------------|
| `Goal` | Yes | Plain-language statement of what to achieve |
| `Scope` | Yes | Glob patterns for files the agent may modify |
| `Metric` | Yes | What number to optimize (with unit and direction) |
| `Verify` | Yes | Shell command that outputs the metric value |
| `Guard` | No | Safety command that must always pass (prevents regressions) |
| `Iterations` | No | Stop after N iterations (default varies by command; `unlimited` = no cap) |
| `Direction` | No | `higher` or `lower` — which direction is improvement |

### Results TSV Format

Every iteration is appended to a `*-results.tsv` file:

```tsv
iteration  commit   metric  delta   status    description
0          a1b2c3d  85.2    0.0     baseline  initial state
1          b2c3d4e  87.1    +1.9    keep      add tests for auth edge cases
2          -        86.5    -0.6    discard   refactor test helpers (broke 2 tests)
3          c3d4e5f  88.3    +1.2    keep      add error handling tests
```

The first line is a TSV comment indicating metric direction (`# higher_is_better` or `# lower_is_better`).

### Handoff & Chaining

Commands that emit a `handoff.json` file (plan, probe, reason, improve) can be chained into downstream commands. When `--chain` is used, the downstream command reads `handoff.json` automatically and uses the upstream Goal/Scope/Metric/Verify config without re-prompting.

Example: `/autoresearch:probe --chain plan,autoresearch` runs probe → plan → core loop, passing config forward at each step.

---

## All Commands

| Command | Default Iterations | Purpose |
|---------|-------------------|---------|
| `/autoresearch` | 25 | Core iterate loop: modify → verify → keep/discard |
| `/autoresearch:plan` | one-shot | Convert goal into validated config with dry-run verification |
| `/autoresearch:debug` | 15 | Hunt bugs via falsifiable hypothesis iteration |
| `/autoresearch:fix` | 20 | Crush errors one-by-one to zero |
| `/autoresearch:security` | 15 | STRIDE + OWASP audit with red-team personas |
| `/autoresearch:ship` | linear phases | Ship through 8 phases with domain-specific checklists |
| `/autoresearch:scenario` | 20 | Generate edge cases across 12 dimensions |
| `/autoresearch:predict` | one-shot | 5 expert personas debate your code |
| `/autoresearch:learn` | 10 | Autonomous documentation engine |
| `/autoresearch:reason` | 8 | Adversarial refinement with blind judge panel |
| `/autoresearch:probe` | 15 | 8 personas interrogate requirements to saturation |
| `/autoresearch:improve` | 15 | Research ICP challenges, rank improvements, generate PRDs |
| `/autoresearch:evals` | one-shot | Analyze TSV results: trends, plateaus, convergence signals |

### Loop Shapes (from CONTEXT.md)

| Shape | Commands | Pattern |
|-------|----------|---------|
| Metric loop | core, fix | commit → verify metric → keep/discard based on direction |
| Saturation loop | probe, improve | iterate until net-new output drops below threshold for N consecutive rounds |
| Hypothesis loop | debug, security | form hypothesis → investigate → classify → repeat |
| Refinement loop | reason | generate candidates → critique → judge → converge |
| Exploration loop | scenario, learn | generate → classify → check coverage/saturation |
| One-shot | plan, predict, evals, ship | No iteration loop — phased pipeline or single-pass analysis |

---

## Safety Hooks System

The repository ships 9 Claude Code hooks (Node.js `.cjs` files in `.claude/hooks/autoresearch/`) that fire automatically on every Claude Code session — not just during autoresearch commands.

| Hook | Event | What it does |
|------|-------|--------------|
| `scout-block` | PreToolUse | Blocks `node_modules/`, `.git/`, `__pycache__/`, etc. from filling context |
| `privacy-block` | PreToolUse | Blocks `.env`, SSH keys, credentials from being read |
| `dangerous-cmd-block` | PreToolUse | Blocks force-push, `rm -rf`, `git reset --hard` |
| `iteration-context` | UserPromptSubmit | Injects recent TSV iteration data after context compaction |
| `subagent-context` | SubagentStart | Gives subagents awareness of active loop state |
| `dev-rules-reminder` | UserPromptSubmit | Re-injects plan path and code standards after compaction |
| `simplify-gate` | UserPromptSubmit | Warns at 400 LOC, blocks at 800 LOC before shipping |
| `session-init` | SessionStart | Sets up project context at session start |
| `stop-notify` | SessionEnd | Terminal notification + optional webhook on session end |

**Hook rules (critical for hook development):**
- Always wrap in try/catch and exit 0 on error (fail-open)
- Never use `console.log` — corrupts stdout JSON. Use `process.stderr.write()` for debug output
- No external npm dependencies — pure Node.js builtins only (exception: vendored `lib/ignore.cjs`)
- Exit codes: `0` = allow/inject, `2` = block. No other exit codes are valid
- Session state: use `/tmp/ar-session-{hash}.json` via `loadSessionState()` / `saveSessionState()`

**Disable a hook:**
```bash
export AR_DISABLE_SCOUT_BLOCK=1
export AR_DISABLE_PRIVACY_BLOCK=1
# etc. — pattern: AR_DISABLE_<HOOK_NAME_UPPERCASE_WITH_UNDERSCORES>=1
```

**Optional webhook for session-end notification:**
```bash
export AR_NOTIFY_WEBHOOK=https://hooks.slack.com/services/...
```

**Custom blocked paths:** Create a `.ckignore` file (gitignore syntax) at the project root.

---

## Development Workflow

### Setup for Development

```bash
# Clone
git clone https://github.com/uditgoenka/autoresearch.git
cd autoresearch

# Symlink for live editing (recommended — changes are immediately active)
ln -s $(pwd)/.claude/skills/autoresearch ~/.claude/skills/autoresearch
ln -s $(pwd)/.claude/commands/autoresearch ~/.claude/commands/autoresearch
ln -s $(pwd)/.claude/commands/autoresearch.md ~/.claude/commands/autoresearch.md

# Or install via guided installer
./scripts/install.sh --claude --global
```

### The Edit → Sync → Test Cycle

1. **Edit** files in `.claude/` (canonical source)
2. **Sync** to other platforms: `./scripts/transform.sh`
3. **Test** by opening Claude Code in a real project and invoking the command

Never edit `.opencode/`, `.agents/`, or `claude-plugin/` directly — these are generated.

### Adding a New Subcommand

1. Create `.claude/commands/autoresearch/<yourcommand>.md`
   - Include YAML frontmatter: `name`, `description`, `argument-hint`
   - Include: argument parsing, setup gate, loop/phases, output spec, chain handoff
   - Target length: 80–120 lines (self-contained)
2. Register in `.claude/skills/autoresearch/SKILL.md` (add one row to the subcommands table)
3. Create `references/<name>.md` only if shared by 3+ commands; otherwise keep logic in the command file
4. Run `./scripts/transform.sh` to sync to OpenCode and Codex
5. Update: `README.md` (commands table), `guide/` (new guide file), `COMPARISON.md` (subcommand count)

### Adding a New Hook

1. Create `.claude/hooks/autoresearch/<name>.cjs`
2. Use the shared library: `require('./lib/ar-hook-utils.cjs')`
3. Follow the fail-open pattern (try/catch, exit 0 on error)
4. Register in `hooks.json` under the correct event
5. Run `./scripts/transform.sh` to update plugin distribution
6. Run `bash tests/test-hooks.sh` to verify

### Multi-Platform Sync

```bash
./scripts/transform.sh              # sync to both OpenCode + Codex
./scripts/transform.sh --opencode   # OpenCode only
./scripts/transform.sh --codex      # Codex only
```

---

## Running & Testing

### Running Autoresearch in a Project

**Basic loop:**
```
/autoresearch
Goal: Increase test coverage from 72% to 90%
Scope: src/**/*.test.ts, src/**/*.ts
Metric: coverage % (higher is better)
Verify: npm test -- --coverage | grep "All files"
Iterations: 25
```

**Don't know the metric? Use plan:**
```
/autoresearch:plan
Goal: Make the API respond faster
```

**Hunt bugs:**
```
/autoresearch:debug
Scope: src/api/**/*.ts
Symptom: API returns 500 on POST /users
Iterations: 15
```

**Fix all errors automatically:**
```
/autoresearch:fix
```
(Auto-detects broken tests/types/lint/build, stops when error count hits zero.)

**Security audit:**
```
/autoresearch:security
Iterations: 15
```

**Analyze past run results:**
```
/autoresearch:evals
/autoresearch:evals --file coverage-results.tsv
```

**Inline evals during a run (checkpoint every 10 iterations):**
```
/autoresearch
Goal: Reduce bundle size below 200kb
Iterations: 30
--evals-interval 10
```

### Testing (Hooks)

Autoresearch itself has no automated tests for the Markdown command files — testing means using them in a real project. However, hooks have a test suite:

```bash
# Syntax check a single hook
node --check .claude/hooks/autoresearch/my-hook.cjs

# Manual test via stdin
echo '{"tool_name":"Read","tool_input":{"file_path":"test.txt"}}' | node .claude/hooks/autoresearch/my-hook.cjs
echo "Exit code: $?"

# Full hook test suite
bash tests/test-hooks.sh
```

**Testing command changes manually:**
1. Symlink your working tree (see Development Workflow)
2. Open Claude Code in a real project
3. Invoke the changed command
4. Verify behavior matches intent
5. Try edge cases: wrong metric, zero files in scope, Guard that always fails

### Installation (for users)

**Claude Code — plugin (recommended):**
```bash
npx skills add uditgoenka/autoresearch
# or:
# /plugin marketplace add uditgoenka/autoresearch
# /plugin install autoresearch@autoresearch
```
Restart session after install.

**Claude Code — manual copy:**
```bash
cp -r autoresearch/.claude/skills/autoresearch ~/.claude/skills/autoresearch
cp -r autoresearch/.claude/commands/autoresearch ~/.claude/commands/autoresearch
cp autoresearch/.claude/commands/autoresearch.md ~/.claude/commands/autoresearch.md
```

**Claude Code / OpenCode / Codex — guided installer:**
```bash
./scripts/install.sh --claude --global
./scripts/install.sh --opencode --global
./scripts/install.sh --codex --global
```

---

## Conventions

### Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | When to use |
|--------|-------------|
| `feat:` | New feature or subcommand |
| `fix:` | Bug fix |
| `docs:` | Documentation-only changes |
| `refactor:` | Restructuring without behavior change |
| `chore:` | Maintenance, version bumps |

Experiment commits (made by the autoresearch loop itself) use the `experiment:` prefix.

### Pull Request Guidelines

- One PR = one feature. Do not bundle unrelated changes.
- Branch from `master`. Target `master` as base.
- Always run `./scripts/transform.sh` after any changes to `.claude/`.
- Update docs as needed: README.md, guide/, COMPARISON.md.
- Do not bump the version — maintainers handle this via `scripts/release.sh`.

### File Size Targets

- Core loop command: ~110 lines
- Subcommand files: 80–120 lines each (self-contained)
- SKILL.md routing table: ~41 lines
- Reference files: as long as needed, loaded on-demand only

### What NOT to Do

- Do not edit `.opencode/`, `.agents/`, or `claude-plugin/` directly — they are generated
- Do not add `console.log` in hook files — it corrupts stdout JSON and breaks Claude Code
- Do not add external npm dependencies to hook files
- Do not create reference files for logic used by only one command — keep it in the command file
- Do not bump the version in PRs — maintainers handle releases
- Do not submit reformatting or whitespace-only PRs

### Code Standards

Hooks follow a strict pattern enforced by the simplify-gate hook (warns at 400 LOC, blocks at 800 LOC):

```js
'use strict';
const { isEnabled, safeParseStdin, log, block, allow, inject } = require('./lib/ar-hook-utils.cjs');
try {
  if (!isEnabled('hook-name')) process.exit(0);
  const stdin = safeParseStdin();
  if (!stdin) process.exit(0);
  // ... hook logic ...
  process.exit(0);
} catch {
  process.exit(0); // fail-open
}
```

---

## Domain Glossary

Key terms (full definitions in `CONTEXT.md`):

| Term | Definition |
|------|------------|
| **Constraint** | Requirement extracted by probe. Things the product MUST NOT violate. |
| **Finding** | Code-derived observation from expert personas or STRIDE/OWASP analysis. Describes current state. |
| **Hypothesis** | Falsifiable claim about a bug's root cause. Used by debug. |
| **Scenario** | Edge case generated across 12 dimensions. Used by scenario command. |
| **Insight** | Externally-researched improvement opportunity. Originates from market/user/competitive data. |
| **ICP** | Ideal Customer Profile. Used by improve to filter and prioritize insights. |
| **Guard** | Optional safety command (e.g., `npm test`) that must pass for a "keep" decision. |
| **Chain** | Sequential handoff between subcommands via `handoff.json`. |
| **Terminal emitter** | A command whose output goes to humans or external tools, not back into autoresearch. |
| **Saturation** | Loop state where net-new output drops below threshold for N consecutive rounds — signal to stop. |
| **Metric direction** | `higher_is_better` or `lower_is_better`. Written as TSV comment on line 1 of results file. |
