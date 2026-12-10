---
name: ae-diagram
description: 当需要画图时使用——流程图、时序图、思维导图、UML 类图/状态图/用例图/活动图/组件图/部署图、ER 图、甘特图、饼图、架构图等；在概设/详设/spec/文档里用文本 DSL（Mermaid 为主、PlantUML 补完整 UML）生成可移植的图。触发词：画图、绘图、流程图、时序图、思维导图、脑图、类图、状态图、用例图、活动图、组件图、部署图、ER图、甘特图、架构图、diagram、flowchart、sequence、mindmap、mermaid、plantuml、uml。
---

# 绘图（ae-diagram）

在文档里画图，用**文本 DSL（diagram-as-code）**，不引入图形化工具。图要能被渲染、语法正确、元素命名与代码一致。

## 选型表（图类型 → 语法）

| 图类型 | 用 | 说明 |
|---|---|---|
| 流程图 | Mermaid `flowchart` | 决策/管线/流程 |
| 时序图 | Mermaid `sequenceDiagram` | 交互/调用时序；要更丰富用 PlantUML |
| 思维导图 | Mermaid `mindmap` | 概念/结构拆解 |
| UML 类图 | Mermaid `classDiagram` | 类关系（够用）；复杂继承用 PlantUML |
| 状态图 | Mermaid `stateDiagram-v2` | 状态机/生命周期 |
| ER 图 | Mermaid `erDiagram` | 数据模型 |
| 甘特图 | Mermaid `gantt` | 计划/进度 |
| 饼图 | Mermaid `pie` | 占比 |
| 用例图 | Mermaid 12+ `usecase-beta` 或 PlantUML | Mermaid 12+ 已支持（beta），PlantUML 更成熟 |
| 组件图 | Mermaid `C4Component` 或 PlantUML | C4 模型适合架构；PlantUML 更灵活 |
| 部署图 | Mermaid `C4Deployment` 或 PlantUML | 同上 |
| 活动图 | PlantUML | Mermaid 不支持，PlantUML 覆盖 |
| 架构图 | Mermaid 11.1+ `architecture-beta` 或 `C4Container` | 云服务/系统架构 |
| 通用有向图/网络 | Graphviz `dot` | 通用图 |

> **beta 风险提示**：`usecase-beta`、`architecture-beta` 为 beta 语法，未来可能变更；关键文档优先用稳定语法或 PlantUML。

## 步骤

1. **判图类型**：对照选型表选语法（默认 Mermaid，缺的类型才用 PlantUML）。
2. **写代码块**：语法与可运行示例见 `references/diagram-syntax.md`，照着改。
3. **命名一致**：图里的节点/参与者/类名，必须与代码/文档里的真实名称一致（不画不存在的元素）。
4. **按渲染约定输出**（见下）。

## 事实红线

- **不画没有依据的图**（凭空编造的架构/关系）。
- 每图须附来源：代码符号（`path#symbol`）、spec AC-ID、或 ADR 编号。
- 代码符号精确一致；业务标签用稳定 ID + 显示名。
- 无依据关系不画；未知项标「待确认」，不得进入事实图。

## 渲染约定

- **首选内嵌 Mermaid 代码块**（````` ```mermaid ````）：GitHub/GitLab/Typora/VSCode 直接渲染，可移植。
- PlantUML 代码块（````` ```plantuml ````）需渲染器；要图片时用 Kroki 生成 SVG/PNG 落 `docs/`。
- **Kroki 使用注意**：公网 Kroki 有超时/敏感信息风险；敏感图用本地 Kroki（Docker）或本地 `plantuml.jar`。
- **版本声明**：宿主环境 Mermaid 版本 < 12 时，`usecase-beta` 不可用，改用 PlantUML。

## 拆图标准

- **预警线**：>20 节点或边密度过高时考虑拆图，**非硬性**。
- **按图型判断**：甘特图/饼图不适用节点数标准。
- **单一主题**：一张图表达一个主题；复杂系统用「总览 + 分图」。

## 评审标准（写完自审）

- [ ] 图能被渲染（语法正确，无残缺标签/未闭合箭头）
- [ ] 元素名与代码/文档一致（evidence：对照真实类名/端点/表名）
- [ ] 每图有来源（path#symbol / AC-ID / ADR 编号）
- [ ] 一张图表达一个主题，节点数在合理范围
- [ ] beta 语法已标注风险或改用稳定语法

## 完成判据

- [ ] 语法可运行、可渲染
- [ ] 命名与事实一致
- [ ] 放在对应的概设/详设/spec 文档里

## 红线

- 不画没有依据的图（凭空编造的架构/关系）。
- 不引入图形化工具/依赖；只用文本 DSL。
