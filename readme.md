# luycSkills

一套面向 **Agentic Engineering** 的自动化开发 skill 库，覆盖从需求澄清到文档交付的完整软件开发生命周期。设计目标：**提高开发效率、减少人工介入、产出物文档符合人类阅读习惯**。

## 设计理念

- **流水线驱动**：7 个节点串联，每个节点的输出是下一个节点的输入，中间产物全部落盘。
- **三处硬门**：Gate A（需求确认）、Gate B（不可逆操作审批）、Gate C（最终交付确认），其余全自动。
- **证据先行**：所有自审/评审都要求给出证据（文件行号 / 命令输出 / 测试向量），不许空勾。
- **档位自适应**：Lean / Standard / Strict 三档，按任务规模与风险自动裁剪产出物。
- **技术栈无关**：skill 不绑定具体语言/框架/命令，项目级规则统一入 `docs/constitution.md`。

## Skill 清单

| Skill | 场景 | 作用 |
|---|---|---|
| `ae-workflow` | 启动新功能/任务，或需要了解整个开发流水线、判断"现在到哪一步、下一步是什么" | **总入口**。定义七节点流水线的输入/输出/门控/回退，三处硬门位置，进度判断方法，目录约定，档位裁剪规则，变更流程 |
| `ae-requirements` | 用户提出一个需求、功能、改动或想法 | 把模糊需求收敛成带可测试验收标准（AC）的需求说明，集中一次 Gate A 确认（需求+AC+优先级+MVP+档位） |
| `ae-specify` | 需求已澄清（有 requirements.md + ac.md） | 把需求转成正式规格 `spec.md`，作为实现/测试/评审的唯一事实源基线；定义外部行为契约边界 |
| `ae-plan` | spec.md 就绪，需要技术方案与任务拆分 | 产出概设（决策者视角）+ 详设（开发者视角）+ 实现计划（执行 agent 视角），AC↔任务双向映射 |
| `ae-implement` | 实现计划就绪，开始写代码 | 按实现计划逐个任务 TDD（红灯→绿灯→重构→验证→提交），小步快跑，每步留证 |
| `ae-test` | 需要设计测试、补充覆盖、做回归或性能验证 | 按档位产出测试计划/设计/报告 + 执行证据 + 缺陷台账；AC↔用例矩阵追溯 |
| `ae-review` | 有代码改动、分支或功能实现完成，需要对照 spec 评审 | 派 fresh 独立评审者逐条核对，分级记录（🔴/🟡/🟢），🔴 清零须经独立复验 |
| `ae-document` | 功能完成，需要补齐或更新文档 | 生成/更新 README / API 文档 / CHANGELOG / ADR；README 命令须经 fresh 代理在干净环境执行验证 |
| `ae-code-style` | 写代码、实现任务、或需要统一代码规范与注释 | 命名/格式/结构/注释规范；通用核心 + 项目配置；自动化闭环（发现→修复→校验→上报） |
| `ae-diagram` | 需要画图（流程图/时序图/UML/ER图/甘特图等） | 用文本 DSL（Mermaid 为主、PlantUML 补完整 UML）生成可移植的图，命名与代码一致 |

## 流水线概览

```
[0 需求澄清] → [1 规格化] → [2 设计/计划] → [3 实现] → [4 测试] → [5 评审] → [6 文档]
  ae-requirements  ae-specify     ae-plan      ae-implement  ae-test   ae-review  ae-document

  Gate A（人工确认需求）          ↑ 不可逆操作前随时 Gate B（人工审批）
                                                            Gate C（文档完成后、最终交付前）
```

## 使用方式

将 skill 目录放入项目的 `.agents/skills/` 或 `.claude/skills/` 目录，agent 会根据 `description` 中的触发词自动加载对应 skill。

## 参考

- [Anthropic Agent Skills 规范](https://www.anthropic.com/news/skills)
- [obra/superpowers](https://github.com/obra/superpowers)——TDD + subagent + 7 阶段工作流
- [GitHub spec-kit](https://github.com/github/spec-kit)——spec-driven development
- [Keep a Changelog](https://keepachangelog.com/zh-CN/)
- [ADR (Michael Nygard)](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
