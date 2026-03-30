---
description: Analyse code quality — complexity, duplication, coverage gaps, and bad patterns
---

# Skill: Code Quality Review

Performs a static analysis of changed code, focusing on complexity, duplication, test coverage gaps, and common bad patterns.

## When to invoke

- When asked to "check code quality", "quality review", or "analyse my code"
- As Step 3 of the pre-review pipeline

## What to do

1. **Identify changed files** — run `git diff --name-only origin/main` or `git diff --name-only main`

2. **For each changed file**, analyse:

   **Complexity**
   - Functions/methods longer than 40 lines
   - Deeply nested logic (>3 levels)
   - Functions with >4 parameters
   - Cyclomatic complexity hotspots (many if/else/switch branches)

   **Duplication**
   - Logic that is repeated across files and could be abstracted
   - Copy-pasted blocks with minor variations
   - Similar utility functions that could be merged

   **Coverage gaps**
   - New functions with no corresponding test
   - Complex logic paths with no test coverage
   - Edge cases (empty arrays, null inputs, boundary values) not tested

   **Bad patterns**
   - Hardcoded values / magic numbers (suggest constants)
   - `console.log` / debug statements left in
   - Commented-out code blocks
   - Overly broad catch blocks (`catch(e) {}`)
   - `any` type in TypeScript without justification
   - Synchronous operations inside async functions

3. **Score each issue** 0–100 confidence. Only report issues ≥75.

## Output format

```
## Code Quality Review

**Files analysed:** N
**Issues found:** N

### Complexity Issues
| File | Location | Issue | Confidence |
|---|---|---|---|
...

### Duplication
...

### Coverage Gaps
...

### Bad Patterns
...
```

## Notes

- Focus on the diff — do not flag pre-existing issues in unchanged lines
- Be specific: include file path, function name, and line range
- Suggest a fix for each issue where practical
