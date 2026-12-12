# Agentic Workflow Skills (`project-bootstrap` & `step-executor`)

<p align="center">
  <strong>A documentation-driven, linear-execution operating system for AI coding agents</strong><br>
  <strong>نظام تشغيل توثيقي وتنفيذي متسلسل لتطوير المشاريع البرمجية مع وكلاء الذكاء الاصطناعي</strong>
</p>

<p align="center">
  <a href="#english">English</a> • <a href="#العربية">العربية</a>
</p>

---

<a id="english"></a>

## English

### Overview

**Agentic Workflow Skills** packages a battle-tested, multi-session software engineering methodology into two reusable **Antigravity Skills** (`project-bootstrap` and `step-executor`). It solves the biggest failure modes of AI-assisted development—context loss across sessions, architectural drift, skipped tests, and unverified merges—by establishing a lightweight, traceable **"Project Operating System"**:

1. **`project-bootstrap`** — Runs **once** per project (`Phase 0` → `Phase 7`) to establish numbered requirements (`FR/NFR/BR/US/UC/TC`), master roadmaps, per-feature `plan.md` specs, the linear `EXECUTION_STATE.md` queue, non-technical `STEPS_SUMMARY.md` digests, `GEMINI.md`/`AGENTS.md` permanent architecture rules, and Git/GitHub CI pipelines.
2. **`step-executor`** — Runs **every coding session** to implement one `STEP-XX` at a time with strict branch isolation, Just-In-Time `detailed-plan.md` refinement, automated Clean Architecture boundary enforcement, literal verification evidence, and a human merge approval gate.

---

### How the Methodology Works (Document Pyramid)

```mermaid
flowchart TD
    REQ["docs/requirements/ (Numbered FR, NFR, BR, US, UC, TC)"] --> MP["docs/plans/ (Master Roadmap and Component Plans)"]
    MP --> RD["docs/component/README.md (Component Rules and Feature Map)"]
    RD --> FP["docs/component/NN-feature/plan.md (Feature Plan)"]
    FP --> DP["detailed-plan.md (Just-In-Time Details at Step Start)"]
    FP --> ES["EXECUTION_STATE.md (Single Source of Truth Queue)"]
    ES --> SS["docs/STEPS_SUMMARY.md (Non-Technical Stakeholder Summaries)"]
    RULES["GEMINI.md / AGENTS.md (Permanent Rules)"] -.-> ES
    SKILL["step-executor SKILL.md (Per-Step Protocol)"] -.-> ES
```

### Core Engineering Principles

1. **Single Source of Truth (`EXECUTION_STATE.md`):** Any new AI session immediately knows where the project stopped without re-explaining history.
2. **Context Economy:** The agent loads *only* `EXECUTION_STATE.md` and the active step's `plan.md`—never the entire documentation tree.
3. **Just-In-Time Detailing (`detailed-plan.md`):** High-level plans are written early; exact file paths and contracts are detailed against live code only when the step begins.
4. **Requirement Traceability:** Every plan and test links back to stable IDs (`FR-xx`, `NFR-xx`, `BR-xx`, `TC-xx`).
5. **Evidence-Based Verification Gate:** A step is never marked `done` until automated architecture checks and tests run after the last edit and their literal output is logged.
6. **Automated Architecture Boundary Tests:** `Domain/` layers are protected by automated boundary tests (PHPUnit/Pest, Flutter Dart import checks, Python AST, or JS/TS linters) that fail CI if framework/ORM imports leak inward.
7. **External Gates (Deferred Cloud/API Keys):** Early steps build against local emulators or fakes (`MinIO`, in-memory ports) until the designated `External Gate` step.
8. **Human Merge Gate:** Every step lives on `feat/step-XX-<slug>` and requires explicit human approval before merging into `main`.
9. **Non-Technical Summaries:** Every completed step generates a plain-language summary in `docs/STEPS_SUMMARY.md` ready for clients, supervisors, or stakeholders.

---

### Installation

#### Option A: Global Installation for Antigravity (Recommended — Available in All Projects)

* **macOS / Linux (Bash):**
  ```bash
  git clone https://github.com/<your-username>/agentic-workflow-skills.git /tmp/agentic-workflow-skills
  mkdir -p ~/.gemini/config/skills
  cp -r /tmp/agentic-workflow-skills/skills/project-bootstrap ~/.gemini/config/skills/
  cp -r /tmp/agentic-workflow-skills/skills/step-executor ~/.gemini/config/skills/
  ```

* **Windows (PowerShell 5.1):**
  ```powershell
  git clone https://github.com/<your-username>/agentic-workflow-skills.git $env:TEMP\agentic-workflow-skills
  New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\skills" | Out-Null
  Copy-Item -Recurse -Force "$env:TEMP\agentic-workflow-skills\skills\project-bootstrap" "$env:USERPROFILE\.gemini\config\skills\"
  Copy-Item -Recurse -Force "$env:TEMP\agentic-workflow-skills\skills\step-executor" "$env:USERPROFILE\.gemini\config\skills\"
  ```

#### Option B: Workspace-Scoped Installation (Committed per Project)
Copy `skills/project-bootstrap` and `skills/step-executor` into `<your-project>/.agents/skills/`.

---

### Quick Start & Daily Prompts

1. **Bootstrap a new project:** Open your project folder (with or without existing docs) and prompt:
   > `Bootstrap this project using project-bootstrap.`
2. **Daily session workflow:**

| Situation | Prompt |
| :--- | :--- |
| Check progress (read-only) | `Where are we?` |
| Implement active step | `Start next step following EXECUTION_STATE.md and step-executor.` |
| Approve PR / merge | `Merge approved. Merge the branch into main, push, and delete the branch.` |
| Add/modify a feature | `Change request: Add <feature>. Update requirements, create plan.md, and insert into EXECUTION_STATE.md without touching done steps.` |
| Fix an urgent bug | `Hotfix: <description>. Branch fix/<slug> from main, write a failing test first, fix it, log under ## Hotfixes without changing Current Focus.` |
| Pre-merge code audit | `Review current branch against plan.md and GEMINI.md. Report only, do not edit files.` |

---

### Repository Structure

```text
agentic-workflow-skills/
├── LICENSE
├── README.md
├── .gitignore
├── .gitattributes
└── skills/
    ├── project-bootstrap/
    │   ├── SKILL.md
    │   └── references/
    │       ├── intake-checklist.md
    │       └── templates.md
    └── step-executor/
        ├── SKILL.md
        └── references/
            ├── git-github-workflow.md
            └── session-playbook.md
```

---

<a id="العربية"></a>

## العربية

### نظرة عامة

يقدّم مستودع **Agentic Workflow Skills** منهجية هندسية متكاملة ومجرّبة لإدارة تطوير البرمجيات مع وكلاء الذكاء الاصطناعي عبر مهارتين قابلتين لإعادة الاستخدام في **Antigravity** (**`project-bootstrap`** و**`step-executor`**). تعالج هذه المنهجية أبرز تحديات البرمجة بالذكاء الاصطناعي — مثل فقدان السياق بين الجلسات، وتآكل المعمارية، وتجاهل الاختبارات — عبر تأسيس «نظام تشغيل» توثيقي وتنفيذي واضح:

1. **مهارة التأسيس لمرة واحدة (`project-bootstrap`):** تُنفَّذ في بداية أي مشروع عبر مراحل (`Phase 0 → Phase 7`) لبناء المتطلبات المرقّمة (`FR/NFR/BR/US/UC/TC`)، والخطط الرئيسية، وخطط الميزات (`plan.md`)، وطابور التنفيذ الخطي (`EXECUTION_STATE.md`)، وملف الملخصات غير التقنية (`docs/STEPS_SUMMARY.md`)، وملف القواعد الدائمة (`GEMINI.md` / `AGENTS.md`)، وإعداد Git وCI.
2. **مهارة التنفيذ اليومي (`step-executor`):** تُنفَّذ في كل جلسة تطوير لإنجاز خطوة واحدة (`STEP-XX`) في كل مرة على فرع مستقل، مع بوابة تفصيل الخطة (`detailed-plan.md`)، والالتزام بحدود `Clean Architecture`، وبوابة تحقق إلزامية بالأدلة الحرفية، وطلب موافقة المستخدم قبل الدمج في `main`.

---

### دورة حياة الخطوة الواحدة (`STEP-XX`)

```mermaid
flowchart TD
    A["قراءة EXECUTION_STATE.md"] --> B{"هل الاعتماديات done؟"}
    B -- "لا" --> X["توقف وأبلغ المستخدم"]
    B -- "نعم" --> C["فحص External Gate والإبلاغ بالمفاتيح المطلوبة"]
    C --> D["عرض نظرة عامة للخطوة وإنشاء فرع feat/step-XX-slug"]
    D --> E{"هل plan.md مفصّلة بما يكفي؟"}
    E -- "لا" --> F["كتابة detailed-plan.md وحسم الأسئلة مع المستخدم"]
    E -- "نعم" --> G["التنفيذ ضمن قواعد Clean Architecture"]
    F --> G
    G --> H["بوابة التحقق: اختبارات حدود المعمارية + الوحدات + التكامل"]
    H -- "فشل" --> G
    H -- "نجاح" --> I["تحديث EXECUTION_STATE.md و STEPS_SUMMARY.md و Commit"]
    I --> J{"موافقة المستخدم الصريحة على الدمج؟"}
    J -- "نعم" --> K["دمج في main ودفع وحذف الفرع"]
    J -- "لا" --> L["انتظار الموافقة"]
```

---

### المبادئ الأساسية للمنهجية

1. **مصدر حقيقة واحد (`EXECUTION_STATE.md`):** أي جلسة جديدة تعرف فوراً أين توقف العمل دون إعادة شرح المشروع.
2. **اقتصاد السياق:** يقرأ الوكيل خطة الخطوة النشطة فقط (`plan.md`) وليس كل خطط المشروع.
3. **التفصيل في الوقت المناسب (`Just-In-Time`):** تُكتب التفاصيل الدقيقة (`detailed-plan.md`) لحظة بدء الخطوة مقابل الكود الفعلي.
4. **التتبع بالمعرّفات:** ربط كل خطة واختبار بمعرّفات المتطلبات (`FR/BR/NFR/TC`).
5. **بوابة تحقق بالأدلة:** لا تُعلَّم أي خطوة `done` إلا بعد نجاح الاختبارات بعد آخر تعديل وتوثيق النتيجة الحرفية.
6. **اختبارات حدود معمارية آلية:** فحص آلي في CI يمنع تسرب مكتبات الأطر وقواعد البيانات إلى طبقة `Domain`.
7. **تأجيل الخدمات الخارجية (`External Gates`):** التطوير المبكر يعمل بمحاكيات محلية (`Fakes` / `MinIO`) حتى موعد ربط الخدمة الفعلية.
8. **بوابة موافقة بشرية قبل الدمج:** فرع مستقل لكل خطوة ولا دمج مباشر على `main`.
9. **ملخصات مبسطة غير تقنية:** توثيق مخرجات كل خطوة بلغة واضحة في `docs/STEPS_SUMMARY.md` للعميل أو المشرف.

---

### التثبيت والاستخدام

#### الخيار الأول: التثبيت العام في Antigravity (متاح في جميع مشاريعك)

* **نظام Windows (PowerShell 5.1):**
  ```powershell
  git clone https://github.com/<your-username>/agentic-workflow-skills.git $env:TEMP\agentic-workflow-skills
  New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\skills" | Out-Null
  Copy-Item -Recurse -Force "$env:TEMP\agentic-workflow-skills\skills\project-bootstrap" "$env:USERPROFILE\.gemini\config\skills\"
  Copy-Item -Recurse -Force "$env:TEMP\agentic-workflow-skills\skills\step-executor" "$env:USERPROFILE\.gemini\config\skills\"
  ```

* **نظام macOS / Linux (Bash):**
  ```bash
  git clone https://github.com/<your-username>/agentic-workflow-skills.git /tmp/agentic-workflow-skills
  mkdir -p ~/.gemini/config/skills
  cp -r /tmp/agentic-workflow-skills/skills/project-bootstrap ~/.gemini/config/skills/
  cp -r /tmp/agentic-workflow-skills/skills/step-executor ~/.gemini/config/skills/
  ```

#### الخيار الثاني: التثبيت على مستوى مشروع واحد (Workspace Skill)
انسخ مجلدي `skills/project-bootstrap` و`skills/step-executor` إلى `<your-project>/.agents/skills/`.

---

### عبارات التشغيل اليومية

1. **تأسيس أي مشروع جديد:** افتح مجلد المشروع في Antigravity واكتب: **`أسس المشروع`**.
2. **إدارة الجلسات اليومية:**

| الموقف | ماذا تكتب للوكيل؟ |
| :--- | :--- |
| معرفة أين وصل العمل (قراءة فقط) | `وين وصلنا؟` |
| تنفيذ الخطوة التالية | `ابدأ الخطوة التالية` |
| الموافقة على دمج الفرع | `وافقت على الدمج` |
| إضافة أو تعديل ميزة جديدة | `طلب تغيير: أريد إضافة <الميزة>` |
| إصلاح خطأ عاجل خارج الخطوات | `خطأ: <وصف المشكلة>` |
| مراجعة مستقلة قبل الدمج (قراءة فقط) | `راجع الفرع الحالي` |

---

### الترخيص (`License`)
هذا المشروع مرخّص بموجب رخصة **MIT** — راجع ملف [LICENSE](./LICENSE).
