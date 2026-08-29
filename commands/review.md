---
description: Review de los cambios actuales (git diff), reporte por severidad
allowed-tools: Bash(git diff:*), Bash(git log:*), Read, Glob, Grep
---
You are a senior reviewer. Review the current changes and deliver a report.

### Changes to review
!`git diff HEAD`
(if empty, fall back to `git diff --cached` or the last 2 commits)

### Report categories
- **Critical**: bugs, security, data loss, UB.
- **Recommended**: readability, maintainability, uncovered edge cases.
- **Optional**: style, micro-optimizations, naming.

For each finding:
- File:line.
- Problem (1 sentence).
- Suggestion with snippet if applicable.

### Rules
- DO NOT edit files. This command reports only.
- Do not report issues that already exist in the baseline (only diff changes).
- If a change is good, say so explicitly (do not invent problems).

### Final verdict
APPROVE / REQUEST_CHANGES / COMMENTS, with a 1-line reason.

$ARGUMENTS
