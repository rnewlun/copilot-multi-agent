---
name: wrap-up
description: End-of-day or end-of-sprint wrap-up; appends decisions and proposes Jira updates
agent: Coordinator
argument-hint: "[day | sprint]"
---
Wrap up: ${input:period:day or sprint}

1. Reread `.agents/plan.md`, `.agents/decisions.md`, and the board. Sync Jira, read-only.
2. Summarize: completed, in review, in progress, `needs-human`, and progress against the sprint goal.
3. List decisions made during this period that should persist. Show me the proposed entries. After I confirm, **append** them to `.agents/decisions.md` with today's date. Never edit earlier entries.
4. Propose Jira updates (comments, transitions) for each changed ticket, with exact text. Make only the ones I approve, one at a time.
5. Note follow-ups for the next session.
