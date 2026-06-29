# Workflow Procedures

Detailed step-by-step procedures for each `codex-collaborator` command.

## Command: `design`

### When triggered
User describes a feature, bug fix, or refactoring and asks Claude to "design tasks for Codex" or "create a task plan."

### Procedure

1. **Analyze the request**
   - Read relevant files in the target project to understand existing interfaces.
   - Identify which modules/files will be created or modified.
   - Clarify ambiguous requirements with the user BEFORE writing tasks.

2. **Decompose into tasks**
   - Each task = one testable, committable change. A task typically touches 1-3 files.
   - If the work spans >5 files, split into multiple dependent tasks.
   - If a task would exceed ~500 lines, split further.
   - Identify dependencies: which tasks must complete before others?

3. **Write task files**
   - Create `.claude/codex-tasks/` directory if it doesn't exist.
   - Write each task as `task-NNN.md` following the format in TASK-FORMAT.md.
   - Number tasks sequentially. If tasks are independent, numbering is arbitrary.
   - Use the `working_dir` frontmatter field to specify the target project root.
   - Default pattern: TDD (test first). For MATLAB/Simulink/config tasks, use the non-TDD pattern.

4. **Write manifest**
   - Create `.claude/codex-tasks/manifest.md`:

   ```markdown
   # Task Manifest

   | ID | Title | Status | Dependencies | Created |
   |----|-------|--------|-------------|---------|
   | task-001 | Add email validator | pending | - | 2026-06-29 |
   | task-002 | Add email validator tests | pending | task-001 | 2026-06-29 |
   ```

5. **Present to user**
   - Show the manifest table.
   - Highlight dependency chains.
   - Note any parallel-executable groups.
   - Ask: "Review the task plan. Ready to implement? (You can reorder, merge, split, or reject tasks.)"

6. **Wait for approval** before proceeding to `implement`.

## Command: `implement`

### When triggered
User says "implement task-003" or "run all pending tasks" or "implement everything."

### Procedure

1. **Validate task readiness**
   - Read the task file and verify `status` is `pending`.
   - Check `dependencies`: all listed task IDs must have `status: completed` in manifest.
   - Verify `working_dir` exists and is accessible.
   - If the task modifies files that already have uncommitted changes, warn the user.

2. **Mark task in_progress**
   - Update the task file's frontmatter `status: "in_progress"`.
   - Update `manifest.md` status to `in_progress`.

3. **Build Codex invocation**

   Use this exact template (single line, no line breaks in the prompt string):

   **Windows (PowerShell):**
   ```powershell
   codex exec -C "<working_dir>" -s danger-full-access --ephemeral -o "<project_root>/.claude/codex-tasks/task-NNN-output.txt" "Read the file <project_root>/.claude/codex-tasks/task-NNN.md completely. Then follow every numbered step in order. For each step: write the code exactly as shown, run the shell commands exactly as written, and check that the expected output matches. Do not skip steps. Do not take shortcuts. Commit only when the final step says to commit. If a step fails, stop and report what went wrong."
   ```

   **Linux/macOS (Bash):**
   ```bash
   codex exec -C "<working_dir>" -s workspace-write --ephemeral -o "<project_root>/.claude/codex-tasks/task-NNN-output.txt" "Read the file <project_root>/.claude/codex-tasks/task-NNN.md completely. Then follow every numbered step in order. For each step: write the code exactly as shown, run the shell commands exactly as written, and check that the expected output matches. Do not skip steps. Do not take shortcuts. Commit only when the final step says to commit. If a step fails, stop and report what went wrong."
   ```

   Replace:
   - `<working_dir>` with the task's `working_dir` value
   - `<project_root>` with the absolute path to the project root (where `.claude/codex-tasks/` lives)
   - `NNN` with the task number

4. **Execute Codex**
   - Run the command via the appropriate shell tool.
   - This is a blocking call — Codex will run until completion or failure.
   - Codex output is captured to the specified `-o` file.

5. **Analyze results**
   - Read `.claude/codex-tasks/task-NNN-output.txt`.
   - Check `git log` for the expected commit message.
   - Check `git diff HEAD~1` to verify the expected changes.
   - If tests were involved, verify the test file content matches expectations.

6. **Update status**
   - **Success**: Set `status: "completed"` in task file and manifest. Report: commit hash, files changed, tests passed.
   - **Failure**: Set `status: "failed"` in task file and manifest. Read the output file. Diagnose which step failed and why. Offer to create a fix task or explain to user.

### Parallel execution

When `implement` is called on multiple independent tasks (no inter-dependencies, no file conflicts):
- Launch each `codex exec` as a background process.
- Monitor all backgrounds for completion.
- Aggregate results.

### Codex invocation notes

**Sandbox:**
- **Windows:** `-s workspace-write` (the default/documentation sandbox) fails on Windows 11 with `CreateProcessAsUserW failed: 5` (ACCESS_DENIED). **Use `-s danger-full-access`** on Windows.
- **Linux/macOS:** `-s workspace-write` works correctly and is recommended for security.
- `--ephemeral` prevents session file accumulation.

**Prompt formatting:**
- The prompt string is a single argument — use single quotes in Bash or handle escaping properly.
- On Windows/PowerShell: for prompts containing special characters (`$`, backticks), use a here-string (`@'...'@`).
- Avoid `@"..."@` (interpolating here-strings) — `$` characters in the prompt will be expanded.

**Python environment:**
- System Python may lack `pytest` and pip may be blocked by network restrictions.
- Task files should use `python -m pytest` (generic); Codex will self-resolve the correct Python.
- If multiple Python environments exist, configure the correct one before invoking Codex or include the full path in task file commands.

**Tool selection (Claude Code):**
- On Windows, use the **PowerShell** tool (not Bash) for `codex exec` and `codex review`. Bash on Windows uses `/usr/bin/bash` which doesn't resolve Windows-style paths.
- On Linux/macOS, use the Bash tool.

## Command: `review`

### When triggered
User says "review the changes" or after `implement` completes.

### Procedure

1. **Check what to review**
   - `git status` to see uncommitted changes.
   - `git log --oneline -5` to see recent commits.
   - Determine the review base: `HEAD~N` (committed) or working tree (uncommitted).

2. **Run Codex review** (Linux/macOS only):
   ```bash
   codex review --uncommitted -C "<project_root>"
   ```
   Or for a specific commit range:
   ```bash
   codex review --base main -C "<project_root>"
   ```

   **⚠️ Windows limitation:** `codex review` does NOT support `-s` (sandbox) flag. Since the default sandbox `workspace-write` fails on Windows 11, `codex review` is **completely unusable on Windows**. Always fall back to Claude-only review on Windows (see Error Recovery table).

3. **Run Claude's own review**
   - `git diff` to see the actual changes.
   - Read any new/modified files.
   - Cross-reference against the original task file's Purpose and Steps sections.
   - Verify: does the implementation match the design?

4. **Categorize findings**

   | Category | Criteria | Action |
   |----------|----------|--------|
   | **Blocking** | Doesn't match spec, tests fail, broken interfaces, wrong behavior | Create fix task immediately |
   | **Advisory** | Style improvements, alternative approaches, minor optimization | Present to user for decision |
   | **Missing** | Spec requirement not addressed | Create new task |

5. **Report structured summary**
   ```
   ## Code Review: task-001

   ### Summary
   3 files changed, 45 insertions, 2 deletions.

   ### Codex Review Output
   [paste relevant findings]

   ### Claude Review
   - ✅ Requirement A satisfied (file:line)
   - ✅ Requirement B satisfied (file:line)
   - ⚠️ Edge case not handled: empty input (file:line)
   - ❌ Missing test for error condition

   ### Verdict
   1 blocking, 2 advisory. Fix task created: task-002.
   ```

6. **For blocking issues**: create fix task(s), offer to `implement` immediately.

## Command: `full-cycle`

### When triggered
User says "do everything" or "full cycle from scratch" — a complete feature request from idea to reviewed, passing code.

### Procedure

1. **Design phase** — Run `design` workflow completely. Do NOT proceed until user approves the task plan.
2. **Implement phase** — Run `implement` on all pending tasks:
   - Group by dependency level.
   - Level 0 (no dependencies) → run in parallel.
   - Level 1 (depends on Level 0) → run after Level 0 all complete.
   - Continue until all tasks done.
3. **Review phase** — Run `review` on all changes.
4. **Fix loop** — If review finds blocking issues:
   - Create fix tasks.
   - Implement fix tasks.
   - Review again.
   - Repeat until no blocking issues remain (max 3 iterations; escalate to user if more).
5. **Final summary** — Report: total tasks, commits, test pass rate, review findings, any remaining advisory items.

### User gates
- User can interrupt between any phase.
- User can specify: "only implement the first 2 tasks then review."
- State is preserved in `manifest.md` — `full-cycle` can resume after interruption.

## Error Recovery

| Symptom | Diagnosis | Recovery |
|---------|-----------|----------|
| Codex exits non-zero | Read output file | Identify failing step, create fix task |
| Codex hangs | Kill process after timeout | Mark task failed, analyze partial output |
| Tests still failing after implement | Codex implementation incomplete | Create fix task with precise failing test |
| Merge conflict | Parallel tasks touched same file | Resolve conflict manually or sequentialize |
| Codex review not available | CLI returns error (Linux/macOS) | Fall back to Claude-only review |
| Codex review on Windows | No `-s` flag; `workspace-write` fails | **Always** fall back to Claude-only review on Windows |
| `CreateProcessAsUserW failed: 5` | `-s workspace-write` on Windows 11 | Use `-s danger-full-access` instead |
| `No module named pytest` | System Python lacks pytest; pip blocked | Use `python -m pytest` or configure Python env (conda/venv) |
| `ModuleNotFoundError` in Bash | Bash doesn't resolve Windows Python paths | Use PowerShell tool for codex exec, not Bash |
