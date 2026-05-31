# CLAUDE.md — autoresearch

This file provides guidance to AI assistants working in this repository.

## Project Overview

**Autoresearch** is a Claude Code (and OpenCode/Codex) skill that implements Karpathy's autoresearch loop: define a goal + a mechanical metric, then run an autonomous iteration cycle (Plan → Loop → Debug → Fix → Secure → Ship) until the metric improves. It ships 13 slash commands, 9 safety hooks, and cross-platform transform scripts.

- **No build step** — all content is Markdown files
- **Canonical source**: `.claude/` (synced to other platforms via `scripts/transform.sh`)
- **Version**: 2.1.2
- **License**: MIT

## Repository Layout

```
autoresearch/
├── .claude/                             # CANONICAL SOURCE — always edit here first
│   ├── skills/autoresearch/             # Skill package loaded by Claude Code
│   └── commands/autoresearch/           # Slash command definitions
│       └── autoresearch.md              # Top-level /autoresearch command
├── bin/                                 # Executable shims (autoresearch, autoresearch)
├── claude-plugin/                       # Claude Code plugin manifest
├── context7.json                        # Context7 MCP integration config
├── docs/                                # Extended documentation
├── guide/                               # Usage guides and examples
├── plugins/                             # OpenCode / Codex plugin adapters
├── scripts/
│   ├── install.sh                       # Guided installer (Claude/OpenCode/Codex)
│   ├── transform.sh                     # Syncs .claude/ to OpenCode + Codex formats
│   ├── release.sh                       # Release helper
│   ├── score-debug-fix.sh               # Metric-scoring helper
│   └── release.md                       # Release notes template
├── tests/                               # Test scenarios
├── AGENTS.md                            # Extended agent instructions
├── COMPARISON.md                        # Platform comparison
├── CONTEXT.md                           # Context engineering notes
├── CONTRIBUTING.md
└── README.md
```

## Multi-Platform Architecture

The canonical skill lives in `.claude/`. Running `scripts/transform.sh` mirrors it into the corresponding directories for other platforms:

| Platform | Skills Dir | Commands Dir |
|----------|-----------|-------------|
| Claude Code | `~/.claude/skills/autoresearch` | `~/.claude/commands/autoresearch` |
| OpenCode | `~/.config/opencode/skills/autoresearch` | — |
| Codex | `~/.agents/skills/autoresearch` | — |

**Always edit `.claude/` first, then sync:**

```bash
./scripts/transform.sh              # sync to OpenCode + Codex
./scripts/transform.sh --opencode   # OpenCode only
./scripts/transform.sh --codex      # Codex only
```

## The 13 Commands

| Command | Purpose |
|---------|---------|
| `/autoresearch plan` | Define goal + metric + constraints |
| `/autoresearch loop` | Run one full iteration cycle |
| `/autoresearch debug` | Diagnose a failing metric |
| `/autoresearch fix` | Apply a targeted fix |
| `/autoresearch secure` | Security sweep before shipping |
| `/autoresearch ship` | Finalize and prepare for release |
| `/autoresearch score` | Evaluate current metric value |
| `/autoresearch context` | Summarize current loop state |
| `/autoresearch reset` | Clear loop state |
| `/autoresearch compare` | Compare two approaches |
| `/autoresearch bench` | Run a benchmark |
| `/autoresearch report` | Generate a loop summary report |
| `/autoresearch help` | Show available commands |

## Installation

```bash
# Claude Code (global)
./scripts/install.sh --claude --global

# OpenCode (global)
./scripts/install.sh --opencode --global

# Codex
./scripts/install.sh --codex --global

# Symlink for live development (changes reflected immediately)
ln -s $(pwd)/.claude/skills/autoresearch ~/.claude/skills/autoresearch
ln -s $(pwd)/.claude/commands/autoresearch ~/.claude/commands/autoresearch
ln -s $(pwd)/.claude/commands/autoresearch.md ~/.claude/commands/autoresearch.md
```

## Development Workflow

### Adding a New Command

1. Create `autoresearch/` command spec file under `.claude/commands/autoresearch/`
2. Run `scripts/transform.sh` to sync across platforms
3. Update the command table in `README.md` and this file
4. Test the command in a real Claude Code session

### Modifying the Skill

1. Edit files under `.claude/skills/autoresearch/`
2. Run `scripts/transform.sh` to propagate changes
3. Test under realistic workload scenarios (not just happy-path)

### Editing Safety Hooks

The 9 safety hooks prevent destructive loop actions. They live in the skill's hook definitions. When editing hooks:
- Never remove a hook without a documented replacement
- Hooks must be idempotent — the loop may invoke them multiple times
- Test that the hook fires correctly via `scripts/score-debug-fix.sh`

## Key Conventions

- **`.claude/` is authoritative**: never edit the synced copies in `plugins/` directly — they are overwritten by `transform.sh`
- **Metric first**: every loop session must define a concrete, mechanical metric before the loop starts; refuse to loop without one
- **95% token reduction goal**: commands are designed to be terse invocations — do not expand the command bodies with prose that inflates token usage
- **Safety before speed**: the 9 hooks exist to prevent the loop from breaking working code; they run even when the user requests "go fast"
- **Cross-platform parity**: changes to `.claude/` that are platform-specific must be documented in `COMPARISON.md`
