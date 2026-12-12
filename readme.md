# luycSkills

一套面向 **Agentic Engineering** 的自动化开发 skill 库，覆盖从项目接入、需求澄清、规格与实现，到测试评审、文档、发布与回滚的完整工程生命周期。

设计目标：**提高开发效率、减少人工介入、让产出物符合人类阅读习惯，并且每个完成声明都有证据。**

## 设计理念

- **流水线驱动**：7 个主节点串联，每个节点的输出是下一个节点的输入，中间产物全部落盘。
- **三处硬门**：Gate A（需求确认）、Gate B（不可逆操作审批）、Gate C（最终交付确认），其余自动推进。
- **证据先行**：自审、评审和完成声明都要有命令、输出、测试向量或代码位置，不许空勾。
- **档位自适应**：Lean / Standard / Strict 按任务规模与风险裁剪产出物，小任务不被重流程拖慢。
- **技术栈无关**：不绑定语言、框架或构建命令；项目规则统一入 `docs/constitution.md`。
- **按需支撑**：调试、验证、安全、重构和发布是能力组件，不额外增加主流程节点或人工门。
- **上下文工程**：用渐进披露、有界输出、子代理隔离、压缩前落盘控制 token 与上下文，长任务不失控（见 `ae-context-budget`）。
- **文档质量**：模板 + 文档说明 + 可读性（`ae-doc-style`）+ 深度（`ae-doc-depth`）四层约束，文档可验收。
- **本地环境可复用**：DB/MQ/JDK 等本机信息归档到私有目录（`ae-local-env`），换项目不重复安装。

## Skill 清单

### 总入口与项目接入

| Skill | 使用场景 | 作用 |
|---|---|---|
| `ae-workflow` | 启动新功能/任务；需要知道“现在到哪一步、下一步是什么” | **总入口**。定义七节点流水线、三处硬门、ledger、目录/命名、档位裁剪、回退与变更流程 |
| `ae-bootstrap` | 首次把流水线接入新项目或既有仓库 | 探测真实技术栈与命令，幂等生成 constitution、七阶段目录和模板；保留已有项目约定 |
| `ae-explore` | 读懂仓库、梳理架构/调用链/数据流、评估改动影响面 | 只读建立带 `path:line` 证据的代码地图，区分事实/推断/未知，为计划、调试和重构提供可信现状 |

### 七节点主流水线

| 节点 | Skill | 使用场景 | 作用 |
|---|---|---|---|
| 0 | `ae-requirements` | 用户提出需求、功能、改动或想法 | 收敛模糊需求；建立 US↔AC 追溯；集中一次 Gate A 确认需求、AC、优先级、MVP 与档位 |
| 1 | `ae-specify` | 需求已澄清，需要正式行为契约 | 生成 spec.md；与 AC 构成事实源基线；明确外部契约边界及 FR↔AC↔测试向量 |
| 2 | `ae-plan` | spec 就绪，需要技术方案与任务拆分 | 产出概设、详设、实现计划；AC↔任务双向映射，任务带 TDD 与验证证据要求 |
| 3 | `ae-implement` | 实现计划就绪，开始编码 | 逐任务执行红灯→绿灯→重构→验证→提交；ledger 可恢复，关键任务独立评审 |
| 4 | `ae-test` | 需要测试设计、集成/回归/性能/安全验证 | 按档位产出计划/设计/报告、执行证据与缺陷台账；建立 AC↔用例追溯 |
| 5 | `ae-review` | 有代码 diff，需要对照 spec 独立把关 | fresh 评审者检查正确性、安全、性能和价值闭环；🔴 清零须经独立复验 |
| 6 | `ae-document` | 功能完成，需要补齐或更新文档 | 生成/更新 README、API、CHANGELOG、ADR；README 命令须在干净环境实跑验证 |

### 工程支撑与交付

| Skill | 使用场景 | 作用 |
|---|---|---|
| `ae-debug` | 测试失败、异常、回归、flaky 或性能退化，根因尚不明确 | 稳定复现、单变量实验、证据化根因定位；先失败回归测试，再做最小修复 |
| `ae-verify` | 声明任务完成、提交、评审通过、交付或发布之前 | 本轮重跑必要命令，核对退出码/测试数/diff/AC；只给有新鲜证据的 PASS |
| `ae-refactor` | 清理存量代码、调整内部结构、升级框架或依赖 | 建立绿色行为基线，小步变换并全量回归；依赖升级检查 breaking changes、漏洞、许可证与回退 |
| `ae-security` | 涉及认证授权、敏感数据、外部输入、加密、生产暴露或第三方依赖 | 威胁建模、隐私与供应链检查；按攻击面验证，高危阻断，报告纳入整体评审 |
| `ae-release` | 需要 PR、合并、打版本、构建制品、发布上线或回滚 | 绑定交付 SHA，自动准备 PR/发布材料；Gate B 后执行不可逆动作，发布后 smoke 与远程核验 |
| `ae-code-style` | 编写代码或统一命名、格式、结构和注释 | 通用规范 + 项目配置；formatter/linter 自动发现、修复、校验和失败上报 |
| `ae-diagram` | 需要流程图、时序图、UML、ER 图、甘特图或架构图 | 使用 Mermaid/PlantUML 等文本 DSL；图元素与真实代码一致，可移植、可评审 |
| `ae-doc-style` | 撰写或修改任何文档（需求/规格/设计/测试/评审/README/ADR） | 可读性规范：段落 / 句长 / 标点 / 表格 / 序号 / 术语一致；避免长文档难读与 AI 味 |
| `ae-doc-depth` | 需要确定某份文档细化到什么程度 | 每份文档、每个章节的最低深度要求 + 按 Lean/Standard/Strict 缩放；避免只有标题没有内容或过度堆砌 |
| `ae-context-budget` | 需要节省 token / 上下文 | 读取、工具输出、子代理、文档、ledger 的省上下文纪律；避免重复读与全量粘贴 |
| `ae-local-env` | 在本机探测/安装/使用本地环境 | 环境信息归档到 `~/.dsh/env/<project>.md` 与全局 `local-env` skill，不提交 git，避免重复安装 |
| `ae-dsh-plugins` | 配置 DSH profile / 需要 PR 面板、会话搜索、长跑终端、worktree、工具安全审查 | DSH 推荐插件清单 + 安装方法 + 版本兼容注意 |
| `ae-decompile` | 需要反编译 jar / war / class 或还原前端代码 | 实测工具选型（Vineflower 首选 / CFR 备选 / js-beautify / webcrack）+ 工作流 + 证据要求 |

## 流水线概览

```text
首次接入：ae-bootstrap        现状调研：ae-explore
                         │
                         ▼
[0 需求澄清] → [1 规格化] → [2 设计/计划] → [3 实现] → [4 测试] → [5 评审] → [6 文档]
  ae-requirements  ae-specify     ae-plan      ae-implement  ae-test   ae-review  ae-document

  Gate A（需求确认）          Gate B（不可逆操作，随时）       Gate C（最终交付）
                                                               │
                                                               ▼
                                                ae-release：PR / 版本 / 发布 / 回滚

按需支撑：ae-debug（根因定位） · ae-verify（证据门） · ae-refactor（行为保持）
          ae-security（安全与隐私） · ae-code-style（代码规范） · ae-diagram（图）
          ae-doc-style（可读性） · ae-doc-depth（深度） · ae-context-budget（省 token）
          ae-local-env（本地环境归档）
```

## 使用方式

将 skill 目录放入项目的 `.agents/skills/` 或 `.claude/skills/`。Agent 会根据各 `SKILL.md` 的 `description` 和触发词自动加载。

推荐顺序：

1. 新项目或既有仓库先运行 `ae-bootstrap`。
2. 新需求从 `ae-workflow` 进入七节点流水线。
3. 代码现状不清时调用 `ae-explore`；故障定位调用 `ae-debug`。
4. 任何关键完成声明前调用 `ae-verify`；高风险功能调用 `ae-security`。
5. 正式交付使用 `ae-release`，合并、共享分支推送、发布和生产部署仍须显式批准。

## DSH 插件安装包

`plugins/@deepseek-ai/` 是推荐 DSH 插件的**本地副本**（forge / session-search / terminal），安装与版本注意见 `plugins/README.md` 和 `ae-dsh-plugins` skill。

## 参考来源（借鉴的 skill）

本库部分 skill 参考 / 内置了以下开源 skill 与规范：

| 本库 skill | 参考来源 | 形式 |
|---|---|---|
| `ae-decompile` | EncidXVII/claude-reverse-engineering-skill、incogbyte/android-reverse-engineering-claude-skill、jimliu/decode-codex | **内置**在 `ae-decompile/references/` |
| `ae-doc-depth` | ISO/IEC/IEEE 29148、arc42、IEEE 1016、ISO/IEC 29119、Diátaxis | 规范引用 |
| `ae-context-budget` | Anthropic Context Engineering、awesome-context-engineering、Claude Code 上下文窗口文档 | 实践提炼 |
| `ae-test` | DORA 2025、GitClear 2026（稳定性 / 代码质量指标） | 数据引用 |
| `ae-workflow` / `ae-review` | obra/superpowers、spec-kit、OpenSpec | 方法论 |
| `ae-diagram` | mermaid-js/mermaid、plantuml、Kroki | 工具选型 |
| `ae-code-style` | Google Java Style、Clean Code、Effective Java | 规范引用 |
| `ae-doc-style` | Google / Microsoft Style Guide、Australian Style Manual、Diátaxis | 规范引用 |

## 参考项目与规范

- [obra/superpowers](https://github.com/obra/superpowers)——TDD、系统化调试、完成前验证、分支收尾与子代理实践
- [GitHub spec-kit](https://github.com/github/spec-kit)——constitution、specify、plan、tasks 与 implement
- [Anthropic Agent Skills](https://github.com/anthropics/skills)——SKILL.md、渐进式披露与可复用资源
- [wshobson/agents](https://github.com/wshobson/agents)——调试、依赖升级、Git/PR、安全与交付工程实践
- [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)——项目调研与文档化方法
- [Keep a Changelog](https://keepachangelog.com/zh-CN/) 与 [ADR](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [Anthropic Context Engineering](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools)——memory / compaction / tool clearing 三种上下文管理手段
- [awesome-context-engineering](https://github.com/yzfly/awesome-context-engineering)——上下文工程资源汇总
- [Diátaxis](https://diataxis.fr/)——README / API 文档的教程 / 参考 / 解释分层
