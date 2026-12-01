# Full-Stack-Day-13 – FS05 Spec-Driven Delivery & Mini-Project 1: SLA tracking
Adds SLA due dates, an overdue flag and dashboard counts to the secured ticket application (Full-Stack-Day-12, commit 5e81cfb).

- Specification: `01-Code/specs/001-sla-tracking/` (spec, plan, tasks with traceability, review checklist); constitution: `01-Code/.specify/memory/constitution.md`
- Architecture: `01-Code/docs/architecture.md`; agent context: `01-Code/AGENTS.md`
- Documents: `02-Documentation`; evidence: `03-Evidence`. Peer review: pending; an AI self-review is in `specs/001-sla-tracking/ai-self-review.md`.

Run (two terminals, in `01-Code`):

    cd backend && uv sync && export JWT_SECRET="$(python3 -c 'import secrets; print(secrets.token_urlsafe(48))')"
    uv run alembic upgrade head && SEED_PASSWORD='choose-12-or-more' PYTHONPATH=src uv run python -m ticket_api.seed
    CORS_ORIGINS=http://localhost:5173 uv run uvicorn ticket_api.main:app --app-dir src --port 8010

    cd frontend && cp .env.example .env && npm ci && npm run dev

Tests: `uv run pytest` (backend), `npm test` and `npm run e2e` (frontend; once `npx playwright install chromium`).

Document: https://docs.google.com/document/d/1-r_rqrJL7TrVcz9e_NPnV3gZk_x3Xt6RJ3HP3KWoKtI/edit (private). Pull request: #1.
