---
name: ae-dsh-plugins
description: 当为 AI 软件开发配置 DSH（DeepSeek Harness）profile、或需要 PR/变更面板、找回历史会话、长跑命令终端、并行 worktree、工具调用安全审查、插件市场时使用；列出推荐的官方插件、安装方法与版本兼容注意。触发词：DSH 插件、plugin、bundle、配置 profile、worktree、session search、terminal、auto review、forge、PR 面板、插件市场。
---

# DSH 插件推荐（ae-dsh-plugins）

AI 软件开发过程中，DSH 官方可选 bundle 里适合的插件。

## 推荐清单

| Bundle | 作用 | 对应流程 |
|---|---|---|
| `@deepseek-ai/dsh-experimental-forge-bundle` | Git 变更请求面板 + worktree 选项 | `ae-release`（PR / 合并 / 变更管理） |
| `@deepseek-ai/dsh-experimental-session-search` | 搜索 / 读取本工作区早期会话 | `ae-context-budget`（找回上下文 / 决策） |
| `@deepseek-ai/dsh-experimental-terminal-bundle` | 长时命令在 sidebar 终端跑、可旁观 | TDD 循环、build / test 长跑 |
| `@deepseek-ai/dsh-experimental-tool-worktree` | 创建 / 进入 Git worktree | 并行 feature / 多 agent 隔离 |
| `@deepseek-ai/dsh-experimental-auto-review` | 每次工具调用前 LLM 风险审查（low 放行 / medium 问人 / high 拒绝） | Gate B（不可逆操作） |
| `@deepseek-ai/dsh-experimental-plugin-market-bundle` | 浏览 / 安装插件索引（Discover 标签） | 发现更多插件 |

## 安装

用 DSH plugin manager（GUI 里装）或 CLI：

```sh
dsh plugin --profile <profile> add @deepseek-ai/dsh-experimental-forge-bundle
```

装完**需要重启 DSH** 才生效（`package-moved`）。

## 版本兼容（重要）

这些是 `experimental` bundle，版本与 DSH 运行时严格绑定：

- 装前用 plugin manager 的 `list_bundles` 看 `availability` / `installTarget.spec`。
- 若报 `incompatible-version`（插件要求某个 alpha 版组件），**需要用户显式授权 version exemption**（会警告崩溃 / 数据丢失风险），不要擅自豁免。
- 优先装与当前 DSH 版本匹配的版本；不匹配就跳过，等插件更新。

## 与 skill 的关系

- **插件**是 DSH profile 级能力（装一次、全局生效），提供 tool / UI。
- **skill** 是方法论（`.agents/skills` 项目级 / `~/.dsh/skills` 全局），提供流程。
- 两者独立：插件给能力，skill 给纪律。
