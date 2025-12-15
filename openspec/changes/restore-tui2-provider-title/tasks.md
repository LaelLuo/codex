## 1. Implementation
- [x] 在 `tui2/src/slash_command.rs` 增加 `SlashCommand::Provider` 与 `SlashCommand::Title`，并保证出现在 slash popup/补全/派发逻辑中。
- [x] 在 `tui2/src/chatwidget.rs` 实现 `/provider` 的派发与弹窗（参考 `tui/src/chatwidget.rs:open_provider_popup`）。
- [x] 为 `/provider` 增加必要的事件/状态更新：在 `tui2/src/app_event.rs` 增加 `AppEvent::UpdateModelProvider`，并在 `tui2/src/app.rs` 中处理它。
- [x] 在 `tui2/src/chatwidget.rs` 实现 `/title`：弹出输入框并将标题写入 rollout 的 `session_meta` header（参考 `tui/src/chatwidget.rs:open_title_prompt` 与 `rewrite_session_title`）。
- [x] 更新 `tui2/src/resume_picker.rs`：加载 `SessionMetaLine.meta.title`，在列表中展示并允许搜索 title；无 title 时回退到 preview。
- [x] 补充/更新 `codex-tui2` 的测试与快照（如 slash popup 与 resume picker 输出发生变化）。

## 2. Validation
- [x] 在 `codex-rs/` 目录运行 `just fmt`。
- [x] 在 `codex-rs/` 目录运行 `just fix -p codex-tui2`。
- [x] 运行 `cargo test -p codex-tui2`。
- [x] 如变更触及 `common/core/protocol` 等共享 crate，再运行 `cargo test --all-features`（交互场景下先征求确认）。
