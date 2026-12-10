---
name: ae-code-style
description: 当写代码、实现任务、或需要统一代码规范与注释时使用；保证命名规范、格式统一、结构清晰、公共 API 有 Javadoc、注释写「为什么」不写「什么」、无魔法数字。触发词：代码规范、代码风格、命名规范、注释、Javadoc、代码注释、code style、naming、comment、format、clean code、代码质量、可读性、可维护性。
---

# 代码规范与注释（ae-code-style）

写代码时遵守统一规范，让代码**可读、可维护、可扩展**。

> **通用核心 + 语言/项目配置**：本 skill 的「命名 / 结构 / 注释」是通用原则；「格式」与「语言特定规则」从 `docs/constitution.md` 读，或探测项目已有配置（`.editorconfig` / `prettier.config` / `checkstyle.xml` / `.eslintrc` 等）。**不默认套用任何特定语言或包结构**。

## 命名规范（通用）

- 名字要**有意义**，不用 `a`/`b`/`temp`/`data` 这类模糊名。
- 布尔方法/变量用 `is`/`has`/`can` 前缀。
- 各语言惯例：
  - Java/TS/C#：类 `PascalCase`，方法/变量 `camelCase`，常量 `UPPER_SNAKE_CASE`
  - Python：类 `PascalCase`，函数/变量 `snake_case`，常量 `UPPER_SNAKE_CASE`
  - Go：导出 `PascalCase`，私有 `camelCase`
- 包/模块名全小写。

## 格式规范（从项目配置读 + 自动化闭环）

- 缩进、行宽、引号风格等**以项目已有配置为准**（`.editorconfig` / formatter 配置）。
- 项目无配置时，按语言主流风格（如 Java Google Style 2 空格/100 列、项目可选 4 空格/120 列；JS/TS 2 空格；Python 4 空格/88 列）。
- **自动化闭环**：
  1. **发现命令**：从项目脚本/构建配置读 formatter/linter 命令（`package.json` scripts / `pom.xml` plugins / `build.gradle` / `Makefile` / `pyproject.toml`）。
  2. **自动修复**：能自动修复的跑 `format` / `lint --fix` / `spotless:apply` 等。
  3. **校验**：再跑 `check` / `lint` / `spotless:check` 至退出码 0。
  4. **失败处理**：修不掉的报错上报给实现者；工具缺失时在 ledger 记录并提示人工安装，**不静默跳过**。

## 结构规范（通用）

- **单一职责**：一个类 / 方法只做一件事；方法短小（>30 行考虑拆，仅作提示非硬性）。
- **不重复（DRY）**：重复逻辑抽方法 / 常量。
- **依赖注入**：通过构造器注入，不在类里 `new` 出依赖；可共享的资源（如 HTTP client、序列化器）用共享实例。
- **分层**：按项目架构分层，不跨层调用。

## 注释规范

### 公共 API 文档

- **范围**：公开类、公开方法、公开接口、导出函数——外部调用方能看到的都算。
- **内容**：作用 + 有对应项才写——`@param`（有参时）、`@return`（非 void 时）、`@throws`（有受检异常时）、边界条件（有特殊约束时）、使用示例（复杂时）。无参/void/无异常时不强求。
- **豁免**：继承/实现自父接口的方法可用 `{@inheritDoc}` 或简短引用，不重复抄写。
- **语言对应**：Java 用 Javadoc，Python 用 docstring，JS/TS 用 TSDoc。
- **契约优先**：API 文档写「参数、返回、边界、异常」等契约，不只写「为什么」。

### 行内注释

- **写「为什么」，不写「什么」**：代码本身说明"什么"（`// 如果为空返回 false` 是废话）；要写"为什么这么做"（`// 禁 DTD，防 XXE`）。
- **魔法数字 → 具名常量**：`10 * 1024 * 1024` → `MAX_SOURCE_BYTES`；`30000` → `TIMEOUT_MS`。
  - **豁免**：`0`/`1`、单位换算（`* 1000`）、测试数据、常量定义本身。
- 不留死代码和注释掉的代码；留 TODO 必须写清"为什么 + 什么时候做"。

## 其他通用规范

- **异常**：不吞异常、保留 cause、不滥用受检异常。
- **不可变**：优先不可变对象；返回集合时考虑防御性拷贝。
- **并发**：共享状态要同步或用并发容器。
- **测试代码**：命名表意（`should_return_xxx_when_yyy`）、AAA 结构（Arrange/Act/Assert）、独立断言。

## 评审标准（写完自审，每条给判定方法）

- [ ] **公共 API 有文档**：所有公开类/方法有 Javadoc/docstring/TSDoc；有参必有 `@param`、非 void 必有 `@return`、有受检异常必有 `@throws`；继承方法可用 `{@inheritDoc}`。
- [ ] **命名规范**：无 `a`/`b`/`temp`/`data` 模糊名；布尔用 `is`/`has`/`can` 前缀；命名符合语言惯例。
- [ ] **无魔法数字**：除 `0`/`1`/单位换算/测试数据/常量定义外，数字都提成具名常量。
- [ ] **行内注释是「为什么」**：逐条看——如果注释只是把代码字面翻译一遍（"如果为空返回 false"），删；如果注释解释了意图/约束/坑（"禁 DTD，防 XXE"），留。
- [ ] **单一职责 + DRY**：判据——同一规则变更是否需要改多处？需要 → 抽方法/常量；一个方法是否做了一件以上可独立命名的事？是 → 拆。
- [ ] **格式与项目配置一致**：跑 formatter/linter `check` 命令退出码 0。
- [ ] **自动化闭环已执行**：发现命令 → 自动修复 → 校验通过；失败已上报，工具缺失已记录。

## 参考

- Google Style Guides（各语言命名/格式 de facto 标准）
- Clean Code（命名、函数、注释原则）
- Effective Java（不可变、构造器、异常）
