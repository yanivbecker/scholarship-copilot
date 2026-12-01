# CLAUDE.md

Guidance for Claude Code sessions in this repository.

## Working agreement
- **Approval gates:** do not start a new phase (see PROJECT_PLAN.md), add major dependencies, or deploy without the owner's explicit approval. Silence is not approval.
- **Learning project:** the owner is learning full-stack development. Explain the "why" before building. Leave well-scoped, meaningful pieces for the owner to write. Keep code readable over clever.
- **After each milestone:** update PROGRESS.md (built / tested / remaining), and update ARCHITECTURE.md's decision log if a decision changed.
- **Never claim something works until it is implemented and tested.** Label any mock or demo data clearly.

## Hard rules
- No personal data, documents, `.env`, or databases in the repo. Data lives in `~/ScholarshipCopilotData/` (configured via env var).
- Secrets only via environment variables. Never hardcode them.
- Eligibility verdicts are deterministic code. AI only extracts criteria, each with a verbatim quote and source URL.
- Never fabricate student experiences. Writing help draws only from profile facts and the story bank.
- Scraper: respect robots.txt and rate limits; never scrape aggregators or login-only portals; block private IP targets.
- No automatic submission, no CAPTCHA interaction.

## Docs
PROJECT_PLAN.md (roadmap) · REQUIREMENTS.md (FR/NFR IDs, reference them in tests/commits) · ARCHITECTURE.md · PROGRESS.md · README.md

## Session handoff (last updated 2026-12-01)
- **State:** Phases 1-9 complete, all pushed, CI green. **Phase 10 is NOT approved.** Wait for the owner's go-ahead before starting it. Full detail is in PROGRESS.md (Current status, Known issues, Next steps).
- **Test counts:** backend 528 (`cd api && uv run pytest`), web 113 (`cd web && npm test`), extension 29 (`cd extension && npm test`).
- **Never touch the owner's real data:** for tests, migrations and manual runs, set `SCHOLARSHIP_DATABASE_URL` and `SCHOLARSHIP_DATA_DIR` to scratch paths. Never load or unload anything in the real launchd (the owner installs it); tests use `DryRunLaunchctl`.
- **Keys:** real keys live only in the git-ignored `api/.env`. Never print, copy or commit them, and keep `api/.env.example` blank. Tests blank every key (autouse fixture in `api/tests/conftest.py`) and make no real AI or search calls.
- **Before committing:** pre-commit runs ruff, pylint, mypy, pyright, prettier, oxlint, tsc (web and extension), gitleaks and the `api-types` check. If backend schemas change, run `npm run gen:api` in `web/`.
- **Deliberate-break checks:** run with `PYTHONDONTWRITEBYTECODE=1` and `-p no:cacheprovider`. A stale `.pyc` once hid a restored mutation.
- **Phase 10 candidates (once approved):** local API authentication (any local program can reach 127.0.0.1:8000 today), a security review, route code-splitting for the over-500 kB bundle, and optional cloud deployment (deploying needs separate approval).
