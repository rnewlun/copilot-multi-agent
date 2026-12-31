---
name: groom-refine
description: Refine backlog tickets with read-only research
agent: Coordinator
argument-hint: "[Jira keys or JQL filter]"
---
Refine tickets: ${input:tickets:Jira keys or JQL filter}

1. Reread `.agents/plan.md`, `.agents/decisions.md`, and the board.
2. Read the named tickets from Jira, read-only. Create board files for any that are missing.
3. For each ticket, delegate to **Research Lead**: clarify scope, find affected code, list open questions, risks, dependencies, and suggest acceptance criteria or splits.
4. Read the updated ticket files and summarize per ticket: ready for planning or not, open questions for the team, and suggested splits.
5. Propose Jira comments with the refinement notes, showing exact text. Post only what I approve, one at a time.
