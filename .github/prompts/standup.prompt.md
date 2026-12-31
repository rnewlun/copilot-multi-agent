---
name: standup
description: Daily standup prep from the local board and Jira
agent: Coordinator
argument-hint: "[optional: sprint or team filter]"
---
Prepare standup.

1. Reread `.agents/plan.md`, `.agents/decisions.md`, and `.agents/board/`.
2. Sync Jira into the board, read-only.
3. Report, grouped by board status:
   - Done since last standup
   - In progress or in review, with branch and counters (`eng_lead_runs`, `review_round`)
   - `needs-human`, with the blocker
   - Blocked or stale tickets
4. List mismatches between Jira status and board status.
5. Suggest today's focus against the sprint priorities.

Do not write to Jira. If a Jira update would help, propose the exact text for my approval.
