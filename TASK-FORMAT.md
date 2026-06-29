# Task File Format Specification

This document defines the **Claude-Codex protocol**: the exact format Claude uses to write implementation tasks that Codex reads and executes.

## File Location

```
<project-root>/.claude/codex-tasks/task-XXX.md
```

Where `XXX` is a zero-padded sequential number: `001`, `002`, ..., `042`.

## Full Template

```markdown
---
task_id: "task-001"
status: "pending"
created: "2026-06-26T15:30:00Z"
dependencies: []
working_dir: "C:\\absolute\\path\\to\\project"
---

### Task 001: Short descriptive title in imperative mood

**Files:**
- Create: `path/to/new_file.ext` (if applicable)
- Modify: `path/to/existing_file.ext` (if applicable)

**Interfaces:**
- Consumes: `module.function(args)` — what this task reads or calls
- Produces: `module.result` — what this task returns or writes

**Purpose:**
2-5 sentences explaining WHAT and WHY. Codex needs context but not a lecture.
Mention the problem this solves and the approach taken.

**Notes:**
Any constraints, edge cases, or gotchas Codex must know.
E.g.: "Use only stdlib, no external dependencies."
E.g.: "Must handle empty input gracefully."

---

- [ ] **Step 1: Write the failing test**

Create `tests/test_feature.ext`:

```python
def test_feature():
    assert feature("input") == "expected"
```

- [ ] **Step 2: Verify test fails**

Run:
```bash
pytest tests/test_feature.ext -v
```
Expected exit code: 1 (test failure). Expected output contains: `FAILED test_feature`.

- [ ] **Step 3: Implement the feature**

In `src/feature.ext`, add:

```python
def feature(input):
    return "expected"
```

- [ ] **Step 4: Verify test passes**

Run:
```bash
pytest tests/test_feature.ext -v
```
Expected: `1 passed` with exit code 0.

- [ ] **Step 5: Run full test suite**

Run:
```bash
pytest -v
```
Expected: all tests pass, exit code 0.

- [ ] **Step 6: Commit**

```bash
git add src/feature.ext tests/test_feature.ext
git commit -m "feat: add feature that returns expected output"
```

---
## Self-Review Checklist

1. **Spec coverage:** Each requirement from Purpose is satisfied by code above.
2. **Test coverage:** Happy path, edge case X, edge case Y are covered.
3. **Placeholder scan:** No TODO, FIXME, "implement later", or "handle edge cases" remain.
4. **Commit message:** Follows conventional commits (`feat:`, `fix:`, `test:`, `refactor:`).
```

## YAML Frontmatter Fields

| Field | Required | Values | Description |
|-------|----------|--------|-------------|
| `task_id` | Yes | `"task-NNN"` | Unique identifier, matches filename |
| `status` | Yes | `pending`, `in_progress`, `completed`, `failed` | Current state |
| `created` | Yes | ISO 8601 UTC | When Claude created the task |
| `dependencies` | Yes | `[]` or `["task-001"]` | Tasks that must be completed first |
| `working_dir` | Yes | Absolute path (escaped) | The project root Codex should work in |

## Status Lifecycle

```
pending ──► in_progress ──► completed
   │              │
   └──────────────┴──────► failed
```

- `pending`: Written by Claude, ready for Codex.
- `in_progress`: Claude has invoked Codex on this task.
- `completed`: Codex ran all steps, tests pass, code committed.
- `failed`: Codex could not complete. Claude must diagnose and create a fix task.

## Step Specification Rules

1. **Every step is a checkbox**: `- [ ] **Step N: Description**`
2. **Shell commands use exact paths**: Never `<project-root>` placeholders. Use `pytest tests/test_x.py -v`, not `run tests`.
3. **Expected output is explicit**: "Expected: `3 passed`" not "Expected: tests pass".
4. **Code blocks are complete**: Include full function/class, not fragments. Codex should copy-paste and it works.
5. **Steps are ordered**: One step = one discrete action. Codex executes top-to-bottom.
6. **Final step is always commit**: Conventional commits format (`feat:`, `fix:`, `test:`, `refactor:`, `chore:`).
7. **Use `python -m pytest`** (not bare `pytest`): Codex can self-resolve the correct Python interpreter path. On Windows with multiple Python environments, this is critical.

## TDD Task Pattern (default)

The default pattern is test-first (Red-Green-Refactor):

1. Write failing test
2. Run test → FAIL
3. Write minimal implementation
4. Run test → PASS
5. Run full suite → all PASS
6. Commit

## Non-TDD Task Pattern (for MATLAB/Simulink, config, docs)

For work where automated tests aren't applicable:

```markdown
- [ ] **Step 1: Create the file**
  ...content...

- [ ] **Step 2: Verify syntax**
  ```bash
  matlab -batch "checkcode('path/to/file.m')"
  ```
  Expected: no errors or warnings.

- [ ] **Step 3: Commit**
```

## Parallel Execution Rules

Tasks can run in parallel when:
1. No task in the set depends on another in the set (check `dependencies` field).
2. No two tasks create or modify the same file (Claude checks during `design`).

When parallel tasks are detected, Claude invokes multiple `codex exec` processes concurrently.

## Anti-Patterns

| Don't | Do Instead |
|-------|------------|
| Reference external files Codex can't see | Inline all code and context in the task file |
| "Implement the thing" — too vague | "Create `foo()` in `src/bar.py` that returns X when given Y" |
| "Run the tests" — no specific command | `pytest tests/test_bar.py::test_foo -v` |
| "Handle edge cases" — deferred responsibility | List each edge case as a test step |
| Multi-page task files (>500 lines) | Split into dependent sub-tasks |
| Tasks that modify 10+ files at once | Split per module/concern |