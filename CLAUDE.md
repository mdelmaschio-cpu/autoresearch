# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

**Autoresearch** is a Claude Code / OpenCode / OpenAI Codex skill that turns any AI coding assistant into an autonomous improvement engine. Based on Karpathy's autoresearch pattern: set a goal + mechanical metric → the agent modifies, verifies, keeps/discards, and iterates until done.

v2.1.x uses a thin 41-line routing skill + 13 self-contained command files (~5–8K tokens each), replacing a monolithic 813-line SKILL.md that used ~100K tokens per invocation — a 95% token reduction.

## Repository Layout

```
autoresearch/
├── claude-plugin/                     # Claude Code plugin (primary)
│   ├── .claude-plugin/plugin.json     # Plugin manifest
│   ├── commands/autoresearch.md       # Main routing command
│   └── hooks/
│       ├── hooks.json                 # Hook definitions
│       ├── dangerous-cmd-block.cjs    # Blocks rm -rf, git push --force, etc.
│       ├── dev-rules-reminder.cjs     # Injects constraints before tool use
│       ├── iteration-context.cjs      # Maintains loop state across iterations
│       ├── privacy-block.cjs          # Blocks leaking API keys / secrets
│       ├── scout-block.cjs            # Blocks unauthorized external calls
│       └── node-hook-runner.sh        # Hook runner shim
├── .claude/
│   └── commands/autoresearch.md       # Local Claude Code commands
├── .opencode/
│   └── commands/                      # OpenCode equivalent commands
├── .agents/                           # Codex plugin manifest
├── scripts/                           # Utility scripts
├── tests/                             # pytest test suite
├── docs/                              # Documentation
├── guide/                             # User guides
├── bin/autoresearch                   # CLI entry point
├── AGENTS.md                          # Codex-compatible agent definitions
├── CONTEXT.md                         # Session context file
├── COMPARISON.md                      # Autoresearch vs alternatives
└── README.md
```

## Commands (13 Total)

| Command | Purpose |
|---------|---------|
| `/autoresearch:plan` | Define goal, metric, scope — creates the loop spec |
| `/autoresearch` | Main loop: modify → verify → keep/discard |
| `/autoresearch:improve` | Iterative improvement on a metric |
| `/autoresearch:debug` | Root-cause tracing + bug hunting |
| `/autoresearch:fix` | Error repair with rollback on regression |
| `/autoresearch:security` | STRIDE + OWASP security sweep |
| `/autoresearch:ship` | Stage + deploy + release |
| `/autoresearch:probe` | Requirements elicitation |
| `/autoresearch:scenario` | Edge case generation |
| `/autoresearch:predict` | 5-expert swarm forecasting |
| `/autoresearch:learn` | Doc generation and knowledge extraction |
| `/autoresearch:reason` | Debate → converge on a decision |
| `/autoresearch:evals` | Eval analysis and results review |

## The 9 Safety Hooks

All hooks live in `claude-plugin/hooks/` and fire automatically during Claude Code sessions:

| Hook | What It Blocks |
|------|---------------|
| `dangerous-cmd-block` | `rm -rf`, `git push --force`, destructive shell commands |
| `dev-rules-reminder` | Runs before tool use to inject iteration constraints |
| `iteration-context` | Maintains loop state (what was tried, what worked) |
| `privacy-block` | API keys, `.env` contents, secrets leaking into output |
| `scout-block` | Unauthorized outbound network calls |

## Installation Methods

**Claude Code (plugin):**
```bash
claude plugin install uditgoenka/autoresearch
```

**OpenCode:**
```bash
opencode plugin install uditgoenka/autoresearch
```

**Manual (Claude Code):**
```bash
cp claude-plugin/commands/autoresearch.md ~/.claude/commands/
cp -r claude-plugin/hooks/ ~/.claude/hooks/
```

## Core Loop Pattern

```
LOOP (N iterations or until metric goal met):
  1. Review current state + git history + results log
  2. Pick the next change (based on what worked, what failed)
  3. Implement the change
  4. Run verification (tests, benchmarks, linters)
  5. If metric improved → git commit and keep
  6. If metric regressed → git reset and discard
  7. Log result (what was tried, outcome, delta)
```

The loop requires three things: a **goal** (what you want), a **metric** (a number you can measure), and a **scope** (what files/directories are in bounds). Set these with `/autoresearch:plan` before running the main loop.

## Testing

```bash
# Run tests
pytest tests/

# Run with verbose output
pytest tests/ -v
```

## Key Conventions

- **Hooks are Node.js CJS modules** — do not convert to ESM; the hook runner is a bash shim that invokes Node
- **Commands are self-contained** — each command file is independently loadable; never import state from other command files
- **The routing command is minimal** — `commands/autoresearch.md` dispatches; it does not implement logic itself
- **Git is memory** — the loop uses `git log`, `git diff`, and `git commit`/`git reset` as its primary state store; do not introduce external state files unless there is a strong reason
- **Scope is enforced by hooks** — the `scout-block` and `dangerous-cmd-block` hooks are safety rails; do not weaken them in edits
- **95% token reduction is a design goal** — keep each command file under ~150 lines; split rather than grow
