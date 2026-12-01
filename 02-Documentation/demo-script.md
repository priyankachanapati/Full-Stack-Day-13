# Three-minute demo
Start: in `01-Code/frontend` run `npm run e2e` once; for a live demo start API and frontend as in the README.

| Time | Show | Say |
|---|---|---|
| 0:00 | ticket list | Tickets had a priority but no deadline, so nobody saw what was late. |
| 0:25 | `git log`, spec.md | I wrote constitution, spec, plan and tasks before code. I decided the rules, for example that weekends don't count. |
| 0:55 | `sla.py`, test table | High 24, medium 72, low 120 hours, weekdays, UTC. A high ticket from Friday noon is due Monday noon. |
| 1:30 | overdue ticket, resolve it | Overdue is calculated for each request and not stored. Resolving ends it, reopening brings it back. |
| 2:05 | dashboard as employee and agent | Employees count their own tickets, agents all. It refreshes every minute. |
| 2:35 | test results | 174 API, 53 frontend and 3 browser tests pass. Peer review: say its current status. |

# Two likely reviewer questions
**Why is the overdue flag not stored?** It depends on the current time, so a stored value becomes wrong without any write and would need a job. The calculation is cheap, and a priority change needs no update. The disadvantage: filtering by overdue in SQL is not possible; with many tickets I would store the due date.
**How do I know the AI-written weekend calculation is right?** The expected dates in `test_sla.py` are written out in the table, not calculated by the code, including Friday end, Saturday, Sunday and another time zone. Another test compares the code with an independent minute-by-minute count. I also had ten deliberate mistakes tried, such as treating Saturday as a working day, and the tests caught all of them.
