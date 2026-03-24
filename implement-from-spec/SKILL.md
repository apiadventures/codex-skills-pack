---
name: implement-from-spec
description: Implement features from an approved spec with strict quality gates. Use when coding from issue/spec requirements and enforce coding standards, test-first flow, and documentation updates.
---

# Implement From Spec

Implement features from a finalized spec with predictable quality and delivery discipline.

## Required Inputs

- Approved spec or issue link
- Scope boundaries (in/out)
- Target branch

If requirements are ambiguous, stop and request clarification before coding.

## Execution Workflow

1. Convert spec into implementation tasks.
- Order by dependency: schema -> API -> UI -> tests -> docs.
- Mark risks and assumptions explicitly.

2. Apply coding standards before writing code.
- Keep model simple; do not add extra IDs/state without justification.
- Reuse existing modules/components before creating new ones.
- Keep changes minimal and scoped.
- No unrelated refactors in the same change.

3. Test-first implementation (default).
- Add or update tests before or alongside implementation.
- Cover success path + key failure path per changed behavior.
- For API writes: include transaction/audit expectations where applicable.

4. Implement in checkpoints.
- Checkpoint A: data/model/migrations
- Checkpoint B: API/service logic
- Checkpoint C: UI behavior
- Checkpoint D: tests + docs

5. Validate each checkpoint.
- Run targeted tests first, then broader suite.
- Build impacted packages.
- Report failures immediately with root cause and fix plan.

6. Update documentation (mandatory).
- Update relevant docs.
- If API contract changed, update API docs.
- If data model changed, update model docs/migration notes.
- Include usage notes for operators/testers when behavior changes.

7. Prepare merge-ready summary.
- Files changed by area
- Test/build evidence
- Migration/deploy impact
- Rollback anchor recommendation

## Output Contract

Return sections in this order:
- `Scope`
- `Implementation plan`
- `Changes made`
- `Validation run`
- `Docs updated`
- `Risks / follow-ups`

## Guardrails

- Never guess requirements; ask when unclear.
- Never skip documenting breaking or behavioral changes.
- Never claim tests/deploys ran unless command evidence exists.
