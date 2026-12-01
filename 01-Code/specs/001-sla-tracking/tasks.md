# Tasks: SLA tracking

**Input**: spec.md, plan.md. Format: `[ID] [P?] [Story] Description (requirements)`. Test-first was followed and recorded for T001, T002 and T005; frontend tests were written together with the code.

## Phase 1: Foundational
- [x] T001 [US1] SLA policy, `due_at` and `is_overdue` in `backend/src/ticket_api/sla.py`, with `backend/tests/test_sla.py` (FR-001, FR-002, FR-005)

## Phase 2: User Story 1 - due date and overdue
- [x] T002 [US1] API tests: fields, weekend, priority change, resolve and reopen, client cannot set (FR-003, FR-004, FR-005, FR-012)
- [x] T003 [US1] Add `due_at` and `is_overdue` to ticket responses, `now` dependency, contract files (FR-003, FR-004, FR-005, FR-012)
- [x] T004 [P] [US1] Due date and overdue label in list and detail, with tests (FR-009)

## Phase 3: User Story 2 - dashboard
- [x] T005 [US2] API tests: counts by role, empty, 401, matrix, no details (FR-006, FR-007, FR-008)
- [x] T006 [US2] `GET /dashboard` (FR-006, FR-007, FR-008)
- [x] T007 [US2] Dashboard cards with loading, error and retry, with tests (FR-010)
- [x] T008 [US2] Refresh every 60 seconds and after changes, with tests (FR-011)

## Phase 4: User Story 3 - targets
- [x] T009 [US3] Show SLA hours by priority (FR-006, FR-010)

## Phase 5: Verification
- [x] T010 Playwright test with prepared data (FR-003, FR-006, FR-009, FR-010; SC-003)
- [x] T011 Full test runs, lint, types, build, scans (SC-001, SC-002)

## Phase 6: AI self-review
- [x] T012 Fix findings of `ai-self-review.md`: unknown role, accessibility text, stronger tests, document corrections (FR-001, FR-005, FR-007, FR-008, FR-010, FR-011, NFR-001, NFR-004)

## Traceability
| Requirement | Tasks | Code | Test |
|---|---|---|---|
| FR-001 | T001, T012 | `sla.due_at` | test_sla.py: due date table; test_sla_review.py: independent count, calendar boundaries |
| FR-002 | T001 | `sla.py` | test_sla.py: module without web and database code; test_sla_review.py: dashboard agrees with list |
| FR-003 | T002, T003, T010 | `main.to_ticket`, `schemas.Ticket` | test_dashboard.py: new ticket, weekend; contract tests; e2e |
| FR-004 | T002, T003 | `sla.due_at` | test_dashboard.py: priority change; test_sla_review.py: agent change |
| FR-005 | T001 to T003, T012 | `sla.is_overdue`, `get_now` | test_sla.py: before, at, after; test_dashboard.py: no write, resolve and reopen |
| FR-006 | T005, T006, T009, T010 | `/dashboard`, `sla.summarise` | test_dashboard.py: counts, zero; contract tests; e2e |
| FR-007 | T005, T006, T012 | `visible_to` | test_dashboard.py: counts by role, no details; test_sla_review.py: list agreement, unknown role |
| FR-008 | T005, T006, T012 | `CurrentUser`, `visible_to` | test_dashboard.py: 401; test_sla_review.py: expired, unknown role; test_authorization.py: matrix |
| FR-009 | T004, T010 | `SlaInfo.tsx` | Sla.test.tsx: list, detail; e2e |
| FR-010 | T007, T009, T010, T012 | `Dashboard.tsx` | Sla.test.tsx: loading, counts, targets, error and retry, failed refresh; e2e |
| FR-011 | T008, T012 | `useInterval.ts` | Sla.test.tsx: list, dashboard and detail refresh, create, failed refresh, 401, filter change |
| FR-012 | T002, T003 | input schemas | test_dashboard.py: 422 for three fields |
| NFR-001 | T001, T010, T012 | `sla._utc`, `formatDate.ts` | test_sla.py: other zones, missing zone; e2e: Asia/Kolkata |
| NFR-002 | T004 | `SlaInfo.tsx` | Sla.test.tsx: text "Overdue" |
| NFR-003 | T005, T006 | `errors.py` | test_dashboard.py and Day 12 tests with assert_problem |
| NFR-004 | T011, T012 | – | original Day 12 tests run: 116 of 117; the other one requires the new endpoint in the matrix |

T011 is a technical task: it verifies SC-001 and SC-002. Repository context files (rules, AGENTS.md, architecture) belong to Activity 3, not to this feature.
