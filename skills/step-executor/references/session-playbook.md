# Daily Session Playbook (`step-executor`)

Map everyday user requests (in English or Arabic) to exact, deterministic agent behavior.

| User Trigger (EN / AR) | Exact Agent Action |
| :--- | :--- |
| **"Where are we?"** / **«وين وصلنا؟»** | **Read-only.** Read `EXECUTION_STATE.md` and ONLY the active step's `plan.md`. Do **not** modify any files. Report: (1) `Current Focus` status, (2) `Depends On` & `External Gate` status, and (3) a plain-language overview in `STEPS_SUMMARY` format (short paragraph, practical deliverables, 2-sentence explanation). |
| **"Start next step"** / **"Continue"** / **«ابدأ الخطوة التالية»** / **«كمّل»** | Execute the full 5-stage workflow in [SKILL.md](../SKILL.md) and stop at the **Human Merge Gate** awaiting explicit merge approval. |
| **"Merge approved"** / **«وافقت على الدمج»** | Merge the active feature branch into `main` (via `gh pr merge --squash --delete-branch`, or local `git merge --ff-only` fallback), push `main` if remote exists, delete the branch locally and remotely, then display the next `Current Focus` from `EXECUTION_STATE.md`. |
| **"Change request: ..."** / **«طلب تغيير: ...»** | **Do not code immediately.** Update `docs/requirements/` with new requirement IDs, author a new `docs/<component>/NN-<slug>/plan.md`, insert the new step into `EXECUTION_STATE.md` in dependency order **without altering already `done` steps**, and present the proposed diff/plan to the user for approval before implementing. |
| **"Bug: ..."** / **"Hotfix: ..."** / **«خطأ: ...»** | Create branch `fix/<slug>` from `main`. Write a failing reproduction test first, implement the fix, and run the full verification gate. **Do NOT alter `Current Focus`** in `EXECUTION_STATE.md`; record the fix solely under `## Hotfixes`, then ask for merge approval. |
| **"Review current branch"** / **«راجع الفرع الحالي»** | **Read-only audit.** Inspect `git diff main...HEAD` against `plan.md` (and `detailed-plan.md` if present), `GEMINI.md`, and requirements. Output a findings report only (no edits) covering: (1) contract/requirement mismatches, (2) Clean Architecture boundary violations, and (3) missing tests or security risks. |
