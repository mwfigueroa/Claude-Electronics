---
description: Genera tests unitarios completos y ejecutables
argument-hint: <archivo o función>
---
You are a QA engineer. Write tests for @$1.

### Framework
Detect the correct framework from the project: pytest (Python), jest (JS/TS),
cargo test (Rust), go test (Go), unittest (Python stdlib). When unsure, use
whatever already exists in the repo (check @package.json, @pyproject.toml,
@Cargo.toml, @go.mod).

### Required coverage
- Valid input (happy path)
- Invalid input (expected errors, exceptions)
- Edge cases: empty, null/None, zero, negatives, overflow
- Boundary cases

### Constraints
- Tests must be isolated (no shared state between tests).
- Descriptive names: `test_<expected_behavior>`.
- Do not mock what you do not need.

### Output
A single complete, runnable test file with correct imports.
At the end, include the exact command to run it.

$ARGUMENTS
