# Changelog

## 0.3.1

### Patch Changes

- 0979b36: Update the Pi SDK baseline and the daemon's embedded Pi runtime to 1.11.0. Keep existing session directory behavior and create parent directories before persisting subagent histories and empty daemon sessions.

## 0.3.0

### Minor Changes

- 36e1eb8: BREAKING: Pi loads each extension from the package-root `index.js`, which delegates to compiled JavaScript in `dist/`. If your configuration references or filters an old entry (`src/index.ts`, `dist/index.js`, or `extensions/`), change it to `index.js` relative to that package. Package-name and package-directory installs pick up the new entry automatically.

### Patch Changes

- a511171: Update the workspace Pi SDK and the daemon's embedded Pi runtime to 1.5.2.

## 0.2.0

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

All notable changes to this package are documented here. The format follows Keep a Changelog.

## [0.1.1] - 2026-09-28

### Changed

- Renamed the npm package from `@BYKWP/pi-system-prompt` to `@yesifan/pi-system-prompt`; install using the new name.

## [0.1.0]

### Added

- `/system-prompt` command for viewing the system prompt and tools sent to the model.
