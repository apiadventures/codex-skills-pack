---
name: pr-guard
description: Enforce PR hygiene for focused scope, commit discipline, and release notes. Use when preparing a PR, reviewing a branch before merge, or validating rollback safety.
---

# PR Guard

Apply strict PR hygiene checks before opening or merging PRs.

## Workflow

1. Verify branch scope.
- Run `git fetch origin main`.
- Run `git diff --name-only origin/main...HEAD`.
- Group changed files by domain: API, app, infra, docs, migrations.
- Flag unrelated domains.

2. Verify commit discipline.
- Run `git log --oneline origin/main..HEAD`.
- Ensure commits are focused and understandable.
- If mixed concerns exist, recommend split/cherry-pick strategy.

3. Verify migration safety.
- If migration files changed, require migration ID list in PR summary.
- Ensure API/app consumers are included when schema changed.

4. Verify validation evidence.
- Require command evidence for relevant checks (build/test/deploy/smoke).
- If not run, mark as not verified.

5. Build PR body with release notes.
- Include:
  - Summary
  - Files/areas touched
  - Migrations
  - Validation run
  - Deploy status
  - Rollback anchor commit

## Output Contract

Return:
- `Scope check: PASS/FAIL`
- `Commit hygiene: PASS/FAIL`
- `Validation evidence: PASS/FAIL`
- `Merge recommendation: SAFE / SAFE WITH CONDITIONS / NOT SAFE`

## Guardrails

- Do not claim tests/deploys ran if they did not.
- Prefer narrow PRs over convenience merges.
- If branch includes multiple issues, explicitly list issue IDs and rationale.
