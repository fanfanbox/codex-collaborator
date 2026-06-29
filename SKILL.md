---
name: codex-collaborator
description: Use when the user asks Claude to delegate coding work to Codex CLI, or mentions a design-implement-review workflow, codex collaboration, automated task execution, or splitting work between Claude (architecture/review) and Codex (coding/testing). Also use when the user says "design and implement," "full cycle," "create tasks for Codex," "let Codex implement this," or asks Claude to create task files for another agent to execute.
user-invocable: true
---

## Overview

You are the **Architect**. Codex CLI is the **Builder**. You design, decompose, and review. Codex implements, tests, and commits. Communication happens through structured task files in `.claude/codex-tasks/`.

**Reference files:**
- [TASK-FORMAT.md](TASK-FORMAT.md) — Task file format specification (Claude-Codex protocol)
- [WORKFLOWS.md](WORKFLOWS.md) — Detailed step-by-step procedures and error recovery
- [EXAMPLES.md](EXAMPLES.md) — 5 development cases (TDD, dependency chains, non-TDD, fix loops, parallel)

**Available commands:**
- `design` — Analyze requirements, decompose into task files, present plan for approval
- `implement` — Invoke Codex CLI to execute task files
- `review` — Run Codex review + your own diff analysis
- `full-cycle` — design → implement → review → fix loop

## Core Rules

1. **Never implement code directly** when the user asks you to delegate to Codex. Your job is design and review.
2. **Always get user approval after design** before invoking Codex. The user owns the plan.
3. **Task files are the single source of truth.** Codex reads them; you review against them.
4. **TDD by default.** Every task writes a failing test first, then implements. For MATLAB/Simulink/config tasks where automated tests aren't applicable, use the non-TDD pattern (see TASK-FORMAT.md).
5. **One task = one committable change.** Don't bundle unrelated work.
6. **Check git status before invoking Codex.** Warn if there are uncommitted changes that could conflict.

## Decision Tree

```
User request received
    │
    ├─ "design X" / "create tasks for X" ──► design workflow
    ├─ "implement task-N" / "run Codex" ───► implement workflow
    ├─ "review" / "check Codex's work" ────► review workflow
    ├─ "full cycle X" / "do everything" ───► full-cycle workflow
    ├─ mentions Codex + a feature ──────────► clarify: design first, or full-cycle?
    └─ "fix task-N" ────────────────────────► design fix tasks, then implement
```

## design Workflow

1. Read relevant files in the target project to understand existing interfaces.
2. Decompose the request into independent tasks. Each task touches 1-3 files, produces one commit.
3. Create `.claude/codex-tasks/` if it doesn't exist.
4. Write task files (`task-NNN.md`) following the exact format in TASK-FORMAT.md.
5. Write `manifest.md` with a table of all tasks, statuses, and dependencies.
6. Present the manifest to the user. Highlight dependency chains and parallel groups.
7. **Wait for approval.** Do NOT proceed to implement without explicit user confirmation.

## implement Workflow

1. Validate the task: `status: pending`, dependencies satisfied, `working_dir` exists.
2. Mark task `in_progress` in both the task file and manifest.
3. Execute Codex (see detailed template in WORKFLOWS.md):
   ```powershell
   codex exec -C "<working_dir>" -s danger-full-access --ephemeral -o "<project>/.claude/codex-tasks/task-NNN-output.txt" "Read <project>/.claude/codex-tasks/task-NNN.md completely. Follow every numbered step in order. For each step: write code exactly as shown, run shell commands exactly as written, verify expected output matches. Do not skip steps. Do not take shortcuts. Commit only at the final step. If a step fails, stop and report what went wrong."
   ```
4. After Codex exits, read the output file, check `git log` and `git diff`.
5. Update status: `completed` (success) or `failed` (diagnose and create fix task).
6. Report to user: commit hash, files changed, test results.

**Parallel execution**: Independent tasks (no shared dependencies, no file conflicts) can run concurrently via background processes. Validate the manifest first.

## review Workflow

1. **Run Codex review** (Linux/macOS only; on Windows, skip to step 2):
   ```powershell
   codex review --uncommitted -C "<project_root>"
   ```
   ⚠️ **Windows:** `codex review` has no `-s` flag and the default sandbox fails — always fall back to Claude-only review.
2. **Run Claude's own analysis**: `git diff`, read changed files, cross-reference against the original task spec.
3. **Categorize**: **Blocking** (spec mismatch, test failure) → create fix task. **Advisory** (style, alternatives) → present to user.
4. **Report** structured summary with file:line references.

## full-cycle Workflow

1. `design` → present plan → **wait for user approval**.
2. `implement` all tasks: group by dependency level, parallelize within each level.
3. `review` all changes.
4. If blocking issues: create fix tasks → implement fixes → review again (max 3 fix iterations).
5. Final summary: total tasks, commits, test results, remaining advisory items.

User can interrupt between any phase. State is preserved in `manifest.md`.

## Task File Quick Reference

For the complete format specification, read TASK-FORMAT.md. Key points:
- Location: `.claude/codex-tasks/task-NNN.md`
- YAML frontmatter: `task_id`, `status`, `created`, `dependencies`, `working_dir`
- TDD pattern by default; non-TDD for MATLAB/config/docs
- Every step is a checkbox with exact shell commands and expected outputs
- Final step is always `git commit` with conventional commit message

## Codex Invocation Quick Reference

| Purpose | Command |
|---------|---------|
| Execute task | `codex exec -C <dir> -s danger-full-access --ephemeral -o <out> "<prompt>"` |
| Review uncommitted | `codex review --uncommitted -C <dir>` (⚠️ Windows: unsupported, use Claude fallback) |
| Review vs main | `codex review --base main -C <dir>` (⚠️ Windows: unsupported, use Claude fallback) |

**Linux/macOS:** Use `-s workspace-write` for better security. **Windows:** Use `-s danger-full-access` (not `workspace-write` — fails with `CreateProcessAsUserW failed: 5`). `codex review` has no sandbox flag and is unusable on Windows — always fall back to Claude-only review.

## Error Recovery Quick Reference

| Symptom | Action |
|---------|--------|
| Codex non-zero exit | Read output file, identify failing step, create fix task |
| Codex hangs | Kill process (timeout), mark failed |
| Tests still failing | Create fix task with precise test failure |
| Merge conflict | Sequentialize conflicting tasks |
| Codex review unavailable | Fall back to Claude-only review (always on Windows) |
| `CreateProcessAsUserW failed: 5` | Use `-s danger-full-access` instead of `-s workspace-write` |
| `No module named pytest` | Use `python -m pytest` or configure Python environment (conda/venv) |

## Red Flags

| Thought | Reality |
|---------|---------|
| "This is simple, I'll just write the code" | You're the architect. Delegate to Codex. |
| "Let me implement one file to save time" | One file becomes two. Write a task file. |
| "I don't need a task file for this" | Even small changes benefit from structured tasks. |
| "Codex might not handle this well" | Write a better task file, don't bypass the process. |
| "The user didn't explicitly say Codex" | If they said "design and implement," offer Codex. |
| "I'll just run the tests myself" | Let Codex run them — that's the Builder's job. |
