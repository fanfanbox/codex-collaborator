# Claude-Codex 协同开发技能 · Claude-Codex Collaborator Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform: Claude Code](https://img.shields.io/badge/Platform-Claude%20Code-blue.svg)](https://claude.ai/code)
[![Partner: Codex CLI](https://img.shields.io/badge/Partner-Codex%20CLI-green.svg)](https://github.com/openai/codex)

> **Claude 做架构师，Codex 做程序员。** 通过结构化 Markdown 任务文件建立通信协议，实现自动化「设计 → 实现 → 审查 → 修复」开发循环。

---

## 目录

- [快速开始](#快速开始)
- [核心概念](#核心概念)
- [安装](#安装)
- [四个工作流](#四个工作流)
  - [design — 设计阶段](#1-design--设计阶段)
  - [implement — 实现阶段](#2-implement--实现阶段)
  - [review — 审查阶段](#3-review--审查阶段)
  - [full-cycle — 全流程](#4-full-cycle--全流程)
- [任务文件格式](#任务文件格式)
- [平台注意事项](#平台注意事项)
- [开发案例](#开发案例)
- [错误恢复](#错误恢复)
- [FAQ](#faq)
- [参考文件](#参考文件)

---

## 快速开始

**前提条件：** [Claude Code](https://claude.ai/code) + [Codex CLI](https://github.com/openai/codex) 均已安装。

**30 秒体验：**

```bash
# 1. 安装技能
git clone https://github.com/fanfanbox/codex-collaborator.git ~/.claude/skills/codex-collaborator

# 2. 在 Claude Code 中对话
#      "full cycle: 写一个 csvstats.py，读取 CSV 文件，对每个数值列输出 mean、median、std"
#
# 3. Claude 自动分解任务 → 调用 Codex 实现 → 审查结果 → 报告
```

**效果：** Claude 负责需求分析、架构设计、任务分解、代码审查。Codex 负责写代码、跑测试、git commit。你只需要在关键节点审批。

---

## 核心概念

```
┌─────────────────────────────────────────────────────────┐
│                      你（用户）                          │
│                   审批 + 提需求                          │
└──┬──────────────────────────────────────────┬──────────┘
   │                                          │
   ▼                                          ▼
┌──────────┐  结构化任务文件(.md)  ┌──────────┐
│  Claude  │ ◄──────────────────► │  Codex   │
│ (架构师) │   .claude/codex-     │ (程序员)  │
│          │   tasks/task-NNN.md  │          │
│ 设计·分解 │                      │ 编码·测试 │
│ 审查·决策 │   manifest.md       │ 提交·执行 │
└──────────┘                      └──────────┘
```

### 角色分工

| 角色 | 负责 | 不负责 |
|------|------|--------|
| **Claude (架构师)** | 需求分析、任务分解、接口设计、代码审查、架构决策 | 写实现代码、运行测试、git commit |
| **Codex (程序员)** | 读任务文件、写代码、跑测试、git commit、输出报告 | 需求理解、架构决策、审查自己的工作 |
| **你 (用户)** | 描述需求、审批方案、决策建议项 | 写代码、分解任务 |

### 通信协议

所有通信通过 `.claude/codex-tasks/` 目录下的结构化 Markdown 文件：

```
项目根目录/
├── .claude/codex-tasks/
│   ├── manifest.md          ← 总路线图（所有任务状态表）
│   ├── task-001.md          ← 任务文件（TDD 格式）
│   ├── task-001-output.txt  ← Codex 执行输出
│   ├── task-002.md
│   └── ...
├── src/
├── tests/
└── ...
```

---

## 安装

### 方式 1：Git Clone（推荐）

```bash
# 安装到用户级技能目录（所有项目可用）
git clone https://github.com/fanfanbox/codex-collaborator.git ~/.claude/skills/codex-collaborator
```

### 方式 2：手动下载

```bash
# 下载 ZIP → 解压到 ~/.claude/skills/codex-collaborator/
```

### 方式 3：项目级安装

```bash
# 仅当前项目可用
git clone https://github.com/fanfanbox/codex-collaborator.git .claude/skills/codex-collaborator
```

### 验证安装

在 Claude Code 中输入：

```
/status
```

如果看到 `codex-collaborator` 技能，安装成功。

也可以在对话中直接说 "design: xxx"，Claude 会自动加载技能。

### 前置环境

| 组件 | 版本要求 | 检查命令 |
|------|---------|---------|
| Claude Code | 最新版 | `claude --version` |
| Codex CLI | ≥ 0.141.0 | `codex --version` |
| Git | ≥ 2.0 | `git --version` |

---

## 四个工作流

### 1. `design` — 设计阶段

**触发词：** "design xxx"、"create tasks for xxx"、"为 xxx 创建任务"

**流程：**

```
用户描述需求
    │
    ▼
Claude 读取项目代码，理解现有接口
    │
    ▼
分解为独立任务（每个 1-3 文件、一次 commit）
    │
    ▼
写任务文件（task-NNN.md）+ manifest.md
    │
    ▼
展示计划给用户 → 等审批
```

**输出示例：**

| ID | Title | Status | Dependencies |
|----|-------|--------|-------------|
| task-001 | Add email validator core | pending | - |
| task-002 | Add email validator CLI | pending | task-001 |
| task-003 | Add email validator docs | pending | - |

task-001 和 task-003 可并行执行；task-002 必须等 task-001 完成。

**设计原则：**
- 每个任务 = 一个可测试、可提交的变更
- 1-3 个文件、一次 commit、<500 行
- 依赖链清晰，无循环引用
- 并行组明确标注

---

### 2. `implement` — 实现阶段

**触发词：** "implement task-003"、"run all pending tasks"、"执行所有待办任务"

**流程：**

```
Claude 验证任务状态（pending）+ 依赖满足
    │
    ▼
标记 in_progress → 调用 codex exec
    │
    ▼
Codex 读任务文件 → 写测试 → 跑测试(红) → 实现 → 跑测试(绿) → git commit
    │
    ▼
Claude 分析输出 → 检查 git log/diff → 更新状态
    │
    ▼
报告：commit hash、文件变更、测试结果
```

**Codex 调用命令：**

```powershell
codex exec -C "<working_dir>" -s danger-full-access --ephemeral `
  -o "<project>/.claude/codex-tasks/task-NNN-output.txt" `
  "Read <project>/.claude/codex-tasks/task-NNN.md completely. 
   Follow every numbered step in order. For each step: write code 
   exactly as shown, run shell commands exactly as written, verify 
   expected output matches. Do not skip steps. Do not take shortcuts.
   Commit only at the final step. If a step fails, stop and report."
```

**并行执行：** 无依赖、无文件冲突的多个任务，Claude 会同时启动多个 Codex 进程并行执行。

---

### 3. `review` — 审查阶段

**触发词：** "review"、"审查代码"、"检查 Codex 的工作"

**流程：**

```
Codex review 自动分析（Linux/macOS）
    +
Claude diff 分析 + 对照 spec 交叉验证
    │
    ▼
分类问题：
  🔴 Blocking  → 自动创建 fix 任务
  🟡 Advisory  → 展示给用户决策
  🔵 Missing   → 创建新任务
    │
    ▼
结构化报告（文件:行号 引用）
```

**审查报告示例：**

```
## Code Review: task-001

✅ compute_stats 返回正确结构 (csvstats.py:159)
✅ main() CLI 参数检查正确 (csvstats.py:179)
⚠️ 空列（所有值非数字）未处理 (csvstats.py:149)
❌ tests 没有覆盖 "无 header + 单列" 场景

Verdict: 1 blocking, 1 advisory. Fix task: task-002.
```

---

### 4. `full-cycle` — 全流程

**触发词：** "full cycle xxx"、"完整开发 xxx"、"从设计到审查全流程"

**流程：**

```
① design  → 展示计划 → 等审批
     │
     ▼
② implement → 按依赖层级执行
     │  Level 0 (无依赖) → 并行
     │  Level 1 (依赖 Level 0) → 串行
     │  ...
     ▼
③ review → 分类问题
     │
     ▼
④ fix loop (最多 3 轮)
     │  阻塞问题 → 创建 fix 任务 → implement → review
     │  无阻塞 → 完成
     ▼
⑤ 最终报告：总任务数、commits、测试通过率、剩余建议项
```

用户可在任意阶段中断，状态保存在 `manifest.md`，随时恢复。

---

## 任务文件格式

任务文件是 Claude-Codex 之间的核心协议。完整规范见 [TASK-FORMAT.md](TASK-FORMAT.md)。

### 最简模板

```markdown
---
task_id: "task-001"
status: "pending"
created: "2026-06-29T10:00:00Z"
dependencies: []
working_dir: "/absolute/path/to/project"
---

### Task 001: 简短标题（祈使语气）

**Files:**
- Create: `src/feature.py`
- Create: `tests/test_feature.py`

**Interfaces:**
- Consumes: 无
- Produces: `feature.compute(input) -> dict`

**Purpose:**
2-5 句话说明做什么、为什么。无需长篇大论。

**Notes:**
约束条件、边界情况、注意事项。

---

- [ ] **Step 1: 写失败测试**
  ...完整代码和命令...

- [ ] **Step 2: 验证测试失败**
  ```bash
  python -m pytest tests/test_feature.py -v
  ```
  预期：`FAILED`，退出码非零。

- [ ] **Step 3: 实现功能**
  ...完整代码...

- [ ] **Step 4: 验证测试通过**
  预期：`1 passed`，退出码 0。

- [ ] **Step N: git commit**
  ```bash
  git add src/feature.py tests/test_feature.py
  git commit -m "feat: add feature that does X"
  ```
```

### 状态生命周期

```
pending ──► in_progress ──► completed
   │              │
   └──────────────┴──────► failed
```

### TDD vs 非 TDD

| | TDD（默认） | 非 TDD |
|---|---|---|
| **第一步** | 写测试 | 写实现 |
| **验证方式** | pytest 红→绿 | 语法检查/手动验证 |
| **适用** | Python/JS/Rust/Go | MATLAB/Simulink/配置/文档 |

### 反模式警示

| ❌ 不要这样 | ✅ 应该这样 |
|---|---|---|
| "实现这个功能" — 太模糊 | "在 `src/bar.py` 中创建 `foo()`，输入 X 返回 Y" |
| "跑测试" — 无具体命令 | `python -m pytest tests/test_bar.py::test_foo -v` |
| "处理边界情况" — 推迟责任 | 把每个边界情况列为一个测试步骤 |
| >500 行的巨型任务 | 拆分为有依赖关系的子任务 |
| 一个任务改 10+ 文件 | 按模块/关注点拆分 |

---

## 平台注意事项

### Windows

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| `CreateProcessAsUserW failed: 5` | `workspace-write` 沙箱在 Win11 不支持 | 使用 `-s danger-full-access` |
| `codex review` 不可用 | `codex review` 无 `-s` 沙箱参数 | 回退到 Claude 手动审查 |
| `No module named pytest` | 系统 Python 缺少 pytest | 使用 conda Python 或 `pip install pytest` |
| pip install SSL 失败 | 网络限制 | 使用 conda 预装包 |

**Windows Codex 调用模板：**

```powershell
# 必须使用 danger-full-access 沙箱
codex exec -C "<dir>" -s danger-full-access --ephemeral -o "<out>" "<prompt>"

# PowerShell here-string 避免 $ 符号转义问题
codex exec -C "<dir>" -s danger-full-access --ephemeral -o "<out>" @'
多行 prompt 内容，$ 符号不会被展开
'@
```

### Linux / macOS

```bash
# 使用 workspace-write 沙箱（安全推荐）
codex exec -C "<dir>" -s workspace-write --ephemeral -o "<out>" "<prompt>"

# review 可用
codex review --uncommitted -C "<dir>"
codex review --base main -C "<dir>"
```

---

## 开发案例

完整案例见 [EXAMPLES.md](EXAMPLES.md)。以下是典型场景：

### 案例 1：单任务 TDD（最简单）

> 用户：*"full cycle: 写一个 csvstats.py，读取 CSV 对每个数值列输出 mean、median、std，只用 stdlib"*

- Claude 分解为 1 个任务 → task-001.md（6 步 TDD）
- Codex 读任务 → 写 test_csvstats.py → pytest 红 → 实现 csvstats.py → pytest 绿 → git commit
- Claude review：✅ 实现匹配 spec，0 阻塞

### 案例 2：多任务依赖链

> 用户：*"design: Markdown 表格解析器。先写核心 parser，再套 CLI"*

- task-001: 核心 `mdtable.parse()` → task-002: CLI 入口
- task-002 等 task-001 完成才能开始（通过 `dependencies` 字段和接口定义保证）

### 案例 3：非 TDD（Simulink/MATLAB）

> 用户：*"design: 给 DAB 模型写 MATLAB 脚本，自动设置采样时间"*

- 跳过 TDD，直接写实现 → 语法检查 → commit
- 适用场景：MATLAB/Simulink/配置文件/文档

### 案例 4：Review → Bug → Fix 循环

Codex 完成实现 → Claude review 发现边界 bug → 自动创建 fix 任务 → Codex 修复 → 再次 review → 通过

### 案例 5：并行执行

3 个完全独立的工具函数（slugify、truncate、hexdump）→ 同时启动 3 个 Codex 进程并行开发

---

## 错误恢复

| 症状 | 诊断 | 恢复方法 |
|------|------|---------|
| Codex 非零退出 | 读 output 文件 | 定位失败步骤 → 创建 fix 任务 |
| Codex 挂起 | 超时后 kill | 标记 failed → 分析部分输出 |
| 测试仍失败 | Codex 实现不完整 | 创建精确引用失败测试的 fix 任务 |
| 合并冲突 | 并行任务改了同一文件 | 手动解决或改为串行 |
| Codex review 不可用 | CLI 报错 | 回退到 Claude 手动审查 |
| `CreateProcessAsUserW` | 沙箱不兼容（Windows） | 用 `danger-full-access` |
| `No module named pytest` | Python 环境问题 | 用 conda Python 或 pip install |
| `ModuleNotFoundError` (Bash) | Bash 不解析 Windows 路径 | 用 PowerShell 工具而非 Bash |

---

## FAQ

### Q: 为什么要分 Claude 和 Codex？Claude 自己也能写代码。

A: 分工带来几个好处：
1. **审查客观性** — Claude 不审查自己写的代码，审查他人的代码更客观
2. **专注架构** — Claude 专注于需求理解和架构决策，不被实现细节分散
3. **可重复性** — 任务文件是文档化的开发记录，可随时重放或移交
4. **规模化** — 多任务并行时，Claude 编排 + Codex 执行 = 真正的并行开发

### Q: Codex 写错了怎么办？

A: Claude 在 review 阶段会发现：
- **阻塞问题**（spec 不匹配、测试失败）→ 自动创建 fix 任务
- **建议问题**（风格、替代方案）→ 展示给你决定
- 最多 3 轮 fix 循环，超过则升级给你决策

### Q: 不适合 TDD 的项目怎么办？

A: 支持非 TDD 模式（见案例 3）。MATLAB/Simulink/配置/文档类任务，跳过测试步骤，用语法检查或手动验证代替。

### Q: Codex review 在 Windows 上不能用？

A: 是的。`codex review` 不支持 `-s` 沙箱参数，Windows 默认沙箱 `workspace-write` 不可用，导致 Codex review 完全无法在 Windows 运行。此时 Claude 会执行手动 diff 分析作为替代，效果等价。

### Q: 可以只用 Claude 不用 Codex 吗？

A: 这个技能的设计前提是 Claude + Codex 协同。如果只用 Claude，直接让 Claude 写代码即可，不需要这个技能。

### Q: 任务文件要写多详细？

A: 核心原则：**Codex 看到任务文件就能独立完成，不需要猜测或额外提问。** 具体来说：
- 代码段要完整、可直接复制粘贴
- Shell 命令要有确切路径和参数
- 预期输出要明确（如 `Expected: 2 passed, exit code 0`）

### Q: 如何并行执行多个任务？

A: Claude 自动检测：
1. 任务间无依赖关系（`dependencies` 字段）
2. 无文件冲突（不修改同一个文件）
3. 满足条件 → 同时启动多个 Codex 进程

---

## 参考文件

| 文件 | 内容 |
|------|------|
| [SKILL.md](SKILL.md) | 技能主入口：YAML 配置、决策树、工作流摘要、快速参考表 |
| [TASK-FORMAT.md](TASK-FORMAT.md) | 任务文件格式完整规范：字段定义、状态机、TDD/非 TDD 模式、反模式 |
| [WORKFLOWS.md](WORKFLOWS.md) | 四个命令的逐步操作程序、Codex 调用模板、错误恢复表 |
| [EXAMPLES.md](EXAMPLES.md) | 5 个典型开发案例：TDD、依赖链、非 TDD、fix 循环、并行执行 |

---

## 许可证

MIT License — 见 [LICENSE](LICENSE) 文件。

---

## 贡献

欢迎提交 Issue 和 PR。特别是：

- 🐛 Windows/Linux/macOS 兼容性报告
- 📝 任务文件格式改进建议
- 🔧 新工作流模式（如 CI 集成、预提交检查）
- 🌍 英文文档完善
