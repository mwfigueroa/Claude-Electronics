---
description: Genera o actualiza CHANGELOG.md desde los commits del último tag
allowed-tools: Bash(git log:*), Bash(git describe:*), Read, Edit, Write
---
Generate/update CHANGELOG.md in Keep a Changelog format.

### Commits to process
!`git log $(git describe --tags --abbrev=0 2>/dev/null)..HEAD --pretty=format:"%h %s" 2>/dev/null || git log --oneline -30`

### Output format
```markdown
## [Unreleased] - {ISO date}

### Added
- ...

### Changed
- ...

### Fixed
- ...

### Security
- ...
```

### Rules
- Classify each commit by its type (feat->Added, fix->Fixed, perf->Changed, etc.).
- Rewrite commit messages in human-readable past tense.
- Group by category; omit empty categories.
- If @CHANGELOG.md already exists, insert the new version at the top.
- DO NOT invent entries that are not in the commits.

$ARGUMENTS
