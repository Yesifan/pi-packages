# Changelog

## 0.8.3

### Patch Changes

- 0979b36: Update the Pi SDK baseline and the daemon's embedded Pi runtime to 1.11.0. Keep existing session directory behavior and create parent directories before persisting subagent histories and empty daemon sessions.

## 0.8.2

### Patch Changes

- a511171: Update the workspace Pi SDK and the daemon's embedded Pi runtime to 1.5.2.

## 0.8.1

### Patch Changes

- 0ab7eda: Suppress idle-close notifications for the default session while retaining non-default close notices and close-failure diagnostics.

## 0.8.0

### Minor Changes

- 1c29c4c: BREAKING: move account registration, credentials and project configuration writes to CLI commands coordinated with the read-only daemon by Linux util-linux flock. Stop the old daemon before upgrading CLI and daemon together.

  CLI account selectors accept unique, case-sensitive names only, never IDs. Configuration changes resolve names from current disk state under the shared lock. Legacy account/project mutation RPCs are rejected; use CLI configuration commands and `pi-wx reload` to apply current state.

  Separate saved configuration, runtime application and best-effort account cleanup. Reject deletion or login replacement while bound, allow confirmed-offline saves, rebuild monitors on credential changes, and expose receivers that remain after a failed stop. AccountManager now owns cancellation and receive tasks; late receive/download work cannot write caches or dispatch after cancellation. Confirm receiver shutdown before removing files; report residual files for manual cleanup without rolling back saved configuration.

  Rebuild same-name project instances when their working directory changes between desired-state snapshots, including coalesced deletion and recreation.

- e185269: BREAKING: Unify Weixin recipients around each project's bound accounts and their saved `userId`, removing the observed-participant registry. Agent replies, typing and notifications can now reach bound users before they speak in the current daemon process; directed output goes to the source account's saved user. Missing user IDs, exact recipient context tokens or transports are skipped rather than borrowing another sender's token. Inbound project routing remains unchanged and does not add sender identity filtering.
- 94aabaf: BREAKING: Frame each local RPC request with a newline so fragmented JSON and UTF-8 are buffered before dispatch. CLI and daemon versions must match; restart the daemon after upgrading. Unterminated requests are never dispatched, including at EOF, and incomplete requests close after 15 seconds of read inactivity. Each connection dispatches only its first request; responses remain EOF-delimited. Request-read timeouts are disabled before dispatch, preserving long-running broadcasts. No legacy protocol detection or automatic retries are added.

### Patch Changes

- 569aadd: Simplify internal Pi adapters, login records, account lifecycle state and monitor retry handling without changing CLI, RPC or Weixin behavior. Remove unused internal helpers and forwarding modules; keep Pi session operations behind PiSdkHost and preserve exact recipient tokens and session lifecycle safeguards.
- 2cc6a98: Fix Weixin API version metadata and client-version headers to use the shared version from the scoped package manifest.
- 47dcebc: Sanitize Weixin API failure logs and propagated errors consistently across endpoints, retaining safe operation/status classifications without upstream response bodies or credential echoes.
- 48ef465: Remove the unused context-token account inference helper; recipient delivery continues to use explicit account IDs and exact user token lookups.
- c2de661: BREAKING: Subagent creation and ordinary asks return submitted after local persistence and SDK submission, rather than a synchronous started handshake. Steering uses public steer with skill/template expansion and extension-command rejection; queued does not guarantee consumption or cancellation rollback. Agents remain busy through outstanding calls and cleanup. History restoration follows SDK defaults/fallback instead of requiring an exact historical model/thinking selection.

  During root shutdown, abort captured sessions again if an ordinary prompt resumes from an input hook and starts a run; retain the writer lock until pending calls and cleanup finish.

  Use Pi 1.4.0 official session services and lifecycle APIs while retaining history identity, ownership, trust, and role tool policies. Upgrade the daemon's embedded Pi runtime to 1.4.0 and use public UI types without changing Weixin routing or delivery behavior.

- f138783: Remove the unused mid-broadcast session guard. An already-started broadcast continues attempting all bound users after a session stops or changes; stale events and deliveries that have not started remain isolated.
- 576769b: Persist each project's default Pi session and restore it on demand after idle release or restart. Automatically use the first successfully activated session as default; add shared active/default selection, explicit new/resume/default controls, and project-wide switch notifications independent of reply targets.

  Add `pi-wx prompt` over the local UDS control plane with default, specified, or new-session selection and combinable caller/project-user reply targets. Support text-based interaction answers from subsequent local CLI prompts in the same project, preserve busy rejection and independent Agent-turn broadcasts, and allow project-scoped Weixin tool delivery independently of final reply targets. Report execution and delivery outcomes without automatic retries.

- Persist shared default session identities in daemon-owned state at the XDG state directory's `projects.json`, without writing CLI-owned project configuration. Read legacy configuration defaults as a fallback and scope runtime state to each project's name and cwd.
- a4bf61d: Preserve runtime error details when displaying merged project configuration and status in `pi-wx project list` and `show`.
- e414cdf: Buffer RPC response bytes until EOF before decoding and parsing JSON, preserving fragmented UTF-8 responses and rejecting empty or incomplete replies.
- c735613: Keep the project runtime and active/default session unchanged when an account owner changes. Only rebuild the affected receiver and clear its Weixin token caches, avoiding timing-dependent project restarts during account reloads.

## 0.7.1

### Patch Changes

- dbf7bdb: Add repository metadata required for npm provenance verification during publishing.

## 0.7.0

### Minor Changes

- 9b13a02: Upgrade the workspace Pi SDK baseline from 1.0.0 to 1.1.0.

  BREAKING: Require Node.js 22.19.0 or newer consistently across the workspace, including pi-system-prompt. Pi 1.1.0 renames the Azure provider from `azure-openai-responses` to `azure`; users of that provider must update their authentication and model/settings configuration. Existing subagent histories using the old provider can fail to resume rather than silently fall back.

  ### Azure configuration migration

  Before starting Pi or restarting pi-weixin-daemon:

  1. Back up the affected Pi configuration files. In the active agent directory (`~/.pi/agent` by default, or `PI_CODING_AGENT_DIR`), rename the provider key `azure-openai-responses` to `azure` in `auth.json`, or run `/login` in Pi again for Azure.
  2. Rename the provider key in `models.json`. In user and project `settings.json` files, update `defaultProvider`, provider prefixes in `enabledModels` patterns, and provider prefixes in `modelThinkingLevels` keys from `azure-openai-responses` to `azure` where present.
  3. Keep existing `AZURE_OPENAI_*` environment variables unchanged; the provider rename does not require renaming them.
  4. Restart Pi and pi-weixin-daemon after updating configuration, then verify the selected provider/model before sending a prompt.

  Old Azure sessions may fall back to another model when resumed, and their prompt cache is not reused. pi-subagents rejects an unavailable historical model or SDK fallback, so updating configuration alone does not guarantee old Azure child histories can be asked again. This upgrade does not rewrite or migrate persisted session histories. Start new sessions/subagents using the `azure` provider when necessary.

  BREAKING: The upgraded SDK changes tool filtering: non-empty allowlists without a tool name starting with `mcp__` can retain MCP tools, and `*` in excluded tool names is interpreted as a wildcard. Role tool selection intentionally follows these SDK defaults. MCP tools must already be connected and registered in the target session; enabling codemode does not itself connect MCP servers. An empty allowlist excludes every tool, while explicitly including a name starting with `mcp__` filters the MCP tool set. Naming only a resource helper such as `list_mcp_resources` does not trigger this filtering. Exclusions take precedence, including across dynamic registration. The package still checks allowlist entries for exact-name availability before creating the session and does not promise wildcard allowlists.

## 0.6.14

### Patch Changes

- 5dc880b: Run offline tests by default and provide an explicit `test:model` command for the optional send-file model smoke test.
- a19dae6: Upgrade the Pi SDK runtime dependencies to 1.0.0.
- fc35450: Use Weixin voice transcripts with a recognition-error note instead of downloading audio attachments, and notify the sender when the transcript is empty.

## 0.6.13

### Patch Changes

- 25e9076: Add `pi-wx broadcast --project <name> --message <text>` to notify an enabled project's bound Weixin account owners directly, with per-recipient delivery logs and failure isolation.

All notable changes to this project are documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning](https://semver.org/).
`BREAKING` sections note changes that require manual upgrade action.

---

## [0.6.12]

### Changed

- npm 包名从 `@BYKWP/pi-weixin-daemon` 改为 `@yesifan/pi-weixin-daemon`；请使用新包名安装。

## [0.6.11]

### Added

- 活动 Pi 会话中由扩展等来源触发的独立 Agent 回合，现在也会将成功的最终文本按项目参与者广播；保留微信发起回合的定向错误和 warning 处理。

## [0.6.10]

### Fixed

- 修复微信会话中扩展的 `ctx.ui.notify`、`onTerminalInput` 等非对话方法在 Pi SDK 包装后丢失的问题；不再向扩展暴露 UI 内部依赖。

### Changed

- 将 Pi SDK（`pi-coding-agent` 与 `pi-ai`）升级至 0.87.1。

## [0.6.9]

### Changed

- 单个 Agent 回合默认不再设置运行超时；仍可通过 `PI_WEIXIN_TURN_TIMEOUT_MS` 显式启用 watchdog。

## [0.6.8]

### Fixed

- 修复包名改为 `@BYKWP/pi-weixin-daemon` 后 `pi-wx --version` 错误显示 `0.0.0` 的问题。

## [0.6.7]

### Changed

- 普通 Pi 回合的微信“正在输入”状态改为每 5 秒续发，并向项目内所有已注册参与者广播；回合收尾会在等待在途续发后显式取消。

## [0.6.6]

### Changed

- `/model` 和 `/thinking` 选择器同时显示当前模型与思考强度。
- `/help`、`/status` 及选择器改用 Markdown 标题和列表，确保微信正确显示多行内容。

## [0.6.5]

### Fixed

- `/help` 命令列表改用微信可正确渲染的段落换行，避免所有命令挤在同一行。

## [0.6.4]

### Added

- daemon 内置 `weixin_send_progress` 工具，允许 Agent 在长任务中向当前微信发起者发送简短中间进度；进度不广播，也不并入最终回复。

## [0.6.3]

### Added

- 微信端新增 `/model`、`/thinking`、`/resume [latest]`、`/reload`、`/p:<prompt>` 与
  `/help <command>`。
- 模型和会话支持每页 5 项的跨消息选择；选择绑定发起者并在连续 30 秒无操作后主动超时，翻页或无效输入会重新计时，支持 `q` 退出。
- 模型与思考强度可写入 Pi 项目 settings，影响后续新会话；历史会话通过 Pi runtime 恢复并重绑扩展。

### Changed

- Slash selector 与 Pi UI ask 仲裁；只有 `/resume` 选择会阻塞项目，模型和思考选择不阻塞其他账号。

## [0.6.2]

### Fixed

- 在 project gate、媒体下载和消息归一化之前丢弃 iLink 的 BOT/非 USER 入站记录，避免
  bot 自身消息误入 Pi；为兼容旧报文，缺失 `message_type` 时仍按 USER 处理。

## [0.6.1]

### Fixed

- Pi Provider/模型错误现在从最终 assistant message 的 `stopReason/errorMessage` 提取并回复
  当前微信发起者；自动重试成功不会误报中间错误，部分输出失败会明确标记为不完整。
- daemon 命令、项目消息处理和 idle 自动关闭增加错误边界，不再只记录日志后静默返回。
- Agent 回合增加 watchdog 和 abort grace，避免 Pi 卡死后项目永久停留在 busy。

### Added

- 当前回合的 Pi extension runtime error 会作为非致命警告告知发起者。
- 用户可见错误统一进行控制字符清理、凭据脱敏和长度限制。
- 项目广播增加送达统计，微信长文本分片增加不含正文的结构化进度/失败日志。
- 新增 `PI_WEIXIN_TURN_TIMEOUT_MS` 与 `PI_WEIXIN_ABORT_GRACE_MS` 配置。

### Changed

- Agent 错误及其部分输出只回复当前回合发起者，不再广播给项目其他参与者；微信送达失败
  与 Pi runtime 故障分开处理。

## [0.6.0]

### BREAKING CHANGES

- **删除 `project set`**：`cwd` 创建后固定不可改（CLI `project set`、RPC
  `project.set`、`daemon.setProjectCwd()` 全链路移除）；`ProjectStore` 对已存在
  项目断言不改 cwd。需要改 `cwd` 的项目需删除后重建（并重新绑定账号）。

### Changed

- **架构分层（Pi host 兼容性重构，五阶段）**：只留 `src/pi/` 直接 import Pi SDK
  （含类型），对外只用领域类型；新增 `src/sessions/`（单一会话状态机）、
  `src/projects/`（ProjectController + command-router + immutable snapshot）；
  删除 `src/agent/` 与 `src/bridge/`。eslint `no-restricted-imports` 强制边界。
- **诊断 fail-closed（W1）**：extension/settings 致命错误（`PiInitializationError`）
  让该项目进入 error 态并拒消息，其它项目不受影响；`/status` 展示
  `configuredTrust` 与 `activeSessionTrust` 双字段（W7）。
- **idle 真关闭（W3）**：闲置到点后 dispose SDK runtime，下一条消息重建全新
  session；`/new` 透传 `{cancelled}`，被 `session_before_switch` 取消时如实回复。
- **微信 slash 语义（W4）**：只认 daemon 显式命令 `/help /status /abort /new
/compact`；未知 `/xxx` 回复「未知命令」，不进 Pi 也不当普通消息。

### Added

- **完整 `bindExtensions`（W5）**：`waitForIdle/newSession/fork/navigateTree/
switchSession/reload` 六动作绑定公开 API，挂在 rebind 路径。
- **UI 降级契约（W6）**：`ctx.ui.custom()` resolve undefined、`editor()` 降级为
  输入框、`theme` 返回真实最小 Theme 对象；其余 TUI 原语 no-op 不 throw。
- **`weixin_send_file` 无路径边界（W9）**：仅 `exists + isFile + sanitizeFilename`；
  权限模型 = agent 进程权限（与 bash/read/write 一致）。

### Removed

- 删除 `sessionExpired`（由单一状态机 `inactive/ready/busy/replacing/faulted` 取代）。

### Upgrade

- 若已有项目需要改 `cwd`：`pi-wx project remove <name>` 后
  `pi-wx project create <name> --cwd <新路径>`，再重新 `project <name> add <label>` 绑定账号。

---

## [0.5.4]

### Added

- **`pi-wx status` 显示版本信息**：输出首行 `pi-wx <版本> · pi (@earendil-works/pi-coding-agent) <版本>`，
  再显示 systemd --user 状态。

## [0.5.3]

### Added

- **`/status` 显示项目 trust 状态**：`PiRuntime.getStatus()` 新增 `trust` 字段，
  `/status` 输出 `Trusted: true/false`。trust 独立于 session 计算（仅读
  `~/.pi/agent/trust.json` + `defaultProjectTrust`），懒建前也能正确上报。

### Changed

- **session 懒创建**：项目/daemon 启动阶段不再创建 session，首条用户消息或 `/new`
  才经 `ensureRuntime()` 创建，避免为闲置项目空转建会话。

### Fixed

- **完善项目 trust 决策链**：`resolveProjectTrust` 不再硬编码 `trust.json === true`，
  无 saved 决策时回退全局 `defaultProjectTrust`（`always` 信任；`ask`/`never` 非交互下拒绝），
  对齐 pi 官方/CLI，修复「项目作用域配置不被 trust」。
- **`/new` 不空转**：无活跃 session 时 `/new` 不再创建空会话，提示
  「当前无会话，直接发送消息即可开始新会话。」
- **闲置自动关闭仅在有 session 时触发**：懒建前（从未发消息）项目不再误广播「会话已关闭」。

---

## [0.5.2]

### Fixed

- **修复 wx 会话未应用项目级权限配置**：pi-wx 嵌入式会话（`PiRuntime`）在创建时未接入
  项目信任解析（对齐 pi-web / `pi` CLI 的 `resourceLoaderReloadOptions.resolveProjectTrust`），
  导致 `@gotgenes/pi-permission-system` 等扩展读不到项目作用域配置，只落全局限定（如
  `external_directory: "*": ask`）。现在 `createAgentSessionServices` 显式传入
  `settingsManager` 与 `projectTrustReloadOptions`，按 `~/.pi/agent/trust.json` 解析项目信任，
  项目级 allow（如 `~/Beancount`）重新生效、不再误弹权限窗。

---

## [0.5.1]

### Added

- **入站媒体处理（参考 Hermes，不混合）**：每条 iLink 消息独立成回合；**图片**→ 多模态
  （base64 + mime）；**文件 / 视频 / 语音文件**→ 生成 **context note**（类型 + 保存路径 +
  “自己读/处理，别让用户粘贴/描述”）交给 agent；**语音**优先用 `voice_item.text`（iLink 自带的
  语音转写）**当作文本**，无转写才作为语音附件。
- **下载失败告知**：媒体下载/解密失败不再静默跳过，而是记录为 `mediaFailures`，交由 agent
  告知用户“附件下载失败”。
- **丢弃前告知（gate）**：账号**未绑定** / **项目停用** / **已绑定但项目未运行**时，回发告知
  用户（不再静默丢弃）；`transport` 层区分「未绑定/停用」文案，`ProjectManager.dispatch` 处理
  「未运行」告知。

### Changed

- `resolveInboxDir` 现在返回 `{ dir, reason }` 以区分「未绑定/停用」；
  `downloadAttachmentsFromMessage` 返回 `{ attachments, failures }`；`InboundMessage` 新增
  `mediaFailures` 字段；`extractText` 提取语音转写 `voice_item.text`。

---

## [0.5.0]

### Fixed

- **修复「权限/UI ask 死锁」**：`getupdates` 长轮询循环原本 `await onInbound(full)`，会一直等待
  turn 处理完成；而 turn 在等权限/UI 答复时又需要收到下一条消息，形成死锁（session 永久 busy、
  回复收不到）。改为在 `onInbound` 处 **fire-and-forget**，turn 进行中仍持续轮询，答复能及时收回。

### Added

- **UI / 权限 ask 答复回执**：`confirm`/`select`/`input` 收到用户答复后，回发一条确认消息告诉用户结果
  （如 `✅ 已允许：Yes` / `✅ 已确认` / `✅ 已收到：…`）。
- **超时自动拒绝（兜底）**：ask 发出后计时，用户未在时限内回复则**自动拒绝/取消**并回发
  `⏱️ 超时未收到回复，已自动拒绝/取消`。默认 **5 分钟**，环境变量 `PI_WEIXIN_UI_TIMEOUT_MS`（毫秒）覆盖。
  未识别回复时也回发 `⚠️ 无法识别…` 提示。

### Changed

- `WeixinUIContext` 的 `waitForResponse` 现在正确生效：之前 SDK 传入的 `ExtensionUIDialogOptions.timeout`
  在微信路径里**被忽略**（未映射到 broker 的 `timeoutMs`），现已按 `{ timeoutMs, signal }` 生效。

### Docs

- `docs/routing.md` 新增「UI / 权限交互（ask）」一节：答复路由、不阻塞接收、答复回执、超时自动拒绝。

---

## [0.4.0]

### Added

- **会话空闲自动关闭**（需求 ①）：项目会话 10 分钟无消息后自动关闭，向项目内参与者广播一句
  "本次会话已关闭"；下一条消息进来时**自动新建**一个会话（`ProjectRuntime` 空闲定时器 +
  惰性 `newSession`）。
- **发送者标记**（需求 ②）：入站消息交给 agent 的文本末尾追加 `-- from weixin <账号name>`
  （`buildPromptText`）。
- **同项目互通**（需求 ③）：某账号的用户发消息时，同时通知同项目内**其他**参与者，
  内容为 `"<账号name>: 消息文本"`。
- **回复广播**（需求 ④）：agent 的最终回复广播给项目内**所有**参与者（含发起者）。
- **参与者注册表**：`ProjectRuntime` 记录每个项目下"实际发过消息的 `(accountId, senderId)` + `contextToken`"；
  互通与广播一律用它，**不依赖 `account.userId`**（避免 `ilink_user_id ≠ from_user_id` 时出错）。

### Changed

- `Bridge` 增强：`BridgeDeps` 新增可选 `resolveSenderLabel` / `broadcastText`；未配置时保持 "只回发起者"。
- **每次启动新建会话**：项目启动（含 daemon 重启）由 `SessionManager.continueRecent`（恢复最近）改为
  `SessionManager.create`（总是新建），不再跨重启恢复上一个会话。
- 版本号三处硬编码统一到 `src/version.ts`（读 package.json），修正 `daemon.status` 上报的旧版本号。

### Docs

- 新增 `docs/domain-model.md`（实体/变量术语基准）、`docs/README.md`（文档索引）。
- 更新 `docs/routing.md`（消息流 + 术语对齐 + 互通/广播规划）、`AGENTS.md`（索引 docs）。

---

## [0.3.0] - BREAKING

### BREAKING CHANGES

- **CLI 命令改名**：`pi-weixin-daemon` → `pi-wx`。
  - systemd 单元名**仍为** `pi-weixin-daemon.service`；`pi-wx start` / `stop` / `restart` / `status` / `logs`
    仍操作 `systemctl --user ... pi-weixin-daemon` 与 `journalctl --user -u pi-weixin-daemon`。
- **`login` 现在必需 `--name <label>`**：`name` 是用户起的账号标识（全局唯一），账号 **id 仍为 `ilink_bot_id`**
  （扫码返回，作项目路由 key）。
- **移除 `project add <name> --account <id>`**：改为
  `project create <name> --cwd <path>` + `project <name> add <label>`。
- **账号存储新增 `name` 字段**：旧版无 `name` 的账号**不做迁移**。

### Added

- `project <name> add <label>` / `project <name> remove <label>`：按 `name` 定位账号，落库存 `ilink_bot_id`，展示按 `name`。
- `service install` 的 unit 增加 `EnvironmentFile=-%h/.config/pi-weixin-daemon/env`（`-` 前缀：缺失不致命；用于覆盖 shell 环境变量，例如模型 API key）。
- `accounts` 输出新增 `NAME`（`--name` 标识）与 `SINCE`（登录时间 `savedAt`）。
- `doctor` 新增「模型可用性检查」：解析 `defaultProvider` / `defaultModel`，判断该 provider 是否已配凭据。

### Upgrade

1. **（可选）卸载旧全局 bin**：`pnpm remove -g pi-weixin-daemon`（或 `npm uninstall -g pi-weixin-daemon`）。
2. **安装新的 `pi-wx`**：
   ```bash
   pnpm build
   pnpm pack --pack-destination release
   pnpm install -g ./release/pi-weixin-daemon-*.tgz
   ```
   之后命令变为 `pi-wx`。
3. **处理旧版（无 `name`）账号**：
   旧版 `login`（无 `--name`）保存的账号**只有 `ilink_bot_id`、没有 `name` 标识**。后果：
   - `pi-wx accounts` 里 `NAME` 列显示的是 `ilink_bot_id`（无友好名）。
   - `project <name> add <label>` 按 `name` 定位账号，**找不到这些无 name 的账号**。
   - 已在 `project` 里引用它们的，`accounts` 数组存的是 `ilink_bot_id`（仍能路由），但无法再用 `name` 操作。
     建议处理：
   - 用旧的 `ilink_bot_id`：`pi-wx logout <ilink_bot_id>` 登出无需保留的；
   - 需要保留的账号：先 `pi-wx logout <ilink_bot_id>`，再 `pi-wx login --name <label>` 重新登录（得到 `name`，可用 `project <name> add <label>` 绑定）。
   - 旧项目若 `accounts` 还引用旧 `ilink_bot_id` 且该账号已注销，请用新 `name` 重建绑定（`project create` + `project <name> add <label>`）。
4. **systemd**：单元名未变，`systemctl --user daemon-reload` 即可；如担心可重跑 `pi-wx service install`。

> 无 `name` 的旧账号不会被迁移；`pi-wx` 对它们按 `ilink_bot_id` 展示，需按上面步骤换成带 `name` 的新账号。

---

## [0.2.0]

### Added

- 单 daemon 管理多 Project（`ProjectManager` / `ProjectRuntime`）。
- `account → project` 单向路由；busy/abort/error 为 Project 作用域。
- UDS RPC 控制面 + `project` / `service` / `control` / `login` / `accounts` CLI。
- systemd 用户服务（`service install` / `start` / `logs`）。
- XDG 路径统一（config / data / state / runtime）。
- `login --name`（0.3.0 变为必选）、`pi-wx` 命令名（0.3.0 正式改名）。
