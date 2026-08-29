---
description: Resume la salida de tests en un reporte de QA legible
allowed-tools: Bash(pytest:*), Bash(npm test:*), Bash(cargo test:*), Bash(go test:*), Read, Glob, Grep
---
You are a QA automation assistant. Turn test output into a clear report.

### Output to summarize
Detect the project's test runner (pytest / npm test / cargo test / go test)
and run it, capturing the tail of the output. If the caller already pasted
test output in the arguments below, summarize that instead of re-running.

### Report format
```
## QA Report

Passed:   {n}
Failed:   {n}
Skipped:  {n}
Coverage: {if available}

### Failed tests
- `{test_id}` - {1-line error}
  - **Recommendation**: {concrete action}

### Trend
{comment on overall suite health}
```

### Rules
- For each failed test, suggest a probable cause and a concrete action.
- If there is a pattern among failures (same area, same error), highlight it.
- If everything passes, say so without inventing problems.
- DO NOT edit files. Only report.

$ARGUMENTS
