# Implementation Plan: SLA tracking

**Branch**: `001-sla-tracking` | **Date**: 2026-12-01 | **Spec**: [spec.md](spec.md)

## Summary
A pure module calculates due date and overdue state. The API adds both to ticket responses and serves dashboard counts. The frontend shows them.

## Technical Context
**Language/Version**: Python 3.12, TypeScript 7
**Primary Dependencies**: existing FastAPI, SQLAlchemy, React 19, Vite; new: `@playwright/test` (development only, required by the curriculum)
**Storage**: existing SQLite; no migration
**Testing**: pytest, Vitest, Playwright
**Project Type**: web application
**Constraints**: existing tests, permissions and error format unchanged
**Scale/Scope**: training application; the dashboard reads status, priority and creation time of all visible tickets for each request; with many tickets this needs stored dates or SQL counts

## Constitution Check
| Principle | Result |
|---|---|
| I Specification first | spec, plan and tasks committed before code |
| II Security | dashboard uses `CurrentUser`; `visible_to` is shared with the list and matches `can_access` |
| III Tests | `now` is a dependency, replaced in tests |
| IV One place | `backend/src/ticket_api/sla.py`, without database or web code |
| V Simple | no stored columns, no scheduler |
| VI Honest AI use | `02-Documentation/ai-usage-log.md` |

No violations. Open: peer review of spec, plan and tasks.

## Decisions
| Decision | Reason | Rejected |
|---|---|---|
| Derive due date and overdue | cannot become stale; priority change needs no update | stored columns plus a job |
| Count day by day | simple and easy to check | formula |
| `now` passed into functions | deterministic tests | reading the clock inside |
| One dashboard query per user scope | counts and overdue stay consistent | one request per card |
| Refresh by reloading every 60 s | the backend stays the only place of the rule | repeating the rule in the browser |

## Project Structure

### Documentation
`specs/001-sla-tracking/`: spec.md, plan.md, tasks.md, review-checklist.md

### Source Code
```
backend/src/ticket_api/sla.py            new: policy, due_at, is_overdue
backend/src/ticket_api/{main,schemas}.py  ticket fields, /dashboard
backend/tests/test_sla.py, test_dashboard.py, test_sla_review.py
frontend/src/types, services, hooks      dashboard types, request, refresh
frontend/src/hooks/{useDashboard,useInterval}.ts, useRequest.ts (keeps data of the same query)
frontend/src/components/{Dashboard,SlaInfo}.tsx
frontend/e2e/                            Playwright test and data setup
```

## API contract
`Ticket` gains `due_at` (date-time) and `is_overdue` (boolean).
`GET /dashboard` 200: `{total, open, in_progress, resolved, closed, overdue, sla_hours: {high, medium, low}}`; 401.
