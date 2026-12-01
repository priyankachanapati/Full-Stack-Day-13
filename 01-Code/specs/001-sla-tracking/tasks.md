# Tasks: SLA tracking

**Input**: spec.md, plan.md. Format: `[ID] [P?] [Story] Description (requirements)`. Tests come first in each story.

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
- [ ] T011 Full test runs, lint, types, build, scans (SC-001, SC-002)

## Traceability
| Requirement | Tasks | Test |
|---|---|---|
| FR-001 | T001 | test_sla.py: due date table, weekends, time zones |
| FR-002 | T001 | test_sla.py: module imports |
| FR-003 | T002, T003, T010 | test_dashboard.py: ticket fields; contract; e2e |
| FR-004 | T002, T003 | priority change |
| FR-005 | T001, T002, T003 | overdue before, at and after; resolve and reopen; time passes without a write |
| FR-006 | T005, T006, T009, T010 | counts; contract; e2e |
| FR-007 | T005, T006 | employee, agent, no details |
| FR-008 | T005, T006 | 401; authorization matrix |
| FR-009 | T004, T010 | TicketsPage and TicketDetailPage tests; e2e |
| FR-010 | T007, T009, T010 | Dashboard tests; e2e |
| FR-011 | T008 | refresh tests |
| FR-012 | T002, T003 | 422 for `due_at` and `is_overdue` |
