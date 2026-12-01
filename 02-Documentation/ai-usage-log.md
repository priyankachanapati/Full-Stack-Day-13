# AI usage log (Day 13)
Tools: Claude Code with Spec Kit 1.4.6 (its scripts and templates); OpenCode 2.3.2 (nemotron-3.5-lightning-free) for the context questions. Cursor was not used, and no Cursor rule was applied by Cursor.

| Work | Produced by | My part |
|---|---|---|
| Business rules | proposed by Claude Code | I decided durations, weekend and time-zone rule, effect of priority and status changes, and to build before the peer review |
| Constitution, spec, plan, tasks | Claude Code | my detailed review pending |
| Code and tests | Claude Code | my review pending |
| Context files and architecture | Claude Code | my review pending |

Main prompts: my Day 13 instructions; the Spec Kit phases constitution, specify, plan, tasks, implement, run in order. The Spec Kit skill files were followed as templates; the slash commands were not typed.

## Found and changed during verification
| Found | Change |
|---|---|
| Two deprecation warnings from a database row method | plain tuples |
| The agent end-to-end test depended on changes of the other test | made independent; also run alone |
| A refresh would have hidden the ticket list for a moment | data of the same query is kept, with a test |
| Non-null assertions in a test broke the frontend rules | rewritten |

Verification: tests first for T001, T002 and T005 (the first run failed because the module or function did not exist yet); 10 deliberate rule mistakes, all caught (`03-Evidence/06`); scans; end-to-end runs.
Existing tests: all 117 API and 42 frontend tests still pass. One row was added to the authorization matrix, and the test data gained the new fields. A stub changed earlier without need was restored.
Self-review: Claude Code reviewed its own work on my request (`specs/001-sla-tracking/ai-self-review.md`): 15 findings, 10 fixed and 1 partly. It is not a peer review.
Peer review: PENDING.
