---
description: Standup diario a partir de la actividad reciente de git
allowed-tools: Bash(git log:*), Bash(git config:*), Bash(git branch:*), Bash(git status:*), Grep, Glob
---
Generate my daily standup based on git activity.

### Recent activity
!`git log --since="1 day ago" --author="$(git config user.email)" --pretty=format:"%h %s" 2>/dev/null || git log --since="1 day ago" --pretty=format:"%h %s"`
!`git log --since="7 days ago" --author="$(git config user.email)" --pretty=format:"%h %s" 2>/dev/null | head -20`

### Standup format
```
## Standup {date}

### What I did yesterday
- {bullet per commit, past tense, human-readable}

### What I will do today
- {inferred from WIP / open branches / TODOs in code}

### Blockers
- {if detected: broken tests, merge conflicts, etc.}
```

### Rules
- Rewrite commit messages in human language (no hashes or jargon).
- If there were no commits yesterday, use the last week.
- For "today", suggest based on: unmerged branches, TODO/FIXME in code,
  assigned issues (if `gh` is available).
- Be brief. Maximum 5 bullets per section.
- DO NOT edit files. Only report.

$ARGUMENTS
