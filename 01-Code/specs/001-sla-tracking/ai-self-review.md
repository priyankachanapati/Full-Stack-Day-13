# AI self-review of SLA tracking
Date: 2026-12-01. Done by Claude Code, which also wrote the code, on the learner's request. **This is not a peer review; the peer review is still pending.**

## Checklist result
| # | Criterion | Result |
|---|---|---|
| 1 | BR-1 to BR-7 clear | Clear and implemented as decided; five business gaps (Q1 to Q5) |
| 2 | Testable, no hidden solution | Was not met: FR-002 to FR-006 and FR-012 named modules, fields and paths. Reworded |
| 3 | Weekend, time zone, priority, status | Rules complete; tests extended (year end, leap day, holiday, other time zone) |
| 4 | FR-007, FR-008, FR-012 | Was not met: unknown role saw data (R1). Fixed |
| 5 | Plan fits, nothing unnecessary | Fits; plan text on data volume was wrong (R8) |
| 6 | Traceability | Was not met: wrong test file names, no non-functional requirements (R6). Fixed |
| 7 | Out of scope | Acceptable; Q2 and Q5 should be confirmed |

## Decisions checked against the code
| Topic | Finding |
|---|---|
| Hours, weekdays, UTC | 24, 72, 120; correct in 1,200 cases against an independent minute count |
| Clock | continuous on weekdays, 24 hours a day, not business hours (BR-2) |
| Public holidays | implemented as normal days; BR-2 said "no public holidays", which can be read both ways (R15, Q5) |
| Priority change | recalculated from creation (BR-5) |
| Resolved, reopened | never overdue while resolved; same due date after reopening (BR-6) |
| Boundary | exactly on time is not overdue (BR-7) |
| Overdue | calculated per request; nothing stored; browser up to 60 seconds old |

## Findings
| ID | Criterion | Finding | Evidence | Severity | Correction | Fixed | Remaining |
|---|---|---|---|---|---|---|---|
| R1 | 4 | A user with an unknown role got own tickets in list and dashboard, while a single ticket was refused. The list part came from Day 12. The database does not allow such a role, so this is defence in depth | `main.visible_to`; new test failed 3 of 3 before the fix | Medium | same rule as `can_access` | Yes | none |
| R2 | 1 | An employee can lower the priority of an own ticket and so remove its overdue state | probe: overdue true, then false after high to low | High (business) | learner decision | No | Q1 |
| R3 | 3, 6 | Weak tests: end-to-end due date only within 24 to 72 hours; no failed-refresh, expired-token or local-time test; expected values not checked independently | `e2e/sla.spec.ts`, `Sla.test.tsx` | Medium | independent counts and new tests | Yes | none |
| R4 | – | When the token expires, the new refresh signs the user out and an unsent form is lost | `useInterval`, `api.ts`; 401 test | Medium | learner decision | No | Q3 |
| R5 | 2 | Solution details in requirements | spec.md FR-002 to FR-006, FR-012 | Medium | reworded | Yes | peer check |
| R6 | 6 | Traceability named tests that are in another file; no code column; no non-functional requirements | tasks.md | Medium | table rewritten | Yes | peer check |
| R7 | 6 | "Tests come first in each story" was not true for the frontend | tasks.md, AI log | Medium | statement corrected | Yes | none |
| R8 | 5 | Plan said the dashboard reads active tickets; it reads all visible tickets | plan.md | Low | corrected; limit named | Yes | none |
| R9 | – | A Day 12 test stub had been changed without need | test_users_comments_contract.py | Low | original restored | Yes | none |
| R10 | – | Card text was read as "Total6"; targets did not say UTC | Dashboard.tsx | Low | space and "(UTC)" | Yes | none |
| R11 | – | Backend and frontend READMEs and frontend/AGENTS.md described Day 10 and 11 | README files | Medium | updated | Yes | none |
| R12 | – | Document said overdue "cannot become stale"; the browser can be 60 seconds old | Google Doc, architecture.md | Low | corrected | Yes | none |
| R13 | – | Claude Code rule copies and Cursor rules were not tested in those tools | context-verification.md | Low | already disclosed | – | none |
| R14 | 6 | Commits group several tasks (for example T002, T003, T005, T006), and the recorded failing run was an import error, not a failing assertion | git log, evidence 03 | Low | recorded here | – | none |
| R15 | 1, 3 | "No public holidays" was ambiguous in BR-2, in the document and in the question put to the learner | spec.md BR-2 | Medium | wording made exact as implemented; meaning to be confirmed | Partly | Q5 |

No critical finding. Dashboard counts match the list for employee, other employee and agent. Backend permissions hold. The original Day 12 API tests were run unchanged: 116 of 117 pass; the remaining one demands that every endpoint is in the matrix and passes with the added row.

## Questions for the learner
| Q | Question | Recommendation | Why it matters |
|---|---|---|---|
| Q1 | May employees change the priority of their own tickets now that it sets the deadline? | Only agents change priority after creation | otherwise overdue tickets can be hidden or deadlines shortened |
| Q2 | Should tickets resolved after the deadline still be visible as late? | Not now; note as a later feature | the dashboard cannot show missed targets |
| Q3 | Should a background refresh sign the user out when the token has expired? | Accept for this project | an unsent form is lost after 30 minutes |
| Q4 | Should the page name the time zone of due dates? | Yes, small text "local time" | weekends are counted in UTC, for example Monday 05:30 in India |
| Q5 | Did "no public holidays" mean that holidays get no special handling, or that they must not count? | No special handling, as implemented | excluding them needs a holiday list and an owner and changes due dates |

## Recommendation
**Ready for peer review.** Not ready for submission before the peer review and the answers to Q1 and Q5.
