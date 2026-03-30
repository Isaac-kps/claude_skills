---
description: Run the local test suite and report results
---

# Skill: Local Testing

Detects and runs the project's test suite locally, reporting pass/fail results and surfacing failure details.

## When to invoke

- When asked to "run tests", "test locally", or "check tests"
- As Step 2 of the pre-review pipeline

## What to do

1. **Detect test runner** — check in order:
   - `package.json`: look for `test` script, or devDependencies containing `jest`, `vitest`, `mocha`, `jasmine`
   - Python: `pytest.ini`, `pyproject.toml [tool.pytest]`, `setup.cfg [tool:pytest]`
   - Go: `go test ./...`
   - Other: `Makefile` with `test` target

2. **Run the test suite** via Bash:
   - `npm test` / `pnpm test` / `yarn test`
   - `npx jest --coverage` / `npx vitest run`
   - `pytest -v --tb=short`
   - `go test ./... -v`

3. **Capture results**:
   - Total tests run
   - Passed / Failed / Skipped counts
   - For each failure: test name, file, line, error message, stack trace (first 5 lines)
   - Coverage summary if available

4. **Report** — failures first, then summary

## Output format

```
## Test Results

**Status:** ✅ All passing / ❌ N failed
**Total:** N tests — N passed, N failed, N skipped
**Coverage:** N% (if available)

### Failed Tests
#### <Test Name>
- **File:** path/to/test.ts:42
- **Error:** <error message>
- **Trace:** <first 3 lines of stack trace>

### Summary
...
```

## Notes

- If tests take >5 minutes, report what's running and surface partial results
- Do not modify test files — report only
- If no test suite is found, flag it as a code quality risk
- For watch-mode test runners, run in single-pass mode (`--run`, `--watchAll=false`)
