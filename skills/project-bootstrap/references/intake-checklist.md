# Project Intake Checklist (`project-bootstrap` Phase 0)

Use this checklist during **Phase 0** to collect all project parameters from existing workspace docs first, then ask the user only for what is missing or ambiguous (max 10 multiple-choice questions).

---

## 1. Core Project Parameters

| Field | What to Collect | Notes / Examples |
| :--- | :--- | :--- |
| **Project Name & `slug`** | Display name + lowercase hyphenated slug | e.g., `Taiz360` / `taiz360`, `Rewaa` / `rewaa` |
| **Scope & Out-of-Scope** | Core value proposition + explicit boundaries | Prevent scope creep early |
| **Components & Tech Stack** | Each deployable app/service and its stack | e.g., `backend (Laravel 12 + PostgreSQL 16)`, `mobile (Flutter)`, `ai (FastAPI)` |
| **Requirements Source** | Path to existing specs, or ask to co-author them | e.g., `docs/requirements/`, `main-idea.md`, or "none yet" |
| **Architectural Pattern** | Per-component pattern & boundary style | e.g., `Modular Monolith + Clean Architecture`, `Feature-First MVVM + Clean` |
| **Docs & Communication Language** | Primary language for docs/summaries | e.g., Arabic with English technical terms, or English |
| **Non-Technical Audience (`{{AUDIENCE}}`)** | Who reads `docs/STEPS_SUMMARY.md`? | e.g., Academic Supervisor / Client / Executive Team |
| **GitHub Repository** | Existing remote URL or create later | Also confirm PR workflow & CI |
| **AGENTS.md Compatibility** | Mirror `GEMINI.md` into `AGENTS.md`? | Recommended if using multiple AI coding tools |
| **External Services & Gates** | Paid/cloud/third-party keys & services | e.g., Stripe, Firebase, S3/R2, Cloudflare, Map tiles, Railway |
| **Local Runtime & OS/Shell** | Local dev tooling and primary shell | e.g., `Docker Compose`, `venv`, `Windows PowerShell 5.1`, `macOS/Linux Bash` |

---

## 2. External Gates Scheduling Guide

Never block early development waiting for production cloud credentials or paid APIs:
1. List every external dependency in `EXECUTION_STATE.md` under `Deferred Decisions & External Services Schedule`.
2. Assign each service to the exact `STEP-XX` where live integration is needed (`External Gate`).
3. Define a local fake/mock/emulator for all steps prior to that gate:
   - **Object Storage (S3/R2):** Local `MinIO` container or local disk adapter.
   - **Payments / Email / SMS / AI APIs:** In-memory `Fake` implementations behind Domain/Application interfaces (`Ports`).
   - **Cloud Hosting & Edge WAF:** Local `Docker Compose` network until the deployment wave.

---

## 3. Recommended Wave Structure (`W0..Wn`)

Group linear steps into logical delivery waves:
- **`W0` — Foundation & Tooling:** Repo scaffolding, Docker Compose, DB/cache setup, CI skeleton, and **automated architecture boundary tests**.
- **`W1` — Core Domain & Auth:** Users/RBAC, core reference entities, audit logging, and baseline security.
- **`W2..Wn-1` — Feature Waves:** Backend modules followed by frontend/client consumption in dependency order.
- **`Wn` — Hardening, E2E & Deployment:** Full end-to-end verification, security audit, production secrets wiring, and cloud deployment.
