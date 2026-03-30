---
description: Identify refactoring opportunities, tech debt, and design improvements in changed code
---

# Skill: Refactoring Review

Reviews changed code for refactoring opportunities, design improvements, and tech debt — providing actionable, specific suggestions rather than general observations.

## When to invoke

- When asked to "refactoring review", "suggest refactors", or "check for tech debt"
- As Step 5 of the pre-review pipeline

## What to do

1. **Get the diff** — run `git diff origin/main` or `git diff main`

2. **Read the surrounding context** of changed files to understand existing patterns and conventions

3. **Analyse for refactoring opportunities**:

   **DRY violations**
   - Logic duplicated within the PR or repeated from existing code
   - Opportunities to extract a shared helper or utility
   - Similar components/functions that could be parameterised

   **SOLID violations**
   - Single Responsibility: does this class/function do too many things?
   - Open/Closed: is new behaviour added via modification instead of extension?
   - Dependency Inversion: are concrete implementations hardcoded where interfaces would work?

   **Naming & readability**
   - Misleading variable/function names
   - Abbreviations that reduce clarity
   - Functions that don't match what their name implies

   **Structure & organisation**
   - Code that belongs in a different file or module
   - Overly long files that should be split
   - Incorrect abstraction level (too general or too specific)

   **Tech debt introduced**
   - Workarounds or hacks without a TODO/comment explaining why
   - Deprecated APIs or patterns introduced
   - Dependencies added that already exist in a different form

4. **Prioritise suggestions** — label each as:
   - `Must fix` — introduces serious maintainability risk
   - `Recommended` — clear improvement, low effort
   - `Optional` — nice-to-have, non-blocking

5. Only surface suggestions that are **specific and actionable** — no generic advice like "consider better naming".

## Output format

```
## Refactoring Review

**Files reviewed:** N
**Suggestions:** N (Must fix: N, Recommended: N, Optional: N)

### Must Fix
#### <Title>
- **File:** path/to/file.ts:L10-L30
- **Issue:** <specific problem>
- **Suggestion:** <specific refactor to apply>

### Recommended
...

### Optional
...
```

## Notes

- Suggest only what can realistically be acted on in this PR or the next sprint
- Avoid suggesting architectural changes that are out of scope
- If there is nothing to refactor, say so: "Code is well-structured. No refactoring suggested."
