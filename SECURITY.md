# Security Policy

## Supported Versions

Security fixes are applied to the latest state of the `main` branch.

| Branch / Version | Supported |
| ---------------- | --------- |
| `main`           | Yes       |
| Older snapshots  | No        |

## Reporting a Vulnerability

Because AI Interview Coach handles user accounts, resumes, and interview transcripts, we take security and privacy issues seriously.

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please use one of the following private channels:

1. **GitHub Private Vulnerability Reporting** (preferred): Go to the repository's **Security** tab and click **"Report a vulnerability"**.
2. **Email:** Send a report to `aaditpatil.personal@gmail.com` with the subject `[SECURITY] AI-Interview-coach: <short summary>`.

### What to Include

- A clear description of the vulnerability and its potential impact
- Steps to reproduce or a minimal proof of concept
- Affected files, endpoints, or dependency versions (if known)
- Any suggested remediation, if you have one

### Response Timeline

- **Acknowledgment:** Within 72 hours of receiving your report
- **Triage & fix plan:** Within 7 days for confirmed vulnerabilities
- **Disclosure:** Coordinated disclosure after a fix is merged to `main`

## Security & Privacy Architecture

Key security properties of this repository are documented in [PRIVACY_AUDIT.md](PRIVACY_AUDIT.md) and verified in `backend/tests/test_auth_security.py`, `backend/tests/test_account_privacy.py`, `backend/tests/test_file_validation.py`, and `backend/tests/test_roles_and_limits.py`:

- **Authentication & RBAC:** Server-enforced JWT authentication, email verification before session issuance, and API-level role enforcement (`student`, `department_faculty`, `operator`).
- **Owner-scoped data access:** Resumes, interviews, exports, and account deletions are strictly scoped to the authenticated owner.
- **On-device media processing:** Optional webcam framing metrics (MediaPipe) and on-device speech models (Kokoro TTS / Moonshine STT) process media locally in the browser; raw video is never uploaded.
- **Safe file handling:** Uploaded resume PDFs are size-checked while streaming and parsed off the async event loop.
