# G02 — Project Structure & Development Conventions

## 01. Document Information

| Field | Value |
|---|---|
| **Document Title** | Project Structure & Development Conventions |
| **Project** | Rahaal System — Reusable ERP Architecture |
| **Repository** | `rahaal-system` (`https://github.com/ahmedosamaaboalia123-dot/rahaal-system`) |
| **Group ID** | `G02` |
| **Project Stage** | Technical Design (`Stage 02 — In Progress`) |
| **Document Version** | `1.1` *(Revision 1.1: تصحيحات `F04`, `F08` وتوسيع ضوابط تنفيذ وكلاء الذكاء الاصطناعي — التمييز بين استقلال التطبيقات وتنظيم المستودعات المقترح وتوحيد تتبع القرارات المعلقة)* |
| **Document Status** | `Draft — Pending Owner Approval` |
| **Primary Standards Reference** | [G01 — Technology & Engineering Standards](./G01_Technology_And_Engineering_Standards.md) *(Version `1.1` — `Draft — Pending Owner Approval`)* |
| **Related Architecture** | [Final_Backend_Architecture_Report_Updated.md](../backend-structure-plan/Final_Backend_Architecture_Report_Updated.md)، [# Frontend Architecture — Master.txt](../frontend-structure-plan/%23%20Frontend%20Architecture%20%E2%80%94%20Master.txt) |
| **Supporting Historical References** | [Backend_Technical_Inventory_Grouped_V1_Renumbered.md](../backend-structure-plan/Backend_Technical_Inventory_Grouped_V1_Renumbered.md)، [Frontend_Technical_Inventory_Grouped_V1_Renumbered.md](../frontend-structure-plan/Frontend_Technical_Inventory_Grouped_V1_Renumbered.md) |
| **Applicable Groups** | `G03` – `G25` |

> **تنويه التمييز المرجعي:** تحافظ هذه الوثيقة على التمييز الصارم بين **المتطلبات المعمارية المعتمدة (`MUST` / `MUST NOT`)** الواردة في وثائق الأساس، و**الاتفاقيات التنظيمية المقترحة (`SHOULD` / `MAY` / `PENDING`)** الخاصة بهيكل المستودعات وتنظيم الملفات وبيئة التطوير وتدفق العمل مع Git وإدارة المهام، و**القرارات المؤجلة (`DEFERRED`)** الموكلة إلى `G03`–`G25` أو مرحلة التنفيذ.

---

## 02. Table of Contents

- [01. Document Information](#01-document-information)
- [02. Table of Contents](#02-table-of-contents)
- [03. Purpose and Scope](#03-purpose-and-scope)
- [04. Project Context and Engineering Philosophy](#04-project-context-and-engineering-philosophy)
- [05. Architecture References and Decision Authority](#05-architecture-references-and-decision-authority)
- [06. Relationship Between G01 and G02](#06-relationship-between-g01-and-g02)
- [07. Standards Classification and Applicability](#07-standards-classification-and-applicability)
- [08. G02.01 — Repository Organization](#08-g0201--repository-organization)
- [09. G02.02 — Backend Project Structure](#09-g0202--backend-project-structure)
- [10. G02.03 — Frontend Project Structure](#10-g0203--frontend-project-structure)
- [11. G02.04 — File Organization & Naming](#11-g0204--file-organization--naming)
- [12. G02.05 — Imports & Dependency Boundaries](#12-g0205--imports--dependency-boundaries)
- [13. G02.06 — Development Environment](#13-g0206--development-environment)
- [14. G02.07 — Git & Development Workflow](#14-g0207--git--development-workflow)
- [15. G02.08 — Documentation & Project Management](#15-g0208--documentation--project-management)
- [16. AI-Assisted Development Conventions](#16-ai-assisted-development-conventions)
- [17. Design Change Management](#17-design-change-management)
- [18. Cross-Group Responsibility Matrix](#18-cross-group-responsibility-matrix)
- [19. Pending Decision Matrix](#19-pending-decision-matrix)
- [20. Deferred Technical Decisions](#20-deferred-technical-decisions)
- [21. Architecture Compatibility Review](#21-architecture-compatibility-review)
- [22. Engineering Compliance Checklist](#22-engineering-compliance-checklist)
- [23. Group G02 Acceptance Criteria](#23-group-g02-acceptance-criteria)
- [24. Relevant Future Design Groups](#24-relevant-future-design-groups)
- [25. Document Status and Next Step](#25-document-status-and-next-step)

---

## 03. Purpose and Scope

### 3.1 Purpose

تأسيس المرجع التنظيمي والتشغيلي الشامل لمجموعة `G02` (`Project Structure & Development Conventions`) عبر توحيد: تنظيم المستودعات وفصل التوثيق عن الكود، البنية التنظيمية للباك إند والفرونت إند، قواعد وضع وتسمية الملفات، حدود الاستيراد والاعتماديات، بيئة التطوير المحلية، تدفق عمل Git، إدارة التوثيق والمهام، وضوابط عمل وكلاء التطوير بالذكاء الاصطناعي (`AI Coding Agents`).

### 3.2 In-Scope vs Out-of-Scope

| Scope | Coverage |
|---|---|
| **In-Scope (`G02`)** | الأقسام الثمانية `G02.01` – `G02.08`، ضوابط `AI Coding Agents`، إدارة تغييرات التصميم، مصفوفات القرارات المعلقة والمؤجلة، والرسوم الهندسية المرجعية. |
| **Out-of-Scope (`G02`)** | إنشاء مستودعات أو مجلدات تطبيق فعلية، كتابة كود مصدري، إنشاء `package.json` أو ملفات التهيئة (`tsconfig`, `eslint`, `vite`, `.env`, `Docker`)، تثبيت حزم، إعادة تصميم `API Engine` أو `Database Infrastructure` أو `Module Manager`، أو بدء `G03`–`G25`. |

---

## 04. Project Context and Engineering Philosophy

### 4.1 Project Lifecycle

| Stage | Name | Current Status |
|---|---|---|
| `01` | Architecture Design | `Completed` |
| `02` | Technical Design | `In Progress` |
| `03` | Implementation | `Not Started` |
| `04` | Validation & Deployment | `Not Started` |

يدمج التصميم التقني (`Stage 02`) المعايير، تعريف المكونات، المسؤوليات، الملكية، الاعتماديات، العقود، هياكل البيانات، التصميم الداخلي، التكامل، معالجة الفشل، الأمن، جاهزية التنفيذ، ومتطلبات الاختبار ضمن المجموعات `G01`–`G25` دون تحويلها إلى مراحل مستقلة ودون إعادة إنشاء مساحة التحليل السابقة. كما يُصمم الأساس الهندسي ليكون قابلًا لإعادة الاستخدام عبر قطاعات ERP متعددة، دون ربط البنية التحتية بمتطلبات نشاط السياحة الدينية لرحال.

### 4.2 Core Objectives

ترتكز الاتفاقيات التنظيمية في `G02` على: البساطة، الاكتمال الهندسي، وضوح الملكية، قابلية التنبؤ بتنظيم المشروع، الاتساق المعماري، سهولة الصيانة، إنتاجية المطور، جاهزية التنفيذ، الأمن، القابلية للاختبار، التوسع المنضبط، التدرج في السعة، انخفاض التعقيد التشغيلي، وكفاءة التطوير المدعوم بالذكاء الاصطناعي — دون تعظيم عدد الملفات أو العمليات التنظيمية بلا مبرر.

---

## 05. Architecture References and Decision Authority

1. **هرمية القرار (`Decision Authority`):** (1) قرارات صاحب المشروع المعتمدة صراحةً، (2) وثائق خط الأساس المعماري الأصلية (`BE Report` و`FE Master`)، (3) وثائق التصميم التقني المعتمدة لاحقًا، (4) التحليلات الهندسية المساندة (ملفات الحصر التاريخية كمرجع مساند فقط)، (5) المقترحات الهندسية.
2. **حالة `G01` المرجعية:** يُستخدم `G01` كمرجع مركزي للمعايير الهندسية، ولكن نظرًا لأن حالته الحالية `Draft — Pending Owner Approval`، فإن مقترحاته لا تُرقّى صمتًا إلى متطلبات معمارية معتمدة داخل `G02`.
3. **إدارة التعارض:** عند تعارض أي مقترح في `G02` مع الأساس المعماري، يُحدَّد المصدر والمتطلب المتأثر بدقة، ويُحفظ الأساس المعماري، ويُوسم المقترح بـ `PENDING Owner Approval` دون تنفيذه.
4. **حماية الملفات:** تظل الوثائق المعمارية الأصلية و`G01` وملفات الحصر التاريخية وتاريخ Git وإعدادات المستودع محميةً (`Read-Only`).

---

## 06. Relationship Between G01 and G02

| Document | Authoritative Ownership Scope |
|---|---|
| **`G01`** | معايير التقنيات، المبادئ المعمارية، معايير البرمجة والتسمية العامة، مبادئ العقود والتواصل، معايير البيانات وقواعد البيانات، مبادئ الإعدادات، معايير الأمن، إدارة الأخطاء، المراقبة، والاختبارات. |
| **`G02`** | تنظيم المستودعات، هيكل المجلدات الجذري والمصدري، قواعد وضع الملفات ونطاقات ملكيتها، تطبيق التسمية على الملفات، حدود الاستيراد والاعتماديات الفيزيائية، بيئة التطوير والأوامر، تدفق عمل Git، تنظيم التوثيق والمهام، وضوابط وكلاء الذكاء الاصطناعي. |

يحيل `G02` إلى معايير `G01` دون إعادة نسخها وتكرارها.

---

## 07. Standards Classification and Applicability

### 7.1 Normative Terms

- **`MUST`:** متطلب إلزامي ناتج عن قرار معماري معتمد.
- **`MUST NOT`:** سلوك محظور وفق المعمارية المعتمدة.
- **`SHOULD`:** افتراض هندسي موصى به يجوز الاستثناء منه بمبرر موثق.
- **`MAY`:** خيار تنظيمي مسموح به عند الملاءمة.
- **`PENDING`:** مقترح ينتظر اعتماد صاحب المشروع.
- **`DEFERRED`:** تفصيل تقني أو تنفيذي مؤجل إلى `G03`–`G25` أو مرحلة التنفيذ.

### 7.2 Traceability Prefixes

| Prefix | Scope | Prefix | Scope |
|---|---|---|---|
| `G02-REPO` | Repository Organization | `G02-GIT` | Git & Development Workflow |
| `G02-BE` | Backend Project Structure | `G02-DOC` | Documentation Organization |
| `G02-FE` | Frontend Project Structure | `G02-TASK` | Task Management |
| `G02-FILE` | File Organization & Naming | `G02-AI` | AI-Assisted Development |
| `G02-DEP` | Imports & Dependency Boundaries | `G02-CHANGE` | Design Change Management |
| `G02-ENV` | Development Environment | | |

---

## 08. G02.01 — Repository Organization

### 8.1 Multi-Repository Separation (`G02-REPO-01` — `MUST` / `PENDING`)

تحفظ المعمارية استقلال تطبيقي الباك إند والفرونت إند (`BE Report §3`; `FE Master §2.2 L135`). ويُقترح تنظيم المشروع عبر ثلاثة مستودعات مستقلة:

| Repository | Proposed Role | Status |
|---|---|---|
| `rahaal-system` | مستودع المعمارية والتوثيق الهندسي والتصميم التقني | موجود حاليًا؛ تخصيصه الدائم للتوثيق فقط `PENDING Owner Approval` |
| `rahaal-backend` | مستودع تطبيق الباك إند (`Node.js / TypeScript / PostgreSQL`) | مقترح (`PENDING Owner Approval`) |
| `rahaal-frontend` | مستودع تطبيق الفرونت إند (`React / Vite`) | مقترح (`PENDING Owner Approval`) |

### 8.2 Diagram 01 — Repository Organization

```mermaid
flowchart TB
    SYS["rahaal-system (Engineering & Technical Design Repository — Existing)"]
    BE["rahaal-backend (Proposed Backend Repository)"]
    FE["rahaal-frontend (Proposed Frontend Repository)"]

    SYS -->|Governs Approved Technical Design| BE
    SYS -->|Governs Approved Technical Design| FE
    BE <-->|HTTP / API Contracts Compatibility| FE
```

> يوضح الرسم الحوكمة والتكامل عبر العقود؛ ولا يفرض `Git Submodules` أو `Git Subtrees`، ولا يعني أن استقلال المستودعات يستلزم توزيعًا فيزيائيًا على خوادم منفصلة (`Deployment Distribution`).

### 8.3 Repository Responsibilities & Independence (`G02-REPO-02` – `G02-REPO-04`)

- **Engineering Repository (`rahaal-system`):** يضم الوثائق المعمارية الأصلية، المعايير، التصميم التقني (`docs/technical-design/`)، مراجعات التوافق، وتصميم التكامل؛ ولا يتحول إلى نسخة مكررة من الكود المصدري. الهيكل الحالي يحتوي على `docs/backend-structure-plan/` و`docs/frontend-structure-plan/` و`docs/technical-design/{G01,G02}`; أما `README.md` الجذري وملفات `G03`–`G25` فهي مقترحات مستقبلية لا تُنشأ في `G02`.
- **Backend Repository (`rahaal-backend` — Proposed):** يحتوي على كود الباك إند، إعداداته، حزمه، اختباراته، الوصول لقاعدة البيانات، ترحيلات الموديولات، وسكربتاته؛ ويكون قابلًا للتثبيت والبناء والاختبار والتشغيل مستقلًا دون استيراد كود الفرونت إند.
- **Frontend Repository (`rahaal-frontend` — Proposed):** يحتوي على كود الفرونت إند، إعداداته، أنظمة الواجهة المشتركة، الموديولات، البنية التحتية، الاختبارات، والأصول؛ ويكون قابلًا للتثبيت والبناء والاختبار مستقلًا (الاعتماد التشغيلي على باك إند شغال أو محاكى للتدفقات المتكاملة لا يلغي استقلال المستودع).
- **Independence Standards (`MUST` / `SHOULD`):** ملفات `package.json` و`lockfiles` وإعدادات التطوير وخطوط البناء والاختبار وتاريخ Git مستقلة لكل مستودع؛ **يُحظر** استيراد الكود المصدري المباشر عبر المستودعات، ولا يُنشأ مستودع رابع أو حزمة `npm` مشتركة تلقائيًا قبل تصميم آلية توزيع العقود في `G24`.
- **Repository Security & Version Compatibility (`MUST` / `DEFERRED`):** حماية الأسرار بـ `.gitignore` صارم وعدم الاعتماد على خصوصية المستودع لحماية الأسرار المسربة؛ والتنسيق المستقبلي لتوافق إصدارات الـ API والمصادقة وعقود الطلب/الاستجابة/الأخطاء والقدرات وRealtime يُفصّل في `G24`.

---

## 09. G02.02 — Backend Project Structure

### 9.1 Authority & Target Root Structure (`G02-BE-01`)

الوثيقة المعمارية للباك إند هي المرجع الأعلى لهيكل الباك إند؛ ويوضح `G02` التنظيم الجذري ومواضع الملفات دون إعادة تصميم `API Engine` أو `Database Infrastructure` أو `Module Manager`.

```text
rahaal-backend/                         # [Proposed Repository Root]
├── src/                                # [Architecture Baseline] Production source code
├── tests/                              # [Architecture Baseline] Cross-module & E2E tests
├── scripts/                            # [Proposed Addition] Dev/maintenance automation
├── docs/                               # [Proposed Addition] Backend implementation notes
├── package.json                        # [Baseline / Proposed npm] Package manifest
├── package-lock.json                   # [Conditional on npm] Reproducible lockfile
├── tsconfig.json                       # [Architecture Baseline] TypeScript config
├── eslint.config.js                    # [Conditional Tooling] ESLint config
├── .prettierrc                         # [Conditional Tooling] Prettier config
├── .editorconfig                       # [Conditional Tooling] EditorConfig
├── .gitignore                          # [Proposed] Ignore rules
├── .env.example                        # [Architecture Baseline] Safe env template
├── .env                                # [Local-Only / Untracked] Local env secrets
└── README.md                           # [Proposed Addition] Onboarding guide
```

*(لا تُنشأ أي من هذه الملفات في `G02`؛ ويبقى `dist/` و`node_modules/` من المخرجات المولدة غير المتتبعة).*

### 9.2 Root Directory Responsibilities

- **`src/`:** الكود المصدري الإنتاجي فقط (خاليًا من `node_modules` و`dist` والتوثيق العام وتصدير البيانات).
- **`tests/`:** اختبارات التكامل الشامل، بدء التشغيل، التفاعل عبر الموديولات، API E2E، واختبارات حدود المعمارية؛ بينما تبقى اختبارات الوحدة/التكامل المحلية داخل الموديولات والأنظمة.
- **`scripts/` & `docs/`:** سكربتات صيانة/تطوير مبررة فقط (بلا منطق أعمال) وتوثيق تنفيذي خاص بالباك إند دون تكرار متضارب للتصميم المركزي.
- **Tooling & Env Files:** `package.json`, `package-lock.json`, `tsconfig.json`, وإعدادات `ESLint/Prettier/EditorConfig` تُعدّ عند التنفيذ؛ `.env.example` قالب آمن، و`.env` محلي غير متتبع في Git.

### 9.3 Backend Source Zones & Diagram 02 (`G02-BE-02` — `MUST`)

```text
src/
├── main.ts                 # Entry point — delegates startup only
├── core/                   # Composition root, core config, module-manager
│   ├── bootstrap.ts
│   ├── config/
│   └── module-manager/
├── infrastructure/         # Technical capabilities (business-agnostic)
│   ├── api-engine/
│   └── database/
├── modules/                # Domain business modules (e.g., customers, accounting)
└── shared/                 # Genuinely general & stable backend resources
    ├── types/
    ├── contracts/
    └── utils/
```

```mermaid
flowchart TB
    MAIN["main.ts (Entry Point)"]
    CORE["core/ (Bootstrap, Core Config, Module Manager)"]
    INFRA["infrastructure/ (api-engine, database)"]
    MOD["modules/ (Standard Business Modules)"]
    SHR["shared/ (types, contracts, utils)"]

    MAIN --> CORE
    CORE --> INFRA
    CORE --> MOD
    CORE --> SHR
    INFRA --> SHR
    MOD --> SHR
    MOD -.->|Declared Infrastructure Contracts| INFRA
```

*(يمثل الرسم الهيكل المعماري واتجاهات البنية/الاعتماد، وليس تسلسل تشغيل `Runtime`).*

- **`main.ts`:** يفوض بدء التشغيل إلى `core/bootstrap.ts`؛ ويُمنع احتواؤه على قواعد أعمال أو SQL أو مسارات أو منطق إدارة موارد (`G09`).
- **`core/`:** يجمع التهيئة والتركيب في `bootstrap.ts` (`G09`)، وإعدادات التطبيق في `config/` (`G04`)، وإدارة الموديولات والاعتماديات والإتاحة في `module-manager/` (`G07` — دون استبداله بـ `Service Locator`).
- **`infrastructure/`:** `api-engine/` (`G08`) و`database/` (`G05`) خاليان من منطق الأعمال المخصص للموديولات.
- **`modules/`:** أمثلة `customers/`, `accounting/`, `inventory/`, `employees/` إرشادية وليست نطاقًا نهائيًا ثابتًا لرحال؛ لا تُنشأ مجلداتها في `G02`.

### 9.4 Standard Backend Module Structure & Diagram 03 (`G02-BE-03` — `MUST`)

```text
module-name/
├── api/                                # Entry metadata & handlers (no Express)
├── operations/                         # Use-case coordination (no raw SQL)
│   ├── features/                       # Coherent use cases
│   └── workflows/                      # Multi-step coordination when genuinely needed
├── business/                           # Pure domain logic (no HTTP/SQL/external I/O)
│   ├── entities/                       # Domain concepts (NOT ORM models)
│   ├── rules/
│   ├── calculations/
│   ├── functions/                      # Coherent domain functions (not a junk drawer)
│   ├── types/                          # Module-local types
│   └── errors/                         # Module-local error definitions
├── data-gateway/
│   └── internal/
│       ├── functions/                  # Data orchestration (no pointless 1:1 wrappers)
│       ├── repositories/               # Module-owned Raw SQL (parameterized)
│       ├── mappers/                    # Row <-> module mapping (no SQL)
│       └── migrations/                 # Module schema changes (runner in G05)
├── integration/
│   ├── imports/                        # Consumed external capabilities
│   ├── exports/                        # Exposed module capabilities
│   ├── contracts/                      # Integration contracts
│   ├── dependencies/                   # Module & feature dependsOn declarations
│   ├── state/                          # Read-only availability store & selectors
│   └── index.ts
├── config/                             # Module-specific config (cannot override global security)
├── tests/
│   ├── unit/
│   └── integration/
├── module.ts                           # Module registration entry (G06/G07)
└── index.ts                            # Controlled public boundary
```

```mermaid
flowchart TB
    API["api/ (Module Entry Handlers)"]
    OPS["operations/ (features, workflows)"]
    BIZ["business/ (entities, rules, calculations, functions, types, errors)"]
    DG["data-gateway/internal/ (functions, repositories, mappers, migrations)"]
    INT["integration/ (imports, exports, contracts, dependencies, state)"]

    API --> OPS
    OPS --> BIZ
    OPS --> DG
    OPS --> INT
```

*(المخطط يمثل الهيكل القياسي؛ لا تُنشأ مجلدات فارغة عند غياب المسؤولية الفعلية).*

### 9.5 Backend Shared Resources & Group Mapping

- **`shared/` (`types/`, `contracts/`, `utils/`):** موارد عامة مستقرة عبر التطبيق فقط؛ يُمنع وضع منطق العملاء/المحاسبة، SQL، عقود الموديولات الخاصة، أو تنفيذ `API Engine`/`Database` داخلها (`G03`).
- **Backend Group Mapping:** `G03` (`Shared Resources`), `G04` (`Core Configuration`), `G05` (`Database Infrastructure`), `G06` (`Standard Module`), `G07` (`Module Manager`), `G08` (`API Engine`), `G09` (`Application Bootstrap`).

---

## 10. G02.03 — Frontend Project Structure

### 10.1 Frontend Language Preservation (`G02-FE-01` — `MUST` / `PENDING`)

تحافظ المعمارية الأصلية (`FE Master §29.1`) على `JavaScript + JSX + JSDoc` مع استخدام `TypeScript` في تصميم سابق لمحرك الـ API (`§37.1`). ونظرًا لعدم صدور اعتماد نهائي لتوحيد `TypeScript`:
- تُحفظ امتدادات `.js` و`.jsx` و`jsconfig.json` كخط أساس معماري، وتُعرض بدائل `.ts`/`.tsx`/`tsconfig.json` بصفتها **مشروطة بموافقة صاحب المشروع (`PENDING`)**.
- **تأثير القرار على المشروع:** يحدد الامتدادات، إعدادات المترجم (`jsconfig` مقابل `tsconfig`)، فحص الأنواع (`JSDoc` مقابل `tsc`)، صياغة العقود، إعدادات البناء (`Vite`) والاختبار (`Vitest`)، قوالب `create-module`، وحل الاستيراد.

### 10.2 Frontend Root Structure & Responsibilities (`G02-FE-02`)

```text
rahaal-frontend/                        # [Proposed Repository Root]
├── src/                                # [Architecture Baseline] Frontend source code
├── public/                             # [Architecture Baseline] Static public assets (NO secrets)
├── tests/                              # [Architecture Baseline] App-level & integration tests
├── scripts/                            # [Architecture Baseline] Dev automation (e.g., create-module)
├── templates/                          # [Architecture Baseline] Approved module templates
├── package.json                        # [Architecture Baseline] Package manifest
├── package-lock.json                   # [Conditional on npm] Lockfile
├── vite.config.js                      # [Architecture Baseline] Vite build/dev config
├── eslint.config.js                    # [Architecture Baseline / Proposed] ESLint rules
├── vitest.config.js                    # [Architecture Baseline / Proposed] Vitest config
├── jsconfig.json                       # [Baseline JS; replaced/extended by tsconfig.json if TS approved]
├── .prettierrc                         # [Architecture Baseline / Proposed] Prettier config
├── .editorconfig                       # [Conditional Tooling] EditorConfig
├── index.html                          # [Architecture Baseline] Document entry (no app logic)
├── .env.example                        # [Architecture Baseline] Safe env template
├── .env.development                    # [Architecture Baseline] Dev public env values
├── .env.production                     # [Architecture Baseline] Prod build public env values
├── .env.local                          # [Local-Only / Untracked] Local overrides
├── .gitignore                          # [Architecture Baseline] Ignore rules
└── README.md                           # [Architecture Baseline] Onboarding docs
```

### 10.3 Frontend Source Zones & Diagram 04 (`G02-FE-03` — `MUST`)

```text
src/
├── main.jsx                            # Entry point (delegates to bootstrap — G23)
├── core/                               # bootstrap/, config/, module-manager/, routing/, providers/,
│                                       # application-shell/, services/, application/, lifecycle/, index.js
├── infrastructure/                     # api-engine/, storage/, realtime/, config/, index.js
├── modules/                            # Domain business modules
└── shared/                             # identifier/ (23), components/{foundation/ (11), 33 components},
                                        # hooks/, utils/, types/, contracts/, constants/, styles/, assets/, index.js
```

```mermaid
flowchart TB
    FMAIN["main.jsx (Entry Point)"]
    FCORE["core/ (Bootstrap, Config, Module Manager, Routing, Providers, Shell, Services, Application, Lifecycle)"]
    FINFRA["infrastructure/ (api-engine, storage, realtime, config)"]
    FMOD["modules/ (Standard Frontend Modules)"]
    FSHR["shared/ (identifier, components/foundation, 33 UI components, hooks, utils, types, contracts, constants, styles, assets)"]

    FMAIN --> FCORE
    FCORE --> FINFRA
    FCORE --> FMOD
    FCORE --> FSHR
    FINFRA --> FSHR
    FMOD --> FSHR
    FMOD -.->|Approved Technical Interfaces| FINFRA
```

- **حفظ مكونات `core/`:** `bootstrap/`, `config/` (`G11`), `module-manager/` (`G20`), `routing/` (`G21`), `providers/` (`G21`), `application-shell/` (`header`, `sidebar`, `main-content`, `state`, `ApplicationShell.jsx` — `G22`, بلا منطق أعمال), `services/` (`authentication`, `authorization`, `session`, `settings`, `notifications`, `error-management`, `localization` — `G18`), `application/`, `lifecycle/` (`G23`), و`index.js`.
- **حفظ مكونات `infrastructure/`:** `api-engine/` (يحافظ على الـ 27 مكونًا في `V1` ويفصل `core`, `request`, `response`, `shared`, `interfaces`, `tests` — `G13`), `storage/` (`G12` — لا تُخزّن فيه أسرار غير محمية), `realtime/` (`G14` — دون حسم البروتوكول في `G02`), `config/`, و`index.js`.
- **حفظ `shared/`:** `identifier/` (23 قسمًا — `G15`), `components/foundation/` (11 قسمًا — `G16`), مكتبة الـ **33 مكونًا رئيسيًا** المعتمدة (`G17` — يُمنع إضافة أو حذف أو إعادة تسمية أي فئة أو تثبيت خصائص L2/L3 هنا)، والموارد العامة الفعلية (`hooks/`, `utils/`, `types/`, `contracts/`, `constants/`, `styles/`, `assets/`, `index.js` — `G10`). *(التسمية المفاهيمية `Shared Resources` لا تنشئ مجلدًا باسم `resources/` غير موجود في الأصل)*.

### 10.4 Standard Frontend Module Structure & Diagram 05 (`G02-FE-04` — `MUST`)

```text
module-name/
├── presentation/   (pages/, components/, configurations/, hooks/, index.js)
├── operations/     (features/, workflows/, index.js)
├── business/       (rules/, calculations/, functions/, index.js)
├── data-gateway/   (api/, state/, cache/, mappers/, index.js)
├── integration/    (imports/, exports/, contracts/, dependencies/, state/, index.js)
├── config/         (settings.js, defaults.js, permissions.js, constants.js, localization.js, index.js)
├── tests/          (unit/, integration/, components/, dependencies/, e2e/)
├── module.js
└── index.js
```

```mermaid
flowchart TB
    PRES["presentation/ (pages, components, configurations, hooks)"]
    FOPS["operations/ (features, workflows)"]
    FBIZ["business/ (rules, calculations, functions)"]
    FDG["data-gateway/ (api, state, cache, mappers)"]
    FENG["Frontend API Engine (infrastructure/api-engine)"]
    FINT["integration/ (imports, exports, contracts, dependencies, availability state)"]

    PRES --> FOPS
    PRES -.->|Read & Subscribe| FDG
    FOPS --> FBIZ
    FOPS --> FDG
    FDG --> FENG
    FINT -.->|Supports Approved Cross-Module Relationships| FOPS
    FINT -.->|Availability & Guard| PRES
```

- لا تتجاوز `presentation/` مسار الاتصال المعتمد؛ تبقى `business/` مستقلة عن React وAPI Engine؛ يمر اتصال `data-gateway/` عبر `Frontend API Engine` (مع منع تكرار `TanStack Query` لمسؤوليات المحرك في `G13`/`G18`)؛ تبقى صلاحيات الباك إند المرجع النهائي؛ وتُحفظ `module.js` و`index.js` كحدود عامة دون كشف الملفات الخاصة.
- **Frontend Group Mapping:** `G10` (`Shared Resources`), `G11` (`Core Configuration`), `G12` (`Storage`), `G13` (`API Engine`), `G14` (`Realtime`), `G15` (`Identifier`), `G16` (`Foundation`), `G17` (`Library`), `G18` (`Core Services`), `G19` (`Standard Module`), `G20` (`Module Manager`), `G21` (`Routing & Providers`), `G22` (`Application Shell`), `G23` (`Application Bootstrap`).

---

## 11. G02.04 — File Organization & Naming

### 11.1 File Ownership Scopes & Placement Rules (`G02-FILE-01`)

```mermaid
flowchart TB
    CS["Component Scope (Single Component Only)"]
    MS["System / Module Scope (Shared Within One System or Module)"]
    AS["Application Shared Scope (Genuinely Cross-System & Business-Agnostic)"]

    CS -.->|Promote Only Upon Proven Reuse| MS
    MS -.->|Promote Only Upon Proven General Utility| AS
```

*(يمثل الرسم نطاقات الملكية والترقية المحتملة فقط، لا اتجاه اعتماد تلقائيًا).*

**قواعد التموضع العشر:** قبل وضع أي ملف يُحدد: (1) مالك المسؤولية، (2) الجهة التي تعدّله، (3) المستهلكون، (4) حقيقة إعادة الاستخدام، (5) اعتماده على تفاصيل خاصة، (6) احتواؤه على منطق أعمال خاص، (7) كونه عقدًا عامًا، (8) إدارته لحالة تشغيلية، (9) حاجته لإعدادات مستقلة، و(10) أضيق نطاق يحقق أبسط تنظيم صحيح.

### 11.2 Backend & Frontend File Naming (`G02-FILE-02`)

تُطبق قواعد `G01` (`kebab-case` للمجلدات والملفات العامة، `PascalCase` للأصناف والواجهات ومكونات React، `camelCase` للدوال والمتغيرات والـ Hooks ببادئة `use`) مع حفظ اللواحق الدلالية المعمارية:

| Context | Semantic Suffixes / Conventions | Illustrative Examples *(Not Production Files)* |
|---|---|---|
| **Backend** | `.manager`, `.controller`, `.resolver`, `.contract`, `.interface`, `.types`, `.config`, `.constants`, `.error`, `.utils`, `.repository`, `.mapper`, `.adapter`, `.registry`, `.store`, `.factory`, `.test` | `request-validator.ts` (contains `class RequestValidator`), `configuration.manager.ts`, `policy.resolver.ts`, `gateway.contract.ts`, `customer.repository.ts` |
| **Frontend (Baseline JS/JSX)** | `.feature.js`, `.workflow.js`, `.api.js`, `.utils.js`, `.store.js`, `.selectors.js`, `.config.js`, `.module.css` *(conditional)*, `.test.jsx` | `DataTable.jsx`, `CustomersPage.jsx`, `useCustomers.js`, `DataTable.module.css`, `create-customer.feature.js` *(يصبح `.ts`/`.tsx` فقط إذا اعتُمد TS)* |

> **ضابط اللواحق:** تصف اللاحقة مسؤولية حقيقية؛ ويُمنع استحداث `Manager` أو `Controller` أو `Factory` لمجرد توفر اللاحقة، كما يُمنع إعادة تسمية ملفات معمارية معتمدة.

### 11.3 Splitting, Prohibited Patterns, Tests & Docs Placement (`G02-FILE-03`)

- **File Splitting:** يُحفظ المنطق البسيط في ملف متماسك واحد، وتُقسّم الأنظمة المعقدة أو العقود العامة المستقلة عند تحسين القراءة والملكية والاختبار — **دون حدود سطرية تعسفية**.
- **Prohibited Patterns (`MUST NOT`):** دالة واحدة لكل ملف بلا مبرر، مجلدات `misc` العشوائية، المجلدات الفارغة، تكرار الأدوات/الإعدادات/العقود، ملفات التغليف الزائدة (`Wrappers`)، وملفات `barrel` المفرطة.
- **Tests & Docs:** تبقى الاختبارات قرب نطاقها (وحدة/مكون/موديول محليًا، وعابرة للحدود في `tests/`) دون تكرار نفس الاختبار؛ وتبقى المعمارية والتصميم المشترك في `rahaal-system`، والتوضيحات التنفيذية في مستودع التطبيق المعني.

---

## 12. G02.05 — Imports & Dependency Boundaries

### 12.1 Backend & Frontend Dependency Directions (`G02-DEP-01` — `MUST`)

يجب التمييز بين استيراد الكود (`Source Imports`)، واعتماديات العقود، واستدعاءات التشغيل، والحقن، وملكية الموارد، وترتيب التنفيذ.

```mermaid
flowchart LR
    B_MAIN["main.ts"] --> B_CORE["core"]
    B_CORE --> B_INFRA["infrastructure"]
    B_CORE --> B_MOD["modules"]
    B_CORE --> B_SHR["shared"]
    B_INFRA --> B_SHR
    B_MOD --> B_SHR
    B_MOD -.->|Declared Contracts| B_INFRA
```

```mermaid
flowchart LR
    F_MAIN["main.jsx"] --> F_CORE["core"]
    F_CORE --> F_INFRA["infrastructure"]
    F_CORE --> F_MOD["modules (Definition)"]
    F_CORE --> F_SHR["shared"]
    F_INFRA --> F_SHR
    F_MOD --> F_SHR
    F_MOD -.->|Approved Technical Interfaces| F_INFRA
    F_UI["Shared UI Components"] -.->|Forbidden Direct Import| F_MOD
```

*(في الفرونت إند: تبقى بعض حدود الطبقات الداخلية رهن التحقق في `G13` و`G18`–`G20`؛ ويُحظر على `Shared UI Components` استيراد مستودعات أو قواعد أو عمليات الموديولات أو تجاوز `Frontend API Engine`، ويتم ربطها عبر الخصائص والتركيب والسياق فقط).*

### 12.2 Public vs Private Boundaries, Aliases & Cycles (`G02-DEP-02` – `G02-DEP-04`)

- **Public Entry Points:** تُستخدم ملفات `index.ts` / `index.js` المعرّفة معماريًا لتصدير المصانع والواجهات والعقود المصرح بها فقط، ولا تعني إتاحة كل رمز داخلي أو إنشاء `index` لكل مجلد فرعي.

```typescript
// Illustrative Example — Permitted Public Boundary
import { createGateway } from "./infrastructure/api-engine";

// Illustrative Example — Forbidden Private Access from External Scope
import { requestRegistry } from "./infrastructure/api-engine/internal/request-registry";
```

- **Import Aliases (`PENDING`):** يُقترح اختصار `@/` للإشارة إلى `src/` (مثل `import { formatDate } from "@/shared/utils/date.utils";`) لتحسين القراءة، دون تغيير صلاحيات الطبقات ومع وجوب توحيد حله في أدوات التطوير والبناء والاختبار والتشغيل. تُستخدم الاستيرادات النسبية (`Relative Imports`) داخل النطاق المحلي حيث تكون أوضح.
- **Import Grouping (`SHOULD`):** (1) استيرادات بيئة التشغيل القياسية، (2) الحزم الخارجية، (3) الواجهات العامة للتطبيق، (4) الاستيرادات المحلية الداخلية، (5) `Type-only imports` — بما لا يتعارض مع استيرادات الآثار الجانبية أو قواعد `ESLint`.
- **Cycles & Cross-Module Integration (`MUST`):** منع `Circular Source Imports` والتفريق بينها وبين التفاعل التشغيلي الثنائي المشروع؛ والتزام التواصل عبر الموديولات بحدود `Integration` و`Availability` (`G07`, `G20`) واستخدام `DI` البسيط (بلا `Service Locator` مخفي أو إطار `DI` ثقيل تلقائي).
- **Enforcement & Prohibited Patterns:** تُضبط الحدود عبر مراجعة الكود، `ESLint`، الفحص الساكن، واختبارات الامتثال المعماري (تُنفذ لاحقًا)؛ ويُحظر استيراد `Shared` للطبقات العليا، أو استيراد `Infrastructure` لتنفيذ الموديولات، أو الوصول المباشر لـ `Repositories` موديول آخر، أو تجاوز `API Engine`.

---

## 13. G02.06 — Development Environment

### 13.1 Local Environment & Diagram 09 (`G02-ENV-01`)

تدعم البيئة الفئات الأربع (`Development`, `Testing`, `Staging [Conditional]`, `Production`) بأبسط إعداد محلي يسمح بتشغيل كل تطبيق مستقلًا:

```mermaid
flowchart LR
    FE_DEV["Frontend Development Server (Vite)"] -->|HTTP API| BE_DEV["Backend Application (Node.js)"]
    BE_DEV --> PG_DEV[("PostgreSQL")]
```

*(لا تُخترع أرقام منافذ أو أسماء مضيفين أو بيانات اعتماد أو إصدارات حزم في `G02`؛ وتُحدد إصدارات Node.js وPostgreSQL والحزم عند التهيئة الفعلية لبيئة التنفيذ).*

### 13.2 Proposed Commands, Docker, Env Files & Onboarding (`G02-ENV-02` – `G02-ENV-04`)

- **Docker (`PENDING`):** مشروط باعتماد `G01` لتشغيل PostgreSQL والخدمات المساندة محليًا؛ غير إلزامي لكل تعديل محلي بسيط، ويُحظر إدخال `Kubernetes` أو `RabbitMQ` أو خدمات موزعة غير مبررة.
- **Standard Commands (`PENDING` — Proposed Interfaces):** `npm ci` (التثبيت المتطابق من `lockfile`)، `npm run dev`، `npm run build`، `npm run start`، `npm run lint`، `npm run format`، `npm run format:check`، `npm run typecheck` (مشروط بلغة الفرونت)، `npm run test`، `npm run test:unit`، `npm run test:integration`، و`npm run test:e2e`. يُمنع استخدام أمر تنسيق يعدّل الملفات كبديل عن أمر فحص غير معدّل.
- **Environment Files & Security (`MUST`):** الباك إند (`.env.example`, `.env`) والفرونت إند (`.env.example`, `.env.development`, `.env.production`, `.env.local`). يُحظر تتبع الملفات المحتوية على أسرار في Git أو وضع أسرار الباك إند في متغيرات الفرونت إند أو استخدام بيانات الإنتاج في التطوير والاختبار. تُفحص المتغيرات الحرجة عند التشغيل (`G04`, `G11`).
- **Artifacts & Onboarding:** تُستبعد `node_modules/`, `dist/`, تقارير التغطية والاختبار، والملفات المؤقتة من Git؛ ويشرح `README.md` المستقبلي للتطبيق الأدوات، الإصدارات، التثبيت، الإعدادات، التشغيل، الاختبار، البناء، وروابط التصميم التقني.

---

## 14. G02.07 — Git & Development Workflow

### 14.1 Proposed Branching & Workflow (`G02-GIT-01` – `G02-GIT-02`)

- **الاستراتيجية المقترحة (`PENDING`):** فرع رئيسي دائم واحد (`main`) يمثل حالة التكامل المقبولة (لا يعني النشر التلقائي للإنتاج)، مع فروع مهام مؤقتة (`feature/`, `fix/`, `refactor/`, `docs/`, `test/`, `chore/`, `perf/`) دون فرض فرع `develop` دائم في المرحلة الأولى.

```mermaid
flowchart LR
    T["Select Task"] --> D["Review Approved Design"]
    D --> B["Create Task Branch"]
    B --> I["Implement Scoped Changes"]
    I --> V["Run Relevant Validation"]
    V --> R["Review Diff"]
    R --> A["Review & Accept"]
    A --> M["Merge to main"]
```

- **ضوابط التنفيذ (`G02-GIT-03`):** ربط المهمة بمرجع تصميم معتمد (عدم تنفيذ كود إنتاجي على مسودة غير معتمدة)، مراجعة النطاق، تعديل الملفات اللازمة فقط وحفظ عمل المستخدم غير المرتبط، التحقق المناسب لطبيعة المهمة دون ادعاء اختبارات لم تُنفذ، ومراجعة الـ `Diff` قبل القبول.

### 14.2 Commits, PRs, History Protection & AI Git Rules (`G02-GIT-04`)

- **Proposed Commit Convention (`PENDING`):** `type(scope): concise description` بأنواع: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `build`, `ci` — بحجم منطقي متماسك لكل commit ودون فرض أدوات تدقيق إضافية قبل اعتمادها.
- **Pull Requests:** توضح العنوان، الغرض، المهمة، مرجع التصميم، النطاق، المكونات المتأثرة، نتائج التحقق، القيود، والأثر الأمني/التوافقي بما يتناسب مع حجم التغيير.
- **History Protection & AI Restrictions (`MUST`):** يُحظر على وكلاء الذكاء الاصطناعي تنفيذ `commit` أو `push` أو `force push` أو `merge` أو حذف الفروع أو إعادة كتابة التاريخ أو تعديل حماية الفروع/خصوصية المستودع أو اعتماد تغييراتهم بأنفسهم دون تفويض صريح من المستخدم. تبقى إعدادات `CI/CD` وتفاصيل النشر مؤجلة.

---

## 15. G02.08 — Documentation & Project Management

### 15.1 Documentation Organization & Authority (`G02-DOC-01`)

- **القاعدة الافتراضية (`SHOULD`):** وثيقة تصميم تقني رئيسية واحدة لكل مجموعة عمل داخل `docs/technical-design/`، ولا تُقسّم المجموعة إلى ملفات إضافية إلا عند تعقد النطاق أو تعدد العقود المستقلة — **دون إنشاء ملف لكل مكون أو قوالب فارغة**.
- **توقعات التصميم المستقبلي:** تغطي كل مجموعة (`G03`–`G25`) بعمق متناسب: النطاق، المراجع، المكونات، المسؤوليات، الملكية، الهيكل، الاعتماديات، العقود، هياكل البيانات، السلوك الداخلي، الإعدادات، الأمن، الفشل، التكامل، الاختبار، القبول، والقرارات المعلقة.

```mermaid
flowchart TB
    OWN["1. Explicitly Approved Owner Decisions"]
    ARC["2. Original Architecture Baseline (BE & FE)"]
    TD["3. Approved Technical Design (G01–G25)"]
    SUP["4. Supporting Historical Analysis"]
    PRP["5. Proposed Engineering Decisions"]
    IMP["Implementation Docs & Source Code (Must Conform to Approved Design)"]

    OWN --> ARC --> TD --> SUP --> PRP
    TD -.->|Governs| IMP
```

- **حالات القرار (`Decision Status`):** `Proposed`, `Pending Approval`, `Approved`, `Deferred`, `Rejected`, `Superseded`. تكرار المقترح أو كتابته كمسودة أو تنفيذه لا يعني اعتماده.
- **ADRs & Versioning:** تُوثق القرارات المهمة داخل وثيقة مجموعتها (سياق، مشكلة، بدائل، قرار، أثر، حالة) دون فرض ملف ADR مستقل لكل قرار؛ وتُتبع الإصدارات عبر Git دون نسخ مكررة.

### 15.2 Lightweight Task Management (`G02-TASK-01`)

- **تعريف المهمة:** `Task ID`, `Title`, `Design Reference`, `Scope`, `Dependencies`, `Deliverables`, `Acceptance Criteria`, `Status` — بخفة دون فرض منصة إدارة مشاريع معينة ودون خلط ترتيب التنفيذ بترتيب خط التشغيل.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Ready: Prerequisites Met
    Ready --> InProgress: Assigned & Started
    InProgress --> ReviewTesting: Deliverables Ready
    ReviewTesting --> Completed: Acceptance Criteria Met
    ReviewTesting --> InProgress: Corrections Required
    Pending --> Blocked: Blocker Detected
    Ready --> Blocked: Blocker Detected
    InProgress --> Blocked: Blocker Detected
    Blocked --> Ready: Blocker Resolved
    Completed --> [*]
```

- **معايير الجاهزية والإنجاز والتقارير:** تعتمد `Definition of Done` على `G01` وفق طبيعة المهمة؛ ويميز تقرير التقدم بين (`Discussed`, `Documented`, `Draft Completed`, `Approved`, `Implemented`, `Validated`, `Accepted`) بالاعتماد على الأدلة الفعلية لا عدد الملفات.

---

## 16. AI-Assisted Development Conventions

*(Rule Prefix: `G02-AI` — `G02-AI-01`)*

1. **Pre-Execution Review:** فحص المستودع والملفات ذات الصلة، وقراءة التصميم التقني ومعايير `G01` واتفاقيات `G02`، وتحديد النطاق والاعتماديات والقرارات المعلقة والاختبارات المطلوبة بعمق متناسب مع حجم المهمة.
2. **Scope Control & Reuse (`MUST`):** يُمنع تنفيذ ميزات غير مطلوبة، أو استحداث طبقات/مديرين/سجلات/عقود مكررة، أو حذف عمل المستخدم، أو إعادة إنشاء مساحة التحليل الملغاة؛ مع فحص وجود المسؤولية مسبقًا قبل إنشاء أي مكون جديد.
3. **Missing Decisions:** التمييز بين تفصيل تنفيذي محلي آمن (يُوثق كافتراض) وبين قرار معماري (يُرفع للاعتماد دون اختراع عقود عامة أو نماذج ملكية).
4. **Validation & Reporting:** تشغيل التحقق المناسب وإعلان النتائج الصادقة (`Passed`, `Failed`, `Partially Verified`, `Not Executed`, `Blocked`) ضمن تقرير تنفيذي واضح، مع فصل نتائج التنفيذ الفعلي عن مواصفات الاختبار.
5. **Mandatory AI Engineering Execution Controls (`G02-AI-02`):**
   - قراءة العقد المرجعي المعتمد قبل استهلاكه؛ وعدم استنتاج التوقيعات العامة من أسماء المكونات.
   - عدم افتراض اعتماد أي تقنية مقترحة (`Proposed`) قبل موافقة صاحب المشروع.
   - عدم استبدال عقد مشترك صمتًا، وعدم معاملة الأمثلة التوضيحية (`Illustrative Examples`) كتصميم إلزامي.
   - عدم حل تعارض معماري جوهري بدافع سهولة التنفيذ.
   - فحص جميع المستهلكين اللاحقين فور تعديل أي عقد سابق (`Cross-Group Contract Check`).
   - التمييز الصريح بين غياب التصميم (`Missing Design`) وغياب التنفيذ (`Missing Implementation`).

### 16.1 Cross-Document Pending Decision Traceability Convention (`F08`)

لتفادي تضارب نسخ القرارات المعلقة عبر `G01`–`G25` دون إنشاء سجل مستقل جديد، يحتفظ كل قرار معلق جوهري بملكية واحدة لدى المجموعة المالكة، وتُشير إليه المجموعات الأخرى باستخدام الحقول الستة التالية:
`Decision ID` | `Owning Group` | `Decision Status` | `Affected Groups` | `Implementation Impact` | `Required Future Action`.

---

## 17. Design Change Management

*(Rule Prefix: `G02-CHANGE` — `G02-CHANGE-01`)*

```mermaid
flowchart LR
    ID["Identify Design Issue"] --> IMP["Analyze Impact"]
    IMP --> PROP["Propose Change"]
    PROP --> APP["Owner Approval"]
    APP --> UPD["Update Authoritative Design"]
    UPD --> IMPL["Implement Change"]
    IMPL --> VER["Verify Change"]
```

- **تصنيف التغيير:** (1) تعديل تنفيذي محلي لا يمس الحدود والعقود، (2) تغيير تصميم تقني لمكون/نظام، (3) تغيير معماري يمس الحدود أو التقنيات أو الملكية أو التواصل. يُحدث المصدر المرجعي الوحيد أولًا ثم تُزامن الاختبارات والتنفيذ.

---

## 18. Cross-Group Responsibility Matrix

| Group(s) | Authoritative Responsibility | Boundary with `G02` |
|---|---|---|
| `G01` | المعايير الهندسية والتقنية العامة | `G02` يطبّقها تنظيميًا ولا يكررها |
| `G02` | المستودعات، الهيكل، التسمية، الاستيراد، البيئة، Git، التوثيق، المهام، `AI` | لا يصمم تفاصيل المكونات أو العقود |
| `G03`–`G09` | التصميم التفصيلي لأنظمة الباك إند | ترث هيكل `G02` وتفصّل ملفاتها وعقودها الداخلية |
| `G10`–`G23` | التصميم التفصيلي لأنظمة الفرونت إند | ترث هيكل `G02` وتفصّل مكوناتها وعقودها الداخلية |
| `G24` | توافق التكامل والعقود بين الباك إند والفرونت إند | `G02` يحفظ استقلال المستودعات و`G24` يحدد التوافق |
| `Implementation` | إنشاء الملفات الفعلية، التهيئة، الكود، والاختبارات | `G02` وثيقة تنظيمية ولا تنفذ الكود |

---

## 19. Pending Decision Matrix

| Decision | Status | Notes / Action Required |
|---|---|---|
| Backend & Frontend Application Independence | `Approved (Baseline)` | مثبت في الوثيقتين المعماريتين |
| Permanent Documentation-Only Role of `rahaal-system` | `Proposed` | يتطلب موافقة صاحب المشروع |
| `rahaal-backend` & `rahaal-frontend` Repository Names | `Proposed` | أسماء مقترحة للمستودعات المستقبلية |
| Additional Root Directories (`scripts/`, `docs/` in app repos) | `Proposed / Conditional` | تُفعّل عند الحاجة الفعلية |
| Frontend TypeScript Adoption | `PENDING Owner Approval` | متوارث من `G01` و`FE Master §37.1` |
| `npm`, `ESLint`, `Prettier`, `EditorConfig`, `CSS Modules`, Testing Libs, `Docker`/`Compose` | `Inherit G01 Status (PENDING)` | بانتظار اعتماد حزمة أدوات `G01` |
| `@/` Import Alias (`@/ → src/`) | `Proposed` | مشروط بتوافق أدوات البناء والاختبار والتشغيل |
| Single Primary Branch (`main`) & Temporary Task Branches | `Proposed` | استراتيجية Git المقترحة |
| Conventional Commits | `Proposed` | صيغة رسائل الالتزام المقترحة |
| Standard Development Command Names (`npm run ...`) | `Proposed` | واجهات أوامر مقترحة |
| Exact Tooling Config, Package Versions, CI/CD, Deployment Config | `Deferred` | مؤجلة لمرحلة التنفيذ و`Validation & Deployment` |

---

## 20. Deferred Technical Decisions

| Deferred Decision | Responsible Group / Stage | Deferred Decision | Responsible Group / Stage |
|---|---|---|---|
| Backend shared resource file details | `G03` | Foundation implementation contracts | `G16` |
| Backend configuration schema | `G04` | Shared Component properties | `G17` |
| Database Infrastructure APIs & pool config | `G05` | Core Services contracts | `G18` |
| Migration execution design | `G05` | Frontend module manifest & capability mgmt | `G19`, `G20` |
| Backend module manifest & availability state | `G06`, `G07` | Routing contracts & Application Shell state | `G21`, `G22` |
| Backend API Engine internal structure & contracts | `G08` | Frontend bootstrap lifecycle | `G23` |
| Backend startup and shutdown design | `G09` | Cross-repository contract compatibility | `G24` |
| Frontend shared resource structure | `G10` | Final tech versions, compiler/lint/env/build configs | `Implementation` |
| Frontend environment schema | `G11` | CI/CD workflows & Release coordination | `Implementation` / `Validation & Deployment` |
| Storage adapters/contracts & FE API Engine design | `G12`, `G13` | Deployment topology | Approved Deployment Design |
| Realtime protocol & Visual identity token schemas | `G14`, `G15`, `G24` | | |

---

## 21. Architecture Compatibility Review

- **Aligned:** حفظ مناطق الباك إند الأربع (`main.ts`, `core`, `infrastructure`, `modules`, `shared`)، القالب القياسي لموديول الباك إند، عزل `Express`، `Raw SQL / No ORM`، مناطق الفرونت إند الأربع، `Identifier` (23)، `Foundation` (11)، مكتبة الـ **33 مكونًا**، محرك الـ API ذي الـ **27 مكونًا** في `V1`، واستبعاد `Micro Frontends` / `Module Federation` / `Event Bus` في البداية.
- **Identified Conflict / Pending Decision:** لغة الفرونت إند (`JS + JSX + JSDoc` في الأساس مقابل مقترح توحيد `TypeScript` في `G01`). حُفظ خط الأساس كما هو في `G02` ووُسمت بدائل TypeScript كمشروطة (`PENDING Owner Approval`).
- **Conditional Boundary:** استخدام `TanStack Query` داخل `data-gateway/` مشروط بعدم تكرار مسؤوليات `Frontend API Engine` (`G13`, `G18`).

---

## 22. Engineering Compliance Checklist

- [ ] حفظ استقلال تطبيقي الباك إند والفرونت إند ومنع استيراد الكود المباشر بينهما (`Architecture Baseline`)، مع إبقاء تنظيم المستودعات الثلاثة وأسماء `rahaal-backend`/`rahaal-frontend` وتخصيص `rahaal-system` الدائم للتوثيق فقط قرارات تنظيمية مقترحة (`Proposed — Pending Owner Approval`) (`F04`).
- [ ] الالتزام بمناطق الباك إند والفرونت إند المعتمدة دون إضافة مناطق جذرية غير مصرح بها.
- [ ] احترام أضيق نطاق ملكية للملفات، والالتزام بقواعد التسمية واللواحق الدلالية من `G01` و`G02`.
- [ ] استهلاك الواجهات العامة (`index.ts`/`index.js`) ومنع الوصول إلى التفاصيل الداخلية أو مستودعات موديول آخر.
- [ ] حماية ملفات البيئة والأسرار، واستبعاد المخرجات المولدة من Git.
- [ ] التزام وكلاء الذكاء الاصطناعي بضوابط `G02-AI-01` و`G02-AI-02` وحظر العمليات التخريبية أو الرفع التلقائي غير المفوض.

---

## 23. Group G02 Acceptance Criteria

تستوفي وثيقة `G02` متطلبات الاكتمال الثلاثين عند: وجودها في `docs/technical-design/G02_Project_Structure_And_Development_Conventions.md`، تغطية `G02.01`–`G02.08`، الارتكاز على المعمارية الفعلية و`G01`، حفظ القرارات المعتمدة، وضوح مسؤوليات المستودعات وهياكل الباك إند والفرونت إند والموديولات، وضوح التسمية والملكية والحدود والاعتماديات، تغطية بيئة التطوير والأمن والأوامر وGit والتوثيق وإدارة المهام و`AI` وإدارة التغيير، إسناد القرارات المؤجلة وتمييز المعلقة، تضمين الرسوم الثلاثة عشر المفيدة، خلوها من الملفات والطبقات الزائدة والاختراعات غير المعتمدة، وجاهزيتها لمراجعة صاحب المشروع.

---

## 24. Relevant Future Design Groups

تُعد `G02` المرجع التنظيمي المباشر للمجموعات `G03`–`G25`: حيث تبني `G03`–`G09` التصاميم التفصيلية للباك إند داخل هيكل `G02.02`، وتبني `G10`–`G23` التصاميم التفصيلية للفرونت إند داخل هيكل `G02.03` (مع مراعاة حسم لغة الفرونت إند)، وتضبط `G24` التوافق عبر المستودعات، وتتحقق `G25` من الاتساق الشامل.

---

## 25. Document Status and Next Step

- **Document Status:** `Draft — Pending Owner Approval`
- **Next Proposed Work Group:** `G03 — Backend Shared Resources` *(لا يبدأ العمل في `G03` تلقائيًا إلا بعد مراجعة واعتماد هذه الوثيقة وتوجيه صاحب المشروع)*.
