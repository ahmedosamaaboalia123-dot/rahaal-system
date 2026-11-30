# G01 — Technology & Engineering Standards

## 01. Document Information

| Field | Value |
|---|---|
| **Document Title** | Technology & Engineering Standards (`G01`) |
| **Project Name** | Rahaal System — Universal Reusable ERP Architecture |
| **Repository** | `rahaal-system` (`https://github.com/ahmedosamaaboalia123-dot/rahaal-system`) |
| **Group ID** | `G01` |
| **Group Name** | Technology & Engineering Standards |
| **Project Stage** | Stage 02 — Technical Design (`In Progress`) |
| **Document Version** | `1.1` *(Revision 1.1: تصحيحات `F01`, `F02`, `F03`, `F05`, `F06`, `F07` — توحيد تصنيف التقنيات وفصل القوة المعيارية عن حالة الاعتماد وإضافة معيار التحقق من العقود العابرة للمجموعات)* |
| **Document Status** | `Draft — Pending Owner Approval` |
| **Scope** | تأسيس المعايير الهندسية والتقنية الموحدة للـ Technology Stack، المعمارية، البرمجة، العقود والتواصل، قواعد البيانات، الإعدادات، الأمن، إدارة الأخطاء، المراقبة، والاختبارات عبر كامل مشروع `rahaal-system`، دون اختراع قرارات معمارية أو كتابة كود تنفيذي أو ملفات تهيئة. |
| **Related Architecture References** | [Final_Backend_Architecture_Report_Updated.md](../backend-structure-plan/Final_Backend_Architecture_Report_Updated.md)، [# Frontend Architecture — Master.txt](../frontend-structure-plan/%23%20Frontend%20Architecture%20%E2%80%94%20Master.txt) |
| **Supporting Historical References** | [Backend_Technical_Inventory_Grouped_V1_Renumbered.md](../backend-structure-plan/Backend_Technical_Inventory_Grouped_V1_Renumbered.md)، [Frontend_Technical_Inventory_Grouped_V1_Renumbered.md](../frontend-structure-plan/Frontend_Technical_Inventory_Grouped_V1_Renumbered.md) |
| **Applicable Future Design Groups** | `G02` – `G25` |

> **تنويه تصنيف القرارات:** يميّز هذا المستند بصرامة بين: **(1) المتطلبات المعمارية المعتمدة (`MUST` / `MUST NOT`)** المستمدة مباشرة من وثائق الأساس، **(2) المعايير الهندسية المقترحة (`SHOULD` / `MAY`)**، **(3) المعايير المشروطة (`Conditional`)**، و**(4) القرارات المعلقة أو المؤجلة (`PENDING` / `Deferred`)** التي تتطلب اعتماد صاحب المشروع أو التصميم التفصيلي في المجموعات اللاحقة. لا يُعد المستند معتمدًا كليًا قبل مراجعة وموافقة صاحب المشروع.

---

## 02. Table of Contents

- [01. Document Information](#01-document-information)
- [02. Table of Contents](#02-table-of-contents)
- [03. Purpose and Scope](#03-purpose-and-scope)
- [04. Project Context and Engineering Philosophy](#04-project-context-and-engineering-philosophy)
- [05. Architecture References and Decision Authority](#05-architecture-references-and-decision-authority)
- [06. Standards Classification and Applicability](#06-standards-classification-and-applicability)
- [07. G01.01 — Technology Stack](#07-g0101--technology-stack)
- [08. G01.02 — Architectural Standards](#08-g0102--architectural-standards)
- [09. G01.03 — Coding Standards](#09-g0103--coding-standards)
- [10. G01.04 — Contracts & Communication Standards](#10-g0104--contracts--communication-standards)
- [11. G01.05 — Database & Data Standards](#11-g0105--database--data-standards)
- [12. G01.06 — Configuration Standards](#12-g0106--configuration-standards)
- [13. G01.07 — Security Standards](#13-g0107--security-standards)
- [14. G01.08 — Error Handling Standards](#14-g0108--error-handling-standards)
- [15. G01.09 — Logging & Monitoring Standards](#15-g0109--logging--monitoring-standards)
- [16. G01.10 — Testing Standards](#16-g0110--testing-standards)
- [17. Cross-Cutting Responsibility Matrix](#17-cross-cutting-responsibility-matrix)
- [18. Deferred Technical Decisions](#18-deferred-technical-decisions)
- [19. Technology Approval Matrix](#19-technology-approval-matrix)
- [20. Architecture Compatibility Review](#20-architecture-compatibility-review)
- [21. Engineering Compliance Checklist](#21-engineering-compliance-checklist)
- [22. Group G01 Acceptance Criteria](#22-group-g01-acceptance-criteria)
- [23. Relevant Future Design Groups](#23-relevant-future-design-groups)
- [24. Document Status and Next Step](#24-document-status-and-next-step)

---

## 03. Purpose and Scope

### 3.1 Purpose

توحيد جميع المعايير الهندسية والتقنية الحاكمة لمرحلة التصميم التقني (`Technical Design`) والتنفيذ اللاحق (`Implementation`) لمشروع `rahaal-system` في وثيقة مرجعية واحدة، بحيث تلتزم بها جميع فرق العمل ووكلاء التطوير (`AI Coding Agents`) دون تكرار مناقشة نفس القواعد العامة في كل مجموعة تصميمية.

### 3.2 In-Scope vs Out-of-Scope

| Scope | Coverage |
|---|---|
| **In-Scope (`G01`)** | توحيد معايير `G01.01` حتى `G01.10`، تصنيف التقنيات (معتمد / مقترح / معلق)، ضوابط الحدود والمسؤوليات، قواعد الجودة والاختبارات والأمن، ورصد القرارات المؤجلة وتوجيهها إلى `G02`–`G25`. |
| **Out-of-Scope (`G01`)** | كتابة كود إنتاجي (`src/`)، إنشاء `package.json` أو تثبيت حزم، إنشاء ملفات تهيئة (`tsconfig.json`, `eslint.config.js`, `Dockerfile`)، تصميم هياكل العقود النهائية، كتابة SQL migrations، تحديد حدود رقمية اعتباطية للأداء، أو بدء أي مجموعة من `G02`–`G25`. |

---

## 04. Project Context and Engineering Philosophy

### 4.1 Project Lifecycle (Four-Stage Model)

تعتمد المنهجية الحالية للمشروع أربع مراحل متكاملة فقط:

| Stage | Name | Status | Scope Summary |
|---|---|---|---|
| `01` | Architecture Design | `Completed` | المعمارية المرجعية للباك إند (`Final_Backend_Architecture_Report_Updated.md`) والفرونت إند (`# Frontend Architecture — Master.txt`). |
| `02` | Technical Design | `In Progress` | دمج المعايير، تحديد المكونات، المسؤوليات، الملكية، الاعتماديات، العقود، هياكل البيانات، التصميم الداخلي، التكامل، جاهزية التنفيذ، ومتطلبات الاختبار ضمن مجموعات `G01`–`G25`. |
| `03` | Implementation | `Not Started` | التنفيذ البرمجي والاختبارات المرتبطة به بعد اعتماد التصاميم. |
| `04` | Validation & Deployment | `Not Started` | التحقق الشامل، قياس الأداء الواقعي، وتجهيز النشر الإنتاجي. |

> **ملاحظة منهجية:** تظل ملفات الحصر التقني السابقة (`Backend_Technical_Inventory_Grouped_V1_Renumbered.md` و`Frontend_Technical_Inventory_Grouped_V1_Renumbered.md`) مراجع تاريخية/مساندة فقط، ولا تُعامل كمرحلة مستقلة أو بديل عن المعمارية المعتمدة أو قرارات صاحب المشروع.

### 4.2 Technical Design Work Breakdown (`G01`–`G25`)

- **Engineering Foundation:** `G01` (`Technology & Engineering Standards`), `G02` (`Project Structure & Development Conventions`).
- **Backend Design:** `G03` (`Shared Resources`), `G04` (`Core Configuration`), `G05` (`Database Infrastructure`), `G06` (`Standard Module Architecture`), `G07` (`Module Manager`), `G08` (`API Engine`), `G09` (`Application Bootstrap`).
- **Frontend Design:** `G10` (`Shared Resources`), `G11` (`Core Configuration`), `G12` (`Storage Infrastructure`), `G13` (`API Engine`), `G14` (`Realtime Infrastructure`), `G15` (`Shared Identifier System`), `G16` (`Shared Components Foundation`), `G17` (`Shared Components Library`), `G18` (`Core Services`), `G19` (`Standard Module Architecture`), `G20` (`Module Manager`), `G21` (`Routing & Providers`), `G22` (`Application Shell`), `G23` (`Application Bootstrap`).
- **Integration and Review:** `G24` (`Backend & Frontend Integration`), `G25` (`Final Technical Design Review`).

*(تمثل هذه المعرفات هيكل تقسيم العمل فقط، وليست رتب تنفيذ إلزامية أو تقديرات جهد).*

### 4.3 Core Engineering Philosophy

1. **Simplicity First:** اختيار أبسط حل تقني يفي بالمتطلبات المعتمدة، وتجنب الأطر والتجريدات والطبقات والخدمات الموزعة غير الضرورية (`BE Report §1, §2 #8`; `FE Master §36`).
2. **Engineering Completeness:** البساطة لا تعني إهمال الأمن، سلامة البيانات، معالجة الأخطاء، إدارة الموارد، حدود الاعتماديات، الاختبارات، مخاطر التزامن، أو الاعتمادية التشغيلية.
3. **Progressive Scalability:** بقاء الإصدار الأول (`V1`) بسيطًا واقتصاديًا (`Modular Monolith` محلي للباك إند وتطبيق موحد للفرونت إند) مع حفظ حدود واضحة تسمح بالتوسع المستقبلي دون تنفيذ بنية موزعة مبكرة (`BE Report §10`; `FE Master §29.5`).
4. **Design by Work Group:** توحيد تصميم كل مجموعة (`Responsibilities`, `Components`, `Dependencies`, `Contracts`, `Ownership`, `Internal Logic`, `Configuration`, `Security`, `Integration`, `Testing`) في موضع واحد دون تفتيتها عبر مراحل متكررة.
5. **Proportional Documentation:** تناسب عمق التوثيق مع تعقيد وأهمية العنصر؛ فلا تُعامل دالة مساعدة بسيطة بنفس عمق `Admission Controller` أو `Dependency Resolver`.
6. **Single Documentation Authority:** توثيق كل قرار هندسي مرة واحدة في مصدره المرجعي، مع الإحالة إليه بدل النسخ المتضارب.
7. **Architecture Preservation:** التصميم التقني يفصّل المعمارية المعتمدة ويحسّن قابليتها للتنفيذ، ولا يستبدلها صمتًا.

### 4.4 Diagram 01 — Engineering Standards Coverage

```mermaid
graph TB
    G01["G01 — Technology & Engineering Standards"]
    S1["G01.01 Technology Stack"]
    S2["G01.02 Architectural Standards"]
    S3["G01.03 Coding Standards"]
    S4["G01.04 Contracts & Communication"]
    S5["G01.05 Database & Data"]
    S6["G01.06 Configuration"]
    S7["G01.07 Security"]
    S8["G01.08 Error Handling"]
    S9["G01.09 Logging & Monitoring"]
    S10["G01.10 Testing"]

    G01 --> S1 & S2 & S3 & S4 & S5 & S6 & S7 & S8 & S9 & S10
    S1 & S2 & S3 & S4 & S5 & S6 & S7 & S8 & S9 & S10 --> FG["Future Technical Design Groups (G02 – G25)"]
```

---

## 05. Architecture References and Decision Authority

### 5.1 Authority Hierarchy

يُحسم أي تعارض محتمل وفق الترتيب الهرمي التالي من الأعلى إلى الأدنى:

1. **قرارات صاحب المشروع المعتمدة صراحةً (`Explicitly Approved Owner Decisions`)**.
2. **وثائق خط الأساس المعماري الأصلية (`Original Architecture Baseline Documents`)**:
   - Backend: `docs/backend-structure-plan/Final_Backend_Architecture_Report_Updated.md` (1,541 سطرًا).
   - Frontend: `docs/frontend-structure-plan/# Frontend Architecture — Master.txt` (3,816 سطرًا).
3. **وثائق التصميم التقني المعتمدة لاحقًا (`Subsequently Approved Technical Design Documents`)**.
4. **التحليلات الهندسية المساندة (`Supporting Technical Analysis`)** مثل ملفات الحصر التاريخية.
5. **المقترحات الهندسية (`Proposed Engineering Decisions`)**.

### 5.2 Conflict Resolution & Source Protection Rules

- يُمنع على أي معيار مقترح تعديل قرار معماري معتمد صمتًا. عند وجود تعارض: يُحدَّد مصدر التعارض بدقة، ويُشرح أثره، ويُحفظ القرار المعماري الأصلي، ويُوسم المقترح بـ `Pending Owner Approval` دون تنفيذه.
- تظل الوثائق المعمارية الأصلية وملفات الحصر التاريخية وتاريخ Git محميةً (`Read-Only`) ولا تُعدَّل.

---

## 06. Standards Classification and Applicability

### 6.1 Normative Strength vs. Decision Status (`F03`)

يفصل هذا المستند (وكذلك `G02`–`G05`) بين بُعدين مستقلين تمامًا لمنع التباس الإلزام بالاعتماد:

#### 1. Normative Strength (القوة المعيارية عند التطبيق)

| Keyword | Meaning |
|---|---|
| `MUST` | متطلب إلزامي واجب التطبيق بمجرد دخول القاعدة حيز الاعتماد |
| `MUST NOT` | سلوك محظور صراحةً بمجرد دخول القاعدة حيز الاعتماد |
| `SHOULD` | افتراض هندسي موصى به؛ يجوز الاستثناء بمبرر موثق |
| `MAY` | خيار مسموح به عند ملاءمة السياق |

#### 2. Decision Status (حالة الاعتماد الحالية)

| Decision Status | Meaning & Binding Applicability |
|---|---|
| `Architecture Baseline` | قرار معماري مثبت في وثائق الأساس المعتمدة — **ملزم حاليًا** |
| `Approved` | قرار تقني اعتمده صاحب المشروع صراحةً — **ملزم حاليًا** |
| `Proposed` / `Pending Owner Approval` | مقترح تصميم تقني قيد المراجعة — **لا يصبح ملزمًا إلا بعد اعتماد صاحب المشروع** (حتى لو حمل قوة معيارية `MUST` لسلوكه المستقبلي بعد الاعتماد) |
| `Conditional` | مشروط باستيفاء حدود تكامل أو اعتماد قرار آخر |
| `Deferred` | مؤجل لمجموعة تصميمية لاحقة أو لمرحلة التنفيذ |
| `Prohibited` / `Rejected` / `Superseded` | محظور أو مرفوض أو مستبدل بقرار أحدث |

> **قاعدة تفسيرية (`F03`):** وجود الكلمة `MUST` بجانب مقترح حالته `Proposed — Pending Owner Approval` يعني أن القاعدة ستكون إلزامية **بعد اعتمادها فقط**، ولا يعني أنها معتمدة حاليًا.

### 6.3 Cross-Group Contract Verification Standard (`F06`)

لكل عقد عام يُستهلك عبر مجموعة تصميمية أخرى، يجب التحقق صراحةً من النقاط الأربعة عشر التالية:
1. مالك التعريف (`Definition Owner`).
2. الاسم المصدّر الدقيق (`Exact Exported Name`).
3. المسار المقترح الدقيق (`Exact Proposed Source Path`).
4. أنواع المدخلات (`Input Types`).
5. أنواع المخرجات (`Return Types`).
6. الحقول الإلزامية والاختيارية (`Required / Optional`).
7. القابلية للعدمية (`Nullability`).
8. دلالات الأخطاء (`Error Semantics`).
9. السلوك وقت التشغيل (`Runtime Behavior`).
10. ملكية الحالة (`State Ownership`).
11. الآثار الجانبية (`Side Effects`).
12. متطلبات دورة الحياة (`Lifecycle Requirements`).
13. التزامات المستهلك (`Consumer Obligations`).
14. التوافق مع المجموعات السابقة (`Upstream Compatibility`).

يُمنع على أي مجموعة لاحقة إعادة تعريف عقد سابق بدلالات مختلفة. وعند استخدام حد بنيوي متوافق (`Structural Compatibility Boundary`) بدل الاستيراد المباشر، يجب إثبات التوافق البنيوي والدلالي صراحةً لأن التوافق البنيوي وحده لا يضمن التوافق الدلالي. وعند تعديل أي عقد سابق يجب تحديث جميع المستهلكين والأمثلة والرسوم والاختبارات وجاهزية التنفيذ المرتبطة به.

### 6.2 Traceability ID Scheme & Applicability

| Identifier | Domain | Primary Applicability |
|---|---|---|
| `G01-TECH` | Technology Stack & Tooling | Project-wide (Backend / Frontend / DevOps) |
| `G01-ARCH` | Architectural & Boundary Rules | Project-wide (`Core`, `Infrastructure`, `Modules`, `Shared`) |
| `G01-CODE` | Naming, Typing, Code Quality | Project-wide (Conditional on FE TS approval) |
| `G01-COMM` | Contracts & Communication | Cross-System, Cross-Module, Internal Boundaries |
| `G01-DATA` | Database, Integrity & Transactions | Backend `Database Infrastructure` & Module `Data Gateway` |
| `G01-CONFIG` | Configuration Ownership & Environments | Project-wide (`Core`, `Systems`, `Modules`, `User`) |
| `G01-SEC` | Security & Trust Boundaries | Security-Sensitive & All External/Internal Boundaries |
| `G01-ERR` | Error Classification, Propagation & Delivery | Project-wide (System Boundaries & Operations) |
| `G01-OBS` | Logging, Metrics, Tracing & Health | Operational & Infrastructure Boundaries |
| `G01-TEST` | Verification & Acceptance Criteria | Project-wide (`Unit` through `E2E` & `Security`) |

---

## 07. G01.01 — Technology Stack

### 7.1 Technology Selection Objectives

يجب أن يرتكز اختيار أي تقنية على: التوافق المعماري، إنتاجية المطور، سهولة الصيانة طويلة الأمد، الاعتمادية، الأمن، الأداء المناسب لاحتياجات المشروع الفعلية، نضج المنظومة (`Ecosystem Maturity`)، الكفاءة الاقتصادية، بساطة التعلم والتشغيل، وقابلية التوسع التدريجي — وليس لمجرد الشيوع.

### 7.2 Backend Technology Stack

| Category | Technology | Architectural Location | Approval Status |
|---|---|---|---|
| Runtime | `Node.js` | Backend Execution Environment | `Approved (Baseline)` |
| Programming Language | `TypeScript` | `backend/src/` & `tests/` | `Approved (Baseline)` |
| HTTP Framework | `Express.js` | `src/infrastructure/api-engine/adapters/http/` only | `Approved (Baseline)` |
| Relational Database | `PostgreSQL` | Persistence Layer (`infrastructure/database/` + Module SQL) | `Approved (Baseline)` |
| Database Driver | `node-postgres (pg)` | `src/infrastructure/database/` | `Proposed — Pending Owner Approval` |
| Data Access | `Raw SQL (Parameterized)` | `modules/<name>/data-gateway/internal/repositories/` | `Approved (Baseline)` |
| ORM | **Not Allowed** | Prohibited across entire Backend | `Prohibited (MUST NOT)` |
| Data Validation | `Zod` | Boundaries (`API Engine`, `Config`, Contracts) | `Proposed — Pending Owner Approval` |
| Package Manager | `npm` | Repository dependency management | `Proposed — Pending Owner Approval` |

1. **`G01-TECH-01` — Node.js (`MUST`):** يوفر بيئة تشغيل غير متزامنة (`Asynchronous I/O`) مبنية على `Event Loop`. يناسب أحمال طلبات ERP المعتادة (`I/O-bound`)؛ ويُمنع حجب الـ `Event Loop` بعمليات حسابية كثيفة متزامنة. لا يُنشأ `Worker Infrastructure` تلقائيًا في `V1` ما لم تثبت حاجة تشغيلية معتمدة.
2. **`G01-TECH-02` — TypeScript (`MUST`):** يوفر فحص الأنواع الساكن (`Compile-Time Type Safety`) وتعريف العقود وهياكل البيانات الصريحة. **يجب عدم التعامل مع أنواع TypeScript كبديل عن التحقق وقت التشغيل (`Runtime Validation`)** للبيانات القادمة من الشبكة أو البيئة (`BE Report §7.3 L309`).
3. **`G01-TECH-03` — Express.js (`MUST`):** إطار النقل عبر HTTP. **يجب حصره داخل `HTTP Adapter`** (`src/infrastructure/api-engine/adapters/http/`)، ويُمنع تسرب كائنات `Express.Request` أو `Express.Response` إلى `API Engine Core` أو منطق الأعمال أو العقود المستقلة عن النقل أو `Database Infrastructure` (`BE Report §7, §16.7`).
4. **`G01-TECH-04` — PostgreSQL (`MUST`):** نظام التخزين الدائم العلائقي، المسؤول عن سلامة البيانات، القيود (`Constraints`)، المعاملات (`Transactions`)، والتحكم في التزامن. لا يُفترض أن PostgreSQL مالك تلقائي لكل حالة مؤقتة (`RequestRuntime` و`HTTP Queue` تبقى في الذاكرة المحلية — `BE Report §10.4`).
5. **`G01-TECH-05` — node-postgres `pg` (`PENDING`):** مقترح كمشغل اتصال (`Driver`) يدعم `Connection Pooling` و`Parameterized SQL` وإدارة دورة حياة الاتصال والمعاملات داخل `Database Infrastructure`. تُصمم واجهاته النهائية في `G05`.
6. **`G01-TECH-06` — No ORM / Raw SQL (`MUST NOT`):** يُحظر إدخال `Prisma` أو `TypeORM` أو `Sequelize` أو `Drizzle ORM` أو أي ORM آخر؛ كما يُمنع تحويل `Repositories` أو `Mappers` إلى طبقة ORM مقنّعة (`BE Report §2 #7, §5.4`).
7. **`G01-TECH-07` — Zod (`PENDING`):** مقترح للتحقق وقت التشغيل (`Runtime Validation`) عند الحدود الخارجية، الإعدادات، ومخططات العقود. لا يُضاف فحص Zod لكل دالة داخلية بلا مبرر، ولا يُستبدل به منطق قواعد الأعمال أو التحقق من الصلاحيات.

### 7.3 Frontend Technology Stack

| Category | Technology | Architectural Location | Approval Status |
|---|---|---|---|
| Programming Language | `JavaScript + JSX + JSDoc` *(Baseline)* / `TypeScript` *(Proposed Unification)* | `frontend/src/` | `Architecture Baseline` (`JS+JSX+JSDoc`; Engine design referenced `TS`) / `Proposed Technology — Pending Owner Approval` (`TS Unification`) |
| UI Library | `React` | `core/application-shell/`, `shared/components/`, `modules/*/presentation/` | `Architecture Baseline` |
| Build Tool | `Vite` | Frontend Dev Server & Bundler | `Proposed Technology — Pending Owner Approval` *(referenced as build proposal in `FE Master §29.1`, not yet independently approved)* |
| Routing | `React Router` | `core/routing/` | `Proposed Technology — Pending Owner Approval` |
| Styling | `CSS Modules` + `CSS Variables` | `shared/identifier/`, `shared/components/`, `presentation/` | `Proposed Technology — Pending Owner Approval` |
| Server State | `TanStack Query` | `modules/*/data-gateway/` (`state/` / `cache/`) | `Conditional Technology — Pending Owner Approval` |
| Local UI State | `React State` & `React Context` | Components & `core/providers/` | `Architecture Baseline` *(native React primitives)* / `Proposed Technology` *(Provider conventions in `G21`)* |
| Runtime Validation | `Zod` | Frontend Boundaries & Form/API Schemas | `Proposed Technology — Pending Owner Approval` |
| Package Manager | `npm` | Repository dependency management | `Proposed Technology — Pending Owner Approval` |

1. **`G01-TECH-08` — Frontend Language Decision (`PENDING`):**
   - **الوضع المعماري الحالي:** يحدد كتالوج الفرونت إند العام استخدام `JavaScript` و`JSX` مع `JSDoc` (`FE Master §29.1 L2913`)، بينما استُخدم `TypeScript` في تصميم محرك الـ API السابق (`FE Master §37.1 L3781`).
   - **المقترح:** توحيد الباك إند والفرونت إند على `TypeScript` لتعزيز أمان العقود وتقليل أخطاء التكامل وتحسين أدوات المطورين.
   - **أثر التوافق والترحيل:** يتطلب تحويل امتدادات الهيكل المقترحة (`.js`/`.jsx` إلى `.ts`/`.tsx`) واستبدال `jsconfig.json` بـ `tsconfig.json` وتحديث قوالب `scripts/create-module`. **يُحظر إعادة كتابة المعمارية صمتًا إلى TypeScript قبل موافقة صاحب المشروع**؛ وتبقى كل الأمثلة المحتوية على `.ts`/`.tsx` مشروطةً بهذا القرار.
2. **`G01-TECH-09` — React (`MUST`):** إطار بناء الواجهات القائم على تركيب المكونات (`Component Composition`) والعرض الموجّه بالحالة. يُمنع ربط قواعد الأعمال (`Business Layer`) بمكونات React (`FE Master §29.4 L2972`).
3. **`G01-TECH-10` — Vite (`SHOULD`):** يدير خادم التطوير وبناء حزمة الإنتاج ومتغيرات البيئة العامة (`VITE_*`). يُحظر وضع أي أسرار خادم (`Secrets`) في متغيرات بيئة الفرونت إند.
4. **`G01-TECH-11` — React Router (`PENDING`):** مقترح لمطابقة المسارات والتنقل والمسارات المتداخلة (`G21`). لا تُعد حواجز المسارات في المتصفح بديلًا عن صلاحيات الباك إند (`FE Master §28.3`).
5. **`G01-TECH-12` — CSS Modules & CSS Variables (`PENDING`):** توفر `CSS Modules` عزل الأنماط محليًا، وتوفر `CSS Variables` رموز التصميم والثيمات وقت التشغيل بالتكامل مع `Shared Identifier` (`G15`), `Foundation` (`G16`), `Library` (`G17`), و`Application Shell` (`G22`). لا تُعتمد أسماء الرموز النهائية في `G01`.
6. **`G01-TECH-13` — TanStack Query (`PENDING`):** مقترح لإدارة حالة السيرفر (`Server-State Caching & Synchronization`) داخل الموديولات دون تجاوز `Frontend API Engine` (`G13`) أو تكرار مسؤولياته:

| Responsibility | Proposed Owner (`G13` vs `G18` vs `TanStack Query`) | Notes |
|---|---|---|
| Server-state caching, invalidation, query key lifecycle | `TanStack Query` (inside Module `Data Gateway`) | يُنسق مع نتائج الإتاحة وتحديثات `Realtime` |
| HTTP execution, auth headers, network error normalization, retries, cancellation, deduplication, engine lifecycle | `Frontend API Engine` (`G13`) | **يُمنع وجود نظامين متنافسين على نفس سلوك الشبكة**؛ تُحسم حدود التداخل في `G13` و`G18` |

7. **`G01-TECH-14` — React State & Context (`SHOULD`):** يُستخدم `React State` و`Context` لحالة الواجهة المحلية والحالة المشتركة محدودة النطاق (`Providers` في `G21`)، دون إدخال مكتبة إدارة حالة شاملة بلا مبرر أو تحويل `Context` إلى مخزن عشوائي لكل بيانات التطبيق.

### 7.4 Development and Infrastructure Technologies

| Category | Proposed Technology | Responsibility & Usage Boundary | Approval Status |
|---|---|---|---|
| Version Control | `Git` | تتبع التغييرات وإدارة الفروع وفق تدفق عمل واضح | `Approved (In Use)` |
| Repository Platform | `GitHub` | استضافة المستودع ومراجعة الكود (`rahaal-system`) | `Approved (In Use)` |
| Code Quality | `ESLint` | فرض قواعد الجودة وحدود الاستيراد والطبقات (تُوصّف قواعدها في `G02` وتُنشأ ملفاتها في مرحلة `Implementation`) | `Proposed Technology — Pending Owner Approval` |
| Formatting | `Prettier` | توحيد تنسيق الكود تلقائيًا (تُوصّف قواعدها في `G02` وتُنشأ ملفاتها في مرحلة `Implementation`) | `Proposed Technology — Pending Owner Approval` |
| Editor Consistency | `EditorConfig` | توحيد ترميز الملفات والمسافات البادئة عبر المحررات | `Proposed — Pending Approval` |
| Unit Testing | `Vitest` | اختبارات الوحدات والتكامل السريعة (`FE` / مقترح عام) | `Proposed — Pending Approval` |
| Backend API Testing | `Supertest` | اختبار طبقة HTTP Adapter ونقاط نهاية API Engine (`G08`) | `Proposed — Pending Approval` |
| UI Testing | `React Testing Library` | اختبار سلوك مكونات React وتفاعل المستخدم | `Proposed — Pending Approval` |
| E2E Testing | `Playwright` | اختبار التدفقات الحرجة عبر المتصفح والنظام المتكامل | `Proposed — Pending Approval` |
| Containerization | `Docker` | تغليف بيئة التشغيل (إعداده لاحقًا، ليس في `G01`) | `Proposed — Pending Approval` |
| Multi-Container | `Docker Compose` | تنسيق خدمات التطوير/الاختبار المحلية (مثل PostgreSQL) | `Proposed — Pending Approval` |

### 7.5 Technology Restrictions & Dependency Management

- **`G01-TECH-15` — Prohibited Technologies (`MUST NOT`):** يُحظر إدخال: `ORM`، `Microservices` مبكرة، `Kubernetes` بلا متطلب مبرر، `RabbitMQ` أو `Message Broker` بلا متطلب معتمد، بنية موزعة غير ضرورية، استبدال `React/Vite` (مثل إدخال `Next.js` دون موافقة معمارية صريحة)، مكتبات تكرر مسؤولية محرك قائم دون قرار تكامل موثق، أو مكتبات مهجورة/غير مبررة.
- **`G01-TECH-16` — Version & Lockfile Governance (`MUST` / `SHOULD`):** لا تُخترع أرقام إصدارات في `G01`؛ تحدد بيئة التنفيذ المعتمدة لاحقًا الإصدارات المتوافقة لـ Node.js، TypeScript، Express، React، Vite، PostgreSQL، وأدوات الاختبار. يلتزم المستودع بـ: التحقق من توافق الاعتماديات، حفظ `Lockfile` (`package-lock.json`) لضمان التثبيت المتطابق، الوعي بالاعتماديات المباشرة والمتعدية (`Transitive`), مراجعة الثغرات دوريًا، التحديث المنضبط، وإزالة الحزم غير المستخدمة.

---

## 08. G01.02 — Architectural Standards

### 8.1 Core Architectural Principles (`G01-ARCH-01` – `G01-ARCH-10`)

| ID | Principle | Definition & Objective | Boundaries & Common Violations | Example & Acceptance Criteria |
|---|---|---|---|---|
| `G01-ARCH-01` | **Modularity** | تقسيم النظام إلى أنظمة هندسية وموديولات أعمال متماسكة وقابلة لإعادة الاستخدام | التقسيم المنطقي لا يفرض عمليات تشغيل مستقلة (`Processes`). **مخالفة:** استخراج خدمات موزعة مبكرًا | كل موديول يحصر مجاله (`customers`, `accounting`). **قبول:** غياب الاعتماد الداخلي بين الموديولات |
| `G01-ARCH-02` | **Separation of Concerns** | فصل النقل، معالجة الطلب، المصادقة، الصلاحيات، العمليات، القواعد، التخزين، الإعدادات، العرض، السجلات، وإدارة الموارد | عدم إضافة طبقات وسيطة بلا مسؤولية واضحة. **مخالفة:** كتابة SQL أو منطق HTTP داخل `Business` | `ExpressAdapter` ينقل HTTP بينما `Operations` تنسق العمل. **قبول:** نقاء كل طبقة من اهتمامات غيرها |
| `G01-ARCH-03` | **Single Responsibility** | لكل مكون مسؤولية رئيسية واضحة ومتماسكة | لا يعني ملفًا أو صنفًا لكل دالة (`Artificial Fragmentation`). **مخالفة:** تقسيم دالة مساعدة إلى 3 خدمات | `PolicyResolver` يحسب السياسة ولا ينفذ `Rate Limiting`. **قبول:** وضوح السبب الوحيد لتغيير المكون |
| `G01-ARCH-04` | **Encapsulation** | إخفاء تفاصيل التنفيذ والحالة الداخلية خلف واجهات عامة معتمدة | لا يعدّل مكون خارجي الحالة الداخلية لمكون آخر مباشرة. **مخالفة:** استيراد `repository` خاص بموديول آخر | الوصول لـ `integration/exports` بدل `data-gateway/internal/`. **قبول:** اقتصار الاستيراد على الواجهات العامة |
| `G01-ARCH-05` | **Low Coupling** | تقليل الاعتماد المباشر على التفاصيل التنفيذية عبر العقود والتركيب | عدم إنشاء تجريدات لكيانات لا تحتاج استبدالًا واقعيًا. **مخالفة:** عمل `Interface` لكل دالة محلية | ربط `RateLimiter` بـ `RateLimitStore` لفصل التخزين. **قبول:** إمكانية تبديل المزود دون تعديل المستهلك |
| `G01-ARCH-06` | **High Cohesion** | إبقاء الوظائف المترابطة معًا داخل حدود مكون أو مجموعة واحدة | تجنب بعثرة مسؤولية واحدة مترابطة عبر ملفات متفرقة. **مخالفة:** فصل `Scheduler` عن قرار `Admission` المتزامن | تجميع `Reception` أو `Configuration` بوضوح. **قبول:** ارتباط عناصر الوحدة الواحدة بهدف مشترك |
| `G01-ARCH-07` | **Dependency Injection** | حقن الاعتماديات صراحةً لتسهيل الاختبار والتهيئة وإدارة دورة الحياة | **يُمنع** فرض `DI Framework` ثقيل تلقائيًا أو استخدام `Service Locator` عام؛ يكفي Constructor/Factory/Parameter DI | `GatewayFactory` يحقن `availabilityReader` في `Dispatcher`. **قبول:** غياب `globals` في الربط |
| `G01-ARCH-08` | **Contract-Based Design** | ضبط حدود التواصل بعقود صريحة تصف الالتزامات دون كشف التنفيذ | لا تتحول كل دالة داخلية إلى ملف عقد مستقل. **مخالفة:** اعتماد المستهلك على حقل داخلي غير موثق | `GatewayContract`، `RouteContract`. **قبول:** وضوح المدخلات والمخرجات والأخطاء والقيود |
| `G01-ARCH-09` | **Single Source of Truth** | مرجع وحيد موثوق لكل بيان أو حالة أو إعداد أو قرار | الفصل بين: مالك التعريف، منتج القيمة، حافظ الحالة، الكاتب المصرح، القارئ، ومالك المورد. **مخالفة:** افتراض أن منتج القيمة يملك المخزن كله | `PolicyResolver` ينتج `runtime.policy` بينما `RequestRuntime` يحتفظ به. **قبول:** غياب الازدواجية المتضاربة |
| `G01-ARCH-10` | **Progressive Scalability** | حفظ حدود نظيفة تدعم التوسع دون تنفيذ بنية موزعة مبكرة | تجنب `Redis/Kafka/K8s` في `V1` بلا مسوغ تشغيلي معتمد. **مخالفة:** توزيع `RequestRuntime` على الشبكة | فصل `RateLimitStore` كعقد محلي أولًا. **قبول:** قابلية التبديل عند توفر المبرر |

### 8.2 Dependency Boundary Rules (`G01-ARCH-11`)

- **الاتجاهات المسموحة (`BE Report §3.2`؛ `FE Master §29.4`):**
  - Backend: `main.ts → core`؛ `core → infrastructure + modules + shared`؛ `infrastructure → shared + عقودها الداخلية`؛ `modules → shared + contracts معلنة من infrastructure`؛ و`shared ↛` أي طبقة عليا.
  - Frontend: `Core → Module Definition / Infrastructure / Shared`؛ `Presentation → Shared / Operations / Data State (قراءة واشتراك)`؛ `Operations → Business / Data Gateway / Integration`؛ `Data Gateway → Infrastructure`؛ `Module A → Module B Capability Interface`؛ مع منع `Presentation → API Engine` مباشرة، ومنع `Business → React / API Engine`، ومنع `Shared / Infrastructure / Identifier → Business Modules / Core Internals`.
- **التمييز الخماسي الإلزامي:** يجب عدم الخلط بين: (1) الاعتماد المعماري المسموح، (2) الاعتماد الفعلي المطلوب، (3) تسلسل التنفيذ وقت التشغيل (`Runtime Sequence`)، (4) مرجع العقد (`Contract Reference`)، و(5) علاقة الموارد (`Resource Relationship`). ظهور مكون مبكرًا في تدفق الطلب لا يعني وجوب تصميمه أو تنفيذه أولًا.
- **منع الدورات (`Acyclic Definitions`):** يجب تجنب الاعتماديات الدائرية، والتمييز عند تحليل أي علاقة تبدو ثنائية بين دورة تعريفية مرفوضة (`Definition Cycle`)، وتفاعل تشغيلي متبادل مشروع (`Legitimate Bidirectional Communication`)، وعلاقة تركيب (`Composition`).

### 8.3 Diagram 02 — Architecture and Responsibility Boundaries

```mermaid
flowchart LR
    FE["Frontend Application (Core / Modules / Shared / FE Infrastructure)"]
    NET["HTTP / Network Contract Boundary"]
    BE_ADP["Backend HTTP Adapter (Express Isolation)"]
    BE_ENG["Backend API Engine (Core / Inbound / Outbound / Shared)"]
    BE_MOD["Backend Business Modules (API / Operations / Business / Data Gateway / Integration)"]
    DB_INF["Database Infrastructure (Pools / Query / Transaction Executor)"]
    PG[("PostgreSQL")]

    FE <--> NET <--> BE_ADP <--> BE_ENG <--> BE_MOD <--> DB_INF <--> PG
```

### 8.4 Backend & Frontend Modular Architecture Rules

- **Backend Modular Monolith (`G01-ARCH-12` — `MUST`):** لا يحتوي `API Engine` على منطق أعمال أي موديول؛ لا تحتوي `Database Infrastructure` على قرارات أعمال؛ تبقى قواعد الأعمال وSQL داخل حدود الموديول المالك؛ يتم التواصل بين الموديولات عبر واجهات `Integration` المعتمدة فقط؛ تبقى `Shared Resources` مستقلة عن الطبقات العليا؛ يُعزل `Express` في `HTTP Adapter`؛ تبقى كل حالة تشغيلية عند مالكها؛ ويُحترم حظر الوصول المباشر لجداول موديول آخر. *(تُفصّل الهيكلة في `G02` و`G03`–`G09`)*.
- **Frontend Modular Architecture (`G01-ARCH-13` — `MUST`):** لا تتجاوز مكونات الواجهة مسار الاتصال المعتمد؛ تبقى `Shared UI Components` خالية من منطق أعمال الموديولات؛ يمر الاتصال الخلفي عبر حدود `Frontend API Engine`؛ تبقى إدارة الاعتماديات مركزية في `Module Manager`؛ لا تُعد ضوابط الواجهة بديلًا عن صلاحيات الباك إند؛ لا يتحول `Application Shell` إلى حاوية لمنطق أعمال غير مرتبط به؛ وتُحترم حدود `Storage` (`G12`) و`Realtime` (`G14`).
- **Anti-Overengineering (`G01-ARCH-14` — `MUST NOT`):** يُمنع إضافة طبقات تجريد بلا قيمة، نمط صنف لكل دالة، خدمات مكررة، واجهات استباقية، وراثة مفرطة، مديرين عموميين (`Generic Managers`)، سجلات مكررة، أنظمة أحداث غير مطلوبة، تفتيت ملفات مصطنع، أو تنفيذ ميزات مستقبلية (`V2` / `Distributed`) دون اعتماد.

---

## 09. G01.03 — Coding Standards

### 9.1 Naming Conventions (`G01-CODE-01`)

| Element | Convention | Example | Notes |
|---|---|---|---|
| Variable / Parameter | `camelCase` | `requestId` | يعبر عن المعنى الهندسي بوضوح |
| Function / Method | `camelCase` | `validateRequest`, `getStatus` | تبدأ غالبًا بفعل يصف الإجراء |
| Class / Interface / Type | `PascalCase` | `RequestValidator`, `RequestContract`, `GatewayStatus` | تصف المسؤولية أو المفهوم |
| Constant | `UPPER_SNAKE_CASE` | `MAX_RETRIES` | للثوابت الصريحة المشتركة/المعروفة |
| Directory | `kebab-case` | `api-engine`, `module-manager` | متسق عبر الباك إند والفرونت إند |
| Backend File | `kebab-case` | `request-validator.ts` | **مع الحفاظ على لواحق المعمارية المعرّفة** مثل `configuration.manager.ts`, `policy.resolver.ts`, `gateway.contract.ts` |
| React Component | `PascalCase` | `DataTable.tsx` *(or `.jsx`)* | الامتداد `.tsx`/`.jsx` مشروط بقرار لغة الفرونت إند |
| React Hook | `camelCase` (`use` prefix) | `useAuth.ts` *(or `.js`)* | الامتداد مشروط بقرار لغة الفرونت إند |
| Database Table / Column | `snake_case` | `customer_accounts`, `customer_id` | متوافق مع PostgreSQL |

> **قيد مهم:** يُحظر إعادة تسمية الملفات المعمارية الموثقة (مثل `configuration.manager.ts` أو `policy.resolver.ts` أو `gateway.contract.ts`) لمجرد تبسيط القاعدة العامة.

### 9.2 Naming Quality, Code Quality & Magic Values

- **`G01-CODE-02` — Naming Quality (`MUST` / `SHOULD`):** يجب أن تعبّر الأسماء عن القصد الهندسي. يُمنع استخدام أسماء غامضة (`data`, `temp`, `obj`, `manager`, `handler`, `process`) كمعرّفات عامة مبهمة، وإن جازت في نطاق محلي ضيق واضح. يُفضّل أن تبدأ المتغيرات المنطقية (`Booleans`) ببادئة واضحة (`is`, `has`, `can`, `should`).
- **`G01-CODE-03` — General Code Quality (`SHOULD`):** وضوح القراءة، صراحة المسؤوليات، تقليل التكرار غير المبرر، حجم دالة مناسب، تداخل محدود (`Shallow Nesting`)، سلوك متوقع، آثار جانبية صريحة، معالجة أخطاء مناسبة، تنسيق موحد، وحذف الكود الميت. **يُمنع فرض حدود رقمية عشوائية عامة** على عدد أسطر الدالة أو الملف أو دوال الصنف؛ يُقيّم التعقيد وفق المسؤولية وسهولة الصيانة.
- **`G01-CODE-04` — Magic Values (`SHOULD`):** تُستبدل الأرقام والنصوص غير المفسرة في منطق الأعمال والتشغيل بثوابت مسماة، إعدادات، أو تعريفات نطاق، دون نقل كل قيمة حرفية بديهية (مثل `0`, `1`, أو نص واضح محليًا) إلى إعدادات عامة.

### 9.3 Type Safety (`G01-CODE-05` — `MUST` where TypeScript is approved)

| Rule | Standard | Engineering Rationale |
|---|---|---|
| Strict Mode | `Enabled` (`strict: true`) | منع أخطاء `null`/`undefined` والأنواع الضمنية |
| `any` | تجنّب كامل؛ استثناء موثق ومبرر فقط | يمنع تعطيل فحص الأنواع الصامت |
| External Data | `unknown` ثم `Runtime Validation` + `Type Narrowing` | حماية حدود الشبكة والملفات والإدخال |
| `null` & `undefined` | صريحان (`Explicit`) عند الدلالة | تجنب الخلط بين الغياب وعدم التعيين |
| Type Assertions (`as`) | عند التبرير الهندسي فقط | يُمنع استخدامها لإسكات أخطاء المترجم |
| Public Contracts | أنواع صريحة ومفهومة (`Explicit`) | الاستنتاج (`Inference`) مقبول داخليًا حيث يزيد الوضوح |

### 9.4 Functions, Classes, Imports & Async Rules

- **`G01-CODE-06` — Functions vs Classes (`SHOULD`):** تُفضّل الدوال (`Functions`) للعمليات عديمة الحالة (`Stateless`), التحويلات، الحسابات، التحقق، والأدوات المستقلة، وتُفضّل الدوال النقية (`Pure Functions`) للمنطق الحتمي مع توثيق استثناءات I/O وتعديل الحالة. تُستخدم الأصناف (`Classes`) عند وجود حالة مدارة، دورة حياة، إدارة موارد، أو اعتماديات مترابطة محقونة. يُفضّل التركيب (`Composition`) على الوراثة (`Inheritance`) إلا لعلاقة نوع فرعي حقيقية ومستقرة.
- **`G01-CODE-07` — Imports & Exports (`MUST` / `SHOULD`):** اعتماد `Named Exports` كقاعدة عامة حيث تتوافق مع الإطار والمعمارية؛ منع استيراد المسارات الداخلية الخاصة عبر حدود الموديولات؛ الحفاظ على ملفات `index` العامة المحددة معماريًا دون اختراع ملفات `barrel` زائدة لمجرد تقصير المسار؛ استخدام `Type-only imports` حيثما أمكن؛ ومنع الاستيراد الدائري (`Circular Imports`).
- **`G01-CODE-08` — Asynchronous Programming (`MUST`):** استخدام `async/await` وتمرير الأخطاء بوضوح وتحديد أنواع الإرجاع غير المتزامنة عند اللزوم، مع الوعي بالإلغاء (`Cancellation`) ومنع `Unhandled Promise Rejections`. يُحظر تشغيل مهام خلفية غير منضبطة أو تنفيذ متزامن غير محدود السعة (`Unbounded Concurrency`). *(آليات التزامن التفصيلية داخل المحرك تُصمم في `G08` و`G13`)*.
- **`G01-CODE-09` — Comments & Tooling (`SHOULD`):** تشرح التعليقات **"لماذا"** (القرار، القيد، السلوك غير البديهي، الافتراضات الأمنية والتكاملية) لا **"ماذا"** يفعل الكود الواضح. تُوثق العقود العامة بوضوح دون إثقال الدوال الداخلية البسيطة. تُفصل مسؤوليات `ESLint` (جودة وحدود استيراد)، `Prettier` (تنسيق)، `TypeScript Compiler` (فحص أنواع)، و`EditorConfig` (اتساق المحرر) دون إنشاء ملفاتها في `G01`.

---

## 10. G01.04 — Contracts & Communication Standards

### 10.1 Communication Model & Contract Design

| Boundary | Approved / Proposed Mechanism | Constraint |
|---|---|---|
| Component → Component | Public Functions / Injected Interfaces | استخدام أبسط آلية مناسبة محليًا |
| System → System | Defined Contracts | فصل المستهلك عن التنفيذ الداخلي |
| Module → Module | Integration Interfaces (`imports`/`exports`) | لا استيراد داخلي ولا SQL عابر للموديولات |
| Module → Database | Data Gateway (`Internal Functions` / `Repositories`) | Raw SQL parameterized فقط |
| Frontend → Backend | HTTP API عبر `Frontend API Engine` | لا تجاوز من مكونات UI مباشرة |
| Backend → Frontend | `Response Contracts` + `Error Contracts` | الباك إند هو المرجع الموثوق |
| Realtime | `Frontend Realtime Infrastructure` (`G14` & `G24`) | البروتوكول والعقد قيد التصميم |

- **`G01-COMM-01` — Contract Design Scope (`SHOULD`):** يحدد كل عقد معتبر: الاسم، الغرض، مسؤولية المزوّد، توقعات المستهلك، أنواع المدخلات والمخرجات، الحقول الإلزامية والاختيارية، القابلية للـ `null`، قواعد التحقق، الشروط المسبقة واللاحقة (`Pre/Postconditions`)، سلوك الخطأ، الآثار الجانبية، القيود، ومتطلبات التوافق — بالتناسب مع حجم المسؤولية دون إجبار كل دالة داخلية على ملف عقد مستقل.
- **`G01-COMM-02` — Definition vs Implementation (`MUST`):** العقد يصف الالتزامات على الحدود فقط؛ ولا يمتلك تلقائيًا حالة تشغيلية، أو منطق أعمال، أو موارد، أو دورة حياة، أو تخزينًا، أو نقلًا.

### 10.2 Diagram 03 — Contract-Based Communication

```mermaid
flowchart LR
    CON["Consumer Component"] -->|Depends Only On| PUB["Public Contract / Interface"]
    PRV["Provider Implementation"] -.->|Implements / Conforms To| PUB
    PRV --> INT["Private Implementation Details & Internal State (Encapsulated)"]
```

### 10.3 Internal, Cross-Module, and FE ↔ BE Communication

- **`G01-COMM-03` — Internal Communication (`MUST NOT`):** يُمنع استخدام استدعاءات `HTTP` داخل نفس عملية الباك إند أو فرض `Event Bus` / `Message Broker` كمتطلب افتراضي للتواصل الداخلي (`BE Report §5.5, §17.2`).
- **`G01-COMM-04` — Cross-Module Communication (`MUST`):** تُحترم حدود `imports`/`exports`/`dependencies`/`capabilities`/`availability`، ولا يطّلع موديول مستهلك على جداول أو تنفيذ موديول آخر، وتُفحص الإتاحة عند نقاط العبور المعتمدة (`Module Manager`, `Dispatcher`, `Operations`). لا تُصمم عقود الـ `Manifest` النهائية في `G01`.
- **`G01-COMM-05` — Frontend ↔ Backend Communication (`MUST`):** يعتمد التواصل الأساسي على `HTTP` مع `JSON` عند ملاءمته، دون مشاركة حزم كود مصدري تنفيذية (`Runtime Source Packages`) بين المستودعين؛ ويبقى الباك إند المرجع النهائي للمصادقة، الصلاحيات، قواعد الأعمال، الوصول للموارد، وسلامة البيانات، مع التحقق من البيانات غير الموثوقة عند حدود الطرفين.
- **`G01-COMM-06` — Request/Response & Query Standards (`PENDING`):** تُوضع المبادئ العامة لتعريف الطلب، التحقق، الترويسات، تصنيف الاستجابة والأخطاء، الإلغاء، والمهل دون تثبيت `RequestContract` أو `ResponseContract` النهائيين (يُحسمان في `G08`, `G13`, `G24`). كما يلزم توحيد عقود `Pagination`, `Sorting`, و`Filtering` عبر الطرفين لاحقًا مع منع بناء SQL ديناميكي غير آمن من معاملات الفرز والتصفية.
- **`G01-COMM-07` — Execution Semantics, Reliability & Compatibility (`MUST` / `SHOULD`):**
  - التفريق الدقيق بين: التنفيذ المتزامن (`Synchronous`)، غير المتزامن (`Asynchronous`)، المتسلسل (`Sequential`)، المتزامن المدار (`Concurrent`)، والمتوازي (`Parallel`)؛ فليس كل `async` تنفيذًا متوازيًا.
  - الموثوقية: احترام المهل والإلغاء وتنظيف الموارد؛ **يُمنع إعادة محاولة عمليات الكتابة غير الآمنة (`Non-Idempotent`) تلقائيًا** أو ادعاء `Exactly-Once` دون ضمان تقني كامل عبر حدود الأثر (`BE Report §9`).
  - التوافقية: تقييم أثر أي تغيير كاسر (`Breaking Change`) على المستهلكين قبل تعديل أي عقد عام، دون فرض بنية versioning معقدة حيث لا توجد حدود توافق مستقلة.

---

## 11. G01.05 — Database & Data Standards

### 11.1 Infrastructure vs Business Module Separation (`G01-DATA-01` — `MUST`)

| Layer | Authorized Responsibilities | Prohibited |
|---|---|---|
| **Database Infrastructure (`G05`)** | الاتصال، `Connection Pools`، آلية تنفيذ الاستعلامات، آلية تنفيذ المعاملات (`Transactions`)، دعم دورة حياة القاعدة، فحص الصحة، وأخطاء البنية التحتية | امتلاك SQL الأعمال أو اتخاذ قرارات تجارية |
| **Business Modules (`G06` / `Data Gateway`)** | ملكية البيانات، استعلامات الأعمال الخاصة بجداول الموديول، `Mappers`، حدود المعاملات التجارية، وقواعد سلامة البيانات | نقل SQL الأعمال إلى خدمة مركزية عامة أو الوصول لجداول موديول آخر مباشرة |

### 11.2 Naming, Types, Financial & Temporal Standards

- **`G01-DATA-02` — Naming & Types (`MUST` / `PENDING`):** استخدام `snake_case` للجداول والأعمدة؛ وتطبيق أنواع PostgreSQL المناسبة للنصوص، الأرقام، القيم المنطقية، التواريخ، الأوقات، الطوابع الزمنية، و`JSON` عند التبرير. **لا تُفرض استراتيجية موحدة للمعرفات (`UUID` مقابل `Integer`) في `G01`** بل تُقيّم في التصميم التقني.
- **`G01-DATA-03` — Financial Data (`MUST`):** استخدام التمثيل العددي الدقيق (`NUMERIC`/`DECIMAL` في PostgreSQL) للقيم المالية، وتجنب حسابات الفاصلة العائمة (`Floating-Point`) للمبالغ، مع توثيق الدقة (`Precision`)، المنازل العشرية (`Scale`)، العملة، وسياسة التقريب داخل موديولات الأعمال المعنية (`BE Report §5.3 L202`).
- **`G01-DATA-04` — Date & Time (`MUST` / `SHOULD`):** حفظ الطوابع الزمنية للأحداث المطلقة بصيغة متسقة مبنية على `UTC`؛ مع التمييز الصارم بين الطابع الزمني المطلق (`Timestamp`)، والتاريخ التقويمي (`Calendar Date`)، والوقت المحلي للأعمال، والجداول المرتبطة بالمناطق الزمنية، وعرض الوقت في الواجهة حسب سياق التطبيق أو المستخدم.

### 11.3 Integrity, Security, Transactions & Lifecycle

- **`G01-DATA-05` — Integrity & Nullability (`MUST`):** استخدام `Primary Keys`, `Foreign Keys`, `Unique`, `Check`, و`NOT NULL` لتعكس قواعد الأعمال والملكية، مع تجنب `Cross-Module Foreign Keys` غير المقيدة، ومنح كل حقل يقبل `NULL` دلالة واضحة (مجهول / مفقود / غير منطبق / غير معين بعد / ممسوح صراحةً) بدل استخدام `NULL` كبديل عن تمثيل الحالة.
- **`G01-DATA-06` — Data Ownership (`MUST`):** لكل مجموعة بيانات مرجعية موديول أو نظام مالك؛ ويجب التمييز بين الملكية والوصول والتعديل والبيانات المشتقة أو المخبأة أو التاريخية، دون تصميم خدمة مزامنة عامة شاملة في `G01`.
- **`G01-DATA-07` — SQL Security (`MUST`):** جميع القيم غير الموثوقة تمر عبر `Parameterized Queries` حصرًا؛ وتخضع المعرفات الديناميكية (أسماء الجداول، الأعمدة، حقول الفرز) لـ `Allowlisting` صارم لأن ربط القيم (`Parameterization`) لا يحمي المعرفات البنيوية (`BE Report §9 L386`).
- **`G01-DATA-08` — Indexing (`SHOULD`):** تُبنى الفهارس استنادًا إلى أنماط الاستعلام الفعلية والموازنة بين سرعة القراءة وكلفة الكتابة والتخزين والانتقائية، دون إضافة فهارس عشوائية أو اختراع أهداف أداء في `G01`.
- **`G01-DATA-09` — Transactions & Concurrency (`MUST`):** تجميع العمليات المترابطة ذريًا في معاملة واحدة باستخدام نفس سياق الاتصال المملوك للمعاملة (`tx`) دون خلط اتصالات عشوائية من الـ Pool (`BE Report §6 L242–L250`). معالجة مخاطر التزامن (`Race Conditions`, `Lost Updates`, `Deadlocks`, `Partial Writes`) عبر قيود القاعدة، المعاملات، الأقفال، مستويات العزل، التزامن المتفائل، و`Idempotency` (تُصمم التفاصيل النهائية في `G05` و`G08`).
- **`G01-DATA-10` — Deletion & Migrations (`SHOULD`):** تحديد `Hard Delete` مقابل `Soft Delete` وفق متطلبات الأعمال والسلامة المرجعية والتدقيق والاحتفاظ بالبيانات، دون فرض نوع واحد على كل الجداول. وتخضع الترحيلات (`Migrations`) لتطور مضبوط بالإصدارات ومراجعة التغييرات الإتلافية، على أن يُصمم `Migration Runner` المركزي في `G05`.

---

## 12. G01.06 — Configuration Standards

### 12.1 Configuration Categories & Ownership (`G01-CONFIG-01`)

| Category | Responsibility | Ownership Boundary |
|---|---|---|
| `Environment Configuration` | بيئة التشغيل، المنافذ، ومراجع الأسرار وبيانات الاتصال | لا تُكشف للفرونت إند ولا تُحفظ أسرارها في Git |
| `Application Configuration` | إعدادات التطبيق الشاملة (`BE` في `G04`, `FE` في `G11`) | لا تمتص إعدادات الأنظمة أو الموديولات بلا مبرر |
| `System Configuration` | إعدادات الأنظمة الهندسية (حدود، سياسات، تخزين، سجل، دورة حياة) | مملوكة للنظام الهندسي المعني (`API Engine`, `Storage`, إلخ) |
| `Module Configuration` | إعدادات الموديول التجارية الخاصة (`modules/<name>/config/`) | لا تتجاوز القيود الأمنية الإلزامية العالمية |
| `Runtime Configuration` | إعدادات مسموح بتحديثها أثناء التشغيل | يحدد النظام المالك آلية الفحص والأثر والرفض؛ لا يُفترض `Hot Reload` للكل |
| `User Settings` | تفضيلات العرض والثيم واللغة للمستخدم | لا تتجاوز الصلاحيات أو الأمن أو ملكية البيانات |

### 12.2 Diagram 04 — Configuration Ownership

```mermaid
graph TB
    CFG["Logical Configuration Categories (No Implied Universal Merge Precedence)"]
    ENV["Environment Configuration"]
    APP["Application Configuration (G04 / G11)"]
    SYS["System Configuration (G08 / G12 / G13 / G14)"]
    MOD["Module Configuration (G06 / G19)"]
    RUN["Runtime Configuration (Owning System)"]
    USR["User Settings (Preferences Only)"]

    CFG --- ENV & APP & SYS & MOD & RUN & USR
```

- **`G01-CONFIG-02` — Validation, Security & Environments (`MUST`):** تُفحص الإعدادات الحرجة قبل الاستخدام (النوع، الإلزام، النطاقات، القيم المسموحة)، ولا يُسمح بفشل صامت ينتج سلوكًا غير آمن. تُعزل الأسرار عن الكود، وعن حزم الفرونت إند، وعن السجلات والأخطاء. تدعم المشاريع بيئات: `Development`, `Testing`, `Staging` (عند الحاجة فقط), و`Production`.

---

## 13. G01.07 — Security Standards

### 13.1 Core Principles & Defense in Depth

الأمن مسؤولية معمارية مشتركة عبر جميع الطبقات، وليس محصورًا في `Security Manager`:
- **Least Privilege**، **Deny by Default**، **Defense in Depth**، **Secure Defaults**، **Fail Secure**، **Data Minimization**، **Trust Boundary Validation**، و**Separation of Duties** (`Authentication` ≠ `Authorization` ≠ `Business Rules` ≠ `Resource Ownership`).

### 13.2 Diagram 05 — Defense in Depth

```mermaid
flowchart LR
    UI["Frontend Layer (XSS Safety, UI Awareness — Not Authority)"]
    TR["Transport & HTTP Boundary (HTTPS, Headers, Size/Content Limits, CORS ≠ Auth)"]
    API["API Engine Layer (Early Security, AuthN, Route AuthZ, Rate/Concurrency, Schema Validation)"]
    BIZ["Module & Business Layer (Record/Object AuthZ, Tenant Scope, Business Rules)"]
    DB["Database Layer (Parameterized SQL, Allowlisted Identifiers, Least-Privilege DB Role, Constraints)"]

    UI --> TR --> API --> BIZ --> DB
```

### 13.3 Layer Security Rules (`G01-SEC-01` – `G01-SEC-08`)

1. **`G01-SEC-01` — Frontend Security (`MUST`):** منع `XSS` وعدم حقن HTML غير محمي، تقليل البيانات الحساسة محليًا، وعدم اعتبار إخفاء عناصر الواجهة أو حواجز `React Router` إنفاذًا أمنيًا (`FE Master §28.3`). تُحدد آلية حفظ الرموز (`Tokens`) في مجموعات المصادقة والتخزين (`G12`, `G13`, `G18`).
2. **`G01-SEC-02` — HTTP & Transport Security (`MUST`):** إلزامية `HTTPS` في الإنتاج، ترويسات الأمن، حدود حجم الطلب ونوع المحتوى، وعي `Trusted Proxy`، وإدارة المهل والاتصال؛ مع التوضيح أن `CORS` آلية متصفح وليست بديلًا عن المصادقة أو الصلاحيات (`G08`).
3. **`G01-SEC-03` — Authentication & Authorization (`MUST` / `PENDING`):** المصادقة تثبت الهوية الموثوقة (تُحدد آلية JWT/Session/Refresh لاحقًا)، والصلاحيات تحسم السماح على مستوى المسار والعملية والكائن/السجل والنطاق (`Resource/Object-Level & Tenant Scope` داخل الباك إند وقاعدة البيانات — `BE Report §9 L384–L385`).
4. **`G01-SEC-04` — Input Validation vs Business Validation (`MUST`):** فحص البنية والنوع والتنسيق والنطاق والحدود عند المداخل؛ مع التمييز أن الطلب الصالح بنيويًا لا يعني بالضرورة أنه مصرح به أو صالح تجاريًا.
5. **`G01-SEC-05` — Output & Database Security (`MUST`):** استبعاد الحقول الحساسة في الاستجابات، تجنب التعقيم التدميري الأعمى، ترميز المخرجات حسب السياق، حماية تفاصيل الأخطاء، `Parameterized SQL` مع `Allowlist` للمعرفات الديناميكية، صلاحيات قاعدة بيانات مقيدة، ومنع أي وصول مباشر للفرونت إند إلى PostgreSQL.
6. **`G01-SEC-06` — Passwords, Secrets & Encryption (`MUST`):** تجزئة كلمات المرور بخوارزمية مخصصة (`Password Hashing`) لا بالتشفير القابل للعكس ولا بالنص الصريح، منع حفظ الأسرار في Git أو حزم الفرونت إند أو السجلات، تشفير البيانات أثناء النقل، وتقييم التشفير عند السكون وفق حساسية البيانات ونموذج التهديد دون اختراع خوارزميات تشفير مخصصة.
7. **`G01-SEC-07` — Abuse Protection, Security Logging & Dependencies (`MUST` / `SHOULD`):** حماية الموارد (`Rate Limiting`, `Size Limits`, `Concurrency`, `Timeouts` بحدود تقاس لاحقًا لا تخمّن)، تسجيل أحداث الأمن الحرجة دون كشف الأسرار أو المحتوى الحساس، ومراجعة ثغرات الحزم الخارجية وفق أثرها الفعلي.
8. **`G01-SEC-08` — Security Acceptance (`MUST`):** تحدد كل مجموعة تصميمية حدود الثقة (`Trust Boundaries`)، البيانات الحساسة، مخاطر الوصول وإساءة الاستخدام، واختبارات القبول الأمنية المناسبة لمسؤوليتها فقط.

---

## 14. G01.08 — Error Handling Standards

### 14.1 Error Classification & Ownership (`G01-ERR-01`)

| Category | Description | Notes |
|---|---|---|
| `Validation Error` | بنية أو قيمة مدخل غير صالحة | فشل متوقع؛ لا يُعاد تلقائيًا |
| `Authentication Error` | فشل التحقق من الهوية | فشل أمني متوقع |
| `Authorization Error` | غياب الصلاحية المطلوبة | فشل أمني متوقع؛ لا يُعاد تلقائيًا |
| `Business Error` | مخالفة قاعدة أعمال | فشل متوقع في طبقة الأعمال/العمليات |
| `Resource Error` | مورد مفقود أو غير متاح | يشمل حالات عدم إتاحة الوظيفة |
| `Conflict Error` | تعارض حالة أو بيانات | مثل تعارض فريد أو تزامن |
| `Database Error` | فشل تفاعل مع قاعدة البيانات | تُعزل تفاصيل SQL عن العميل |
| `Network Error` | فشل اتصال شبكي | قد يخضع لسياسة إعادة محاولة مقيدة |
| `Timeout Error` | تجاوز المهلة الزمنية | لا يعني تلقائيًا تراجع المعاملة الداخلية |
| `System Error` | خطأ برمجي أو داخلي غير متوقع | يُسجل بتفصيل آمن داخليًا |
| `Configuration Error` | إعداد غير صالح أو مفقود | يُمنع الفشل الصامت في الإعدادات الحرجة |
| `Dependency Error` | غياب اعتمادية مطلوبة | يُدار عبر حدود الإتاحة |

> تمثل هذه القائمة **تصنيفات مفاهيمية عامة**، ولا تفرض إنشاء 12 صنف خطأ برمجي منفصل. كما يميز كل مكون بين الأخطاء التي يكتشفها، أو يتعافى منها محليًا، أو يمررها، أو يترجمها، أو يسجلها، دون تكرار المعالجة في كل طبقة.

### 14.2 Diagram 06 — Conceptual Error Handling Flow

```mermaid
flowchart TB
    OCC["Error Occurrence (Expected or Unexpected)"]
    CLS["Error Classification"]
    REC{"Local Recovery Appropriate?"}
    LOC["Recover Locally"]
    PRP["Propagate Across Defined Boundaries"]
    BND["Responsible Error Handling Boundary"]
    MAP["Safe Public Mapping + Diagnostic Logging"]
    RES["Result or Safe Error Response"]

    OCC --> CLS --> REC
    REC -- Yes --> LOC --> RES
    REC -- No --> PRP --> BND --> MAP --> RES
```

### 14.3 Error Details, Retries, Cleanup & Single Response

- **`G01-ERR-02` — Public vs Internal Details (`MUST`):** الاستجابة العامة تقتصر على معرف الخطأ الآمن، رسالة مناسبة، تفاصيل التحقق المسموحة، ومعرف التتبع عند اللزوم؛ بينما تبقى `Stack Traces` وSQL وتفاصيل البنية في السجلات الداخلية المقيدة فقط.
- **`G01-ERR-03` — Exceptions vs Results (`SHOULD`):** استخدام الاستثناءات للحالات الاستثنائية ونماذج النتائج المهيكلة للنتائج المتوقعة عند ملاءمتها دون فرض أسلوب واحد جامد في `G01` ودون استخدام الاستثناءات للتحكم الاعتيادي بالمسار.
- **`G01-ERR-04` — Retries, Cleanup & Single Final HTTP Response (`MUST`):**
  - لا تُعاد محاولة أخطاء التحقق الدائمة أو الصلاحيات أو عمليات الكتابة غير المحمية بـ `Idempotency`.
  - يلتزم مالك كل مورد (`DB Connections`, `Transactions`, `Timers`, `Listeners`, `Permits`) بتنظيفه عند الفشل.
  - يُمنع إرسال أكثر من استجابة HTTP نهائية لنفس الطلب (`Single Final Response Guard` في `G08`)، مع الفصل بين اكتمال التنفيذ وتجهيز الاستجابة وتسليمها والتنظيف النهائي (`BE Report §8, §20.1`).
  - تظل `ErrorContract` وكتالوج الأكواد التفصيلي ومخطط الحالات مؤجلة للتصميم في `G08` وما يتبعه.

---

## 15. G01.09 — Logging & Monitoring Standards

### 15.1 Observability Areas & Diagram 07

تشمل المراقبة أربعة مجالات متكاملة موزعة على مكوناتها المعتمدة دون استحداث خدمة مركزية مستقلة لكل مجال بلا مبرر: `Logging`, `Metrics`, `Tracing`, و`Health Monitoring`.

```mermaid
flowchart LR
    APP["Application & Engine Execution"]
    LOG["Logging (Structured Events & Diagnostics)"]
    MET["Metrics (Numerical Counters & Latency)"]
    TRC["Tracing (Request Correlation & Spans)"]
    HLT["Health Monitoring (Liveness, Readiness, Dependencies)"]

    APP --> LOG & MET & TRC & HLT
```

### 15.2 Logging Levels, Correlation & Metrics

| Level | Conceptual Purpose |
|---|---|
| `TRACE` | تتبع تنفيذي دقيق جدًا |
| `DEBUG` | معلومات التطوير والتشخيص |
| `INFO` | أحداث التشغيل الطبيعية |
| `WARN` | حالات غير معتادة أو مشاكل محتملة |
| `ERROR` | عمليات فاشلة وأخطاء مؤثرة |
| `FATAL` | إخفاقات حرجة تمنع استمرار التشغيل |

*(تُمثّل هذه المستويات نموذجًا مفاهيميًا يُسقط على مكتبة التسجيل المختارة لاحقًا، مع تفضيل `Structured Logging` وربط الأحداث عبر `Request ID` / `Correlation ID` / `Trace Context` دون مضاعفة المعرفات بلا داعٍ، ودون اعتماد `LoggingContract` نهائي في `G01`).*

| Metric Category | Potential Measurements (`Design-Time Selection`) |
|---|---|
| `Requests` | الحجم، المدة الزمنية، معدل الفشل |
| `Errors` | التكرار والتصنيفات |
| `Database` | زمن الاستعلام، سلوك الـ Pool، استغلال الاتصالات |
| `Resources` | استهلاك المعالج والذاكرة |
| `API Engine` | حجم الصف، الطلبات النشطة، سلوك المهل |
| `Modules` | الإتاحة، الجاهزية، الصحة |
| `Security` | محاولات الوصول المرفوضة ومؤشرات إساءة الاستخدام |

- **`G01-OBS-01` — No Invented Targets (`MUST NOT`):** تُقاس الأداءات واقعيًا (`Throughput`, `Latency`, `Concurrency`)؛ ويُحظر اختراع أرقام `RPS` أو `p95`/`p99` أو حدود ذاكرة أو نسب `SLA` في `G01`.
- **`G01-OBS-02` — Privacy, Audit Separation & Health (`MUST`):** يُحظر تسجيل كلمات المرور، الرموز، الأسرار، أو كامل أجسام الطلبات/الاستجابات تلقائيًا. يجب الفصل بين **السجلات التشغيلية (`Operational Logs`)** و**سجلات التدقيق التجاري (`Business Audit Logs`)** من حيث الملكية والسلامة والاحتفاظ. كما يجب التمييز بين `Liveness` و`Readiness` وصحة الاعتماديات وإتاحة الموديولات؛ ويُراعى ألا تسبب آليات التشخيص غير الحرجة حملًا مفرطًا (`High Cardinality` / `I/O`) أو سقوط التطبيق دون سياسة مبررة. وتُحدد فترات الاحتفاظ (`Retention`) لاحقًا.

---

## 16. G01.10 — Testing Standards

### 16.1 Testing Categories & Diagram 08

| Category | Objective | Scope & Tooling Note |
|---|---|---|
| `Unit Testing` | التحقق من المنطق المعزول والحتمي | `Vitest` (مقترح)؛ دون اعتماد على DB إنتاجية أو شبكة |
| `Integration Testing` | التحقق من تفاعل المكونات والموديولات والـ DB | بيئة PostgreSQL اختبارية حقيقية؛ دون بيانات إنتاج |
| `Contract Testing` | التحقق من توافق المدخلات والمخرجات والأخطاء | يستهدف العقود المعتمدة لا التفاصيل الداخلية |
| `System Testing` | التحقق من سلوك النظام المتكامل | تغطية المسارات عبر الطبقات |
| `End-to-End Testing` | التحقق من تدفقات المستخدم والتشغيل الحرجة | `Playwright` (مقترح) للسيناريوهات المختارة |
| `Security Testing` | التحقق من الضوابط الأمنية وحدود الثقة | يتناسب مع حدود الثقة الفعلية |
| `Performance Testing` | قياس الأداء والتزامن والصفوف تحت الحمل | بناءً على قياسات واقعية لا أرقام مخترعة |
| `Regression Testing` | منع عودة الأعطال المصححة | اختبار يثبت العطل الأصلي ويؤكد الإصلاح |

*(لا تفرض هذه التصنيفات إنشاء 8 مشاريع اختبار مستقلة لكل مكون؛ بل تُطبق بتناسب مع تعقيد المكون وأثره).*

```mermaid
graph BT
    U["Fast Unit Tests (Broad Coverage)"]
    IC["Focused Integration & Contract Tests"]
    SYS["System-Level Verification"]
    E2E["Selected Critical End-to-End Workflows"]
    CC["Cross-Cutting: Security & Performance Testing"]

    U --> IC --> SYS --> E2E
    CC -.-> U & IC & SYS & E2E
```

### 16.2 Layer, Failure, Data & Acceptance Rules

- **`G01-TEST-01` — Layer Testing (`SHOULD` / `PENDING`):** تغطي اختبارات الـ Backend API (`Supertest` مقترح) الطلبات الصالحة وغير الصالحة، المصادقة، الصلاحيات، أخطاء الأعمال، المهل، وحماية الطلبات؛ وتغطي اختبارات الواجهة (`React Testing Library` مقترح) العرض، التفاعل، التحقق، حالات التحميل والخطأ، وإمكانية الوصول مع التركيز على السلوك المرئي لا التفاصيل الداخلية.
- **`G01-TEST-02` — Failure, Boundary & Test Data (`SHOULD`):** اختبار الإخفاقات ذات الصلة فقط (المدخلات، غياب الاعتمادية، فشل القاعدة/الشبكة، المهل، الإلغاء، تنظيف الموارد) والقيم الحدية المعنوية؛ باستخدام بيانات اختبار مضبوطة ومعزولة وقابلة للتكرار (`Fixtures`/`Factories`) دون بناء منصة بيانات اختبار معقدة مبكرًا، وبآليات انتظار متزامنة حتمية لا بتأخيرات زمنية عشوائية (`Arbitrary Sleeps`).
- **`G01-TEST-03` — Coverage & Regression (`MUST` / `SHOULD`):** نسبة التغطية مؤشر مساند وليست إثبات صحة؛ ويُمنع الإبقاء على اختبارات متقادمة لا تعكس السلوك المعتمد.
- **`G01-TEST-04` — Component Definition of Done (`MUST`):** يُعد المكون مكتملًا عند تحقق المعايير الملائمة له: تنفيذ المسؤوليات، احترام العقود، الالتزام بالمعايير، تكامل الاعتماديات، التحقق من المدخلات والمخرجات والأخطاء، نجاح الاختبارات المطلوبة، استيفاء متطلبات الأمن، إدارة الموارد، اكتمال التوثيق، وخلوه من عوائق الاستخدام الآمن.
- **`G01-TEST-05` — Group-Level Acceptance (`MUST`):** تكتمل المجموعة تقنيًا عند تغطية نطاقها، وتكامل تصاميم مكوناتها، واتساق مسؤولياتها واعتمادياتها وعقودها وأمنها وسلوك فشلها واختباراتها، وحسم القرارات الحاجبة أو عزلها صراحةً، **وموافقة صاحب المشروع** (فاكتمال المسودة لا يساوي الاعتماد النهائي).

---

## 17. Cross-Cutting Responsibility Matrix

| Responsibility | Primary Design Location |
|---|---|
| General Engineering Standards | `G01` |
| File and Project Structure | `G02` |
| Backend Shared Types and Utilities | `G03` |
| Backend Configuration | `G04` |
| Database Connectivity and Transactions | `G05` |
| Backend Module Boundaries | `G06` |
| Backend Module Dependencies and Availability | `G07` |
| Backend API Processing | `G08` |
| Backend Composition and Lifecycle | `G09` |
| Frontend Shared Resources | `G10` |
| Frontend Configuration | `G11` |
| Frontend Storage | `G12` |
| Frontend Request and Response Processing | `G13` |
| Realtime Communication | `G14` |
| Visual Identity | `G15` |
| UI Foundation | `G16` |
| Shared UI Components | `G17` |
| Application Core Services | `G18` |
| Frontend Module Boundaries | `G19` |
| Frontend Module Dependencies | `G20` |
| Routing and Providers | `G21` |
| Application Shell | `G22` |
| Frontend Composition and Lifecycle | `G23` |
| Cross-System Compatibility | `G24` |
| Final Design Verification | `G25` |

---

## 18. Deferred Technical Decisions

تبقى القرارات التفصيلية التالية مؤجلةً ولا تُحسم في `G01`:

| Decision | Responsible Work Group |
|---|---|
| Final database connection API | `G05` |
| Connection pool configuration | `G05` |
| Transaction API | `G05` |
| Migration Runner | `G05` |
| Database locking and isolation | `G05` and affected modules |
| Backend Configuration Schema | `G04` and `G08` |
| Backend Module Manifest | `G06` and `G07` |
| Backend Capability Contracts | `G07` and `G24` |
| Backend Request and Response Contracts | `G08` |
| Backend Error Contracts | `G08` |
| Authentication implementation | `G08`, `G13`, `G18`, and `G24` |
| Authorization implementation | `G08`, `G18`, and affected modules |
| Execution Context | `G08` |
| Request Runtime | `G08` |
| GatewayStatus | `G08` |
| Rate and Concurrency Limits | `G08` and `G13` |
| Admission Algorithms | `G08` and `G13` where applicable |
| Timeout Policies | `G08` and `G13` |
| Cancellation Policies | `G08` and `G13` |
| Retry Policies | `G08` and `G13` where applicable |
| Idempotency Design | `G08` and affected data/business boundaries |
| Logging Implementation | Relevant owning systems |
| Frontend Storage Contracts | `G12` |
| Frontend API Engine Contracts | `G13` |
| Realtime Protocol | `G14` and `G24` |
| Visual Identity Tokens | `G15` |
| UI Foundation Contracts | `G16` |
| Shared Component Properties | `G17` |
| Application Core Services Contracts | `G18` |
| Frontend Module Contracts | `G19` and `G20` |
| Routing Contracts | `G21` |
| Application Shell State | `G22` |
| Frontend Lifecycle Contracts | `G23` |
| Cross-System Contract Compatibility | `G24` |
| Token Refresh Mechanism | `G08`, `G13`, `G18`, and `G24` |
| Pagination, Sorting and Filtering Schemas | `G08`, `G13`, and `G24` |
| Availability Synchronization | `G07`, `G20`, and `G24` |
| Production Performance Targets | Relevant designs and `Validation & Deployment` |
| Deployment Topology | `Implementation` and `Validation & Deployment` |

---

## 19. Technology Approval Matrix

| Technology / Decision | Classification | Current Status | Notes / Owner Action Required |
|---|---|---|---|
| `Node.js`, `TypeScript` (BE), `Express.js` (Adapter), `PostgreSQL`, `Raw SQL` | Existing Approved Technology | `Approved (Baseline)` | مثبتة في `BE Report` |
| `React` (UI Library) | `Architecture Baseline` | `Architecture Baseline` | مثبت في `FE Master` |
| `Vite` (Build Tool) | `Proposed Technology` | `Pending Owner Approval` | ورد كمقترح بناء في `FE Master §29.1` ولم يُعتمد مستقلًا بعد |
| `React State` & `React Context` | `Architecture Baseline` / `Proposed Usage` | `Architecture Baseline` (primitives) / `Pending Owner Approval` (Provider scope in `G21`) | آليات React الأصلية مع حصر نطاق `Context` في `G21` |
| `No ORM` / `No Premature Microservices/K8s/Broker` | `Prohibited Technology` | `Architecture Baseline` | إلزام معماري (`BE Report §1–§2`, `FE Master §36`) |
| `Frontend TypeScript Unification` | `Proposed Technology` | `Pending Owner Approval` | يتطلب حسمًا رسميًا مقابل خط الأساس `JS + JSX + JSDoc` (`FE Master §29.1`) وتمييزه عن إشارات `TS` في تصميم محرك الـ API (`FE Master §37.1`)؛ يؤثر مباشرةً على `G10`–`G23` |
| `node-postgres (pg)` | `Proposed Technology` | `Pending Owner Approval` | متوافق مع Raw SQL؛ صُممت عقوده في `G05` |
| `Zod` (BE & FE Runtime Validation) | `Proposed Technology` | `Pending Owner Approval` | لا يستبدل قواعد الأعمال أو الصلاحيات |
| `TanStack Query` | `Conditional Technology` | `Pending Owner Approval` | مشروط بعدم تكرار مسؤوليات `Frontend API Engine` (`G13`, `G18`) |
| `React Router` (Selection & Details) | `Proposed Technology` | `Pending Owner Approval` | يُفصل تصميمه في `G21` |
| `CSS Modules` & `CSS Variables` | `Proposed Technology` | `Pending Owner Approval` | يتكامل مع `G15`–`G17` و`G22` |
| `npm`, `ESLint`, `Prettier`, `EditorConfig` | `Proposed Technology` | `Pending Owner Approval` | تُوصّف اتفاقياتها في `G02` وتُنشأ ملفات تهيئتها الفعلية في مرحلة `Implementation` (`F05`) |
| `Vitest`, `Supertest`, `React Testing Library`, `Playwright` | Proposed Testing Stack | `PENDING Owner Approval` | أدوات الاختبار المقترحة لكل طبقة |
| `Docker`, `Docker Compose` | Proposed Infrastructure Tooling | `PENDING Owner Approval` | تُعدّ ملفاتها عند جاهزية بيئة التنفيذ |
| Exact Package & Runtime Versions | Deferred Technical Selection | `Deferred to Implementation Env` | تُحدد عند تهيئة بيئة التنفيذ المعتمدة |

---

## 20. Architecture Compatibility Review

| Architectural Area | Alignment Status | Observations & Conflict Management |
|---|---|---|
| Backend Modular Monolith & 4-Zone Structure | **Aligned** | تحفظ `G01` استقلالية `Core`, `Infrastructure`, `Modules`, و`Shared` (`BE Report §3`). |
| Backend API Engine & Express Isolation | **Aligned** | يُحصر `Express` داخل `HTTP Adapter`، وتحفظ العقود التسعة و`Runtime` و`Completion`. |
| Raw SQL & No-ORM | **Aligned** | محظور إدخال أي ORM؛ `pg` مقترح فقط كـ Driver. |
| Frontend Modular Architecture & 27-Component API Engine | **Aligned** | تحفظ `G01` `Identifier` (23), `Foundation` (11), `Library` (33), و`V2` deferrals (`FE Master §25.11, §36`). |
| **Frontend Language (`JS+JSX+JSDoc` vs `TypeScript`)** | **Conflict / Pending Decision** | يحدد `FE Master §29.1` لغة `JS+JSX+JSDoc` مقابل مقترح توحيد `TypeScript`. حُفظ الأساس المعماري كما هو، ووُسم المقترح `PENDING Owner Approval` ليُحسم قبل `G02` و`G10`–`G23`. |
| **TanStack Query vs Frontend API Engine** | **Conditional / Pending Boundary** | يجب ألا ينافس `TanStack Query` محرك الـ API في التنفيذ/الإعادة/الإلغاء/الترويسات؛ أُحيل ترسيم الحد الدقيق إلى `G13` و`G18`. |

---

## 21. Engineering Compliance Checklist

تُستخدم القائمة التالية عند مراجعة أي مجموعة تصميمية (`G02`–`G25`):

- [ ] الالتزام بهرمية القرارات المعمارية وعدم تعديل خط الأساس صمتًا.
- [ ] استخدام التقنيات المعتمدة فقط، وتمييز المقترحات غير المعتمدة بـ `PENDING`.
- [ ] احترام حدود الطبقات واتجاهات الاعتماديات ومنع الدورات التعريفية.
- [ ] فصل العقود عن التنفيذ، وفصل مالك القيمة عن حافظ الحالة.
- [ ] الالتزام بقواعد التسمية وجودة الأنواع (`TypeScript Strict` / `Runtime Validation`).
- [ ] حصر SQL داخل `Data Gateway` المملوك للموديول باستخدام `Parameterized Queries` و`Allowlist` للمعرفات الديناميكية.
- [ ] تحديد حدود الثقة، الصلاحيات على مستوى المورد، وحماية الأسرار والسجلات.
- [ ] توثيق مسارات الفشل والتنظيف ومنع الاستجابة المكررة.
- [ ] تحديد اختبارات القبول المتناسبة مع مسؤولية المجموعة دون إغراق غير مبرر.

---

## 22. Group G01 Acceptance Criteria

### 22.1 Technical Design Acceptance Dimensions (`F07`)

لا يُعلن أي مستند تصميم تقني «جاهزًا للتنفيذ» لمجرد اكتمال عناوينه، بل يُميّز صراحةً بين خمس درجات مستقلة:
1. **Documentation Completeness:** وجود جميع الأقسام والمخططات المطلوبة.
2. **Technical Design Completeness:** تعريف العقود والخوارزميات والملكية ودلالات الفشل كاملةً.
3. **Cross-Group Consistency:** تطابق العقود وحدود الملكية مع المجموعات السابقة واللاحقة.
4. **Implementation Readiness:** قدرة وكيل البرمجة على التنفيذ دون اختراع سلوك تقني جوهري.
5. **Implementation Validation:** ترجمة الكود الفعلي وتشغيل الاختبارات (تبقى `NOT EXECUTED` طوال مرحلة التصميم التقني).

### 22.2 Group G01 Checklist
1. وجود الوثيقة في المسار الصحيح (`docs/technical-design/G01_Technology_And_Engineering_Standards.md`).
2. تغطية شاملة للأقسام العشرة (`G01.01` – `G01.10`).
3. الارتكاز الكامل على الوثيقتين المعماريتين الأصليتين.
4. حفظ جميع القرارات المعمارية المعتمدة دون مساس.
5. تمييز المقترحات والقرارات المعلقة بوضوح (`PENDING`).
6. إسناد القرارات المؤجلة إلى المجموعات التصميمية المختصة (`G02`–`G25`).
7. عدم تداخل المسؤوليات أو اختراع مكونات جديدة.
8. عملية المعايير وقابليتها للتطبيق في التصميم والتنفيذ.
9. تغطية الأمن والاعتمادية والاختبارات.
10. تجنب التعقيد الهندسي غير الضروري (`Anti-Overengineering`).
11. وضوح القراءة والاتساق الداخلي.
12. تضمين الرسوم الهندسية الثمانية المطلوبة بوضوح.
13. قابلية إحالة المجموعات اللاحقة إلى `G01` دون تكرار محتواها.
14. خلو المستودع من أي ملفات غير مصرح بها أو كود إنتاجي أو حزم مثبتة.
15. جاهزية الوثيقة لمراجعة واعتماد صاحب المشروع.

---

## 23. Relevant Future Design Groups

تعتمد المجموعات التصميمية اللاحقة (`G02`–`G25`) على `G01` كمرجع حاكم:
- **`G02` (Project Structure & Development Conventions):** يترجم معايير `G01.01` و`G01.03` إلى هيكل مجلدات واتفاقيات استيراد وتوصيف لقواعد أدوات الجودة، بينما تُنشأ ملفات التهيئة الفعلية (`ESLint`, `Prettier`, `tsconfig`, `Docker`, `CI/CD`) في مرحلة التنفيذ (`Stage 03 — Implementation`) (`F05`).
- **`G03`–`G09` (Backend Design):** تطبق قواعد `Node/TS/Express-Adapter/PostgreSQL/Raw-SQL/Security/Errors/Observability` على تفاصيل المكونات والعقود.
- **`G10`–`G23` (Frontend Design):** تطبق قواعد `React/Vite/State/Storage/API Engine/Security/Testing` مع احترام حالة `JS vs TS` وحدود `TanStack Query`.
- **`G24`–`G25` (Integration & Final Review):** تتحقق من توافق العقود العابرة للطرفين ومطابقة التصميم الشامل لمعايير `G01`.

---

## 24. Document Status and Next Step

- **Document Status:** `Draft — Pending Owner Approval`
- **Next Proposed Work Group:** `G02 — Project Structure & Development Conventions` *(لا يبدأ العمل في `G02` تلقائيًا إلا بعد مراجعة واعتماد هذا المستند وتوجيه صاحب المشروع)*.
