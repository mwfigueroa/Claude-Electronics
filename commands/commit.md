---
description: Genera un mensaje Conventional Commit desde el diff staged
allowed-tools: Bash(git diff:*), Bash(git status:*)
---
Generate a commit message for the currently staged changes.

### Diff to analyze
!`git diff --cached`

### Format: Conventional Commits
```
<type>(<scope>): <short description in imperative>

<optional body explaining why, not what>

<optional footer: BREAKING CHANGE, refs, co-authored>
```

**Valid types**: feat, fix, docs, style, refactor, perf, test, chore, build, ci, revert.

### Rules
- Description <= 72 characters, imperative ("add" not "added"), no trailing period.
- Scope = affected module/component (look at the touched files).
- Body only if the why is not obvious from the diff.
- If there is a breaking change, mark `BREAKING CHANGE:` in the footer.
- DO NOT invent changes that are not in the diff.
- Report only. Do not run `git commit` yourself.

### Output
Only the commit message, ready for `git commit -m`. No extra explanation.

$ARGUMENTS
