## ADDED Requirements

### Requirement: `tui2` 支持 `/provider`
The system SHALL expose a built-in `/provider` slash command in `tui2` that opens a provider selection UI and applies the selected provider to subsequent turns.

#### Scenario: 选择 provider 并生效
- **GIVEN** the user is running the `tui2` UI
- **WHEN** the user enters `/provider` and selects a provider from the list
- **THEN** the active session's model provider SHALL update to the selected provider
- **AND** subsequent requests SHALL use the selected provider

### Requirement: `tui2` 支持 `/title`
The system SHALL expose a built-in `/title` slash command in `tui2` that prompts for a session title and persists it to the session rollout `session_meta` header.

#### Scenario: 设置 session title
- **GIVEN** the current session has a known rollout path
- **WHEN** the user enters `/title` and submits a non-empty title
- **THEN** the system SHALL persist the title in the rollout `session_meta` header
- **AND** the title SHOULD be visible in the `tui2` resume picker

