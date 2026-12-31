---
name: work-ticket
description: Run one ticket through Engineering Lead within the run and review limits
agent: Coordinator
argument-hint: "<JIRA-KEY>"
---
Work ticket: ${input:key:Jira key, e.g. PROJ-123}

1. Reread `.agents/plan.md`, `.agents/decisions.md`, and `.agents/board/<KEY>.md`. Sync this ticket from Jira, read-only.
2. If acceptance criteria are missing or unclear, send it to **Research Lead** first and report back before engineering.
3. If `status` is `needs-human`, or `eng_lead_runs` is 3, stop and tell me what is stuck.
4. Confirm the branch name `<type>/<KEY>-<slug>`. Increment `eng_lead_runs`, then delegate to **Engineering Lead**.
5. Read the ticket file afterward. Report outcome, branch, PR link or branch to open a PR from, review rounds used, and open findings.
6. Propose the Jira comment or transition with exact text. Make it only if I approve.
