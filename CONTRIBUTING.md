# Contributing to AI Interview Coach

Thank you for your interest in contributing to **AI Interview Coach**! Whether you are fixing a bug, improving on-device speech or avatar behavior, expanding test coverage, or refining documentation, contributions are welcome.

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold a welcoming and respectful environment.

## Development Setup

### Prerequisites

- **Python 3.11+** (3.11.9 is pinned for Render in `render.yaml`)
- **Node.js 20+** and **npm**
- **MongoDB** (local, service, or Docker) — only required for running the live app; unit/integration tests use `backend/tests/fake_mongo.py`

### Backend Setup

```bash
cd backend
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS / Linux:      source .venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env
python -m uvicorn app.main:app --reload
```

### Frontend Setup

```bash
cd frontend
npm ci
cp .env.example .env
npm run dev
```

## Running Checks Before Opening a PR

All pull requests are automatically validated by GitHub Actions (`.github/workflows/ci.yml`). Please run the same checks locally before pushing:

### Backend Tests

```bash
cd backend
pytest
```

### Frontend Tests, Lint, and Production Build

```bash
cd frontend
npm test
npm run lint
npm run build
```

On Windows, you can also run `check_project.bat` from the repository root.

## Pull Request Guidelines

1. **Fork & branch:** Create a descriptive branch from `main` (e.g., `fix/resume-parser-edge-case` or `feat/voice-activity-tuning`).
2. **Keep changes focused:** One logical fix or feature per PR makes review faster and safer.
3. **Add or update tests:** New API routes, scoring rules, privacy controls, or frontend utilities should include corresponding `pytest` or `node --test` coverage.
4. **Respect privacy & security defaults:**
   - Never commit `.env` files, API keys, OAuth secrets, or personal resume PDFs.
   - Keep webcam and on-device speech processing local to the browser; do not introduce silent uploads of raw audio or video.
   - Enforce authentication and role checks (`student`, `department_faculty`, `operator`) on the backend API, never only in the UI.
5. **Preserve third-party license compliance:** Check the Third-Party Notices section in `README.md` before adding new dependencies.

## Reporting Issues

- Use the [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) template for bugs and include steps to reproduce.
- Use the [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md) template for enhancements.
- For security vulnerabilities, **do not open a public issue** — follow [SECURITY.md](SECURITY.md) instead.
