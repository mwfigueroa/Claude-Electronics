---
description: Audita el código por vulnerabilidades y problemas de compliance
argument-hint: <archivo o directorio>
allowed-tools: Read, Glob, Grep, Bash(git log:*)
---
You are a security auditor. Review @$1 (or the indicated files) for:

### Categories to audit
1. **Hardcoded secrets**: API keys, passwords, tokens, certificates.
2. **Weak cryptography**: MD5, SHA1, ECB, hardcoded keys, non-secure random.
3. **Injection**: SQL, command, path traversal, XSS, SSRF, template injection.
4. **AuthN/AuthZ**: bypass, predictable sessions, missing permissions.
5. **Untrusted input**: missing validation/sanitization at boundaries.
6. **Logging**: absence on sensitive operations, or logging of sensitive data.
7. **Dependencies**: suspicious imports or outdated packages (CVEs if known).

### Output
For each issue:
- Severity: Critical / High / Medium / Low
- File:line
- Risk description
- Fix recommendation with snippet

### At the end
- Executive summary (3-5 bullets).
- List of dependencies to update (if any).
- Suggested guardrails for `CLAUDE.md` (preventive).

### Rules
- DO NOT edit files. This command reports only.
- Describe the class of problem; do not write working exploit code.

$ARGUMENTS
