## ADDED Requirements

### Requirement: resume picker 展示 session title
The system SHALL display `SessionMetaLine.meta.title` in the `tui2` resume picker when present, and fall back to the first-user-message preview when absent.

#### Scenario: 有 title 时展示 title
- **GIVEN** a recorded session has `SessionMetaLine.meta.title` set
- **WHEN** the user opens the `tui2` resume picker
- **THEN** the picker SHALL display the title for that session

#### Scenario: 无 title 时回退到 preview
- **GIVEN** a recorded session has no `SessionMetaLine.meta.title`
- **WHEN** the user opens the `tui2` resume picker
- **THEN** the picker SHALL display the preview text for that session

### Requirement: resume picker 搜索匹配 title
The system SHALL include session title text in the `tui2` resume picker search matching.

#### Scenario: 使用 title 命中搜索
- **GIVEN** a recorded session has a title set
- **WHEN** the user types a query that matches the title
- **THEN** the session SHALL be included in the filtered results

