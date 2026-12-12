---
name: step-executor
description: >-
  Executes software development one linear STEP at a time using EXECUTION_STATE.md as
  the single source of truth: reads the active step, checks dependencies and external gates,
  creates a feature branch, writes detailed-plan.md when needed, implements within Clean
  Architecture rules, runs the mandatory verification gate, updates EXECUTION_STATE.md and
  docs/STEPS_SUMMARY.md, commits, and asks for merge approval. Use when the user says
  "where are we?", "start next step", "continue", "merge approved", "change request",
  "hotfix", "review current branch", "وين وصلنا؟", "ابدأ الخطوة التالية", "كمّل",
  "وافقت على الدمج", "طلب تغيير", "خطأ:", or "راجع الفرع الحالي". If a project-specific
  <slug>-step-executor skill exists in .agents/skills/, prefer that project-specific skill.
---

# Step Executor (`step-executor`)

> **Scope Override:** If the current workspace has a project-specific `<slug>-step-executor` skill inside `.agents/skills/`, prefer that project-specific skill (it contains project-pinned commands and paths).
>
> **Precondition:** Verify `EXECUTION_STATE.md` exists at the repository root before taking any action. If missing, **stop immediately** and advise the user to run `project-bootstrap` first (`"bootstrap project"` / `"أسس المشروع"`).

Read `GEMINI.md` (or `AGENTS.md`) to obtain the project's **documentation language**, **Clean Architecture rules**, **forbidden imports**, and **literal verification commands**. For daily prompt triggers and Git workflows, see [session-playbook.md](./references/session-playbook.md) and [git-github-workflow.md](./references/git-github-workflow.md).

---

## Stage 1: Read State & Gate Check
1. Read `EXECUTION_STATE.md` (`Current Focus`, and the active step's `Depends On` and `External Gate` columns).
2. Verify every dependency in `Depends On` has status `done`. If any dependency is not `done`: **halt and report the blocker to the user**.
3. Check `External Gate`: if the step requires external API keys or cloud services that are not yet configured, notify the user upfront and propose continuing with local fakes/mocks/emulators where defined.
4. **Status & Step Overview Format:** Present in the project's documentation language:
   - Current step status + any `External Gate`.
   - A short overview in `docs/STEPS_SUMMARY.md` format (brief intro paragraph, *"What does this produce practically?"*, *"How to explain it in two sentences?"*).
5. **Create Feature Branch Before Editing Any File** (never edit or commit directly on `main`):
   - **Bash:**
     ```bash
     git checkout main && (git pull origin main || true) && git checkout -b feat/step-XX-<slug>
     ```
   - **Windows PowerShell 5.1:**
     ```powershell
     git checkout main
     git pull origin main   # skip if no remote is configured yet
     git checkout -b feat/step-XX-<slug>
     ```

---

## Stage 2: Focused Context & Plan Detail Gate
1. Load **ONLY** the active step's `plan.md` (do not read other feature plans to preserve context window).
2. **Plan Detail Gate:** If `plan.md` is high-level or lacks exact file paths, contracts, or edge cases, write `detailed-plan.md` alongside `plan.md` grounded in the current codebase, `GEMINI.md`, and completed steps. Resolve any open questions with the user **before** writing application code.
3. Verify zero contradictions with `GEMINI.md` and requirements.

---

## Stage 3: Architecture-Compliant Implementation
1. Enforce the inward dependency rule and forbidden-import rules defined in `GEMINI.md` (e.g., `Domain/` must remain 100% framework- and ORM-free; `Presentation/` must not bypass `Application/`/`Domain/`).
2. Keep entry points thin (`Controller`/`CLI Command`/`Handler` validates input and delegates to a single `UseCase`).
3. **Do not modify `docs/requirements/`** during normal feature steps (only on an explicit Change Request).
4. Write unit tests for `Domain` and `Application` using fakes/mocks, plus integration tests matching the feature plan's `TC-xx` acceptance criteria.
5. Never commit secrets, `.env` files, keys, or credentials.

---

## Stage 4: Mandatory Verification Gate
Run the literal verification commands from `GEMINI.md` §7 **after your final edit** for every touched component (plus automated architecture boundary tests):

1. Run **automated architecture boundary tests** first (e.g., PHPUnit `Architecture` testsuite, Flutter `domain_boundary_test.dart`, Python AST boundary test, etc.).
2. Run **linters / static analysis** and the **full component test suite**.
3. If anything fails, fix the issue and re-run until 100% green.
4. **Never mark a step `done` without running the checks after the final edit and recording the literal command and output** (e.g., `92 passed (2138 assertions)`).

---

## Stage 5: Closeout & Human Merge Gate
1. Update `EXECUTION_STATE.md`:
   - Set the completed step's status to `done` and the next step's status to `next`.
   - Update `Current Focus` to point to the next active step.
   - Append a concise entry to `Completed Steps Log` (key deliverables, `detailed-plan.md` path if used, literal verification command + passing result).
2. Append a non-technical stakeholder summary to `docs/STEPS_SUMMARY.md`.
3. Commit on the feature branch using **Conventional Commits** (e.g., `feat(backend): implement order dispatch (STEP-10)`). See [git-github-workflow.md](./references/git-github-workflow.md).
4. Summarize to the user (in the project's language): what was built, the literal verification output, and what comes next.
5. **Request explicit user approval before merging into `main`.** Never merge or push to `main` unapproved.
