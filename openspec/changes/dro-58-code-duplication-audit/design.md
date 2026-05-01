## Context

DRO-58 has no detailed description or comments, so the safest interpretation is an engineering audit rather than an immediate refactor. Duplicate code can appear as exact copied blocks, near-duplicates with small edits, or semantically equivalent logic expressed differently. A useful result must separate true maintenance risks from harmless repetition, generated files, tests with deliberate fixtures, and framework boilerplate.

## Goals / Non-Goals

**Goals:**

- Identify meaningful duplicate code in the repository.
- Exclude generated, vendored, build output, and intentionally repeated fixture code from findings.
- Classify each finding by duplication type, risk, confidence, and affected ownership area.
- Propose concrete fixes that fit the existing codebase patterns.
- Provide validation steps for each recommended fix.

**Non-Goals:**

- Automatically refactor duplicate code as part of this proposal.
- Introduce new shared abstractions where duplication is clearer or safer than coupling unrelated flows.
- Rewrite architecture, formatting, or naming outside the duplicate-code findings.
- Require a specific duplicate-detection tool across all future repositories.

## Decisions

- Use a two-pass audit. First run broad detection with repository-appropriate tools and search patterns; then manually review candidates for semantic relevance and false positives.
- Classify findings as exact duplicate, near duplicate, semantic duplicate, repeated configuration, repeated test fixture, generated/vendor duplicate, or acceptable intentional repetition.
- Recommend fixes only for findings where shared behavior, helper extraction, data-driven configuration, or consolidation would reduce real maintenance risk.
- Include a validation plan per fix proposal, such as targeted tests, type checks, lint checks, or manual scenario verification.
- Preserve existing local conventions when recommending abstractions, module boundaries, and naming.

## Risks / Trade-offs

- Static duplicate detectors can over-report boilerplate and under-report semantic duplication.
- Over-abstraction can create coupling that is worse than the original duplication.
- Some duplicate fixes may require broader tests before implementation if current coverage is weak.
- Repositories with many generated or vendored files need explicit exclusions to keep results useful.
