# runloop

Personal Claude Code plugin: three skills that cover the full development cycle.

## Skills

| Skill | What it does |
|-------|-------------|
| `/runloop:dive` | Research the codebase, create a GitHub Issue, write an implementation plan |
| `/runloop:deep` | Execute the plan via parallel subagents, commit in parts, verify |
| `/runloop:done` | Code review, manual QA, push, create PR |

## Install

```bash
claude plugin add ivan-hilckov/runloop
```

## Local development

Run Claude Code with the plugin loaded from the local directory:

```bash
claude --plugin-dir .
```

Then invoke any skill:

```
/runloop:dive
/runloop:deep <slug>
/runloop:done <slug>
```

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [GitHub CLI](https://cli.github.com/) (`gh`) — authenticated, for issue/PR creation

## License

MIT
