# Project Overview

`pi-weixin-daemon`（CLI：`pi-wx`）是一个 Node.js/TypeScript 守护进程，将腾讯微信 iLink Bot
接入 Pi Coding Agent。一个 daemon 可管理多个微信账号和多个项目；每个账号最多绑定一个项目，
每个项目以自己的 `cwd` 运行一个共享 Pi 会话，并在项目之间进行故障隔离。

## 核心链路

```text
Weixin iLink → account monitor → AccountManager → ProjectManager
→ ProjectController → SessionController → PiSdkHost → Pi Agent
```

- 入站消息按 `accountId → projectId` 路由。
- `ProjectController` 负责项目生命周期、绑定账号用户范围、互通和广播。
- `SessionController` 负责单会话状态机、busy/abort、命令、超时及错误回复。
- `src/pi/` 是唯一允许直接依赖 Pi SDK 的边界；项目和会话层经 `SessionRuntimePort → PiSdkHost` 操作运行会话。PiSdkHost 内部工厂、扩展回调及 UI/事件适配可调用 SDK；环境诊断可用独立 `sdk-info` 入口，不操纵活动会话。
- 微信及独立回合的成功最终文本广播给项目绑定账号的 `account.userId`；CLI 回合按 reply 投递，交互答复按 `TurnOrigin` 区分 CLI/微信。微信来源的文件、错误、进度和 UI 默认定向到来源账号用户；文件工具另支持项目 userId 目标，无微信来源时默认向项目用户发送。UI 回答者与询问对象保持一致。
- 所有微信出口使用收件用户及 `(accountId, userId)` 精确 token；缺用户/token/transport 时跳过并记录。入站 token 按实际 sender 保存，不借用其他用户的 token；不新增普通入站 sender 过滤。
- 无 HTTP server、数据库或消息队列，控制面使用 Unix Domain Socket RPC。

## 主要目录

- `src/accounts/`：微信账号 transport 的注册与生命周期。
- `src/weixin/`：iLink API、长轮询、消息归一化、媒体及发送实现。
- `src/projects/`：账号到项目的路由、项目控制器、配置和绑定账号用户范围。
- `src/sessions/`：共享 Pi 会话状态机、prompt 构造和回复结果处理。
- `src/pi/`：Pi SDK host、事件转换、Extension/UI 适配。
- `src/daemon.ts`：运行时组合根；`src/cli/`：`pi-wx` CLI 和 RPC 客户端。
- `test/unit/`、`test/integration/`：默认运行的离线单元及集成测试。
- `test/model/`：仅通过 `test:model` 显式运行的真实模型发送文件冒烟；微信出口仍使用 fake transport。

## 开发命令

在 monorepo 根目录运行：

```bash
pnpm --filter @yesifan/pi-weixin-daemon typecheck
pnpm exec biome lint packages/pi-weixin-daemon
pnpm --filter @yesifan/pi-weixin-daemon test
pnpm --filter @yesifan/pi-weixin-daemon test:model # 可选，会访问真实模型
pnpm --filter @yesifan/pi-weixin-daemon build
```

运行环境要求 Node.js `>=22.19.0`、pnpm `11.x`；当前开发与内嵌运行时基线为 Pi SDK `1.11.0`，版本和依赖以 `package.json` 与 workspace catalog 为准。UI 适配使用公开 SDK 类型；项目级标量设置仍写项目设置，不替换为 global setter。

---

## Specifications

添加、编辑或实施 spec 前，先阅读[需求与规格索引及维护规则](docs/requirements/README.md)，并按其规则维护 spec 和索引。Specs 统一存放在 `docs/requirements/`。

## 项目文档索引

本项目的机制 / 领域模型文档在 [`docs/README.md`](docs/README.md)，建议按以下顺序阅读：

1. [`docs/domain-model.md`](docs/domain-model.md) —— 实体与变量的术语基准（先读）。
2. [`docs/routing.md`](docs/routing.md) —— 消息路由与会话生命周期。
3. [`docs/ilink-protocol.md`](docs/ilink-protocol.md) —— 微信 iLink 协议机制存档。
