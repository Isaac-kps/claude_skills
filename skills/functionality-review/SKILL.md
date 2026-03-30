---
description: Review logic correctness, edge cases, and potential bugs in changed code
---

# Skill: Functionality Review

Reviews the logic of changed code for correctness, edge case handling, and potential bugs — acting as a thorough first technical reviewer.

## When to invoke

- When asked to "review functionality", "check my logic", or "find bugs"
- As Step 4 of the pre-review pipeline

## What to do

1. **Get the diff** — run `git diff origin/main` or `git diff main` to read all changed code

2. **Read CLAUDE.md** (if present) for project-specific conventions or requirements

3. **Launch 3 parallel Sonnet agents** to independently review the diff:

   **Agent A — Logic correctness**
   - Are conditionals correct? (`>` vs `>=`, `&&` vs `||`)
   - Are loops correct? (off-by-one, infinite loop risk)
   - Are return values handled correctly by callers?
   - Are async/await and Promise chains correct?

   **Agent B — Edge cases & error handling**
   - What happens with null/undefined inputs?
   - What happens with empty arrays/strings?
   - Are errors caught and handled, or silently swallowed?
   - Are network/IO failures handled gracefully?
   - Are type coercions safe?

   **Agent C — Security & data integrity**
   - Are user inputs validated before use?
   - Is sensitive data logged or exposed?
   - Are SQL/command injections possible?
   - Are race conditions possible in concurrent code?
   - Are auth checks present where needed?

4. **Score each issue** 0–100 confidence. Only report issues ≥75.

5. **Filter false positives** — do not flag:
   - Pre-existing issues in unchanged lines
   - Intentional patterns explained by comments
   - Issues already caught by the linter

## Output format

```
## Functionality Review

**Files reviewed:** N
**Issues found:** N (High: N, Medium: N)

### High Confidence Issues (≥90)
#### Issue 1 — <brief title>
- **File:** path/to/file.ts:42
- **Finding:** <description of the bug or risk>
- **Suggestion:** <how to fix it>

### Medium Confidence Issues (75–89)
...
```

## Notes

- Be specific — vague observations are not useful
- Link to exact file and line in your findings
- If no issues found: say so clearly — "No functionality issues found. Logic appears correct."
