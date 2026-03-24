---
name: api-transaction-check
description: Validate API routes for transaction safety and audit atomicity. Use when reviewing API write-path changes, especially routes with multiple sequential DB writes.
---

# API Transaction Check

Detect transaction anti-patterns in API route changes and provide concrete fixes.

## Workflow

1. Scope changed API files.
- Compare branch diff against `origin/main`.
- Focus on route and shared API logic files.

2. Identify multi-write handlers.
- Flag route handlers that perform 2+ sequential writes.
- Verify they use explicit transaction wrappers.

3. Verify query helper usage.
- Inside transactions: use transaction-scoped query helper.
- Outside transactions: normal query helper for reads/single writes.

4. Verify audit atomicity.
- If route is transactional, ensure audit logs are written in the same transaction.

5. Verify side-effect boundaries.
- Flag SES/Cognito/S3/external API calls inside transactions.
- Require these calls to happen after commit.

6. Produce findings and fixes.
- For each finding: file, route, risk, and patch strategy.

## Output Contract

Return:
- `Findings` ordered by severity
- `Routes reviewed`
- `Safe routes`
- `Recommended fixes`

## Guardrails

- Do not rewrite business logic when only transaction wrapping is needed.
- Prefer minimal-diff fixes.
- Preserve existing error semantics unless change is explicitly requested.
