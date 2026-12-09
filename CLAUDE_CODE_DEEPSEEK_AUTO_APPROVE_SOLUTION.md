# Claude Code 基于 DeepSeek API 的自动批准方案记录

> 日期：2026-12-09
> 环境：Windows 11 / VS Code + Claude Code 扩展 v2.1.340
> 后端：DeepSeek Anthropic 兼容 API（`https://api.deepseek.com/anthropic`）
> 模型：`deepseek-flash[1m]`（主模型）、`deepseek-v4-pro[1m]`（Opus/Sonnet 槽位）

## 1. 目标

在 Claude Code 接入 DeepSeek API 的前提下启用"自动批准"：让 Claude 执行文件编辑、Bash 命令等操作时不再逐项弹出审批。

## 2. 背景：Claude Code 的权限模式

| 模式（配置值） | 行为 |
|---|---|
| Manual（`default` / `manual`） | 标准模式：文件修改、Bash 命令、网络请求均需批准 |
| Accept edits（`acceptEdits`） | 自动接受工作目录内的文件编辑，以及 `mkdir/touch/rm/rmdir/mv/cp/sed`；其他 Bash 命令仍需批准 |
| Plan（`plan`） | 只读探索，不修改源码 |
| Auto（`auto`） | 由 Anthropic 服务端分类器（classifier）审查后自动放行 |
| Don't ask（`dontAsk`） | 不弹询问；凡是需要审批的操作直接拒绝（是"自动拒绝"，不是自动批准） |
| Bypass permissions（`bypassPermissions`） | 跳过所有权限检查，全部放行 |

切换方式：VS Code 扩展点击输入框底部的**模式指示器**；终端 CLI 用 `Shift+Tab` 循环；也可通过设置 `permissions.defaultMode` 指定新会话的起始模式。

## 3. 关键结论：原生 Auto 模式在 DeepSeek 后端不可用

Auto 模式的动作审查由 **Anthropic 服务端的 classifier** 完成，且只支持特定 Claude 模型：

- Anthropic API / AWS 上的 Claude Platform / Google Cloud（Anthropic managed）：Opus 4.6+、Sonnet 4.6+、Haiku 5.5、Fable
- Amazon Bedrock / Google Cloud Agent Platform / Microsoft Foundry：Sonnet 5+、Opus 4.7+、Haiku 5.5、Fable

当 `ANTHROPIC_BASE_URL` 指向 `https://api.deepseek.com/anthropic` 时，该端点不会透传 Claude Code 的服务端安全审查；DeepSeek 模型也不在支持列表中。

### 3.1 实测验证

使用 VS Code 扩展内置的 `claude.exe`，在 print 模式下发起一次需要审批的 Bash 调用：

```bash
claude -p 'Run exactly this Bash command with the Bash tool, then report its exact output: node -e "console.log(41+1)"' \
  --permission-mode auto --output-format json
```

结果：动作被拒绝，模型收到如下错误：

```
Auto mode is unavailable: its safety check does not run for this session, so Bash was not run.
Other actions that need the check will be denied too, and retrying won't help.
```

JSON 输出中记录（节选）：

```json
"permission_denials": [
  {
    "tool_name": "Bash",
    "tool_use_id": "call_00_...",
    "tool_input": { "command": "node -e \"console.log(41+1)\"" },
    "auto_mode_unchecked": "no_check_in_session"
  }
]
```

调试日志进一步说明：

```
Auto mode can't check actions in this session. Its safety check runs on the server,
and your requests go through api.deepseek.com, which doesn't pass it through.
```

### 3.2 结论

- `--permission-mode auto`、`permissions.defaultMode: "auto"` 在 DeepSeek 后端均无效。
- VS Code 中选择 Auto 会退回 Manual；`claude -p` 等无人应答场景会直接拒绝需要审查的操作。
- 该限制来自服务端审查链路与模型支持范围，无法通过本地配置绕过。

## 4. 采用的方案：Bypass permissions（全自动）

### 4.1 配置修改

**① Claude Code 用户设置** `%USERPROFILE%\.claude\settings.json`（即 `~/.claude/settings.json`），在现有配置中加入：

```json
"permissions": {
  "defaultMode": "bypassPermissions"
}
```

（`model`、`effortLevel`、`modelSettings` 等原有配置保持不变。）

**② VS Code 用户设置** `%APPDATA%\Code\User\settings.json`：

```json
"claudeCode.allowDangerouslySkipPermissions": true,
"claudeCode.initialPermissionMode": "bypassPermissions",
```

两项缺一不可：

- `claudeCode.allowDangerouslySkipPermissions`：允许扩展出现并使用 Bypass 模式。没有它，扩展会忽略 `defaultMode: "bypassPermissions"` 并退回 Manual。
- `claudeCode.initialPermissionMode`：新会话起始模式的最高优先级（高于"上次手动选择的模式"和全局 `defaultMode`），保证每个新对话都自动以 Bypass 启动，无需重复配置。
- 该设置只接受 `default`/`manual`、`acceptEdits`、`plan`、`bypassPermissions`，**不接受 `auto`**。

### 4.2 生效方式

1. VS Code 执行 `Ctrl+Shift+P` → `Developer: Reload Window`。
2. 新开一个 Claude Code 对话，自动以 Bypass permissions 启动。
3. 首次启用如弹出风险确认，选择接受；之后不再提示。
4. 已打开的旧会话不会热切换：点击输入框底部模式指示器 → 选 **Bypass permissions**（仅当前会话生效），或直接开新会话。

### 4.3 验证结果

- 两个设置文件均通过 JSON 解析校验，关键值已确认：
  - `~/.claude/settings.json` → `permissions.defaultMode = "bypassPermissions"`
  - VS Code → `claudeCode.allowDangerouslySkipPermissions = true`，`claudeCode.initialPermissionMode = "bypassPermissions"`
- 功能验证：新会话中让 Claude 执行任意 Bash 命令（如 `node -e "console.log(42)"`），不再出现审批提示即表示生效。

## 5. 风险与边界

- Bypass 模式跳过所有权限检查（Bash、文件写入、网络请求），模型可以不经确认执行任意命令。
- 仍保留少数硬性保护：显式 `ask` 规则、`AskUserQuestion`、关键路径 `rm`/`rmdir` 等。
- 建议只在可信工作目录中使用，不要在含敏感凭据或生产系统的目录中放任模型自由执行。
- 项目级 `.claude/settings.json` 或 `.claude/settings.local.json` **无法**授予 `auto`/`bypassPermissions`（会被忽略），必须写在用户级或 managed 设置中。
- VS Code 扩展的起始模式不读取项目 `.claude/` 设置，只认用户级设置、上次选择或内置默认。

## 6. 回退方法

- **恢复逐项审批**：删除 VS Code 设置中的 `claudeCode.allowDangerouslySkipPermissions` 与 `claudeCode.initialPermissionMode` 两行，并删除 `~/.claude/settings.json` 中的 `permissions` 段，然后 Reload Window。
- **降低危险度但不完全关闭**：把 `claudeCode.initialPermissionMode` 改为 `acceptEdits`（自动接受编辑，Bash 仍询问），或改为 `default`（全部询问）。
- 也可在模式指示器中为当前会话临时切回 Manual / Accept edits。

## 7. 备选方案：Accept edits + allow 白名单（更稳妥）

若不想完全跳过权限检查，可使用：

```json
"permissions": {
  "defaultMode": "acceptEdits",
  "allow": [
    "Bash(git status)",
    "Bash(git diff *)",
    "Bash(git log *)"
  ]
}
```

效果：工作目录内的文件编辑和常见文件命令自动放行；其他 Bash 命令仍会询问。每次在审批弹窗选择 "Yes, and don't ask again for: xxx" 会把该规则永久写入 allow 列表，常用命令很快不再打断。

## 8. 参考

- 权限模式：https://code.claude.com/docs/en/permission-modes
- 权限配置：https://code.claude.com/docs/en/permissions
- 设置项：https://code.claude.com/docs/en/settings
- Auto 模式配置：https://code.claude.com/docs/en/auto-mode-config
