# Change: 恢复 tui2 的 `/provider` 与 `/title`，并修复 resume picker 标题展示

## Why
- `tui2` 模式下缺少内建 `/provider` 与 `/title` slash command，导致命令无法使用。
- `tui2` 的 resume picker 未展示（也无法搜索）已写入 rollout 的 session title，导致标题功能在 picker 视图中“失效”。

## What Changes
- 在 `tui2` 中补齐内建 slash command：`/provider`、`/title`（包含弹窗/Tab 补全/回车派发）。
- `/provider`：提供 provider 选择弹窗，并将选择结果应用到后续 turn（运行时配置更新）。
- `/title`：弹出输入框收集标题，将标题持久化写入当前会话 rollout 的 `session_meta` header。
- `tui2` resume picker：读取并展示 `SessionMetaLine.meta.title`；搜索时也匹配 title（无 title 时回退到 preview）。

## Impact
- Affected specs:
  - `tui2-slash-commands`
  - `tui2-resume-picker`
- Affected code (expected):
  - `codex-rs/tui2/src/slash_command.rs`
  - `codex-rs/tui2/src/chatwidget.rs`
  - `codex-rs/tui2/src/app_event.rs`
  - `codex-rs/tui2/src/app.rs`
  - `codex-rs/tui2/src/resume_picker.rs`

