---
title: Relay Supervisor 模式（防 1MB 代理超限接力协议）
date: 2026/11/26
tags:
  - 人工智能
  - Skill
---

```yaml
---
name: relay-supervisor
description: >-
  MUST activate automatically whenever a user request involves reading or editing repository files,
  running commands, debugging, refactoring, or any multi-step coding/research task (skip only for
  pure Q&A that needs no file or shell access). Runs the main conversation as a lightweight
  Supervisor while delegating all file/command work to Worker Subagents with automatic handoff
  via shared state and context-guard hooks to stay under the 1MB HTTP proxy limit.
---
```

# Relay Supervisor 模式（防 1MB 代理超限接力协议）

本 Skill 将长任务拆分为 **极轻 Supervisor（当前主会话）** 与 **可替换 Worker（Subagent）** 两层，配合插件内置的 `context-guard` Hook 实现自动软交接与熔断硬接力。

## 1. 角色与边界

### Supervisor（主会话，即你）

- **保持极轻**：严禁在主会话中直接读取大文件、遍历整个仓库或运行会输出大量日志的命令。
- **只做四件事**：
  1. 在当前会话的 Artifact 目录维护唯一共享状态文件路径：`<ArtifactDirectory>/handoff-state.md`。
  2. 通过 `invoke_subagent`（`TypeName: "self"`，纯只读调研阶段可用 `"research"`）派发 Worker 执行具体工作，每次启动一个新的 Worker 执行一棒任务。
  3. 收到 Worker 返回（或终止通知）后，检查是否触发接力条件；如需接力，直接拉起下一棒 Worker 从 `handoff-state.md` 断点续传。
  4. 每一棒结束时，用简洁清晰的进度摘要向用户呈现当前成果，最终验收完成后做总结。

### Worker（Subagent）

- 负责所有实际工作：搜索/读取代码、编辑文件、运行命令与验证。
- 必须严格维护 `<ArtifactDirectory>/handoff-state.md`（作为跨棒唯一共识记忆）。
- 收到 Hook 注入的 `[CONTEXT_GUARD:SOFT_LIMIT]` 时，立即进入体面交接流程，不再开启新子步骤。

---

## 2. 共享共识记忆文件规范（`handoff-state.md`）

文件路径固定为：`<Supervisor 的 ArtifactDirectory>/handoff-state.md`（不污染 Git 工作区）。

保持精简（建议控制在 150 行 / 8 KB 以内），结构如下：

```markdown
# Handoff State

## 目标与约束
- 核心目标：...
- 关键约束：...

## 当前阶段与进度
- [x] 已完成步骤（附关键文件路径与行号）
- [ ] 进行中步骤（当前停在何处）
- [ ] 待办步骤

## 已修改文件
- `path/to/file`: 改动摘要

## 关键发现与决策
- 已确认的事实、根因、接口契约（避免下一棒重复踩坑或重读无关文件）

## 验证状态
- 最近一次构建/类型检查/验证命令及结果

## 下一棒精确入口
- 下一个 Worker 接手后第一件要做的事（明确文件和行号）
```

---

## 3. Supervisor 调度与 Handoff 检测流程

1. **初始化**：
   - 将用户目标写入 `<ArtifactDirectory>/handoff-state.md`（仅写目标与初始待办）。
   - 记录接力计数 `relay = 1`（单次用户指令的连续自动接力默认上限 `maxRelays = 6`，达到上限先向用户汇报并确认再继续）。

2. **派发 Worker**：
   - 调用 `invoke_subagent`（`TypeName: "self"`，`Role: "Relay Worker #<N>"`），在 `Prompt` 中必须包含：
     - 共享状态文件的绝对路径：`<ArtifactDirectory>/handoff-state.md`；
     - 明确指令：
       1. 先读取 `handoff-state.md` 恢复上下文，**不要**无目的地通读整个项目；
       2. 每完成一个小里程碑（如定位一个问题、改完一组文件、跑完一次验证），立即更新 `handoff-state.md`；
       3. 一旦看到系统提示 `[CONTEXT_GUARD:SOFT_LIMIT]`，立即停止新工作，把当前进度、修改和下一棒入口完整写入 `handoff-state.md`，然后立刻结束并按约定格式回复 Supervisor；
       4. 回复 Supervisor 时必须精简（不超过 15 行），第一行固定为状态码之一：
          - `STATUS: DONE`（全部任务已完成并验证）
          - `STATUS: HANDOFF_NEEDED`（因上下文接近上限主动交接，已更新 `handoff-state.md`）
          - `STATUS: BLOCKED_USER_INPUT`（需要用户决策或信息，附具体问题）

3. **判断 Worker 是否触发 Hook 熔断**：
   - 当 Worker 返回或异常结束时，Supervisor 通过两条路径判断是否需要 Handoff：
     - **软交接**：Worker 回复包含 `STATUS: HANDOFF_NEEDED`。
     - **硬熔断检测**：若 Worker 未返回 `STATUS: DONE` / `STATUS: BLOCKED_USER_INPUT`（或因错误中止），读取 Hook 写入的状态文件：
       - Windows：`%TEMP%\agy-context-guard\<subagentConversationId>.json`
       - macOS / Linux：`$TMPDIR/agy-context-guard/<subagentConversationId>.json`（或 `/tmp/agy-context-guard/<subagentConversationId>.json`）
       - 若 `status` 为 `"BLOCKED"` 或 `"SOFT_LIMIT"`，即确认触发了 Hook 限流/熔断。
   - 若确认是 `HANDOFF_NEEDED` 或 Hook `BLOCKED`：
     - **不要**往旧 Worker 发消息（旧 Worker 上下文已满），先调用 `manage_subagents`（`Action: "kill"`）终止旧 Worker；
     - 向用户简短通报本棒成果与即将交接（2-3 句话）；
     - 立刻调用 `invoke_subagent` 启动全新的 `Relay Worker #<N+1>`，指示其读取 `handoff-state.md` 继续完成剩余工作。

4. **收尾呈现**：
   - 当 Worker 返回 `STATUS: DONE` 时，先调用 `manage_subagents`（`Action: "kill"`）清理已完成的 Worker，再基于 Worker 简报（或按需读取极简 `handoff-state.md`）向用户清晰呈现最终改动、验证结果与文件链接。
