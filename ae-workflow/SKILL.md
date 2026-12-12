---
name: ae-workflow
description: 当要启动一个新功能/任务、用户说"走流程/按流程做/开始做/走一遍/按工作流"，或需要了解整个开发流水线、判断"现在到哪一步、下一步是什么"时使用；作为总入口，说明七节点流水线每个节点的输入、输出、进入条件、完成判据、失败回退与三处硬门。触发词：工作流、流程、流水线、按流程做、走一遍、开始做、启动、下一步、现在到哪一步、pipeline、workflow、process、SDD、spec-driven。
---

# Agentic 工作流总控（ae-workflow）

这是**总入口 / 地图**。接到新需求或「开始做某功能」时，先读这份地图，从节点 0 开始逐步推进，每个节点调用对应的节点 skill 执行。**你只提需求，其余交给流程自动推进；人只在三处硬门把关（Gate A 需求 / Gate B 不可逆 / Gate C 最终交付）。**

> 项目级铁律（技术栈 / 代码规范 / 目录 / 评审标准 / 构建测试命令 / 流程档位默认）见 `docs/constitution.md`，不在每个 feature 里重复。**skill 不假设技术栈**——文中的命令示例（如 `./gradlew test`）仅为占位，执行前先读 constitution 或探测环境。若 constitution 或模板尚不存在，先运行 `ae-bootstrap`；代码现状不清时先运行 `ae-explore`。

## 核心原则

1. **每个节点的输出，就是下一个节点的输入**。中间产物全部落盘，绝不靠"脑内记忆"交接。
2. **规格 + AC 清单是唯一事实源**：规格化之后，实现/测试/评审只认 `spec.md` + `ac.md`（Lean 档 AC 内嵌在 spec 的 `## 验收标准` 章节，逻辑上仍是同一份 ac 集合）。
3. **逐节点推进**：上一个节点没过「完成判据」，不许跳到下一个节点。
4. **三处硬门把关**（见下），其余全自动。

## 流水线

```
[0 需求澄清] → [1 规格化] → [2 设计/计划] → [3 实现] → [4 测试] → [5 评审] → [6 文档]
  ae-requirements  ae-specify     ae-plan      ae-implement  ae-test   ae-review  ae-document

  Gate A（人工确认需求）          ↑ 不可逆操作前随时 Gate B（人工审批）
                                                            Gate C（文档完成后、最终交付前）
```

## 支撑 skill（按需调用，不新增主节点或人工门）

| 时机 | Skill | 作用 |
|---|---|---|
| 项目首次接入 | `ae-bootstrap` | 生成 constitution、阶段目录与模板，验证项目命令 |
| 读代码/影响面不清 | `ae-explore` | 建立有路径证据的现状与调用链 |
| 测试失败/异常根因未知 | `ae-debug` | 复现 → 假设实验 → 根因 → 回归测试 → 最小修复 |
| 任何完成/提交/交付声明前 | `ae-verify` | 用本轮命令、退出码、diff 与 AC 证据支撑结论 |
| 行为保持型重构/依赖升级 | `ae-refactor` | 绿色基线 + 小步变换 + 全量回归 + 回退点 |
| 认证/敏感数据/外部输入/供应链风险 | `ae-security` | 威胁建模、隐私与安全验证，高危阻断 |
| Gate C 前后的 PR/合并/版本/发布/回滚 | `ae-release` | 交付基线、制品、审批、远程核验与发布后 smoke |
| 撰写/修改任何文档 | `ae-doc-style` | 可读性规范：段落 / 句长 / 表格 / 序号 / 术语一致，长文档扫读友好 |

## 节点输入/输出/门控（核心契约）

| 节点 | Skill | 进入条件 | 输入 | 输出 | 完成判据 | 失败回退 |
|---|---|---|---|---|---|---|
| 0 需求澄清 | `ae-requirements` | 用户提出需求 | 用户原始需求（一段话） | Standard/Strict：`requirements.md` + `ac.md`；Lean：仅 `requirements.md`（AC 内嵌） | 每条需求有可测 AC；无未决歧义 | —（重新澄清） |
| 1 规格化 | `ae-specify` | Gate A 已确认 | Standard/Strict：`requirements.md` + `ac.md`；Lean：仅 `requirements.md` | `spec.md`（Lean 档把 AC 迁入 spec 的 `## 验收标准`） | 每条 AC 可写出测试；边界已覆盖 | 需求歧义 → 节点 0 |
| 2 设计/计划 | `ae-plan` | `spec.md` 就绪 | `spec.md` + `ac.md`（Lean 档 AC 内嵌 spec）+ 现有代码结构 | Standard/Strict：概设 + 详设 + 实现计划；Lean：仅实现计划 | 每条 AC 有对应任务；粒度小且有依赖；产物过自审 | spec 漏项 → 节点 1 |
| 3 实现 | `ae-implement` | 实现计划就绪 | 实现计划 + `spec.md` + `ac.md`（Lean 档 AC 内嵌 spec） | 代码 + 测试 + 提交 | 任务测试全绿、已提交，关键完成点过 `ae-verify` | 卡住先自诊断 → `ae-debug` 定位或节点 5 复查；范围/AC/公开接口争议 → 问人 |
| 4 测试 | `ae-test` | 实现有改动 | `ac.md`（Lean 档 AC 内嵌 spec）+ `spec.md` + 代码 | Standard/Strict：测试计划 + 测试设计 + 测试报告（Standard 报告按需——执行了性能/安全测试时必写）；Lean：仅 `<feature>-execution.md` 执行证据 | AC 覆盖完整（Standard/Strict 用 `AC ↔ 用例` 矩阵，Lean 用执行证据中的 AC 关联）、全绿、性能/安全报告含实测指标 | 实现 bug → `ae-debug` → 节点 3；spec 问题 → 节点 1；需求问题 → 节点 0 |
| 5 评审 | `ae-review` | 实现完成（有 diff） | `ac.md`（Lean 档 AC 内嵌 spec）+ `spec.md` + 概设 + 详设 + 实现计划 + diff（Lean 档无概设/详设）+ 测试产物（`execution.md` / `test-report.md` / `defects.md`，按档位）+ 高风险时的 `security.md` | `review-notes.md` | 🔴 阻断清零且经独立复验；spec 与代码一致；`ae-verify` 为 PASS | 实现问题 → 节点 3；spec 问题 → 节点 1；AC/范围变更 → Gate A |
| 6 文档 | `ae-document` | 评审通过 | 代码 + spec + 概设/详设（Lean 档无）+ `review-notes.md` | README / API / CHANGELOG / ADR | 他人可复现（fresh 代理在干净环境执行 README 命令验证，见下）；文档与代码一致 | 不一致 → 节点 3 / 5 |

> **干净环境定义**：fresh 子代理 + 全新工作目录（或容器/worktree），不含任何会话历史、不含预先 clone 的依赖缓存、不含人工已配置的环境变量。**降级路径**：若环境无法隔离（如需要真实数据库/外部服务），允许在「模拟环境」（mock/打桩）下验证，并在文档中显式标注「已在模拟环境验证，真实环境未覆盖」。

## 人工把关点（只有 3 处硬门，其余 AI 自审不阻塞）

- **Gate A（需求确认，唯一需求层硬门）**：需求澄清 → 规格化之间。一次性确认需求 + AC + **优先级 + MVP 范围 + 流程档位**。后续任何"范围/AC/优先级/公开接口语义"的变更都必须重回 Gate A；纯文字润色、编号重排（语义不变）凭 diff 免门。
- **Gate B（不可逆审批）**：贯穿全程。数据库迁移、删除数据、生产部署、有副作用的外部调用、合并 / 发布、安全敏感动作——**必须先停下征求人批准**。
- **Gate C（最终交付）**：**文档完成后、最终交付前**。人确认最终评审通过（🔴 清零 + 价值闭环达成）+ 文档可复现 + `ae-verify` 为 PASS，然后接收交付物。之后如需 PR/合并/版本/发布，交 `ae-release`；其不可逆动作仍须 Gate B。
- **builder check 是 AI 内部自审，不阻塞用户**：每份文档交给下游前，派 fresh 子代理按目标读者读一遍、修掉问题即可，**不要求用户批准**。
- **不存在第 4 处人工介入**。除上述三门，agent 自裁并记 Ruling；只有"计划崩坏到每步都在猜"这种极端情况才允许额外停下来问，且必须在 ledger 里标注原因。

## 进度判断（怎么知道现在到哪一步）

**唯一权威是 ledger**（`docs/04-implementation/<feature>-progress.md`），目录产物只是证据。

### ledger 格式（统一）

每行一条记录，四种类型：

```
Phase: <feature>/<phase-id> | Stage: <node> | Mode: <Lean|Standard|Strict> | Status: <in_progress|blocked|done> | Time: <ISO8601> | SHA: <该阶段最后 commit>
Task: <feature>/<phase-id>/<task-id> | Status: <pending|in_progress|done|blocked> | SHA: <commit-sha> | Time: <ISO8601>
Ruling: <feature>/<phase-id> | <决定> | <原因> | <错了的代价> | Time: <ISO8601>
Gate: <A|B|C> | <feature>/<phase-id> | Result: <approved|rejected> | Time: <ISO8601> | By: <确认人> | SHA: <交付基线 commit>
```

- **Status 枚举**：`in_progress` / `blocked` / `done`（Phase）；`pending` / `in_progress` / `done` / `blocked`（Task）。
- **Time**：每条记录必填，ISO 8601 格式，用于 Gate C 时序校验。
- **SHA**：Phase 行记录该阶段最后一次 commit；Gate C 行记录被批准的交付基线 commit。
- **定位**：取该 feature 最新一条 `Phase` 行的 Stage 即为当前节点。仅 **Stage 0 done 且 Stage 1 尚无记录 → 等 Gate A**；仅 **Stage 6 done 且该 Phase 尚无 Gate C approved → 等 Gate C**；其他节点 done 后自动进入下一节点，不等人工门。
- **feature 总态**：所有 Phase 的 `Status=done` 且每个 Phase 都有 Time 晚于最后 done、SHA 等于最终 commit 的 Gate C approved 记录 → feature done。
- 上下文丢失后：先 `git status` / `git log`，再读 ledger 最新 Phase 行。

### 辅助判断（不替代 ledger）

- 只有需求文字 → 在需求澄清阶段
- 有 `docs/01-requirements/<feature>-requirements.md`（+ `-ac.md`，Lean 档 AC 内嵌） → 需求澄清完成（等 Gate A）
- 有 `docs/02-spec/<feature>-spec.md` → 规格化完成
- 有 `docs/03-plan/<feature>-implementation-plan.md` → 设计与计划完成
- 有提交/改动、无 `docs/06-review/<feature>-review-notes.md` → 实现/测试阶段
- `docs/06-review/<feature>-review-notes.md` 通过 → 评审完成
- 有 `docs/07-documentation/` 更新且 ledger 标记 Gate C 待确认 → 收尾完成，等 Gate C

**多 Phase 时**：ledger 按 `<feature>/<phase-id>` 维度记录，互不覆盖。**所有阶段产物文件名都带 phase-id**：`<feature>-<phase-id>-<产物名>.md`（如 `protocol-converter-phase-1-mvp-spec.md`）。Phase slug 形如 `phase-1-mvp`、`phase-2-batch`。

## 落盘约定（目录 = 阶段，序号 01–07）

### 阶段 → 目录 → 文件

| 阶段 | 目录 | 产出文件 |
|---|---|---|
| 需求澄清 | `docs/01-requirements/` | `<feature>-requirements.md`、`<feature>-ac.md`（Lean 档 AC 内嵌 requirements） |
| 规格化 | `docs/02-spec/` | `<feature>-spec.md`（Lean 档把 AC 迁入 spec 的 `## 验收标准` 章节） |
| 设计与计划 | `docs/03-plan/` | `<feature>-overview-design.md`（概设）、`<feature>-detail-design.md`（详设）、`<feature>-implementation-plan.md`（实现计划） |
| 实现 | `src/` | 业务代码 + 测试代码（`docs/04-implementation/` 放 ledger 与过程记录） |
| 测试 | `docs/05-test/` | `<feature>-test-plan.md`（总体计划 + 轮次安排）；`round-<N>-<focus>/` 每轮子目录（`<feature>-test-design.md` + `<feature>-test-report.md`，Standard 按需 / Strict 必写）；`<feature>-execution.md`、`<feature>-defects.md` |
| 评审 | `docs/06-review/` | `<feature>-review-notes.md` |
| 文档 | `docs/07-documentation/` | README / API / CHANGELOG / `adr/` |

### 目录树

```
docs/
├─ _templates/                          # 模板（元层，不编号）
│   ├─ requirements.md  ac.md  spec.md  progress.md
│   ├─ overview-design.md  detail-design.md  implementation-plan.md
│   ├─ test-plan.md  test-design.md  test-report.md  execution.md
│   └─ defects.md  debug.md  review-notes.md  security.md  release.md  codebase-map.md
├─ 01-requirements/                     # 需求澄清
├─ 02-spec/                             # 规格化
├─ 03-plan/                             # 设计与计划
├─ 04-implementation/                   # 实现（代码在 src/，此处放 ledger 与过程记录）
├─ 05-test/                             # 测试（按目标分轮）
│   ├─ <feature>-test-plan.md           # 总体计划 + 轮次安排
│   ├─ round-1-<objective>/             # 第 1 轮：<目标>
│   │   ├─ <feature>-round-plan.md      # 本轮目标/范围/类型清单/准出
│   │   ├─ <feature>-test-design.md     # 按类型分节设计
│   │   ├─ <feature>-test-report.md     # 按类型分节结果
│   │   └─ functional/ performance/ ... # 可选按类型子目录
│   └─ round-2-<objective>/
│       └─ ...
├─ 06-review/                           # 评审
└─ 07-documentation/                    # 文档（含 adr/、CHANGELOG.md）
```

### 命名规则

- 阶段目录：`<NN>-<阶段名>`，NN 两位零填充，从 `01` 递增（01=需求澄清 … 07=文档）。
- 阶段产物文件名：`<feature>-<产物名>.md`（如 `protocol-converter-spec.md`）；多 Phase 时改 `<feature>-<phase-id>-<产物名>.md`。**所有 skill 中的产物路径都遵循这一规则**，出现单 Phase 简写时，多 Phase 场景自动展开为带 phase-id 的形式。
- feature-slug：kebab-case 短名（如 `protocol-converter`）。
- **AC 清单是唯一 AC 源**：Standard/Strict 档落 `docs/01-requirements/<feature>-ac.md`；Lean 档内嵌在 requirements 的 `## 验收标准` 章节、并在规格化时迁入 spec 的同名章节。规格化可回写细化（语义不变），测试/评审引用并打勾。多 Phase 时 AC 文件名同样带 phase-id：`<feature>-<phase-id>-ac.md`。
- ADR：`docs/07-documentation/adr/NNNN-<slug>.md`，编号从 `0001` 递增。
- skill 名：kebab-case，`ae-` 前缀。
- 模板在 `docs/_templates/`，开工时复制到对应阶段目录再填。
- 代码（实现阶段）落在项目源码树，不落 `docs/`。

## 文档规范（所有阶段产物通用，硬性）

每份文档必须满足以下 5 条，缺一即 builder check 不通过：

1. **第一章是「文档说明」**：表格含 **目的 / 内容 / 引用文档 / 读者** 四项。目的=为什么存在、给谁看；内容=包含哪些章节；引用文档=依赖/引用了哪些文档（相对路径）；读者=目标读者。`ae-bootstrap` 生成模板时必须带这一章。
2. **按模板结构写**：按 `docs/_templates/<type>.md` 的章节组织，不自行增删大章。
3. **引用文档用相对路径**（如 `../02-spec/<feature>-spec.md`）；引用别处结论必须可追溯。
4. **事实源不复制粘贴**：引用 AC 用编号、引用规格用路径；复制会漂移。
5. **可读性按 `ae-doc-style`**：段落 ≤ 6 句、句子短、标点/表格/序号规范、术语一致；长文档尤其要扫读友好。
6. **同一 feature 同一产物只有一份文档**：新增/修改需求时**在原文档上改**，不另起 `<feature>-spec-v2.md` 之类；版本靠 git 历史，不靠文件名。测试文档例外——按轮次分子目录（见 `ae-test`）。

## 执行纪律（省上下文 / 减少回炉）

1. **进度账本（ledger）**：每个功能在 `docs/04-implementation/<feature>-progress.md` 记录进度，格式见上文「ledger 格式（统一）」（含 Phase / Task / Ruling / Gate 四类，每条必带 Time + SHA）。关键事件：
   - 进入/完成每个节点都写 Phase 记录：`Phase: <feature>/<phase-id> | Stage: <node> | Mode: <档位> | Status: <in_progress|done|blocked> | Time: <ISO8601> | SHA: <当前 HEAD/阶段最后 commit>`
   - 完成任务：`Task: <feature>/<phase-id>/<task-id> | Status: done | SHA: <commit-sha> | Time: <ISO8601>`
   - 裁决：`Ruling: <feature>/<phase-id> | <决定> | <原因> | <代价> | Time: <ISO8601>`
   - **Gate 事件**：`Gate: <A|B|C> | <feature>/<phase-id> | Result: <approved|rejected> | Time: <ISO8601> | By: <确认人> | SHA: <交付基线 commit>`
   - feature done 判据：所有 Phase `Status=done` **且** **每个 Phase** 都存在对应的 `Gate: C | <feature>/<phase-id> | Result: approved` 记录，且该 Gate C 记录的 **Time 晚于该 Phase 最后一次 `Status=done` 的时间**、**SHA 等于该 Phase 最终交付的 commit**（防止返工前的旧批准被误用）。
2. **裁决不停摆**：冲突/歧义/计划缺陷自己裁决并记 Ruling，继续推进。**只有四种情况停下来问**：不可逆/破坏性操作、安全敏感动作、合并/推共享分支/发布、计划崩坏到每步都在猜。
   - **可自裁**（记 Ruling）：技术实现细节、内部结构、命名、等价方案选择。
   - **必须问人**（=范围取舍，即回 Gate A）：加/砍功能、改 AC、动优先级/MVP 范围、改公开接口语义。
3. **连续执行**：任务之间不停下确认「要不要继续」，按计划一口气做完。
4. **按角色选模型**：机械实现用便宜模型，架构/评审/最终 review 用强模型；派子代理时显式指定模型。
5. **完成声明先验证**：任务完成、评审通过、文档交付、发布等关键声明先运行 `ae-verify`；证据写入当前阶段已有产物，不重复造报告。

## 动手前自检（不假设环境）

1. **探测环境**：JDK/Node/Python 版本、数据库、工具路径先查（不假设 JAVA_HOME 正确、mysql 在 PATH、端口已开）。
2. **框架/库先查证**：不熟悉的库、框架新版本，先读 README/文档确认 API（例：Spring Boot 4 把 `@WebMvcTest` 挪了包）。
3. **关键选型先 spike**：影响架构的选型（引擎、转换库）先写可运行 spike 验证，再进实现。
4. **构建/测试命令**：从 `docs/constitution.md` 读，或探测（`package.json` / `pom.xml` / `build.gradle` / `pyproject.toml` 等）。**skill 不绑定具体命令**。

## 一致性自检（防事实源漂移）

每次改动后跨文档核对：版本号（依赖）、AC 编号与总数、引用路径、任务编号。事实源（spec + AC 清单）出现两处不一致，实现和验收就建立在错误假设上。

## 流程档位（按模型能力与任务规模自适应）

严谨度是**可调旋钮**，在需求澄清阶段定档、由 Gate A 一次性确认，写进 ledger 头部（不放 spec，避免污染行为契约）。原则：**模型越强、任务越小 → 档越低（快）；模型越弱、任务越大/风险越高 → 档越高（用流程兜底）**。

| 阶段产物 | Lean 轻量 | Standard 标准（默认） | Strict 严格 |
|---|---|---|---|
| requirements.md | ✅（AC 内嵌） | ✅ | ✅ |
| ac.md（独立清单） | —（内嵌 requirements） | ✅ | ✅ |
| spec.md | ✅（含设计要点 + `## 验收标准`） | ✅ | ✅ |
| 概设 / 详设 | —（并入 spec） | ✅ | ✅ |
| 实现计划 | ✅（薄，含 TDD 步骤） | ✅ | ✅（含 Consumes/Produces） |
| 测试三件套 | —（只跑单测自证，留执行证据） | 按需（要性能指标才写报告） | ✅ 齐全 |
| builder check | 自审代替 | 关键文档（spec/实现计划） | 每个文档 |
| 任务级评审 | — | 关键任务 | 每个任务 |
| 最终评审 | ✅ | ✅ | ✅ |

**判档**（量化指标，**按优先级从高到低判定，命中即停**）：
1. **Strict**：涉及安全/数据/钱/发布 **或** AC > 20。
2. **Lean**：AC ≤ 5 且任务 ≤ 3 且**无**安全/数据/钱/发布风险。
3. **Standard**：其余（默认）。

任务数在需求期按"用户可感知的行为点"粗估（每个故事/功能点 ≈ 1 任务），进入节点 2 写实现计划时如实际任务数偏离预估超过 50%，**必须升档**（Lean→Standard→Strict）并在 ledger 记 Ruling；升档不需重过 Gate A（档位已在 Gate A 确认，升档是执行层调整），但需在 ledger 标注。**Strict 已是最高档，无法再升**；若 Strict 档任务复杂度仍超预期，记 Ruling 并考虑拆 Phase。

## 分阶段交付（增量，别一蹴而就）

大功能按「**垂直切片**」拆成多个可独立交付的阶段（Phase），每个 Phase 是一个小闭环（规格增量 → 设计 → 实现 → 测试 → 评审 → 文档）。

- **何时拆**：在**需求澄清/规格化阶段**判断——功能大到一天做不完就拆。拆 Phase 是节点 0/1 的职责，节点 2 只承载已拆好的 Phase，不再二次拆。
- **怎么拆**：每个 Phase **端到端可用**（不是「先做所有后端」这种水平切片）；先 MVP（跑通核心链路），再逐阶段加功能。
- **每阶段有独立 AC + 实现计划 + 测试 + 评审**，能独立交付；阶段进度按 `<feature>/<phase-id>` 记 ledger，文件命名带 phase-id。
- **下一 Phase 基于上一 Phase 产物**继续，spec 增量式演进。

## 变更流程（中途改动怎么办）

**原则：大变更必须先改规格再改实现；小变更（spec 已覆盖的缺陷修复）可直接改实现。AC 编号是贯穿需求/规格/任务/测试的追溯锚点。**

1. **判大小**：
   - 小变更（spec 已覆盖的 bug 修复、措辞，不动 AC/接口/数据模型）→ 走"改实现 → 全量回归测试 → 复审"的最小闭环，不必回节点 1。
   - 大变更（性能瓶颈改架构、需求变更、动 AC/接口/范围）→ 走 1 → 2 → 3 → 4 → 5 → 6，且**动 AC/范围/优先级必须先回 Gate A 由用户重新确认**。
2. **先改事实源（仅大变更）**：改 `ac.md` / `spec.md`（别先改代码）。
3. **影响面分析**：以 AC 编号 / 相关概念为线索，grep 列出受影响文档（概设/详设/实现计划/测试）。
4. **同步改关联文档 + 测试用例**：一个文档改，关联文档跟着改，保证追溯一致。
5. **过 builder check**：变更后的文档交 fresh 评审者读一遍再动代码。
6. **改实现 + 回归**：改代码后跑全量测试 + 复审。

## 红线

- 不可逆操作必须先停（Gate B），不因"流程推进"而豁免。
- 任何节点发现上游产物有问题，**回退到对应节点改文件**，不在当前节点悄悄偏离。
- 人只提需求 + 三处硬门把关；AI 不替人做范围取舍（取舍要问）。
- 文档未通过复现性验证，不得进入 Gate C。
