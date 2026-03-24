---
name: ui-regression-check
description: Run targeted UI regression checks across role-critical routes. Use before deploy or merge when UI/layout/navigation changes were made.
---

# UI Regression Check

Execute a fast, route-based regression pass for UI changes.

## Workflow

1. Preflight
- Build app.
- Record branch and commit hash.

2. Check critical navigation + landing routes
- Validate key role-based entry routes and primary navigation routes.

3. Check known fragile areas
- Masthead/navigation consistency
- Secondary nav visibility/positioning
- Mobile drawer z-index and open/close behavior
- Form row layout regressions
- Date formatting consistency (no raw ISO strings in UI)

4. Check role journey smoke
- Login + core task path for each role.

5. Record results
- PASS/FAIL per route and scenario
- Attach screenshots or exact error payload for failures

## Output Contract

Return:
- `Build status`
- `Route checks`
- `Journey checks`
- `Failures`
- `Go/No-go recommendation`

## Guardrails

- Report only verified outcomes.
- Distinguish backend/API failure vs UI regression.
- Keep checklist short and high signal.
