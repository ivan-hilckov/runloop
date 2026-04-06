# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**runloop** — personal Claude Code plugin with skills, agents, and hooks. Distributed as a Claude Code plugin via `.claude-plugin/plugin.json`.

## Architecture

```
.claude/
  skills/              # local skills for plugin development (rl-create, rl-release)
.claude-plugin/
  plugin.json          # plugin manifest (name, version, author)
skills/                # published skills — auto-discovered by SKILL.md in subdirectories
reference/             # shared reference files (commit-convention, status-protocol, artifact-format)
hooks/                 # hooks — auto-discovered by hooks.json
```

Components (`skills/`) live in the repo root, NOT inside `.claude-plugin/`.

## Plugin System

- **Skills** (`skills/<name>/SKILL.md`): model-invoked, activated by `description` in YAML frontmatter
- **Namespace**: all components available as `/runloop:<name>` after installation

## Testing locally

```bash
claude --plugin-dir .
```

## Conventions

- Files and directories: kebab-case
- Versioning: semver in `plugin.json` (source of truth)
- SKILL.md frontmatter: `name` (identifier), `description` (when to activate)

## Implemented skills

- `/dive` — research codebase, create GitHub Issue, write adaptive implementation plan
- `/deep` — execute plan via parallel subagents, commit in parts, verify
- `/done` — code review, manual QA, push, create PR

## Local skills (development)

- `/rl-create` — skill factory: analysis, design, implementation, validation, integration
- `/rl-release` — plugin publishing: quality checks, version bump, tag, push, GitHub release
