# Standard Project Operating System Templates

Adapt placeholders (`{{...}}`) and tech-specific snippets to the target project's language and stack during Phases 1–7.

---

## 1. Feature Plan Template (`docs/<component>/NN-<feature-slug>/plan.md`)

```markdown
# Feature NN: <Feature Title>
> **ID:** `FEAT-<COMPONENT>-NN`
> **Priority:** `Must Have | Should Have | Could Have`
> **Depends On:** <Links to prerequisite feature plans or "None">
> **Requirements Covered:** `FR-..` | `BR-..` | `NFR-..` | `US-..` | `UC-..`
> **Master Plan Reference:** <Link to relevant section in docs/plans/>
---
## 1. Goal & Scope
- **In Scope:** ...
- **Out of Scope:** ...

## 2. Code Structure (File Tree by Architectural Layer)
- `Domain/`: ...
- `Application/`: ...
- `Infrastructure/`: ...
- `Presentation/`: ...

## 3. Endpoints & Contracts
- **Routes / Endpoints / Commands:** ...
- **DTOs & Validation Rules:** ...
- **Unified Success / Error Response & Status Codes:** ...

## 4. Test Plan & Acceptance Criteria
- **Test Cases (`TC-xx`):** ...
- **Verification Commands:** ...
- **Expected Passing Output:** ...
```

---

## 2. Execution State Template (`EXECUTION_STATE.md`)

```markdown
# {{PROJECT_NAME}} — Linear Execution State (Single Source of Truth)
> **Architecture:** <One-line architectural summary>
> **Protocol:** Every session starts by reading ONLY this file and the active step's plan. Never mark a step `done` without literal passing test and architecture boundary output.
---
## Current Focus
- **Next Active Step:** `STEP-00` — <Description>
- **Target Component:** `All`
- **Plan to Read:** `docs/*/Initial/initial-setup.md`
- **External Gate:** None
- **Last Completed Step:** —
---
## Deferred Decisions & External Services Schedule
| Resource / Service | When to Configure | Temporary Fake / Local Fallback | Reason |
| :--- | :--- | :--- | :--- |
| `<Service>` | `STEP-XX` | `<Local emulator or fake interface>` | `<Why deferred>` |
---
## Master Linear Execution Queue
Status values: `done` | `next` | `in_progress` | `todo` | `blocked`

| Step | Wave | Component | Feature Scope | Status | Depends On | External Gate | Plan File |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- | :--- |
| `STEP-00` | W0 | All | Initial setup, tooling & architecture boundary tests | `next` | — | None | `docs/*/Initial/initial-setup.md` |
---
## Completed Steps Log
<!-- Keep entries concise; put deep implementation notes in detailed-plan.md.
Format: - `STEP-XX` (<Component>): <Key outputs> | `detailed-plan.md`: <path or N/A> | Verified: `<literal command>` -> `<literal output e.g. 92 passed>` -->
---
## Hotfixes
<!-- Urgent out-of-band fixes on `fix/<slug>` branches without altering Current Focus -->
```

---

## 3. Step Summary Entry Template (`docs/STEPS_SUMMARY.md`)

```markdown
## `STEP-XX`: <Title in Project Language> (`<English Title>`)
Short overview paragraph explaining the goal and deliverables in plain, non-technical terms.

### What Does This Step Produce Practically? (or equivalent in project language)
- **<Pillar 1>:** ...
- **<Pillar 2>:** ... (including passing test count)

### How to Explain It to {{AUDIENCE}} in Two Sentences?
> "..."
---
```

---

## 4. Permanent Rules Blueprint (`GEMINI.md` / `AGENTS.md`)

Include these 8 sections:

1. **Project Identity & Authoritative Sources:** Repository layout, `docs/requirements/` (read-only during coding unless an explicit Change Request is approved), and **Approved Names Glossary** (canonical domain terms to prevent naming drift).
2. **Architecture & Boundary Rules:**
   - Strict inward dependency rule (`Presentation -> Application -> Domain`, `Infrastructure -> Application/Domain`).
   - Explicit **forbidden imports** per component in `Domain/` and `Application/`.
   - Thin entry points (each controller/CLI command/handler validates input, calls one `UseCase`, and maps output).
   - Exact Dependency Injection (DI) binding location.
   - **Automated Architecture Boundary Tests** (created in `STEP-00`/`STEP-01`):
     - *PHP/Laravel:* PHPUnit `Architecture` testsuite or Pest `arch()` scanning `Domain/` for `Illuminate\`, `Eloquent`, `App\Models`.
     - *Dart/Flutter:* `test/architecture/domain_boundary_test.dart` scanning imports in `features/*/domain/` for `package:flutter/`, `dio`, `http`, `dart:io`, etc., and ensuring `presentation/` never imports `data/`.
     - *Python:* `ast`-based `pytest` test scanning `domain/` modules for framework/ORM imports (`fastapi`, `sqlalchemy`, `django`).
     - *TypeScript/Node:* `dependency-cruiser` or AST test forbidding framework/ORM imports inside `domain/`.
3. **Visual Identity & UX (if UI exists):** Brand colors (Hex), typography, RTL/LTR direction, responsive breakpoints, accessibility rules.
4. **Non-Negotiable Contracts:** Database invariants, unified JSON success/error envelope, API prefix/versioning, and critical business rules tagged with `BR-xx`.
5. **External Integrations & Fallbacks:** Timeouts, retry policies, and graceful degradation / local fakes.
6. **Security, Secrets & Infrastructure:** Zero secrets in Git, private/quarantined handling for untrusted uploads, rate limiting, auth/RBAC rules, Docker/deployment parity.
7. **Literal Local Verification Commands:** Exact copy-pasteable commands per component (architecture boundary tests + unit/integration tests + linters).
8. **Session Continuity & Git Protocol:**
   - `EXECUTION_STATE.md` is the sole source of truth for progress.
   - Start every session by reading `EXECUTION_STATE.md` (`Current Focus`, `Depends On`, `External Gate`) and ONLY the active step's `plan.md`.
   - On status queries or step start, report current status + External Gate + non-technical overview in `STEPS_SUMMARY` format.
   - Branch `feat/step-XX-<slug>` from `main` before editing any file; never commit directly to `main`.
   - Plan Detail Gate: if `plan.md` is high-level, write `detailed-plan.md` against current code and resolve open questions before coding.
   - Closeout: after verification passes, update `EXECUTION_STATE.md` + `docs/STEPS_SUMMARY.md`, commit, summarize results, and request explicit merge approval.

---

## 5. Git, GitHub & CI Templates (Phase 7)

### `.gitignore` (Adapt to Project Stack)
```gitignore
# Secrets & Credentials (NEVER commit)
.env
.env.*
!.env.example
keys/
*service-account*.json
*.jks
*.keystore
*.pem
*.p12
key.properties
storage/*.key

# Common Dependencies & Build Artifacts
vendor/
node_modules/
__pycache__/
.venv/
dist/
build/
.dart_tool/

# OS & IDEs
.DS_Store
Thumbs.db
.idea/
.vscode/
```

### `.gitattributes`
```gitattributes
* text=auto eol=lf
*.sh text eol=lf
*.py text eol=lf
*.php text eol=lf
*.dart text eol=lf
*.ts text eol=lf
*.yml text eol=lf
*.yaml text eol=lf
Dockerfile text eol=lf
*.ps1 text eol=crlf
*.bat text eol=crlf
```

### `.github/pull_request_template.md`
```markdown
## STEP-XX: <Title>
**Plan:** `docs/<component>/NN-<slug>/plan.md` (+ `detailed-plan.md`)
**Requirements Covered:** `FR-..`, `BR-..`, `NFR-..`

### What Was Done?
-

### Verification Checklist
- [ ] Architecture boundary tests passing
- [ ] Full test suite passing: `<exact command>` -> `<literal output>`
- [ ] `EXECUTION_STATE.md` updated (`done` + concise Log + next `Current Focus`)
- [ ] `docs/STEPS_SUMMARY.md` updated
- [ ] Zero secrets, `.env`, or keys in diff
```

### `.github/workflows/ci.yml` (Skeleton — Tailor Jobs to Project Components)
```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  # Duplicate and customize one job per component (backend, frontend, worker, etc.)
  component-checks:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: <component-dir>
    steps:
      - uses: actions/checkout@v4
      - name: Setup Runtime & Install Dependencies
        run: echo "Replace with language/runtime setup and install command"
      - name: Run Architecture Boundary Tests
        run: echo "Replace with automated architecture boundary test command"
      - name: Run Linter & Full Test Suite
        run: echo "Replace with linter + unit/integration test command"

  secrets-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```
