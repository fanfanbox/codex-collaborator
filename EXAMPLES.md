# Codex Collaborator — 开发案例

用 5 个案例说明 `codex-collaborator` skill 的用法。每个案例展示：用户说什么、Claude 做什么、Codex 做什么、最终结果。

---

## 案例 1：单任务 TDD 全流程（最简单）

### 场景

用户有一个 Python 项目，想加一个 CSV 统计计算器。

### 用户说

> "full cycle: 写一个 csvstats.py，读取 CSV 文件，对每个数值列输出 mean、median、std。只用 stdlib。"

### Claude 做什么

1. **design**：分析需求 → 分解为 1 个任务 → 写 `task-001.md` → 写 `manifest.md` → 展示给用户
2. 用户审批通过后，**implement**：调用 `codex exec`
3. Codex 完成后，**review**：交叉验证实现是否匹配 spec

### 任务文件 `task-001.md`（节选）

```markdown
---
task_id: "task-001"
status: "pending"
dependencies: []
working_dir: "c:\\path\\to\\project"
---

### Task 001: Add CSV statistics calculator

**Files:** Create: `csvstats.py`, `tests/test_csvstats.py`
**Purpose:** CLI tool that reads CSV, prints mean/median/std per numeric column.

- [ ] **Step 1: Write the failing test** (test_csvstats.py)
- [ ] **Step 2: Verify tests fail** → `python -m pytest -v`
- [ ] **Step 3: Implement csvstats.py** (compute_stats + main)
- [ ] **Step 4: Verify tests pass** → `python -m pytest -v`
- [ ] **Step 5: Run full suite** → `python -m pytest -v`
- [ ] **Step 6: Commit** → `git commit -m "feat: add CSV statistics calculator"`
```

### Codex 做什么

```
$ codex exec -C "c:\path\to\project" -s danger-full-access --ephemeral \
    -o ".claude/codex-tasks/task-001-output.txt" \
    "Read .claude/codex-tasks/task-001.md. Follow every step..."
```

Codex 读取任务文件 → 创建 test_csvstats.py → pytest 报错（红）→ 实现 csvstats.py → pytest 通过（绿）→ git commit

### 结果

```
✅ task-001 completed
   Commit: 32b9089
   Files: csvstats.py, tests/test_csvstats.py
   Tests: 2 passed
   Review: 0 blocking, 1 advisory
```

---

## 案例 2：多任务依赖链（先库后 CLI）

### 场景

用户想做一个 Markdown 表格解析库，分两步：先写核心解析器，再套 CLI。

### 用户说

> "design: 做一个 markdown 表格解析器。分两步：先写核心 parser 返回 list of dicts，再写 CLI 入口读取 stdin 转 JSON。"

### Claude 做的事

1. 读取项目结构，理解现有代码
2. 分解为 2 个有依赖关系的任务
3. 展示 manifest：

```markdown
| ID | Title | Status | Dependencies |
|----|-------|--------|-------------|
| task-001 | Markdown table parser core | pending | - |
| task-002 | Markdown table CLI | pending | task-001 |
```

4. 提醒用户：task-002 必须等 task-001 完成才能开始

### 执行顺序

```
task-001 (Level 0)
    │
    └── 完成后
         │
         └── task-002 (Level 1)
```

Claude 先执行 task-001，检查 `git log` 确认 commit 存在后，再执行 task-002。

### task-001 接口定义（关键）

```markdown
**Interfaces:**
- Consumes: 无（stdlib only）
- Produces: `mdtable.parse(text: str) -> list[dict[str, str]]`
```

task-002 引用这个接口：

```markdown
**Interfaces:**
- Consumes: `mdtable.parse(text: str)` from task-001
- Produces: CLI `echo "|a|b|" | python -m mdtable`
```

---

## 案例 3：非 TDD 任务（Simulink/配置/文档）

### 场景

用户需要给 Simulink 模型添加一个子系统参数配置脚本。

### 用户说

> "design: 给 DAB 模型写一个 MATLAB 脚本，自动设置所有 Subsystem 的采样时间。"

### 任务文件（非 TDD 模式）

```markdown
- [ ] **Step 1: Create the setup script**

   Create `scripts/set_sample_time.m`:

   ```matlab
   function set_sample_time(model_name, Ts)
       load_system(model_name);
       blocks = find_system(model_name, 'Type', 'Block');
       for i = 1:length(blocks)
           try
               set_param(blocks{i}, 'SampleTime', num2str(Ts));
           catch
               warning('Cannot set SampleTime on %s', blocks{i});
           end
       end
       save_system(model_name);
   end
   ```

- [ ] **Step 2: Verify syntax**

   ```bash
   matlab -batch "checkcode('scripts/set_sample_time.m')"
   ```
   Expected: no errors or warnings.

- [ ] **Step 3: Commit**

   ```bash
   git add scripts/set_sample_time.m
   git commit -m "feat: add sample time setup script for DAB model"
   ```
```

### 与 TDD 的区别

| | TDD | 非 TDD |
|---|---|---|
| 第一步 | 写测试 | 写实现 |
| 验证方式 | pytest 红→绿 | 语法检查/手动验证 |
| 适用 | Python/JS/Rust/Go | MATLAB/Simulink/配置/文档 |

---

## 案例 4：Review 发现 Bug → Fix 循环

### 场景

Codex 实现了 task-001（CSV 统计），Claude review 发现一个边界情况没处理。

### Claude review 输出

```
## Code Review: task-001

### Claude Review
- ✅ compute_stats 返回正确结构
- ✅ main() CLI 参数检查正确
- ⚠️ 空列（所有值非数字）返回 key 但 values=[] —— 未处理
- ❌ tests 没有覆盖 "无 header + 单列" 场景

### Verdict
1 blocking (空列 bug), 1 advisory. Fix task created: task-002.
```

### 自动创建 fix 任务

Claude 自动生成 `task-002.md`：

```markdown
---
task_id: "task-002"
status: "pending"
dependencies: ["task-001"]
working_dir: "c:\\path\\to\\project"
---

### Task 002: Fix empty column handling in csvstats

**Files:** Modify: `csvstats.py`

**Purpose:**
Fix bug found in review of task-001: when a column has no parseable numeric
values, csvstats still creates a key in the result dict with an empty values
list. Should skip the column entirely.

- [ ] **Step 1: Write regression test**
  ```python
  def test_column_all_strings_is_skipped():
      csv = _make_csv([["name"], ["Alice"], ["Bob"]])
      result = csvstats.compute_stats(csv)
      assert "name" not in result
  ```

- [ ] **Step 2: Fix csvstats.py**
  In compute_stats(), change: `if len(values) >= 2:` → keep.
  Add before loop: columns = {k:v for k,v in columns.items() if v}

- [ ] **Step 3: Run tests → 3 passed**

- [ ] **Step 4: Commit**
  ```bash
  git commit -m "fix: skip columns with no numeric values in csvstats"
  ```
```

### Fix 循环

```
task-001 completed → review → 1 blocking
    → task-002 created → implement task-002
        → review → 0 blocking ✅
```

最多 3 轮 fix 循环，超过则升级给用户决策。

---

## 案例 5：无依赖任务并行执行

### 场景

用户的项目需要同时加 3 个独立工具函数：`slugify`、`truncate`、`hexdump`。

### 用户说

> "full cycle: 加三个工具函数 —— slugify.py, truncate.py, hexdump.py —— 都只依赖 stdlib，互不相关。"

### Claude 做的事

1. **design**：分析 3 个任务完全独立（无共享依赖，无共享文件），标注为可并行：

```markdown
| ID | Title | Status | Dependencies |
|----|-------|--------|-------------|
| task-001 | Add slugify utility | pending | - |
| task-002 | Add truncate utility | pending | - |
| task-003 | Add hexdump utility | pending | - |

All 3 tasks are independent and can run in parallel.
```

2. 用户审批后，**implement** 并行启动 3 个 `codex exec`：

```
┌─ task-001 (codex exec) ───► commit abc123 ──┐
├─ task-002 (codex exec) ───► commit def456 ──┤──► review all
└─ task-003 (codex exec) ───► commit ghi789 ──┘
```

3. 三个都完成后，一次性 review 所有变更。

### 并行条件检查表

| 条件 | 检查 |
|------|------|
| 每对任务间无依赖关系 | `dependencies` 字段不互相引用 |
| 无共享文件冲突 | 无两个任务修改同一个文件 |
| 无共享接口依赖 | 一个任务的输出不是另一个的输入 |

---

## 快速参考卡

### 用户说什么 → 触发什么

| 用户说 | 触发 |
|--------|------|
| "写一个 xxx" | Claude 判断：简单→自己写；复杂→建议 Codex |
| "design xxx" | `design` 流程：分析→分解→写任务→展示→等审批 |
| "implement task-003" | `implement` 流程：验证→调 Codex→分析结果→更新状态 |
| "review" | `review` 流程：Codex review + Claude diff 分析 |
| "full cycle xxx" | design → 等审批 → implement → review → fix loop |
| "fix task-003" | 创建 fix task → implement |

### 任务文件速查

```markdown
---
task_id: "task-001"          # 必须，匹配文件名
status: "pending"            # pending → in_progress → completed/failed
dependencies: []             # 前置任务 ID 列表
working_dir: "C:\\..."       # Codex 工作目录（绝对路径，双反斜杠）
---
```

### Codex 调用速查

```powershell
# 执行任务
codex exec -C "<dir>" -s danger-full-access --ephemeral -o "<out>" "<prompt>"

# 代码审查（⚠️ Windows 不支持，回退到 Claude 手动 review）
codex review --uncommitted -C "<dir>"
codex review --base main -C "<dir>"
```

### 环境注意事项

| 问题 | 方案 |
|------|------|
| Windows sandbox `workspace-write` 报错 | 用 `danger-full-access` |
| `codex review` Windows 不可用 | Claude 手动 review |
| `python -m pytest` 找不到模块 | `C:\Users\jianw\miniconda3\python.exe -m pytest` |
| pip install SSL 失败 | 用 conda 预装的包 |
