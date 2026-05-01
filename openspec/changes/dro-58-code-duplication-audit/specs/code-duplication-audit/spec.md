## ADDED Requirements

### Requirement: Repository Duplicate Audit
The audit process SHALL inspect the repository for exact, near, and semantic duplicate code while excluding generated, vendored, build output, and intentionally repeated fixture content.

#### Scenario: Duplicate scan is prepared
- **WHEN** an engineer starts the duplicate-code audit
- **THEN** the audit scope, repository-specific exclusions, and selected detection methods are documented before findings are reported

#### Scenario: Duplicate candidates are reviewed
- **WHEN** duplicate candidates are produced by tools or manual search
- **THEN** each candidate is reviewed to distinguish actionable duplication from false positives, generated content, framework boilerplate, and intentional repetition

### Requirement: Duplicate Finding Classification
Each reported duplicate finding SHALL include affected files, duplicate category, duplicated behavior, confidence level, impact, and rationale for whether it is actionable.

#### Scenario: Actionable duplicate is reported
- **WHEN** a duplicate introduces maintenance risk, inconsistent behavior risk, or unnecessary repeated business logic
- **THEN** the finding includes enough context for a reviewer to understand where the duplication exists and why it should be addressed

#### Scenario: Intentional repetition is retained
- **WHEN** repeated code is clearer or safer than introducing shared coupling
- **THEN** the audit records the repetition as intentionally retained with a concise reason

### Requirement: Prioritized Remediation Proposals
The audit deliverable SHALL provide prioritized fix proposals for actionable duplicate findings and SHALL include validation guidance for each proposed fix.

#### Scenario: Fix proposal is created
- **WHEN** a duplicate finding is marked actionable
- **THEN** the proposal identifies the recommended remediation, priority, estimated effort, expected risk, and validation steps

#### Scenario: Final report is delivered
- **WHEN** the audit is complete
- **THEN** the final report lists actionable findings, intentionally retained repetitions, recommended follow-up tasks, and commands or checks used during the audit
