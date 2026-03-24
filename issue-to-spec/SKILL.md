---
name: issue-to-spec
description: Convert an issue into an implementation-ready spec with acceptance criteria, test plan, and deploy plan. Use when starting feature work and before coding.
---

# Issue to Spec

Convert issue text into a coding-ready plan with no ambiguity.

## Workflow

1. Read issue and project context.
- Pull issue (for example: `gh issue view <id>`).
- Identify area: API, app, infra, data model, docs.
- Identify constraints already agreed in repo context.

2. Clarify before coding.
- List assumptions and unknowns.
- Ask focused questions when behavior is ambiguous.
- Do not implement until critical decisions are resolved.

3. Produce implementation spec.
- Include:
  - Problem statement
  - In-scope / out-of-scope
  - API contract changes
  - Data model / migration changes
  - UI behavior and states
  - Error handling and edge cases
  - Security/permission impact

4. Define acceptance criteria.
- Use concrete Given/When/Then criteria.
- Include role-based behavior where relevant.

5. Define test plan.
- Unit tests
- Integration/API tests
- Manual QA checklist by route
- Regression checks for impacted paths

6. Define deploy and rollback plan.
- Migration order
- Deploy order
- Smoke checks
- Rollback anchor

## Output Contract

Return sections in this order:
- `Summary`
- `Clarifications`
- `Spec`
- `Acceptance Criteria`
- `Test Plan`
- `Deploy/Rollback`

## Guardrails

- Keep model simple; avoid extra IDs/state unless justified.
- Prefer reuse/extraction over duplicated UI/API logic.
- Explicitly call out any breaking change.
