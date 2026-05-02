## Why

Linear task DRO-58 ("Проверить код на дубли и предложить исправления") asks to check the codebase for duplicate code and propose fixes, but it does not define scope, outputs, or acceptance criteria. This change establishes a repeatable audit workflow so duplicate-code findings can be detected, triaged, and converted into actionable remediation proposals without introducing unreviewed behavior changes.

## What Changes

- Add a code duplication audit capability that defines how to scan the repository for exact, near, and semantic duplicates.
- Require the audit to start with a repository inventory and explicit exclusions before reporting findings.
- Require duplicate findings to include affected files, duplicate category, impact, confidence, and suggested remediation.
- Require recommendations to be prioritized by maintenance risk, defect risk, and refactor effort.
- Define the expected deliverable as an audit report with proposed fixes, intentionally retained repetitions, follow-up candidates, and validation steps.
- Keep implementation refactors out of scope for this change unless a follow-up task explicitly approves them.

## Capabilities

### New Capabilities

- `code-duplication-audit`: Detect duplicate code, classify findings, and produce prioritized fix proposals with validation guidance.

### Modified Capabilities

- None.

## Impact

- Affects engineering workflow and review artifacts for duplicate-code analysis.
- Does not change runtime behavior, public APIs, data storage, or deployment configuration.
- May use repository-appropriate static analysis, search, and test commands during execution, but this proposal does not mandate new production dependencies.
- Creates follow-up implementation work only after duplicate findings are reviewed and prioritized.
