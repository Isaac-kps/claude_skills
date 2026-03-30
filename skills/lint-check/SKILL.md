---
description: Run project linters and report all violations
---

# Skill: Lint Check

Detects and runs the project's configured linter(s), then surfaces all violations in a structured format.

## When to invoke

- When asked to "lint", "run lint", or "check linting"
- As Step 1 of the pre-review pipeline

## What to do

1. **Detect linter** — check for config files in order:
   - JavaScript/TypeScript: `.eslintrc*`, `eslint.config.*`, `.prettierrc*`
   - Python: `.pylintrc`, `pyproject.toml [tool.pylint]`, `flake8`, `ruff.toml`
   - Ruby: `.rubocop.yml`
   - Go: `golangci-lint`
   - Fallback: check `package.json` scripts for `lint` key

2. **Run the linter** via Bash using the project's own script where available:
   - `npm run lint` / `pnpm lint` / `yarn lint`
   - `eslint . --format json` for structured output
   - `pylint <src>` / `ruff check .`
   - `rubocop`

3. **Parse output** — extract:
   - File path
   - Line number
   - Rule / error code
   - Severity (error vs warning)
   - Message

4. **Report** — group by severity (errors first), then by file

## Output format

```
## Lint Results

**Status:** ✅ Clean / ❌ N errors, N warnings

### Errors (must fix)
| File | Line | Rule | Message |
|---|---|---|---|
...

### Warnings (recommended)
| File | Line | Rule | Message |
|---|---|---|---|
...
```

## Notes

- If no linter config is found, inform the team and suggest setting one up
- Auto-fixable issues: note which violations can be fixed with `--fix` / `--write`
- Do not modify files — report only, unless explicitly asked to auto-fix
