---
description: Refactoriza priorizando claridad primero, performance después
argument-hint: <archivo a refactorizar>
---
Refactor the code in @$1. Priority order (from *Mastering Claude Code*, Ch. 5):

1. **Clarity and maintainability** first.
2. **Performance** only when safe and when it does not hurt readability.

### Rules
- DO NOT change observable behavior (existing tests must still pass).
- Keep useful comments; remove only the obvious ones.
- Respect the repo style (look at neighboring files).
- If you apply a design pattern, name it and justify briefly.

### Output
1. Refactored code (direct edit of the file).
2. A `### Summary of changes` markdown section at the end:
   - What you changed and why (bullets).
   - Pattern applied (if any).
   - Risks or trade-offs.

### Validation
After editing, detect the project's test command (pytest / npm test /
cargo test / go test) and run it. Report pass/fail with the tail of the
output. If something that previously passed now fails, revert and explain.

$ARGUMENTS
