# AI Interview Coach

[![CI](https://github.com/unXpected5000/AI-Interview-coach/actions/workflows/ci.yml/badge.svg)](https://github.com/unXpected5000/AI-Interview-coach/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB.svg)](backend/requirements.txt)
[![React + Vite](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB.svg)](frontend/package.json)

An open-source, privacy-first full-stack interview practice platform. Candidates manage and build resumes, get role-relevant questions, practice by typing or speaking, use a call-style spoken interview room with on-device speech models (Kokoro-82M TTS and Moonshine STT) and local MediaPipe framing metrics, receive question-level coaching and a final report, and export session results.

> **Live Demo:** https://ai-interview-coach-3bj.pages.dev | **Docs:** [Deployment](DEPLOYMENT.md) · [Privacy Audit](PRIVACY_AUDIT.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## Project layout

- `backend/`: FastAPI application, MongoDB repositories, resume parsing, question generation/adaptation, answer evaluation, coaching reports, and export endpoints.
- `frontend/`: React + Vite application, webcam capture, live speech recognition (browser service or on-device Moonshine), an on-device natural interviewer voice (Kokoro), interview flow, results, and resume management.

## Workflow

1. Register with name, email, password, department and year, then enter the 6-digit code emailed to you (no session is issued until the address is verified). Google sign-in also works; Google users add department and year on first sign-in.
2. In Resume Studio, upload and manage a PDF, optimize it for a target role, or use the built-in Classic, Modern, and Compact resume layouts.
3. Start an interview. The backend creates ten resume/skill-based questions. Choose LOW, MEDIUM, HARD, or INTERVIEW READY difficulty and fixed or adaptive behavior, then choose question-by-question practice or the call-style live room.
4. In the live room the interviewer speaks with a natural on-device voice (Kokoro-82M, about 90 MB downloaded once; the browser voice is an option). The next planned question is synthesised while you answer, so it plays without a pause. Speech recognition is live: Auto uses the browser's recognizer and switches instantly to on-device Moonshine transcription if that fails, without losing what you already said; "On-device only" never sends audio anywhere. Typed mode is always available. The 3D interviewer blinks, shifts gaze, nods while listening, raises or knits its brows, smiles, breathes, and lip-syncs to the actual voice audio. A realistic avatar can replace it (see below). Webcam access starts only after the candidate enables it, and approximate face tracking runs locally.
5. The server derives filler and word counts from the transcript, computes speech timing from browser timing metadata, and may add a follow-up (up to three per interview). Adaptive difficulty uses the last three evaluated answers and moves only one level at a time; skips and evaluation failures do not trigger a change. The 80/55 cutoffs are coaching heuristics, not validated ability measures.
6. Skip is available in both practice and live modes (skipped questions score 0). Complete or end a session to save coaching scores and a report. Export a completed report as PDF, or export session JSON/transcript. Delete a resume to remove its optimization history, interviews, answers, and scores.

## Roles

- `student` (default for every new account): practices interviews and manages their own resumes.
- `department_faculty` (HOD): sees students in their own department with summary progress (interview counts and scores), and can edit student name, phone, and year. HODs cannot see resumes, answers, or transcripts, cannot change scores, and cannot move a student to another department.
- `operator`: application-wide user management, including moving students between departments and assigning HOD or operator roles. Operators cannot change their own role.

Roles are enforced by the API, not just hidden in the UI. Clients can never choose a role. Bootstrap the first operator by setting `OPERATOR_EMAILS` to that person's address; the account becomes an operator the next time it signs in with a verified email. There is no built-in default operator.

## Report scoring and themes

Answers are scored on the server with lexical (word and short-phrase overlap) similarity plus completeness, relevance, structure, and depth heuristics. This is a lightweight wording measure, not deep semantic understanding, so a correct answer phrased differently can score lower. Answers are not sent to an embedding API. Readiness is a coaching category, not a hiring prediction. Defaults are 0–19 needs substantial practice, 20–39 developing, 40–59 moderate readiness, 60–79 good progress, and 80–100 strong interview readiness. A high score based only on LOW/easy questions is capped at “Good progress”; performance at a lower difficulty is not evidence of readiness for harder interviews. Set `READINESS_DEVELOPING_THRESHOLD`, `READINESS_MODERATE_THRESHOLD`, `READINESS_GOOD_PROGRESS_THRESHOLD`, and `READINESS_STRONG_THRESHOLD` in `backend/.env` to change score boundaries; values must be strictly increasing. Unanswered and skipped questions contribute zero, while failed evaluations are excluded from the score denominator and identified separately. Low completion is shown as a limited-sample assessment.

The live webcam panel can be dragged with its header and resized from its corner; its position is constrained above the question panel. The light/dark theme toggle applies across the application while preserving accent colors.

## Speech recognition and privacy

The browser's SpeechRecognition service may send microphone audio to the browser's recognition provider. On-device transcription (Moonshine, about 60 MB downloaded once from Hugging Face) runs in a web worker: an energy-based voice detector splits speech into phrases, previews update about once a second, and each phrase is finalised after a pause. Audio stays in memory on the device and only the transcript is submitted. On a CPU-only laptop captions trail speech by roughly 2-3 seconds; WebGPU-capable browsers are faster. English only.

`node scripts/verifySpeechModels.mjs` (in `frontend/`) runs a round trip (Kokoro speaks, Moonshine transcribes) to check both models outside the browser.

### Realistic interviewer avatar (optional)

Place a glTF binary at `frontend/public/avatars/interviewer.glb` with ARKit facial blendshapes (`jawOpen`, `eyeBlinkLeft`, `mouthSmileLeft`, `browInnerUp`, ...) and, ideally, Oculus visemes (`viseme_aa`, `viseme_O`, ...). Avatars exported from tools such as Avaturn or Character Creator usually include these; check the asset's license. The app frames the head and shoulders and drives the same blinking, gaze, expressions, head motion, and lip-sync. Without the file, the built-in avatar is used.

Third-party notices: Kokoro text preparation in `src/speech/kokoroText.js` is adapted from kokoro-js (Apache-2.0). The `phonemizer` package bundles espeak-ng, which is licensed GPL-3.0-or-later; consider this if you distribute the app under other terms.

## Requirements

- Python 3.11+
- Node.js and npm
- MongoDB (local or hosted)
- Optional LLM provider credentials for generated questions, adaptations, and coaching. Fallback behavior is used when the provider is unavailable.

## Configuration

Copy `backend/.env.example` to `backend/.env` and set the MongoDB URI and any desired LLM credentials. Password registration requires SMTP settings (`SMTP_HOST`, `SMTP_FROM_EMAIL`, and usually `SMTP_USERNAME`/`SMTP_PASSWORD`); without them registration returns a clear 503 instead of creating unverifiable accounts. For local development only, `EMAIL_DEV_LOG_CODES=true` with `APP_ENV=development` prints codes to the API console instead of emailing them. Set `OPERATOR_EMAILS` and, optionally, `DEPARTMENTS`. To enable Google sign-in, create a Google OAuth Web application client, set its ID as `GOOGLE_CLIENT_ID` in `backend/.env` and `VITE_GOOGLE_CLIENT_ID` in `frontend/.env` (copy `frontend/.env.example`). Register every exact frontend origin in Google Cloud Console under **Authorized JavaScript origins**. For this deployment include `https://ai-interview-coach-3bj.pages.dev` with no path and no trailing slash, as well as local origins `http://localhost:5173` and `http://127.0.0.1:5173`. Also ensure the same client ID is configured in Cloudflare Pages and Render. The client ID is public; never put a client secret in the frontend. Keep other secrets out of source control. The frontend defaults to `http://localhost:8000/api`; set `VITE_API_BASE_URL` if your backend uses another address.

## Run locally

Double-click **`Start AI Interview Coach.bat`** in the project folder (or run `scripts\create_desktop_shortcut.ps1` once to add Start/Stop shortcuts to your desktop). The launcher:

1. checks Python 3.11+ and Node.js;
2. creates `backend\.venv`, installs backend requirements and frontend packages on first run (and again when they change);
3. creates `backend\.env` on first run with a generated JWT secret and development settings, where verification codes are printed to the backend window until SMTP is configured;
4. starts MongoDB using whatever is already on port 27017, the Windows `MongoDB` service, or a Docker container (`ai-interview-coach-mongo`, data kept in the `ai-interview-coach-mongo-data` volume; Docker Desktop is started if needed and the first run downloads the `mongo:7.0` image);
5. starts the API and web app in their own windows and opens http://127.0.0.1:5173.

`Stop AI Interview Coach.bat` stops the servers and the MongoDB container (data is kept). `run_project.bat` still works and calls the same launcher. To run things manually, use two terminals:

```powershell
cd backend
.venv\Scripts\activate
python -m uvicorn app.main:app --reload
```

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The API documentation is at `http://127.0.0.1:8000/docs`.

## Checks

Run `check_project.bat` for the project checks. Individual commands:

```powershell
cd backend
.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.venv\Scripts\python.exe -m pytest
```

```powershell
cd frontend
npm test
npm run lint
npm run build
```

Tests use local/fake dependencies where possible and do not require a live MongoDB or LLM service.

## Main API areas

- `/api/auth`: registration (returns 202 and emails a code), `verify-email`, `resend-verification`, login, and `me`
- `/api/users/me`, `/api/meta/profile-options`: profile completion and department list
- `/api/department/students`: HOD-only, own department
- `/api/admin/users`: operator-only user and role management
- `/api/health`: readiness (503 unless MongoDB answers); `/api/health/live`: process liveness
- `/api/auth/google`: Google Identity Services credential verification and app-session creation
- `/api/resumes`: upload (size checked while streaming; PDF parsing off the event loop), list, view, and owner-scoped delete
- `/api/interviews`: start, answer, complete, and list sessions
- `/api/interviews/{id}`: owner-scoped session read and permanent session/report deletion
- `/api/interviews/{id}/export/{pdf|json|transcript}`: owner-scoped downloads
- `/api/account/export`, `/api/account/consent`: authenticated data export and consent history
- `DELETE /api/account`: permanent account and dependent-record deletion

## Legal pages

The Privacy Policy, Terms, Cookies, and Refund pages describe what the code actually does. Operator details are read from frontend build variables (`VITE_LEGAL_OPERATOR_NAME`, `VITE_LEGAL_CONTACT_EMAIL`, `VITE_LEGAL_POSTAL_ADDRESS`, `VITE_LEGAL_GOVERNING_LAW`, `VITE_LEGAL_MINIMUM_AGE`, optional `VITE_LEGAL_INSTITUTION`); unset values are shown as "not configured". Have the documents reviewed before a public launch.

## Notes and limitations

Rate limits (sign-in, registration, verification, interview start/answer/complete, resume upload, and the optimizer) are kept in the API process's memory. They are bounded, reset on restart or free-tier sleep, and are not shared across instances; use a shared store if you ever run more than one instance. Limits are applied per email/account first; per-IP limits are generous because proxies can make many users share one address. Over a limit the API returns `429` with `Retry-After`.

Camera measurements are optional and need explicit consent. Face visibility, framing, approximate head orientation and movement, an estimated gaze direction, and an upright-shoulders estimate (only when both shoulders are visible) are computed in the browser with MediaPipe. Only derived numbers and a coarse timeline are saved, and only when you choose to save them. Video is never uploaded. These are not measures of confidence, honesty, emotion, or reliable eye contact. The MediaPipe WASM runtime is served from this site (matching the installed package); the face and pose model files download once from Google's model storage.


Speech timing is estimated from browser recognition timestamps; it is not a full acoustic analysis. On-device speech recognition depends on browser and language-pack support; otherwise recognition may use the browser's online service. The live room currently uses browser TTS/STT and is not connected to a realtime voice API. Realtime voice can use a billable API and is not enabled in this project. Camera frames are processed locally, and camera values are approximate framing signals only; they do not measure confidence, emotion, or interview quality. The procedural 3D model uses state-driven mouth motion tied to TTS playback; it is not phoneme-accurate lip synchronization. Camera and microphone access requires browser permission and a secure context (localhost is treated as secure by browsers).

## Contributing, Security & License

- **Contributing:** See [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md) for local setup, testing commands, and pull request guidelines.
- **Security:** Please report vulnerabilities privately following [SECURITY.md](SECURITY.md). See [PRIVACY_AUDIT.md](PRIVACY_AUDIT.md) for privacy architecture details.
- **License:** Source code in this repository is licensed under the [MIT License](LICENSE). See the Third-party notices above regarding `kokoro-js` (Apache-2.0) and `phonemizer` / `espeak-ng` (GPL-3.0-or-later).
