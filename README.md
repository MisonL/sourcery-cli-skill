# sourcery-cli-skill

Codex skill for running Sourcery CLI as a local Python code review tool.

## What It Does

- Reviews local Python code with `sourcery review`
- Supports diff-scoped review with `--diff`
- Supports CI-style gating with `--check`
- Supports safe automatic refactors with `--fix`
- Documents the auth boundary for private or closed-source projects

## Files

- `SKILL.md`: skill trigger metadata and workflow instructions
- `agents/openai.yaml`: Codex UI metadata

## Validate

```bash
uv run --with pyyaml python /Users/mison/.codex/skills/.system/skill-creator/scripts/quick_validate.py /Volumes/Work/code/sourcery-cli-skill
```

## Sourcery CLI Check

```bash
sourcery --version
sourcery --verify
```

For private or closed-source projects, run `sourcery login` before `sourcery review`.
