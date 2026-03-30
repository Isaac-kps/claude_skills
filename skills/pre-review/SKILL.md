---
description: Run the full pre-review pipeline before opening a PR
---

# Skill: Pre-Review

Orchestrates the full automated pre-review pipeline — lint, tests, code quality, functionality, and refactoring — before a human reviewer looks at the code.

## When to invoke

- Before opening a pull request
- After completing a feature or bug fix
- When asked to "pre-review", "run pre-review", or "check my code before PR"

## What to do

Run each step **sequentially**. Collect all findings. Produce a single consolidated report at the end.

### Step 1 — Lint Check
1. Detect the project's linter config (ESLint, Prettier, Pylint, RuboCop, etc.) from config files in the root
2. Run the linter via Bash: `npm run lint`, `eslint .`, `pylint`, etc.
3. Capture all violations with file, line, and rule

### Step 2 — Local Testing
1. Detect the test runner (Jest, Vitest, Pytest, Mocha, etc.) from `package.json` or config files
2. Run the full test suite: `npm test`, `pytest`, etc.
3. Record: total tests, passed, failed, skipped, any error output

### Step 3 — Code Quality Review
Launch a Sonnet agent to:
- Identify functions/classes with high cyclomatic complexity
- Flag duplicated logic that could be abstracted
- Note missing or inadequate test coverage for changed files
- Highlight any hardcoded values, magic numbers, or secrets

### Step 4 — Functionality Review
Launch a Sonnet agent to:
- Read the diff of changed files (`git diff main` or `git diff origin/main`)
- Check logic correctness: are conditions right? Are edge cases handled?
- Flag potential null/undefined errors, off-by-one errors, missing error handling
- Check that the code does what it claims to do

### Step 5 — Refactoring Review
Launch a Sonnet agent to:
- Identify code that violates DRY, SOLID, or project conventions
- Suggest specific, actionable refactors (not general advice)
- Flag tech debt introduced by the change
- Note any deprecated APIs or patterns in use

## Output

Save a consolidated report to `report/pre-review/pre-review-<YYYY-MM-DD-HHmm>.md`.

### Report format

```markdown
# Pre-Review Report — <YYYY-MM-DD HH:mm>

**Branch:** <current branch>
**Files changed:** N

---

## Summary
| Check | Status | Issues Found |
|---|---|---|
| Lint | ✅ Pass / ❌ Fail | N |
| Tests | ✅ Pass / ❌ Fail | N passed, N failed |
| Code Quality | N issues | — |
| Functionality | N issues | — |
| Refactoring | N suggestions | — |

---

## Lint Violations
...

## Test Results
...

## Code Quality Issues
...

## Functionality Issues
...

## Refactoring Suggestions
...
```

## Notes

- Always run lint and tests first — if these fail, surface them immediately and note that quality/functionality review may be incomplete
- Confidence threshold: only surface issues you are ≥75% confident are real problems
- Do not flag style issues already covered by the linter
- Do not re-run if a report for this branch already exists in the last 30 minutes (check `report/pre-review/`)
