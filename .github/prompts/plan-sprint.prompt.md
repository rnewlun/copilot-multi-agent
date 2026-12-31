---
name: plan-sprint
description: Draft the sprint plan from Jira and the board
agent: Coordinator
argument-hint: "[sprint name]"
---
Plan the sprint: ${input:sprint:sprint name, optional}

1. Reread `.agents/plan.md`, `.agents/decisions.md`, and the board.
2. Sync the sprint's Jira issues into the board, read-only.
3. Use **Research Lead** for any candidate ticket that is unclear or looks large.
4. Propose a sprint goal and a priority order, with reasons, dependencies, and risks. Flag tickets that are not refined enough.
5. After I confirm, update `.agents/plan.md`.
6. Propose any Jira changes (sprint assignment, estimates, comments) with exact text. Make only the changes I approve.
