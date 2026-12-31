# Copilot multi-agent workflow

A local multi-agent setup for VS Code with GitHub Copilot custom agents. Jira is the system of record, code lives in Bitbucket, and a local board in `.agents/board/` tracks each ticket. Ryan talks only to the Coordinator. Agents may open PRs; humans merge.

## File tree

```
.
├── README.md
├── .github/
│   ├── copilot-instructions.md
│   ├── review-checklist.md
│   ├── agents/
│   │   ├── coordinator.agent.md
│   │   ├── research-lead.agent.md
│   │   ├── researcher.agent.md
│   │   ├── engineering-lead.agent.md
│   │   ├── engineer.agent.md
│   │   ├── test-writer.agent.md
│   │   └── reviewer.agent.md
│   └── prompts/
│       ├── standup.prompt.md
│       ├── groom-refine.prompt.md
│       ├── plan-sprint.prompt.md
│       ├── work-ticket.prompt.md
│       └── wrap-up.prompt.md
├── .agents/
│   ├── plan.md
│   ├── decisions.md
│   └── board/
│       └── _TEMPLATE.md      # copied to .agents/board/<KEY>.md per ticket
└── .vscode/
    ├── settings.json
    └── mcp.json
```

## How it fits together

```
Coordinator (level 1, talks to Ryan)
├── Research Lead (level 2)
│   └── Researcher (level 3)
└── Engineering Lead (level 2)
    ├── Engineer (level 3)
    ├── Test Writer (level 3)
    └── Reviewer (level 3)
```

Each agent's `agents:` list names only the agents below it, so nothing can call back up the chain.

## Setup

1. **VS Code version.** Use a current VS Code release. Nested subagents (`chat.subagents.allowInvocationsFromSubagents`) arrived in 1.113. A bug around 1.136 rejected depth-3 calls even when the allow-list permitted them (microsoft/vscode#335257); it was fixed in a later release.
2. **Pick the harness.** In the Chat view, select the **Local** harness. The `agents:` allow-lists and prompt files (`.prompt.md`) are Local-harness features. Current docs say the Local harness is deprecated and will be removed by February 2027, and that the Copilot harness schema does not accept `agents:`. See "Verify these".
3. **Copy the files** into the repo root, keeping the layout above.
4. **Settings.** `.vscode/settings.json` turns on nested subagents. Reload the window.
5. **Atlassian MCP.** Open `.vscode/mcp.json`, start the `atlassian` server, and sign in with your Atlassian account (OAuth). Pick the Jira site the team uses. If your org allows Bitbucket through Atlassian MCP, select that workspace too.
6. **Bitbucket MCP (optional).** If a separate Bitbucket MCP is approved, uncomment the `bitbucket` entry and its input. The token is prompted, never stored in the file. If no Bitbucket MCP is approved, agents push the ticket branch and you open the PR.
7. **Models.** Open each `.agent.md` and use frontmatter completion on `model:` to insert the exact model identifiers your VS Code offers. The names used here are best guesses.
8. **Keep `.agents/` local (optional).** If the board should not be committed, add to `.gitignore`:

   ```gitignore
   # Local agent board and notes
   .agents/
   ```

   If you want the board shared with the team, leave it tracked.

## Use

Select **Coordinator** in the agents dropdown, then run a prompt with `/`:

| Prompt | What it does |
| --- | --- |
| `/standup` | Board + Jira state, blockers, today's focus |
| `/groom-refine` | Research Lead refines backlog tickets |
| `/plan-sprint` | Drafts sprint goal and priorities for `.agents/plan.md` |
| `/work-ticket` | Runs one ticket through Engineering Lead |
| `/wrap-up` | Summarizes, appends confirmed decisions to `.agents/decisions.md`, proposes Jira updates |

Or just talk to Coordinator. At the start of every session it rereads the plan, decisions, and board.

Board statuses: `todo` → `research` → `in-progress` → `review` → `done`, with `needs-human` for anything stuck. Only you move a ticket to `done`, after a human merges.

## Roles and models

| Agent | Level | Role | Models (fallback order) | Reasoning |
| --- | --- | --- | --- | --- |
| Coordinator | 1 | Talks to Ryan, board, Jira sync, delegation | Opus 5.5 → GPT 6.3 Astra | high |
| Research Lead | 2 | Refinement research, writes research notes | Sonnet 5.5 → GPT 6.1 Sol | medium |
| Researcher | 3 | One read-only research question | Sonnet 5.5 → GPT 6.1 Sol | medium |
| Engineering Lead | 2 | Splits ticket, runs workers, integrates | Opus 5.5 → GPT 6.3 Astra | high (target medium-high) |
| Engineer | 3 | One narrow task, tests + lint must pass | Sonnet 5.5 → GPT 6.1 Sol | medium (low-medium) |
| Test Writer | 3 | Tests for acceptance criteria | GPT 6.1 Sol → Sonnet 5.5 | medium |
| Reviewer | 3 | Read-only review, severity labels | GPT 6.3 Astra → Opus 5.5 | high |

Reviewer's primary model (GPT) is a different family from Engineer's primary (Claude Sonnet), so review is not done by the same model family that wrote the code.

## Guardrails

- **3 levels max.** Coordinator → leads → workers. Workers have `agents: []` and no `agent` tool.
- **3 Engineering Lead runs per ticket** (`eng_lead_runs`). Coordinator increments it before each run; at 3 the ticket becomes `needs-human`.
- **2 review rounds per ticket** (`review_round`). Round 2 only checks earlier blocking fixes. After round 2 without approval, `needs-human`.
- **Repeated blocker.** If the same blocker or test failure is still there in a later review after being reported (`repeat_blocker_count` reaches 1), `needs-human`.
- **Only blocking findings** send work back. `should-fix` and `nit` go to the human reviewer.
- **Jira writes** happen only after you approve the exact text, one change at a time. Jira sync is read-only.
- **Coordinator never writes code.** It may edit only `.agents/`. VS Code has no path-scoped edit permission, so this is enforced by instruction.
- **Humans merge.**

## Verify these

Checked against current VS Code docs on Dec 30, 2026. Items below are uncertain or changed recently.

1. **Harness.** Docs say `agents:` allow-lists are Local-only and the Copilot schema does not accept `agents`, `argument-hint`, or `handoffs`. Prompt files run only in Local. Local is deprecated and slated for removal by February 2027. Confirm which harness your corporate VS Code uses and whether `agents:` is enforced there. If not, the chain limits fall back to instructions only.
2. **Prompt files after Local removal.** Docs recommend converting prompt files to skills for the Copilot harness. Plan for that.
3. **Nesting setting and version.** `chat.subagents.allowInvocationsFromSubagents` is confirmed and shipped in 1.113. Confirm your build includes the fix for #335257 (depth-3 allow-list checks).
4. **Tool names.** Used the aliases `read`, `search`, `edit`, `execute`, `agent`, `web`. Docs confirm these for Copilot and show `read`/`search`/`agent` for Local; Local reference names are qualified (`edit/editFiles`, `execute/runInTerminal`, `agent/runSubagent`). Check the tools picker if a tool is missing. `execute` lets an agent run commands, so "read-only" for Researcher and Reviewer is enforced by instruction.
5. **MCP tool reference.** `atlassian/*` assumes the server is named `atlassian` in `mcp.json`. Rename to match if different.
6. **Model strings.** `"Claude Opus 5.5 (copilot)"`, `"GPT-6.3 Astra (copilot)"`, `"Claude Sonnet 5.5 (copilot)"`, `"GPT-6.1 Sol (copilot)"` are guesses. Docs say Local uses qualified display names like `<model name> (copilot)`, while Copilot completions insert runtime model IDs. Use completion to get the real values.
7. **`reasoning-effort`.** Confirmed as a frontmatter key; supported values depend on the model. `high` and `medium` are assumed valid. "Medium-high" and "low-medium" are not set as values.
8. **`model-policy`.** Left unset (default `preferred`), so you can override the model in the picker. Set `required` if you want to lock each agent to its list.
9. **Prompt `agent:` key.** Confirmed; set to `Coordinator`, matching that agent's `name`. Agent names are case-sensitive.
10. **MCP file location.** `.vscode/mcp.json` with `servers` and `inputs` is the Local format, which fits the Local harness this design needs. Docs now call it deprecated for new Copilot setups and point to workspace-root `.mcp.json` with `mcpServers`. If you move to the Copilot harness, convert it.
11. **Atlassian URL.** `https://mcp.atlassian.com/v2/mcp` is the current URL in Atlassian's setup docs. v1 endpoints move to v2 tools on March 1, 2027.
12. **Bitbucket MCP.** No specific Bitbucket MCP server was assumed; the optional entry is a placeholder.
13. **Settings keys.** `chat.agentFilesLocations` and `chat.promptFilesLocations` are documented as still supported.
