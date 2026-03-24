---
name: deploy-check
description: Run dev deployment workflow safely and consistently. Use when asked to migrate/deploy API or app, verify outputs, or provide deploy status and rollback-ready notes.
---

# Deploy Check

Execute deploy operations in a deterministic order and report outcomes clearly.

## Workflow

1. Confirm branch and working tree state.
- Run `git branch --show-current`.
- Run `git status --short`.
- Warn if unrelated uncommitted files exist before deploy.

2. Build and verify locally before deploy.
- Build impacted packages first.

3. Run migrations only when schema changed.
- Capture migration IDs applied.

4. Deploy changed services/stacks.
- Capture stack result and outputs.

5. Deploy web/app when changed.
- Capture invalidation/deploy IDs and status.

6. Run smoke checks.
- Health endpoint and key route checks.

7. Return a deploy report.
- Include: branch, commit hash, migrations, deploy status, invalidation/deploy ID, and follow-up test advice.

## Output Contract

Always provide these sections:
- `Preflight`
- `Build`
- `Migration`
- `Deploy`
- `Smoke`
- `Rollback anchor`

## Guardrails

- Never run destructive git commands.
- Never hide a failed step; report exact command and error summary.
- If cloud auth is expired, request re-auth and continue after refresh.
