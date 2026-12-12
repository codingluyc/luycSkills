---
name: ae-review
description: 当有代码改动、分支或功能实现完成、需要对照 spec 做评审或把关时使用；派 fresh 独立评审者逐条核对正确性/安全/性能/规范，产出分级 review notes 并推动修订。触发词：评审、复查、review、code review、检查代码、把关、审一下、PR review。
---

# 评审（ae-review）

> 流程位置：`ae-workflow` 评审阶段。标准输入=`ac.md`（Lean 档 AC 内嵌 spec 的 `## 验收标准` 章节）+ `spec.md` + 概设/详设（Lean 档无）+ 实现计划 + 测试产物（`execution.md` / `test-report.md` / `defects.md`，按档位）+ `ae-verify` 结论 + diff；高风险时另加 `<feature>[-<phase-id>]-security.md`。独立调试/重构送审可只带：相关 AC/spec、调试或重构记录、基线与回归证据、diff、verify 结论，**不要求补齐完整设计文档**。输出=`review-notes.md`。实现问题回实现阶段，未知根因回 `ae-debug`，spec 问题回规格化阶段，AC/范围变更回 Gate A。

对改动做**独立**评审。原则（吸收自 superpowers `requesting-code-review` / `receiving-code-review` / `verification-before-completion`）：

- **别自己审自己**：评审必须派 **fresh 独立评审者（子代理）**，只给它「文档 + diff + 读者身份」，不给你的思考过程——自己审自己的产物会烧上下文、且不独立。
- **evidence-before-claims**：每条评审意见都要给出证据（哪个文件哪行 / 哪个测试 / 哪个 AC）。
- **分级**：Critical / Important / Minor，判据见下。

## 分级判据

| 级别 | 判据 | 处置 |
|---|---|---|
| 🔴 Critical | 与 AC 不符 / 明显 bug / 数据丢失风险 / 性能严重退化 / 经上下文定级的高危安全风险 | 必须修才能合并；安全级别由 `ae-security` 按可利用性/暴露/资产/控制判定，未定级先临时阻断 |
| 🟡 Important | 推进前应修，权衡后可接受（如可维护性、轻微性能、测试覆盖不足） | 修 / 不修需记录取舍 + 决策人 |
| 🟢 Minor | 可选，记下即可（如命名、注释、风格） | 记录即可 |

## 步骤

1. **派 fresh 评审者**：用 `subagent` 派一个独立评审者，给它 DESCRIPTION（做了什么）、PLAN_OR_REQUIREMENTS（ac/spec/概设路径，或独立调试/重构的最小证据包）、BASE_SHA / HEAD_SHA（或 diff）、**测试与 verify 产物**（`test-report.md` / `defects.md` / 每轮 `evidence/` 证据目录），高风险时附 security 报告。不让它拿你的会话历史。
2. **评审者逐条核对**：
   - **规格一致性**：满足 AC 吗？有没有偷做 / 漏做？
   - **正确性**：边界、异常、并发、幂等、空值
   - **价值闭环**：解决了用户痛点 / 成功标准吗？有没有触发反目标？
   - **安全**：注入、越权、敏感信息、路径穿越、不可信输入、**XML 解析禁 DTD/外部实体（XXE）**
   - **性能**：明显热点、N+1、无界循环 / 内存
   - **可维护性**：命名、职责、重复、是否引入未声明依赖
   - **代码质量（重点查）**：重复代码 / 复制粘贴、圈复杂度、死代码、魔法数字、错误掩盖（空 catch / 吞异常）、命名一致性；对齐 GitClear 2026 的 AI 代码质量信号（提交内复制 +41%、代码块重复 +81%、掩盖错误结构 +47%）
   - **测试证据**：打开 `docs/05-test/round-*/evidence/`，核对报告结论与原始命令输出 / 框架报告是否一致；无证据或对不上 = 结论不成立
   - **测试质量**：覆盖、断言有效性、是否有 flaky 风险
3. **分级记录**（`docs/06-review/<feature>-review-notes.md`）：
   - 首屏：范围 / BASE_SHA→HEAD_SHA / 结论 / 🔴🟡🟢 计数
   - 每项含：ID / 级别 / 证据（文件:行号）/ 影响 / 建议 / 状态 / 复验记录
4. **核实后修订**（`receiving-code-review`）：
   - **先核实再改**：每条意见必须复现或给出证据（测试 / spec 引用 / 代码位置），**无证据不改**。
   - 不清晰先问清；按 blocking → simple → complex 顺序改，逐条验证。
   - 反馈错了就用技术理由驳回，**记录采纳/驳回 + 理由**。
   - 争议无法自决 → 交第二评审者仲裁。
   - **范围/AC/公开接口语义变化 → 回 Gate A**。
5. **状态流转与复验**：
   - 每条意见状态：`open → fixed → verified` 或 `open → rejected`（附理由 + **经独立评审者确认**，防止作者误驳）。
   - **🔴 清零判定**：🔴 不得处于 `open` 或 `fixed` 状态；`verified` 或**经独立评审者确认的 `rejected`** 均视为清零。作者不能自判清零，也不能自判驳回。
   - 修订后按影响面跑 `ae-test` 回归并交 `ae-verify` 核验当前证据键；测试绿 ≠ 通过，必须独立复验。
   - spec、代码一致，高风险 security 发现已闭环，且 `ae-verify` 为 PASS 后才判「通过」。

## 完成判据

- [ ] 评审者是 fresh 子代理（不是自己）
- [ ] 🔴 Critical 无 `open` / `fixed` 状态（`verified` 或经独立评审者确认的 `rejected` 均可清零），🟡 有明确的「修 / 不修」取舍记录 + 决策人
- [ ] 复验通过（测试仍绿），每条意见有证据 + 状态流转记录；`ae-verify` 为 PASS
- [ ] 高风险时 security 报告已纳入，🔴 无 open/fixed
- [ ] `review-notes.md` 已写，首屏含范围/SHA/结论/计数

## 红线

- spec 本身有问题 → 回 `ae-specify` 改规格，不在代码里悄悄偏离。
- 动 AC/范围 → 先回 Gate A，同步 plan/test/文档，再以新基线复审。
- 未定级的安全发现先临时阻断并交 `ae-security`；定级按可利用性/暴露/资产/控制，不把所有安全提示机械升为 🔴。
- 不许 performative agreement（"你说得对！"）：要么核实、要么技术反驳。
- 测试绿 ≠ 评审通过；🔴 清零必须经独立评审者核验。
