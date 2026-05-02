## 1. Audit Preparation

- [ ] 1.1 Inventory repository languages, package managers, source directories, and test commands.
- [ ] 1.2 Define exclusions for generated files, vendored dependencies, build outputs, snapshots, lockfiles, and deliberate fixtures.
- [ ] 1.3 Select repository-appropriate duplicate detection methods, combining static tools with targeted search where needed.
- [ ] 1.4 Record the audit scope, excluded paths, and commands planned for the final report.

## 2. Duplicate Detection

- [ ] 2.1 Run exact and near-duplicate scans across production code.
- [ ] 2.2 Search for semantic duplicates in high-risk areas such as validation, parsing, authorization, data mapping, and API/client logic.
- [ ] 2.3 Review scan output manually and remove false positives or intentional repetitions.
- [ ] 2.4 Capture commands, tool versions, and notable scan limits that affect confidence.

## 3. Findings Triage

- [ ] 3.1 Record each finding with affected files, duplicate category, duplicated behavior, confidence, and risk.
- [ ] 3.2 Rank findings by maintenance impact, defect risk, implementation effort, and likely test coverage.
- [ ] 3.3 Identify findings that should remain duplicated and document the reason.
- [ ] 3.4 Group related findings that should be handled by the same follow-up refactor.

## 4. Fix Proposals

- [ ] 4.1 Propose a concrete remediation for each actionable finding.
- [ ] 4.2 Include expected validation steps for each proposed fix.
- [ ] 4.3 Produce the final audit report for DRO-58 with prioritized recommendations and follow-up task candidates.
- [ ] 4.4 Review the report against the OpenSpec requirements before marking the audit complete.
