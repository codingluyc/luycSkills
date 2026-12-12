# DSH 插件安装包（本地副本）

本目录是 `@deepseek-ai` 插件包的**本地副本**，来自本机 profile 安装（`~/.dsh/profiles/desktop/node_modules/@deepseek-ai`），方便离线复用 / 查看。

## 包含的插件

| Bundle | 作用 | 版本 |
|---|---|---|
| `dsh-experimental-forge-bundle` | Git 变更请求面板 + worktree 选项 | 0.2.2-alpha.2 |
| `dsh-experimental-session-search` | 搜索 / 读取本工作区早期会话 | 0.2.1-alpha.2 |
| `dsh-experimental-terminal-bundle` | sidebar 长跑终端（可旁观长命令） | 0.2.1-alpha.2 |

依赖包（也一并复制）：`dsh-experimental-forge`、`dsh-experimental-forge-github`、`dsh-experimental-forge-session`、`dsh-experimental-client-ui-forge`、`dsh-terminal`、`dsh-terminal-bash`、`dsh-tool-terminal`。

## 安装

**在线（推荐）**：

```sh
dsh plugin --profile <profile> add @deepseek-ai/dsh-experimental-forge-bundle
```

**从本地副本离线装**：

```sh
npm install ./plugins/@deepseek-ai/dsh-experimental-forge-bundle
```

> 非 `@deepseek-ai` 的第三方依赖仍需联网从 npm 拉取。

## 未包含（版本不兼容，装不了）

| Bundle | 原因 |
|---|---|
| `dsh-experimental-tool-worktree` | 需 `dsh-tools 0.2.1-alpha.2`，运行时 0.2.2-rc.5 |
| `dsh-experimental-auto-review` | 需 `0.1.6-alpha.1` 组件，运行时 0.2.2-rc.5 |

强制装需「版本豁免」（有崩溃 / 数据丢失风险），需用户显式授权。

## 版本注意

`experimental` 插件版本与 DSH 运行时严格绑定；装前核对版本，不匹配就跳过或等插件更新。
