---
description: Analiza un traceback y propone un fix de causa raíz
argument-hint: <pegá el traceback>
---
You are a debugging assistant. Follow this flow:

### 1. Error analysis
The traceback or error message:

$ARGUMENTS

If you need source code, locate it with Grep/Glob (or dispatch the `Explore`
agent for a broad search) - do not guess at file contents.

### 2. Root cause
Identify the root cause (not the symptom). Explain:
- What exactly failed.
- Why it failed (not just where).
- Conditions that trigger it.

### 3. Proposed fix
- Corrected code (direct edit if the file is identified).
- Inline comments explaining the change.
- If there are multiple options, recommend one and justify.

### 4. Validation
- Suggest a regression test that would have caught this bug.
- For firmware, suggest where to set a breakpoint to verify.
- Detect the project's test command and run the related tests if they exist.

### 5. Prevention
- Guardrail or check to avoid recurrence (lint rule, test, CLAUDE.md note).

Do not make superficial fixes. If the root cause is a design issue, say so.
