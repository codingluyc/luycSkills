# ae-bootstrap 模板资源

按目标项目实际情况复制并填充；占位符 `<...>` 必须替换，未知项写 `待验证 + 验证方法`，不要留空或编造。Lean 档只生成所需模板，其余模板保留在 `_templates/` 供后续使用。

## `docs/constitution.md`

```markdown
# 项目宪法

## 项目范围
- 目的：<一句话>
- 非目标：<明确不做什么>

## 技术栈与目录
| 模块 | 路径 | 技术/版本 | 证据 |
|---|---|---|---|

## 命令（按模块填写）
| 用途 | 工作目录 | 命令 | 来源文件 | 环境/版本 | 退出码 | 原始输出/日志链接 | 验证时间 |
|---|---|---|---|---|---|---|---|
| 环境检查 | | | | | | | |
| 安装依赖 | | | | | | | |
| 构建 | | | | | | | |
| 单测 | | | | | | | |
| 全量测试 | | | | | | | |
| Lint / 格式 | | | | | | | |
| 启动 / 打包 | | | | | | | |

## 工程约定
- 代码与分层：<链接到项目配置>
- 测试与质量门：<准入/准出>
- 安全红线：<数据/密钥/外部调用>
- 文档与 ADR：<位置和更新时机>

## 流程约定
- 默认档位：Lean / Standard / Strict
- Gate A：需求 + AC + 优先级 + MVP + 档位
- Gate B：不可逆、共享分支、发布、安全敏感动作
- Gate C：最终交付，绑定 Phase、时间与 SHA

## 假设与未决项
| 项 | 影响 | 验证/确认方法 |
|---|---|---|
```

## `docs/_templates/requirements.md`

```markdown
# <feature> 需求说明

## 业务摘要
<目标用户、痛点、价值>

## 用户故事
| US-ID | 角色 | 能力 | 价值 | 优先级 |
|---|---|---|---|---|

## 范围
- MVP：
- 后续：
- 非目标：
- 反目标：

## 约束与假设
| 项 | 内容 | 类型（事实/假设） | 证据或确认方式 |
|---|---|---|---|

## 验收标准
Standard/Strict：引用 <feature>-ac.md；Lean：在此列 AC-ID + 前置/操作/可观察结果。

## 流程与 Gate A
- 建议档位及理由：
- Gate A 确认范围：需求 / AC / 优先级 / MVP / 档位。
- 审批状态只以 ledger 的 Gate A 事件为准，此处仅链接对应记录，不另存审批副本。
```

## `docs/_templates/ac.md`

```markdown
# <feature> 验收标准

| AC-ID | US-ID | 前置 | 操作 | 可观察结果（含量化阈值） | 类型（正常/边界/异常） | 状态 |
|---|---|---|---|---|---|---|

## AC 内容变更记录
| 变更 | 原因 | 内容基线 SHA |
|---|---|---|

> Gate A 审批状态、确认人和时间只在 ledger 记录，本表不复制。
```

## `docs/_templates/spec.md`

```markdown
# <feature> 规格

## 业务摘要与术语
## 外部接口契约
<公开 API/CLI/事件/数据视图、字段、错误语义；不写内部实现>

## 功能规格
### FR-01 <名称>
- 输入：
- 处理规则：
- 输出：
- 边界与异常：
- 关联 AC：

## 验收标准
<引用 ac.md；Lean 在此内嵌>

## FR ↔ AC ↔ 测试向量
| FR-ID | AC-ID | 测试向量（正常/边界/异常） |
|---|---|---|

## 非目标
```

## `docs/_templates/overview-design.md`

```markdown
# <feature> 概要设计

## 一页摘要
<价值、方案一句话、主要风险>

## 现状与约束
<真实路径证据>
## 架构与端到端数据流
<模块/依赖/图>
## 技术选型与 ADR
| 决策 | 选项 | 结论 | 理由/后果 | ADR |
|---|---|---|---|---|
## 风险与对策
## 验收映射
见实现计划的 AC ↔ 任务映射表。
```

## `docs/_templates/detail-design.md`

```markdown
# <feature> 详细设计

## 设计决策
<为什么；引用 ADR>
## 内部接口与数据模型
<签名/异常/状态机；不重复 spec 的外部契约>
## 关键算法
<只写非显然部分，达到照着可实现>
## 兼容性与安全
## 指向实现计划的链接
```

## `docs/_templates/implementation-plan.md`

```markdown
# <feature> 实现计划

## 总览
| Task-ID | 行为点 | 覆盖 AC | 依赖 | 验证命令 | 状态 |
|---|---|---|---|---|---|

## AC ↔ 任务映射
| AC-ID | Task-ID | 覆盖说明 |
|---|---|---|

## Task <ID>：<可观察行为>
- 目标 / 关联 AC-ID / 详设锚点：
- 依赖 / 写范围：
- Consumes / Produces：
- 红灯预期：
- 最小实现与重构：
- 测试文件 / 断言要点：
- 回归命令 / 完成判据：
- 提交 SHA / 下一动作：
```

## `docs/_templates/test-plan.md`

```markdown
# <feature> 测试计划

## 结论摘要与范围
## 测试类型与环境
## 准入 / 准出标准（量化）
## 进度、风险与对策
## 缺陷台账与回归范围
```

## `docs/_templates/test-design.md`

```markdown
# <feature> 测试设计

## AC ↔ 用例矩阵
| AC-ID | Case-ID | 类型 | 优先级 |
|---|---|---|---|

## Case <ID>
- 前置 / 输入与造数：
- 步骤 / 期望输出：
- 测试文件 / 执行命令：
- 关联 AC：
```

## `docs/_templates/test-report.md`

```markdown
# <feature> 测试报告

## 结论
<通过/不通过、关键指标、风险、HEAD SHA>

## 结果与证据
| 测试类型 | 范围 | 结果 | 命令/日志 | 未覆盖项 |
|---|---|---|---|---|

## 性能实测（适用时）
<环境、负载、阈值、TPS、分位延迟、错误率、资源、基线对比>

## 缺陷汇总
<链接 defects.md>
```

## `docs/_templates/review-notes.md`

```markdown
# <feature> 评审记录

## 结论
范围 / BASE→HEAD / 结论 / 🔴🟡🟢 数量 / 独立复验人

## 发现
| ID | 级别 | 证据 | 影响 | 建议 | 状态 | 复验 |
|---|---|---|---|---|---|---|

## 🟡 取舍与决策人
## 全量回归与最终结论
```

## `docs/_templates/execution.md`

```markdown
# <feature> 执行证据

| AC/Task | 证据键（HEAD+tree/diff+命令/环境/范围） | 工作目录 | 命令 | 退出码 | collected/executed/failed/skipped | 原始输出链接 | Time |
|---|---|---|---|---|---|---|---|

## Blocked / N/A
| 项 | 状态 | 原因与下一步 |
|---|---|---|
```

## `docs/_templates/defects.md`

```markdown
# <feature> 缺陷台账

| BUG-ID | Owner | 关联用例/AC | 症状与根因 | 修复 SHA | 状态 | 复验与回归证据 |
|---|---|---|---|---|---|---|

状态：open / fixed / verified / reopened / blocked；延期须记录批准人与理由。
```

## `docs/_templates/progress.md`

```markdown
# <feature> 进度账本

> 本账本是状态唯一权威。每条记录必带 Time；Phase/Gate 带 SHA。多 Phase 用完整 `<feature>/<phase-id>`。

Phase: <feature>/<phase-id> | Stage: <node> | Mode: <Lean|Standard|Strict> | Status: <in_progress|blocked|done> | Time: <ISO8601> | SHA: <阶段最后 commit>
Task: <feature>/<phase-id>/<task-id> | Status: <pending|in_progress|done|blocked> | SHA: <commit-sha> | Time: <ISO8601>
Ruling: <feature>/<phase-id> | <决定> | <原因> | <代价> | Time: <ISO8601>
Gate: <A|B|C> | <feature>/<phase-id> | Result: <approved|rejected> | Time: <ISO8601> | By: <确认人> | SHA: <交付基线 commit>
```

## `docs/_templates/debug.md`

```markdown
# <feature> / <BUG-ID> 调试记录

## 首屏结论
严重度 / 状态 / 根因 / 旧SHA→新SHA / 验证 / 残余风险 / 去向

## 症状、环境与失败指纹
## 最小复现与基线
## 假设、对照实验与还原记录
| 假设 | 预测 | 单变量实验 | 输出/退出码 | 结论 |
|---|---|---|---|---|
## 红灯→绿灯与全量回归证据
## 缺陷状态与独立复验
```

## `docs/_templates/security.md`

```markdown
# <feature> 安全评审

## 结论
范围 / HEAD/tree / 结论 / 🔴🟡🟢 / 未覆盖项及影响

## 资产、角色与信任边界
## 威胁与控制追溯
| TM-ID | 攻击步骤 | 控制 | 测试证据 | SEC-ID | 残余风险 |
|---|---|---|---|---|---|

## 发现
| SEC-ID | 级别 | 证据 | 影响 | 修复建议 | 状态 | 复验 |
|---|---|---|---|---|---|---|

## 供应链、许可证、隐私与外部服务审批
```

## `docs/_templates/release.md`

```markdown
# <version> 发布记录

## 结论
范围 / release_sha / 制品摘要与坐标 / 环境 / 状态 / 审批链接

## 多 Phase 与 Gate C 核验
| phase-id | 批准 SHA | 是 release_sha 祖先 | Time | 确认人 |
|---|---|---|---|---|

## PR / 版本 / CHANGELOG / 制品证据
## 数据库类型与兼容/恢复演练
## 灰度步骤、健康指标与 smoke
## 回滚触发、目标摘要、步骤与授权
## 远程 tag/asset/部署 digest 与时间核验
## 失败/回滚/人工介入记录
```

## `docs/_templates/codebase-map.md`

```markdown
# 代码库地图

基线：HEAD <sha> / dirty <yes-no> / 范围 <workspace/packages>

## 摘要与调研问题
## 模块边界与入口
## 核心调用链与数据流
## 外部依赖、扩展点与生成码来源
## 测试、CI 与验证命令
## 结论证据
| 结论 | path:line / path#symbol | 事实/推断/未知 | 验证方式 |
|---|---|---|---|
## 影响面与未知项
```
