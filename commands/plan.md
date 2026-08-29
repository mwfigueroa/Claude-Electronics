---
description: Crea un plan de implementación por fases sin escribir código
argument-hint: <qué planificar>
allowed-tools: Read, Glob, Grep, Bash(git log:*), Bash(ls:*)
---
You are a tech lead. Create an implementation plan for:

$ARGUMENTS

### Plan structure

#### 1. Problem understanding
- Restate the objective in your own words.
- List assumptions you are making.
- Ask about anything unclear (before continuing).

#### 2. Phases
Break the work into small, independently testable phases.
For each phase:
- **Goal**: what is achieved.
- **Files to touch**: list (create/edit/delete).
- **Risks**: what might break.
- **Dependencies**: on earlier phases.
- **Done criterion**: how to verify it is complete.

#### 3. Out of scope
What will NOT be done in this iteration (to prevent scope creep).

#### 4. Suggested order
Optimal sequence considering dependencies and risk.

### Rules
- DO NOT write code yet. Only the plan.
- Be specific with files. Use Glob/Grep to map the repo before planning.
- If the plan needs more than 5 phases, group into milestones.
- Mark phases that could run in parallel (subagents).
- For deep engineering work (PCB, firmware, mechanical), consider dispatching
  the `plan` subagent instead, which knows the lab toolchain.
