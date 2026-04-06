# Dive / Deep / Done — Design Spec

Three skills for the runloop plugin that cover the full development cycle: research and planning, implementation, and delivery.

## Decisions

| Question | Decision |
|----------|----------|
| State transfer between skills | Artifacts in `docs/ai/<slug>/` |
| Issue creation | GitHub Issues; user writes the body, dive creates it |
| Plan depth | Adaptive: flat list for simple tasks, DAG for complex |
| Manual QA in done | Describe how to test, wait for "good" or problem report |
| Infrastructure | Self-contained — no dependency on sp plugin |
| Language | Russian instructions in SKILL.md/agents; English in commits and artifacts |

## Architecture

Approach B: lightweight orchestrators with shared reference files.

### File Layout

```
runloop/main/
├── reference/                        # shared across all skills
│   ├── commit-convention.md          # TICKET type(SLUG): description
│   ├── status-protocol.md            # DONE, BLOCKED, NEEDS_CONTEXT, DONE_WITH_CONCERNS
│   └── artifact-format.md            # docs/ai/<slug>/ structure and naming
│
├── skills/
│   ├── dive/
│   │   ├── SKILL.md                  # orchestrator: explore → issue → plan
│   │   └── agents/
│   │       ├── explore-agent.md      # codebase researcher (sonnet)
│   │       ├── log-writer.md         # writes exploration log (haiku)
│   │       └── plan-agent.md         # adaptive planner (sonnet)
│   │
│   ├── deep/
│   │   ├── SKILL.md                  # orchestrator: execute → verify → commit
│   │   └── agents/
│   │       ├── task-executor.md      # implements tasks (sonnet, escalates to opus)
│   │       └── reviewer.md           # spec + quality review (sonnet)
│   │
│   └── done/
│       ├── SKILL.md                  # orchestrator: review → QA → push → PR
│       └── agents/
│           ├── code-reviewer.md      # code review with scored issues (sonnet)
│           ├── issue-fixer.md        # fixes review/QA issues (sonnet)
│           └── pr-agent.md           # push and PR creation (haiku)
```

### Artifacts

Each skill reads and writes files in the target project:

```
<project>/docs/ai/<slug>/
├── <slug>-exploration.md     # dive: full Q&A log
├── <slug>-task.md            # dive: issue body + link
├── <slug>-plan.md            # dive: implementation plan
├── <slug>-report.md          # deep: execution report
└── <slug>-review.md          # done: code review report
```

### Model Selection

| Role | Model | Escalation |
|------|-------|------------|
| Data collection, log writing, push/PR | haiku | — |
| Research, analysis, planning, review | sonnet | — |
| Implementation (task-executor) | sonnet | opus on NEEDS_CONTEXT retry |

---

## Skill: dive

**Purpose.** Research the codebase, create a GitHub Issue, write an implementation plan.

**Trigger phrases.** "dive", "исследуй", "разберись", "новая задача", "создай issue", "что нужно сделать".

### Phases

```
1. Init      → parse $ARGUMENTS, initialize state
2. Explore   → user-driven Q&A loop with explore-agent
3. Issue     → user formulates task, GitHub Issue created
4. Plan      → adaptive planning (flat or DAG)
5. Complete  → summary, suggest /runloop:deep
```

### Phase 1 — Init

If `$ARGUMENTS` is empty, ask via AskUserQuestion: "Что хочешь исследовать?"

Initialize:
- `EXPLORATION_SUMMARY` = "" (cumulative key findings)
- `QA_LOG` = [] (full Q&A records)
- `ITERATION` = 0

Read `agents/explore-agent.md` once; reuse in all loop iterations.

### Phase 2 — Explore (loop)

Repeat until user exits:

**2a. Prompt enrichment.** Build prompt for agent: topic (first question), current question, `EXPLORATION_SUMMARY`.

**2b. Dispatch explore-agent (sonnet).** Returns structured output: ANSWER, DETAILS, KEY_FILES, SUMMARY.

**2c. Show result.** Display ANSWER and DETAILS to user.

**2d. Update state.** Append SUMMARY to `EXPLORATION_SUMMARY`. Append full record to `QA_LOG`:

```
Q: <user question>
A: <ANSWER + DETAILS>
KEY_FILES: <list with file:line>
```

Increment `ITERATION`.

**2e. Next step.** AskUserQuestion:
- "Задать ещё вопрос"
- "Создать issue на основе исследования" → Phase 3
- "Сохранить лог и завершить" → dispatch log-writer, end skill

**2f. Long session warning.** At 20+ questions, warn and recommend saving.

### Phase 3 — Issue

1. Show numbered list of topics from `QA_LOG`.
2. AskUserQuestion: "Какие вопросы взять как контекст? Опиши задачу."
3. User describes the task and selects relevant Q&A entries.
4. Propose 2–3 slug variants based on topic (kebab-case, English, max 40 chars, prefix `dive-`). Add "Other" for custom input.
5. Dispatch `log-writer` (haiku) → writes `docs/ai/<slug>/<slug>-exploration.md`.
6. Create GitHub Issue: `gh issue create --title "<title>" --body "<user text + link to exploration log>"`.
7. Save issue reference to `docs/ai/<slug>/<slug>-task.md`.
8. AskUserQuestion: "Составить план реализации?" / "Завершить".

### Phase 4 — Plan (adaptive)

1. Dispatch `plan-agent` (sonnet) with: issue body, exploration log, codebase context.
2. Agent assesses complexity:
   - **Simple** (1–3 files, no architectural decisions) → flat task list, no DAG.
   - **Complex** (4+ files, dependencies between tasks) → DAG with depends_on, file intersection matrix, routing mode.
3. Show plan to user. AskUserQuestion: "Ок" / "Поправить" / "Отменить".
4. Write `docs/ai/<slug>/<slug>-plan.md`.
5. Commit artifacts: `TICKET docs(SLUG): add exploration and plan`.

### Phase 5 — Complete

```
Готово:
- Exploration: docs/ai/<SLUG>/<SLUG>-exploration.md
- Issue: #<NUMBER>
- Plan: docs/ai/<SLUG>/<SLUG>-plan.md

→ /runloop:deep <SLUG>  (Recommended)
→ Завершить
```

---

## Skill: deep

**Purpose.** Execute the plan: write code through parallel subagents, commit in parts, verify.

**Trigger phrases.** "deep", "выполни", "реализуй", "напиши код", "execute", "implement".

### Phases

```
1. Parse     → load plan, build task list
2. Execute   → parallel/sequential dispatch of task-executor
3. Verify    → lint, types, tests, build — auto-fix once
4. Complete  → write report, suggest /runloop:done
```

### Phase 1 — Parse

- `$ARGUMENTS` = slug or path to plan file.
- If empty → find latest `docs/ai/*/plan.md` by date.
- Read plan, extract tasks.
- Create TodoWrite checklist — one task = one todo item.
- Read `agents/task-executor.md` and `agents/reviewer.md` once.

### Phase 2 — Execute

**Grouping.** Tasks with no file intersections and no depends_on → parallel dispatch. Tasks with dependencies → sequential.

**Dispatch task-executor (sonnet).** Input: WHAT, HOW, FILES, CONTEXT, CONSTRAINTS, VERIFY. Agent writes code, runs VERIFY steps. Returns: STATUS, FILES_CHANGED, COMMITS.

**Status handling:**
- `DONE` → commit per commit-convention, mark todo complete.
- `DONE_WITH_CONCERNS` → dispatch reviewer (sonnet), max 2 iterations → commit.
- `BLOCKED` → skip dependent tasks, continue independent ones.
- `NEEDS_CONTEXT` → 1 retry with expanded context + escalate to opus.

**Commits.** Each completed task or group gets its own commit: `TICKET type(SLUG): description`.

### Phase 3 — Verify

1. Run validation: lint → type-check → test → build (project-dependent).
2. On failure → 1 auto-fix attempt via task-executor.
3. Commit fixes: `TICKET fix(SLUG): fix <description>`.
4. Unresolvable errors → record in report, do not block.

### Phase 4 — Complete

1. Write `docs/ai/<slug>/<slug>-report.md` (all task statuses, changed files, commits).
2. Commit report: `TICKET docs(SLUG): add execution report`.
3. Output:

```
Выполнено: N/M задач
Report: docs/ai/<SLUG>/<SLUG>-report.md

→ /runloop:done <SLUG>  (Recommended)
→ Завершить
```

---

## Skill: done

**Purpose.** Code review, manual QA, push, and PR creation.

**Trigger phrases.** "done", "ревью", "review", "проверь", "push", "pr", "готово", "отправь".

### Phases

```
1. Parse      → load context: report, plan, diff
2. Review     → automated code review + fix selected issues
3. QA         → describe how to test, wait for user feedback
4. Publish    → push + PR creation
5. Complete   → PR link, summary
```

### Phase 1 — Parse

- `$ARGUMENTS` = slug or path to report.
- If empty → find latest `docs/ai/*/report.md`.
- Collect context: report, plan, diff from main (`git diff main...HEAD`).
- Determine SLUG, TICKET_ID, branch.

### Phase 2 — Review

1. Dispatch `code-reviewer` (sonnet) with full diff + report + plan.
2. Returns: SUMMARY + ISSUES[] (score 0–100, severity, category, file:line, description, suggested_fix).
3. Filter by severity:
   - Critical (80–100) + Important (50–79) → show to user.
   - Minor (0–49) → list but do not fix.
4. AskUserQuestion: "Исправить Critical+Important (Recommended)" / "Исправить всё" / "Пропустить фиксы".
5. If fixing → dispatch `issue-fixer` (sonnet) per issue, commit: `TICKET fix(SLUG): ...`.
6. Write `docs/ai/<slug>/<slug>-review.md`.

### Phase 3 — QA (manual verification)

1. Based on plan and report, generate testing instructions:
   - What to run (dev server, CLI command, specific URL).
   - What to verify (concrete scenarios, expected behavior).
2. Show instructions to user.
3. AskUserQuestion (free input): "Проверь и напиши 'good' или опиши проблему."
4. If problem → dispatch `issue-fixer` (sonnet) for fix → commit → repeat QA.
5. If "good" → Phase 4.

### Phase 4 — Publish

1. Dispatch `pr-agent` (haiku):
   - `git push -u origin <branch>`.
   - Determine PR status: create or update.
2. AskUserQuestion: "Ready for review (Recommended)" / "Draft".
3. `gh pr create` with body from review + report. Labels mapped from commit types.

### Phase 5 — Complete

```
PR: <URL>
Review: docs/ai/<SLUG>/<SLUG>-review.md

→ Завершить
```

---

## Shared Reference Files

### commit-convention.md

Format: `TICKET type(SLUG): description`

- Ticket ID first (from issue number), space-separated.
- Types: feat, fix, refactor, docs, test, chore, style, perf.
- Description in English, lowercase, imperative mood.
- Artifact commits use `docs` type.

### status-protocol.md

Agent return statuses:
- `DONE` — task completed successfully.
- `DONE_WITH_CONCERNS` — completed but flagged potential issues.
- `BLOCKED` — cannot proceed; missing dependency or unclear requirement.
- `NEEDS_CONTEXT` — needs more information to complete.

### artifact-format.md

All artifacts live in `docs/ai/<slug>/`. Slug format: kebab-case, English, max 40 characters. Files named `<slug>-<type>.md`.

---

## Skill Pipeline

```
dive                    deep                    done
─────────────────────   ─────────────────────   ─────────────────────
Explore (Q&A loop)      Parse plan              Parse context
    ↓                       ↓                       ↓
Create Issue            Execute tasks           Code review
    ↓                   (parallel/sequential)       ↓
Write Plan                  ↓                   Manual QA
    ↓                   Verify (lint/test)          ↓
Suggest deep                ↓                   Push + PR
                        Suggest done                ↓
                                                Complete
```

Artifacts flow: `exploration.md` → `task.md` → `plan.md` → `report.md` → `review.md`.
