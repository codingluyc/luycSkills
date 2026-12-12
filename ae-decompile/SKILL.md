---
name: ae-decompile
description: 当需要反编译 Java 的 jar / war / class、或还原前端打包/混淆代码时使用；给出经过实测的工具选型（Vineflower 首选、CFR 备选、js-beautify / webcrack 前端）与工作流，产出可读源码并记录证据。触发词：反编译、decompile、jar、war、class、混淆、还原源码、前端反混淆、webcrack、vineflower、cfr、js-beautify。
---

# 反编译（jar / war / 前端）

## 选型表（已实测）

| 目标 | 首选 | 备选 | 说明 |
|---|---|---|---|
| Java jar / war / class | **Vineflower** | CFR / jd-cli | Vineflower 质量最高（enum / 复杂结构还原干净）；CFR 简单类够用，但 Java 25 的 enum 只能出 `class extends Enum`（实测） |
| 前端 minified JS / CSS | **js-beautify** | prettier | 快速美化 |
| webpack / browserify 打包、obfuscator.io 混淆 | **webcrack** | unwebpack-sourcemap | 拆包、还原模块结构；有 sourcemap 先恢复源码 |

## 工具下载

- Vineflower：`https://github.com/Vineflower/vineflower/releases/download/1.11.1/vineflower-1.11.1.jar`
- CFR：`https://repo1.maven.org/maven2/org/benf/cfr/0.151/cfr-0.151.jar`
- js-beautify / webcrack：`npx.cmd -y js-beautify` / `npx.cmd -y webcrack`（Windows 的 `npx.ps1` 常被执行策略禁，用 `.cmd`）

## 命令

```bash
# Java jar / war（war 同理：解压后反编译 WEB-INF/classes）
java -jar vineflower.jar target.jar out-dir/

# 单类快速反编译
java -jar cfr.jar target.jar --outputdir out-dir/

# 前端
npx.cmd -y js-beautify bundle.js -o bundle.beautified.js
npx.cmd -y webcrack bundle.js -o webcracked/
```

## 工作流

1. **识别目标**：jar / war / class、前端 bundle、是否混淆 / 打包。
2. **选工具**：按选型表；jar / war 用 Vineflower，前端用 js-beautify / webcrack。
3. **导出到文件**：反编译输出落到实验目录，别把大段代码贴进对话。
4. **分片读**：按需要读关键类，不整锅读。
5. **留证据**：结论带 文件:行 / 类名 / 命令，不空口说。

## 证据要求

- 每个结论可追溯到反编译产物（文件 + 行）或原字节码偏移。
- 记录工具版本（如 Vineflower 1.11.1、CFR 0.151）。
- 拿不到的信息（被删 / 加密）如实标注，不猜。

## 实测记录（2026-12）

- 项目 166MB Spring Boot jar：Vineflower → 132 个 `.java`，enum 干净；CFR → 132 个，enum 退化为 `class extends Enum`。
- 前端 75.8KB minified → js-beautify 127KB / 4176 行。

## 内置参考 skill（references/）

以下 skill 已收录在本 skill 的 `references/` 下，按需查阅（不再外链）：

| 目录 | 来源 | 内容 |
|---|---|---|
| `references/encidxvii-reverse-engineering/` | EncidXVII/claude-reverse-engineering-skill | 按目标类型路由；`references/managed-bytecode.md` 讲 jar/class，`js-electron-wasm.md` 讲前端 |
| `references/incogbyte-android-reverse-engineering/` | incogbyte/android-reverse-engineering-claude-skill | jadx / Fernflower / Vineflower 反编译 APK/AAR/JAR；`references/fernflower-usage.md` |
| `references/jimliu-deobfuscate-javascript/` | jimliu/decode-codex | 前端反混淆工作流：`workflows/webpack-bundle.md`、`full-restoration.md` 等 |
