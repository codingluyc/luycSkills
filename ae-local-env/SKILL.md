---
name: ae-local-env
description: 当在本机探测/安装/使用数据库、消息队列、JDK、构建工具等本地环境时使用；把环境信息归档到本机固定目录（~/.dsh/env/<project>.md 与全局 local-env skill），不提交 git，避免重复安装与重复探测。触发词：本地环境、环境信息、数据库、中间件、安装、复用、归档、env、本机。
---

# 本地环境归档（ae-local-env）

## 固定目录

- **机器级通用环境**：全局 skill `~/.dsh/skills/local-env/SKILL.md`（所有项目共用）。
- **项目级环境**：`~/.dsh/env/<project>.md`（Windows：`C:\Users\<user>\.dsh\env\`）。
- **两者都是私人信息，禁止提交到 git / luycSkills。**

## 什么时候归档

- 探测到的中间件（DB / MQ / 缓存）、JDK / Node 版本、端口、连接方式。
- 安装 / 启动 / 验证命令。
- 特殊坑（如 Docker 起不来、npm.ps1 被禁）。

## 怎么用

1. 开工前先读 `~/.dsh/env/<project>.md` + 全局 `local-env`，**已装的直接用，不重复安装**。
2. 新发现的环境信息追加进去（先记再干）。
3. 环境变了同步更新。

## 安全

- 密码 / 密钥：只在本地文件写「见环境变量 X」或本机密码库；**不把明文密码写到会进 git 的地方**。
