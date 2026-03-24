# Codex Skills Pack

Reusable engineering workflow skills for Codex.

## Included skills
1. `issue-to-spec`
2. `implement-from-spec`
3. `pr-guard`
4. `deploy-check`
5. `api-transaction-check`
6. `ui-regression-check`

## Install one skill
```bash
python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo <your-org>/codex-skills-pack \
  --path issue-to-spec
```

## Install all skills
```bash
python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo <your-org>/codex-skills-pack \
  --path issue-to-spec \
  --path implement-from-spec \
  --path pr-guard \
  --path deploy-check \
  --path api-transaction-check \
  --path ui-regression-check
```

Restart Codex after install.

## Notes
- These are generic templates. Customize commands/examples for your repo.
- Keep each skill self-contained under its folder with `SKILL.md`.
