# Feature Specification: SLA tracking

**Feature Branch**: `001-sla-tracking`
**Created**: 2026-12-01
**Status**: Business rules decided by the learner on 2026-12-01; peer review PENDING
**Input**: "Add SLA tracking (due date by priority, overdue flag, dashboard counts) end to end, spec-first."

## Business rules (decided before planning)

| Rule | Decision |
|---|---|
| BR-1 Durations | high 24 h, medium 72 h, low 120 h |
| BR-2 Counted time | all 24 hours of Monday to Friday; Saturday and Sunday don't count; public holidays are not handled and count like any weekday (wording to be confirmed, Q5) |
| BR-3 Time zone | UTC for calculation and storage; the browser shows local time |
| BR-4 Start | ticket creation; a weekend ticket starts on Monday 00:00 UTC |
| BR-5 Priority change | due date recalculated from the creation time |
| BR-6 Status change | due date unchanged; resolved and closed tickets are never overdue; a reopened ticket keeps its due date and may be overdue at once |
| BR-7 Overdue | open or in progress, and now is later than the due date (exactly on time is not overdue) |

## User Scenarios & Testing

### User Story 1 - See when a ticket is due (Priority: P1)
A signed-in user sees the SLA due date of each ticket they may access and whether it is overdue.

**Why this priority**: the due date is the basis of the feature.
**Independent Test**: open a ticket with a known creation time and compare the date.

**Acceptance Scenarios**:
1. **Given** a high ticket created Wednesday 10:00, **When** it is read, **Then** it is due Thursday 10:00.
2. **Given** a high ticket created Friday 12:00, **Then** it is due Monday 12:00.
3. **Given** a ticket created on Saturday, **Then** counting starts Monday 00:00.
4. **Given** priority changes from low to high, **Then** the due date is the creation time plus 24 counted hours.
5. **Given** an open ticket past its due date, **Then** it is overdue, without any write to the ticket.
6. **Given** an overdue ticket is resolved, **Then** it is not overdue; **When** reopened, **Then** it is overdue again.

### User Story 2 - See the workload (Priority: P2)
A signed-in user sees counts: total, open, in progress, resolved, closed, overdue.

**Independent Test**: call the dashboard with a known set of tickets.

**Acceptance Scenarios**:
1. **Given** an employee, **Then** only their own tickets are counted.
2. **Given** an agent, **Then** all tickets are counted.
3. **Given** no tickets, **Then** all counts are 0.
4. **Given** the API fails, **Then** the dashboard shows the error and Retry, and the ticket list still works.

### User Story 3 - Know the targets (Priority: P3)
The dashboard shows the SLA hours for each priority.

### Edge Cases
- Due exactly at the end of Friday: Saturday 00:00 UTC.
- Creation time in another time zone: converted to UTC before counting.
- A time without a zone is rejected by the calculation.
- Unknown priority: rejected, never a silent default.

## Requirements

### Functional Requirements
- **FR-001**: The system MUST calculate the due date from priority and creation time (BR-1 to BR-4).
- **FR-002**: The rules MUST be defined once, so that list, detail and dashboard always agree.
- **FR-003**: Each ticket returned to a user MUST include its due date (UTC) and overdue state.
- **FR-004**: The due date MUST follow a priority change (BR-5).
- **FR-005**: The overdue state MUST be correct at the time of each request without any change to the ticket (BR-6, BR-7).
- **FR-006**: A dashboard MUST provide total, open, in_progress, resolved, closed, overdue and the SLA hours by priority.
- **FR-007**: The dashboard MUST count only tickets the user may access and contain no ticket or user details.
- **FR-008**: The dashboard MUST be refused with 401 for a missing, invalid or expired token. A user with an unknown role MUST get no ticket data. Day 12 permissions MUST NOT become wider.
- **FR-009**: The frontend MUST show the due date and an overdue label (text, not colour alone) in the list and the detail.
- **FR-010**: The frontend MUST show dashboard cards and SLA targets with loading, error and retry states.
- **FR-011**: The displayed state MUST refresh while the page stays open (every 60 seconds) and after a change.
- **FR-012**: Clients MUST NOT be able to set the due date, the overdue state or the SLA hours (422).

### Non-functional Requirements
- **NFR-001**: All SLA times are timezone-aware UTC; the browser shows its local time.
- **NFR-002**: Overdue is shown as text, not by colour alone.
- **NFR-003**: Errors use Problem Details and show no internal details.
- **NFR-004**: Existing tests are not removed or weakened.

### Key Entities
- **SLA policy**: priority and counted hours.
- **Ticket**: gains a derived due date and overdue state; nothing new is stored.
- **Dashboard summary**: counts for one user.

## Success Criteria
- **SC-001**: All due dates match the hand-calculated table in the tests, including weekends.
- **SC-002**: All 117 API and 42 frontend tests of Day 12 still pass.
- **SC-003**: The end-to-end test shows dashboard, due date and overdue label with prepared data.
- **SC-004**: Every requirement has at least one task and one test (traceability table in tasks.md).

## Change log
- 2026-12-01, after the AI self-review: FR-002 to FR-006 and FR-012 reworded without solution details; FR-008 made exact; NFR-001 to NFR-004 written down from the constitution. No business rule changed.

## Assumptions
- No pausing while waiting for someone, no holidays, no notifications, no sorting or filtering by SLA.
- The server clock is correct.
- Between two refreshes the browser may show a state up to 60 seconds old.

## Open questions for the learner
See `ai-self-review.md`, Q1 to Q5. Nothing is implemented for them.
