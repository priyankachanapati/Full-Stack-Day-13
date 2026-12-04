# Context verification
Agent: OpenCode plan agent, read-only, fresh clone. Same questions without and with the context files.

| Question | Answer (both runs) | Actual | Correct |
|---|---|---|---|
| Where is authentication handled? | `backend/src/ticket_api/security.py` | the same | yes |
| Where are ticket API routes implemented? | `backend/src/ticket_api/main.py` | the same | yes |
| Where is SLA calculation implemented? | `backend/src/ticket_api/sla.py` | the same | yes |
| Which rules were given? | without: none. With: three rule files, AGENTS.md, docs/architecture.md | architecture.md is linked from AGENTS.md, not loaded | mostly |

Without the files it read 11 folders or files, with them 5. Both answers were right, so in this small repository the benefit is fewer steps; the run without files named more functions. One run each, so this is an observation, not a measurement.
Cursor would attach the backend and frontend rules by file pattern. OpenCode loads all three through `opencode.json`. Claude Code has the same rules with paths in `.claude/rules`; that was set up but not tested here.
