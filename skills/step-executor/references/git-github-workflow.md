# Git & GitHub Workflow (`step-executor`)

Always execute the command block matching the user's shell (**Bash** on macOS/Linux/WSL, or **Windows PowerShell 5.1** on Windows — note that PowerShell 5.1 does not support `&&`).

---

## 1. Branch & Conventional Commit Naming

| Change Type | Branch Format | Commit Message Example |
| :--- | :--- | :--- |
| Feature / Step | `feat/step-XX-<slug>` | `feat(backend): implement order dispatch (STEP-10)` |
| Urgent Hotfix | `fix/<slug>` | `fix(mobile): handle expired token on refresh` |
| Docs / Rules | `docs/<slug>` | `docs(rules): add plan detail gate` |
| Chore / Tooling | `chore/<slug>` | `chore(git): enforce LF line endings` |

---

## 2. Step Lifecycle with GitHub CLI (`gh`) — Preferred Path

### Bash (macOS / Linux / Git Bash)
```bash
# 1) Start of step: branch from up-to-date main
git checkout main && git pull origin main && git checkout -b feat/step-XX-<slug>

# 2) During work: small logical commits
git add -A && git commit -m "feat(<component>): <summary> (STEP-XX)"

# 3) After Verification Gate & updating EXECUTION_STATE.md + docs/STEPS_SUMMARY.md
git push -u origin feat/step-XX-<slug>
gh pr create --base main --title "STEP-XX: <Title>" --fill

# 4) ONLY after explicit user merge approval & passing CI
gh pr merge --squash --delete-branch
git checkout main && git pull origin main
```

### Windows PowerShell 5.1
```powershell
# 1) Start of step: branch from up-to-date main
git checkout main
git pull origin main
git checkout -b feat/step-XX-<slug>

# 2) During work: small logical commits
git add -A
git commit -m "feat(<component>): <summary> (STEP-XX)"

# 3) After Verification Gate & updating EXECUTION_STATE.md + docs/STEPS_SUMMARY.md
git push -u origin feat/step-XX-<slug>
gh pr create --base main --title "STEP-XX: <Title>" --fill

# 4) ONLY after explicit user merge approval & passing CI
gh pr merge --squash --delete-branch
git checkout main
git pull origin main
```

---

## 3. Local Merge Fallback (No `gh` CLI or No Remote Configured Yet)

Run **only after explicit user approval to merge**:

### Bash
```bash
git checkout main && git merge --ff-only feat/step-XX-<slug>
# If a remote 'origin' exists:
git push origin main
git branch -d feat/step-XX-<slug>
# If the branch was pushed to origin:
git push origin --delete feat/step-XX-<slug>
```

### Windows PowerShell 5.1
```powershell
git checkout main
git merge --ff-only feat/step-XX-<slug>
# If a remote 'origin' exists:
git push origin main
git branch -d feat/step-XX-<slug>
# If the branch was pushed to origin:
git push origin --delete feat/step-XX-<slug>
```

---

## 4. Wave Completion Tags
When the final step of a Wave (`W0..Wn`) is merged:
```bash
git tag -a wN-done -m "Wave N complete"
git push origin --tags
```

---

## 5. One-Time GitHub Repository Hardening (Optional)
1. Link remote: `git remote add origin https://github.com/<user>/<repo>.git`
2. In GitHub **Settings → Branches → Add branch protection rule** on `main`:
   - Require a Pull Request before merging.
   - Require CI status checks (`component checks` + `secrets-scan`) to pass.
3. (Optional) Map each Wave to a **Milestone** and each `STEP-XX` to an **Issue** auto-closed with `Closes #<issue-number>` in the PR description.
