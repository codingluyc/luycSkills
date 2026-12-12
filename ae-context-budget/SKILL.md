---
name: ae-context-budget
description: 当需要节省 token / 上下文、或长会话/多任务时使用；按「上下文工程」纪律控制加载量与压缩——渐进披露、有界输出、子代理隔离、压缩前落盘、检索优先。触发词：省 token、省上下文、上下文、token、context、compaction、压缩、精简、不要重复读、减少回炉。
---

# 省 token / 省上下文（ae-context-budget）

原则：**每一步只把「刚好需要」的信息放进上下文；用文件代替记忆；不重复读；不粘贴长输出。**
方法来自上下文工程实践（Anthropic context engineering、awesome-context-engineering、Claude Code 上下文窗口文档）。

## 1. 加载策略（渐进披露）

- **只读需要的**：先 `glob` / `grep` 定位，再 `read` 目标文件（用 offset / limit），不整文件读。
- **三层加载**：元信息（name / description）常驻；正文按需；`references/`、脚本、模板等**用到才读**（不读零成本）。
- **skill 自身要轻**：`SKILL.md` ≤ 150~200 行（约 600~800 token），重内容放 `references/`。

## 2. 有界输出（防 context rot）

- 长上下文会稀释注意力（context rot），**旧 / 无关内容要清**。
- 命令输出过滤（`Select-String` / `grep`），只留关键行；完整输出存文件、给路径。
- 大 JSON / 日志不贴进对话；引用文件路径 + 关键片段。

## 3. 子代理隔离

- 独立任务用 `subagent`（全新上下文）；需要会话上下文才用 `subagent_fork`。
- 子代理 prompt 只给任务 + 必要上下文，**不重复整段会话历史**。
- 子代理返回结论，不返回中间步骤。

## 4. 压缩前落盘（compaction-safe）

- 上下文会被压缩（`/compact` 或自动压缩），**压缩会丢细节**；压缩前把关键决策落盘：
  - 进度 → `docs/04-implementation/<feature>-progress.md`（ledger）。
  - 结论 → 对应阶段文档（spec / design / report）。
  - 跨会话 → handoff 文件（结构化摘要，比整段历史省 token）。
- 恢复时**信任文件 + git log**，不靠记忆；压缩后只重读最近改过的文件。

## 5. 检索优先

- 用 `grep` / `glob` / `read` 的 offset 定位，不靠"我记得"。
- 跨会话复用：`ae-local-env` 记环境、`docs/` 记结论、`ledger` 记进度。

## 6. 文档与引用

- 文档只维护一份（见 `ae-workflow` 文档规范），不写副本。
- 引用别处结论用路径 / 编号，不复制粘贴（复制会漂移 + 费 token）。

## 反模式

- 重复读同一个大文件。
- 把完整命令输出 / 日志贴进对话。
- 子代理 prompt 里重复整段会话历史。
- 长会话不落盘、压缩后才想找回决策。
- 文档写多份副本。
