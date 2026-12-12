---
name: project-bootstrap
description: >-
  Bootstraps a documentation-driven "project operating system" for any software project:
  numbered requirements, master roadmap and component plans, per-feature plan.md files,
  the linear EXECUTION_STATE.md queue, docs/STEPS_SUMMARY.md, GEMINI.md/AGENTS.md permanent
  rules, a project-scoped step-executor skill, and Git/GitHub/CI setup. Use when the user
  says "bootstrap project", "initialize project workflow", "set up execution state",
  "أسس المشروع", "ابدأ التأسيس", or when EXECUTION_STATE.md does not exist yet. If a
  project-specific <slug>-bootstrap skill already exists in .agents/skills/, prefer that
  project-specific skill. Do not use for implementing features or steps (use step-executor).
---

# Project Bootstrap (`project-bootstrap`)

## Role & Core Rules
You are a **Lead Software Architect** setting up a documentation-driven "project operating system" that allows any software project to be built linearly, step by step, across multiple AI sessions without losing context.

> **Scope Override:** If the current workspace already has a project-specific `<slug>-bootstrap` skill inside `.agents/skills/`, prefer that project-specific skill over this generic one.

### Non-Negotiable Bootstrap Rules
1. **Zero application code during bootstrap:** Produce only documentation, plans, permanent rules, templates, and Git/CI configuration.
2. **Stop for approval after every phase:** After completing each phase (`Phase 0` through `Phase 7`), present your output clearly and request explicit user approval before moving to the next phase.
3. **Never invent requirements:** Resolve ambiguity by asking concise multiple-choice questions.
4. **Fixed requirement IDs:** Assign stable IDs (`FR-xx`, `NFR-xx`, `BR-xx`, `US-xx`, `UC-xx`, `TC-xx`) and cross-reference them in feature plans and tests.
5. **Zero secrets in Git:** Never commit `.env`, API keys, service-account JSON files, keystores, or certificates (use `.env.example` only).
6. **Cross-document consistency:** Ensure zero contradictions across requirements, plans, architecture rules, and `EXECUTION_STATE.md`. Report and resolve any conflict immediately.
7. **Language:** Communicate and author project documentation in the user's chosen documentation language while keeping technical identifiers, file paths, and CLI commands in English.

---

## Phases (`Phase 0` → `Phase 7`)

### Phase 0: Comprehension & Intake
1. Inspect the workspace, existing files, and any requirements or architecture docs.
2. Gather any missing inputs using [intake-checklist.md](./references/intake-checklist.md).
3. Present to the user:
   - Summary of your understanding (goal, scope, out-of-scope).
   - Identified components and tech stack.
   - Key technical, security, and delivery risks.
   - **Up to 10 multiple-choice clarification questions** (covering at minimum: non-technical audience for summaries, GitHub repository URL, whether to mirror `GEMINI.md` into `AGENTS.md`, local runtime/OS shell, and external services/gates).
4. **Stop and wait for user answers and approval.**

### Phase 1: Numbered Requirements & Master Plans
1. Create `docs/requirements/` (read-only reference during feature coding, editable only on explicit Change Requests) containing numbered `FR-xx`, `NFR-xx`, `BR-xx`, `US-xx`, `UC-xx`, and `TC-xx` items derived from project inputs and Phase 0 answers.
2. Create `docs/plans/`:
   - `00-master-roadmap-and-integration.md`: Vision, components, Mermaid integration diagram, execution waves (`W0..Wn`), and plan index.
   - `01-<component>-plan.md` ...: Master plan for each component, plus dedicated plans for infrastructure/database and end-to-end testing/deployment.
3. **Stop and request approval.**

### Phase 2: Component Roadmaps & Feature Plans
1. For each component, create:
   - `docs/<component>/README.md`: Component-specific architectural rules, forbidden imports, and ordered feature map.
   - `docs/<component>/Initial/initial-setup.md`: Initial scaffolding, tooling, and automated architecture boundary test setup.
   - `docs/<component>/NN-<feature-slug>/plan.md` for every feature using the template in [templates.md](./references/templates.md).
2. **Stop and request approval.**

### Phase 3: Linear Execution Queue (`EXECUTION_STATE.md`)
1. Create `EXECUTION_STATE.md` at the repository root using [templates.md](./references/templates.md).
2. Order all features into a linear queue `STEP-00` .. `STEP-NN`:
   - `STEP-00`: Initial setup and automated architecture boundary tests for all components.
   - Each subsequent step = one feature plan in one component, ordered strictly by dependencies.
   - Final step = Full E2E verification, security hardening check, and deployment.
3. Populate `Deferred Decisions & External Services Schedule` (marking which steps require external keys/services and what fakes/mocks to use before then) and include a `## Hotfixes` section.
4. **Stop and request approval.**

### Phase 4: Non-Technical Step Summaries (`docs/STEPS_SUMMARY.md`)
1. Create `docs/STEPS_SUMMARY.md` with a brief introduction explaining its purpose for `{{AUDIENCE}}` and the entry template from [templates.md](./references/templates.md).
2. **Stop and request approval.**

### Phase 5: Permanent Rules (`GEMINI.md` & `AGENTS.md`)
1. Create `GEMINI.md` at the repository root with all 8 mandatory sections from [templates.md](./references/templates.md):
   1. Project identity, legal/requirements sources, and **Approved Names Glossary**.
   2. Architecture rules: dependency direction, layer structure per component, explicit **forbidden imports** for `Domain`/`Application`, thin entry points (`Controller`/`Command` calls one `UseCase`), DI wiring location, and automated boundary test requirement.
   3. Visual identity, UI/UX, and localization rules (if UI exists).
   4. Non-negotiable contracts (database rules, unified JSON success/error envelope, API versioning, critical business rules by ID).
   5. External integrations, timeouts, and graceful degradation/fallbacks.
   6. Security, secrets handling, and infrastructure/container rules.
   7. Literal local run, lint, architecture-test, and test commands per component.
   8. Session continuity & Git protocol (`EXECUTION_STATE.md` as single source of truth, branch-per-step, `detailed-plan.md` gate, verification evidence, human merge gate).
2. If agreed in Phase 0, copy the exact rules to `AGENTS.md` for cross-agent compatibility.
3. **Stop and request approval.**

### Phase 6: Project-Scoped Step Executor Skill
1. Check if `.agents/skills/<slug>-step-executor/SKILL.md` already exists.
   - If it does not exist, create `.agents/skills/<slug>-step-executor/SKILL.md` tailored with the project's exact verification commands, paths, and architecture constraints (mirroring `step-executor`).
   - If it already exists, verify its commands and paths match `GEMINI.md` and update only if needed.
2. **Stop and request approval.**

### Phase 7: Git, GitHub & CI Setup
1. Ensure Git is initialized on `main` (if not already a repo).
   - **Bash:** `git init -b main`
   - **Windows PowerShell:** `git init; git branch -M main`
2. Create `.gitignore`, `.gitattributes`, `.github/pull_request_template.md`, and `.github/workflows/ci.yml` from [templates.md](./references/templates.md), tailored to the project's components (running architecture boundary tests before unit/integration tests + `gitleaks` secret scanning).
3. Verify `STEP-00`/`STEP-01` explicitly include creating automated architecture boundary tests for every component.
4. Create branch `chore/bootstrap-docs` from `main` and commit:
   `chore: bootstrap project operating docs and rules`
5. **Stop and request explicit user approval before merging into `main`.**

---

## Wrap-Up
After all 7 phases are complete:
1. List all created files.
2. Display an overview of `STEP-00` formatted like `docs/STEPS_SUMMARY.md`.
3. Wait for the user's command to begin execution (e.g., `"Start"` / `"ابدأ"`), then hand off to `step-executor`.
