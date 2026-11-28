# Backend Technical Inventory — Grouped V1.0

> **ملاحظة حوكمة:** هذا الملف هو **الحصر الهندسي المُستكمل والمُتحقق منه** لجانب الباك إند. لا يُعد اعتمادًا لتصميم تقني تفصيلي جديد ولا بديلًا عن ملفات التصميم التقني لكل مجموعة، ولا يُنشئ قرارات معمارية غير موجودة في الوثيقة المرجعية. تصنيفا **Design Complexity** و**Required Design Level** هما **تصنيفان تنظيميان فقط** لتخطيط العمل المستقبلي.

## 1. Document Information

| Field | Value |
|---|---|
| Document Title | Backend Technical Inventory — Grouped V1.0 |
| Document Role | Complete & Audited Technical Inventory (Pre-Detailed Design Stage) |
| Total Groups | 50 (`BE-G001` – `BE-G050`) |
| Total Items | 124 (`BE-C001` – `BE-C124`) |
| Max Group Size | 6 items (`BE-G037`) |
| Upstream Intermediate File Note | `Technical_Inventory_V1.md` غير موجود داخل مساحة العمل الحالية؛ تم إجراء التحقق والمطابقة مباشرة بين الوثيقة المعمارية الأصلية وملف الحصر المجمّع الحالي. |
| Organizational Classifications Notice | حقلا `Design Complexity` و`Required Design Level` تصنيفان تنظيميان فقط ولا يمثلان قرارات معمارية أو التزامات تنفيذية. |

## 2. Architecture Source

| Field | Value |
|---|---|
| Primary Exclusive Source | `Final_Backend_Architecture_Report_Updated.md` (1,541 lines) |
| Source Version | 1.0 — Architectural Baseline + Distributed-Readiness Proposal + Module Dependencies Update |
| Source Status | تصميم معماري قبل التنفيذ؛ لا يمثل كودًا إنتاجيًا أو ضمان أداء مثبتًا. تحديث الاعتماديات تصميم مقترح، لا تنفيذ مثبت. |
| Target Tech Stack in Source | Node.js، TypeScript، Express Adapter، PostgreSQL، Raw SQL |
| Architectural Pattern | Modular Monolith قابل للتطور تدريجيًا إلى Distributed-Ready Modular Monolith |
| Source Integrity Rule | الوثيقة المعمارية ثابتة المرجع ولم يتم تعديل أي حرف أو سطر فيها. |

## 3. Inventory Summary

### 3.1 Scope Breakdown
| Scope Category | Groups | Items | Item Range |
|---|---:|---:|---|
| V1 Active Architecture Scope (incl. Approved, Proposed, Partially Approved, Unresolved) | 47 | 116 | `BE-C001` – `BE-C116` (`BE-G001` – `BE-G047`) |
| Future Evolution / Distributed Readiness Reference (`A01`–`A08`) | 3 | 8 | `BE-C117` – `BE-C124` (`BE-G048` – `BE-G050`) |
| **Total** | **50** | **124** | **`BE-C001` – `BE-C124`** |

### 3.2 Counts by Component Type
| Component Type | Count |
|---|---:|
| Functional Component | 48 |
| Module Template | 25 |
| Design Unit | 16 |
| Contract | 13 |
| Deferred Item | 8 |
| Composition Unit | 5 |
| Data Structure | 5 |
| Configuration | 1 |
| Interface | 1 |
| Testing Unit | 1 |
| Utility | 1 |

### 3.3 Counts by Architecture Status
| Architecture Status | Count |
|---|---:|
| Partially Approved | 53 |
| Approved | 41 |
| Proposed | 16 |
| Future Evolution | 8 |
| Unresolved | 6 |

### 3.4 Counts by Required Design Level (Organizational Only)
| Required Design Level | Count |
|---|---:|
| Standard Technical Design | 54 |
| Full Technical Design | 40 |
| Basic Specification | 16 |
| Reference Only | 8 |
| Pending Decision | 6 |

## 4. Classification Rules

### 4.1 Component Types (Taxonomy)
- `Functional Component`: مكون وظيفي في `Module Manager` (9) أو `API Engine` (39: 14 Inbound + 11 Outbound + 14 Shared شاملة Lifecycle Manager المحسوب مرة واحدة).
- `Composition Unit`: وحدات التجميع والتركيب (`main.ts`, `Application Bootstrap`, `Gateway`, `Gateway Factory`, `Gateway Bootstrap`).
- `Design Unit`: وحدات تصميم تشغيلية أو تنظيمية مسؤولة عن تنسيق أو نقل أو تخزين أو بنية قاعدة البيانات أو مزوّدين.
- `Contract`: العقود الأساسية التسعة (`BE-C063`–`BE-C071`) + العقود العابرة للأنظمة (`BE-C106`, `BE-C110`, `BE-C111`, `BE-C112`).
- `Interface`: واجهة حقن مجردة (`BE-C108` `Availability Reader`).
- `Data Structure`: هياكل البيانات والأنواع التصميمية (`BE-C058` `Request Runtime`, `BE-C072` `ExecutionContext`, `BE-C073` `GatewayStatus`, `BE-C105` `Shared Types`, `BE-C109` `Availability Snapshot`).
- `Configuration`: تكوين التطبيق العام (`BE-C003` `Core Configuration`).
- `Utility`: الأدوات المساعدة المشتركة (`BE-C107` `Shared Utils`).
- `Module Template`: أجزاء القالب القياسي الـ 25 للموديول (`BE-C080`–`BE-C104`) — تُحسب مرة واحدة كقالب لا مضروبة في أمثلة البزنس (`customers`, `accounting`, `inventory`, `employees`).
- `Testing Unit`: معمارية الاختبارات (`BE-C116`).
- `Deferred Item`: عناصر الجاهزية الموزعة المؤجلة للتطور المستقبلي (`BE-C117`–`BE-C124`).
- *(الأنواع الأخرى ضمن التصنيف الموحد — `UI Component`, `Hook`, `Organizational File`, `Pending Decision` — عددها 0 في الباك إند).*

### 4.2 Architecture Status & Design Level Rules
- `Approved`: معتمد صراحةً في الوثيقة المرجعية كجزء من Baseline V1 دون نقاط معلقة تحول دون شكله العام.
- `Proposed`: موصوف صراحةً في الوثيقة باعتباره تصميمًا مقترحًا في تحديث الاعتماديات أو الجاهزية المحلية (L4 و§19 و§21.4).
- `Partially Approved`: دوره المعماري العام معتمد، ولكن تفاصيله التنفيذية أو عقوده النهائية أو قيمه التشغيلية مذكورة صراحةً باعتبارها غير محسومة أو مقترحة في §4/§14/§19/§21.
- `Unresolved`: مسجل صراحةً كقرار معلق أو غير محسوم في الوثيقة (مثل `ExecutionContext`, `GatewayStatus`, `Migration Runner`, `IdempotencyStore`, `Authentication/Authorization Providers`).
- `Future Evolution`: مرجع تطور مستقبلي غير مفروض للتنفيذ في V1 (`A01`–`A08`).
- أي حقل لم يرد نص صريح به في الوثيقة يُسجل حرفيًا: `Unspecified in Architecture`.
- مستويات التصميم (`Full Technical Design`, `Standard Technical Design`, `Basic Specification`, `Reference Only`, `Pending Decision`) ودرجات التعقيد (`Low`, `Medium`, `High`, `Very High`, `N/A — Reference Only`, `N/A — Pending Decision`) تصنيفات تنظيمية فقط.

### 4.3 Original Counting Boundaries (Preserved Verbatim)
- Backend API Engine: 39 functional components (14 Inbound + 11 Outbound + 14 Shared)، ويُحسب `Lifecycle Manager` (`BE-C051`) مرة واحدة رغم وجوده الفعلي في `core/lifecycle/`.
- العقود الأساسية التسعة تبقى تسعة (`BE-C063`–`BE-C071`)؛ `ExecutionContext` (`BE-C072`) و`GatewayStatus` (`BE-C073`) أنواع تصميم إضافية وليست عقودًا أساسية جديدة.
- عناصر قالب الموديول تُحسب مرة واحدة (`BE-C080`–`BE-C104`)، لا مضروبة في موديولات الأمثلة؛ ومجلدات الاختبار الفرعية وملفات `index.ts` التفصيلية تُغطى ضمن `Internal Coverage`.
- مسؤوليات قاعدة البيانات والجاهزية المستقبلية لا تعني وجود تنفيذ نهائي معتمد؛ البنود المؤجلة ليست مهام تنفيذ لـ V1.
- التجميع تنظيمي وليس ترتيب تنفيذ معتمدًا (الترتيب الفعلي يتحدد بعد خريطة الاعتماديات).

## 5. Groups Index

| Group ID | Group | Items | Status | Component IDs |
|---|---|---:|---|---|
| BE-G001 | Application Core | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C001`, `BE-C002`, `BE-C003` |
| BE-G002 | Module Registration & Capabilities | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C004`, `BE-C005`, `BE-C006` |
| BE-G003 | Dependency Resolution | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C007`, `BE-C008`, `BE-C009` |
| BE-G004 | Availability & Module Coordination | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C010`, `BE-C011`, `BE-C012` |
| BE-G005 | Request Reception & Identification | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C013`, `BE-C014` |
| BE-G006 | Parsing & Validation | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C015`, `BE-C016` |
| BE-G007 | Security & Access | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C017`, `BE-C018`, `BE-C019` |
| BE-G008 | Rate Limiting | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C020` |
| BE-G009 | Execution Admission | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C021`, `BE-C022`, `BE-C023` |
| BE-G010 | Routing & Dispatch | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C024`, `BE-C025`, `BE-C026` |
| BE-G011 | Response Reception & Validation | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C027`, `BE-C028` |
| BE-G012 | Error Handling | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C029` |
| BE-G013 | Response Preparation | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C030`, `BE-C031`, `BE-C032` |
| BE-G014 | HTTP Status & Headers | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C033`, `BE-C034` |
| BE-G015 | Serialization & Delivery | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C035`, `BE-C036`, `BE-C037` |
| BE-G016 | Configuration & Policy | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C038`, `BE-C039` |
| BE-G017 | Request Registry | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C040` |
| BE-G018 | Performance & Adaptation | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C041`, `BE-C042` |
| BE-G019 | Logging & Tracing | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C043`, `BE-C049` |
| BE-G020 | Timeout & Cancellation | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C044`, `BE-C045` |
| BE-G021 | Circuit Breaker | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C046` |
| BE-G022 | Idempotency | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C047` |
| BE-G023 | Health & Resources | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C048`, `BE-C050` |
| BE-G024 | Gateway Lifecycle & Composition | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C051`, `BE-C052`, `BE-C053`, `BE-C054` |
| BE-G025 | Request & Response Orchestration | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C055`, `BE-C056` |
| BE-G026 | Completion Coordination | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C057` |
| BE-G027 | Runtime & Store | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C058`, `BE-C059` |
| BE-G028 | HTTP Transport | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C060`, `BE-C061`, `BE-C062` |
| BE-G029 | Gateway & Route Contracts | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C063`, `BE-C064`, `BE-C073` |
| BE-G030 | Request & Response Contracts | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C065`, `BE-C066`, `BE-C067` |
| BE-G031 | Security Contracts | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C068`, `BE-C069`, `BE-C072` |
| BE-G032 | Policy & Transport Contracts | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C070`, `BE-C071` |
| BE-G033 | Database Connections & Queries | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C074`, `BE-C075` |
| BE-G034 | Database Transactions | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C076` |
| BE-G035 | Database Lifecycle & Migrations | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C077`, `BE-C078`, `BE-C079` |
| BE-G036 | Module API & Operations | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C080`, `BE-C081`, `BE-C082` |
| BE-G037 | Module Business Layer | 6 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C083`, `BE-C084`, `BE-C085`, `BE-C086`, `BE-C087`, `BE-C088` |
| BE-G038 | Module Persistence | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C089`, `BE-C090`, `BE-C091`, `BE-C092` |
| BE-G039 | Module Integration Boundary | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C093`, `BE-C094`, `BE-C095` |
| BE-G040 | Module Dependency Definitions | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C096`, `BE-C097`, `BE-C098`, `BE-C099` |
| BE-G041 | Module Availability State | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C100`, `BE-C101` |
| BE-G042 | Module Configuration & Definition | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C102`, `BE-C103`, `BE-C104` |
| BE-G043 | Shared Resources | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C105`, `BE-C106`, `BE-C107` |
| BE-G044 | Availability & Capabilities Contracts | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C108`, `BE-C109`, `BE-C110` |
| BE-G045 | Durable / Operational Store Contracts | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C111`, `BE-C112` |
| BE-G046 | Security Providers | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C113`, `BE-C114` |
| BE-G047 | Deployment & Test Architecture | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `BE-C115`, `BE-C116` |
| BE-G048 | Distributed Contracts & Versioning | 3 | مرجع تطور / مؤجل أو معلق | `BE-C117`, `BE-C118`, `BE-C119` |
| BE-G049 | Distributed Context & Events | 3 | مرجع تطور / مؤجل أو معلق | `BE-C120`, `BE-C121`, `BE-C122` |
| BE-G050 | Distributed Failure & Testing | 2 | مرجع تطور / مؤجل أو معلق | `BE-C123`, `BE-C124` |

### 5.1 Audited Group Size & Cohesion Evaluation
| Group ID | Group Name | Items | Evaluation & Decision |
|---|---|---:|---|
| `BE-G009` | Execution Admission | 3 (`BE-C021`, `BE-C022`, `BE-C023`) | **Keep Intact (لا تقسيم):** حجم المجموعة (3 عناصر) ضمن النطاق المثالي (3–5)، والعناصر الثلاثة مرتبطة بعقد تناسق ذري مشترك في §18.1 (L767) و§24 M08 (L1442): `Concurrency Manager` يملك permits، و`Request Scheduler` يملك bounded queue دون permits، و`Admission Controller` ينسق القرار الذري دون تسريب partial acquisition. تفريقها يكسر التحقق من الـ invariants المشتركة. |

## 6. Detailed Groups, Component Responsibilities, Internal Coverage & Source References

### BE-G001 — Application Core (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C001 | main.ts | Composition Unit | Approved | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — §3 (الهيكل النهائي للمشروع) & §4 (تشغيل التطبيق وربط الموديولات), L68–L133 |
| BE-C002 | Application Bootstrap | Composition Unit | Partially Approved | Very High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §3.1, §4 (تشغيل التطبيق), §11, §14 #7, §20.3, L71, L98, L117–L134, L457, L509, L901–L925 |
| BE-C003 | Core Configuration | Configuration | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §3, §3.1, §4, §11, L72, L89–L90, L98, L119, L457 |

#### BE-C001 — main.ts

| Field | Value |
|---|---|
| Component ID | BE-C001 |
| Component Name | main.ts |
| Group ID | BE-G001 |
| Component Type | Composition Unit |
| Architecture Section | §3 Project Structure, §4 Application Bootstrap |
| Architecture Path | `src/main.ts` |
| Responsibility | نقطة بدء التطبيق وتفويض التشغيل إلى `Application Bootstrap` (`core/bootstrap.ts`). |
| Responsibility Boundaries | لا يحتوي على routes، ولا SQL، ولا business rules؛ اتجاه الاستيراد المسموح: `main.ts → core` فقط. |
| Internal Coverage | تفويض تشغيل التطبيق إلى `core/bootstrap.ts` دون منطق تكوين أو نقل HTTP مباشر. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §3 (الهيكل النهائي للمشروع) & §4 (تشغيل التطبيق وربط الموديولات), L68–L133 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### BE-C002 — Application Bootstrap

| Field | Value |
|---|---|
| Component ID | BE-C002 |
| Component Name | Application Bootstrap |
| Group ID | BE-G001 |
| Component Type | Composition Unit |
| Architecture Section | §3 Project Structure, §4 Application Bootstrap, §11 Deployment Profiles, §20.3 Gateway Bootstrap |
| Architecture Path | `src/core/bootstrap.ts` |
| Responsibility | الـ composition root للتطبيق كله: تحميل الـ configuration والتحقق منه، تهيئة database infrastructure، إنشاء API Engine بالاعتماديات، تهيئة Module Manager، تحميل الموديولات وحل الاعتماديات والربط وتوزيع الإتاحة، تهيئة Gateway وتسجيل routes الموديولات، ثم بدء HTTP adapter فقط بعد نجاح التهيئة. |
| Responsibility Boundaries | لا ينفذ use cases أو SQL؛ يختار Deployment Profile عبر configuration خارج الكود دون تكرار bootstraps؛ عند فشل startup يغلق الموارد المنشأة بترتيب عكسي؛ عند shutdown يمنع الطلبات الجديدة ويدير queued/active requests ثم يغلق الموديولات وDB بعد actual settlement أو انتهاء مهلة الإغلاق. |
| Internal Coverage | تسلسل البدء المعتمد (9 خطوات): `main.ts → Application Bootstrap → validate configuration → initialize database → create API Engine → load/register modules → resolve dependencies → bind/initialize → publish availability → initialize gateway → register module APIs/routes → start HTTP adapter`؛ توليد Instance Identity (§10.2, §25.1)؛ إجراءات فشل التشغيل (reverse-order resource cleanup)؛ إجراءات الإغلاق (graceful shutdown policy النهائية ما زالت غير محسومة §14 #7). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §3.1, §4 (تشغيل التطبيق), §11, §14 #7, §20.3, L71, L98, L117–L134, L457, L509, L901–L925 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

#### BE-C003 — Core Configuration

| Field | Value |
|---|---|
| Component ID | BE-C003 |
| Component Name | Core Configuration |
| Group ID | BE-G001 |
| Component Type | Configuration |
| Architecture Section | §3 Project Structure, §4 Application Bootstrap, §11 Deployment Profiles |
| Architecture Path | `src/core/config/` (وملفات البيئة الجذرية `.env`, `.env.example`) |
| Responsibility | توفير إعدادات التطبيق العامة والتحقق منها (validation) وتمريرها لتهيئة Database وAPI Engine وModule Manager واختيار Deployment Profile. |
| Responsibility Boundaries | لا يحتوي على business rules أو SQL؛ يختلف عن Module Config (`modules/<name>/config/`) وعن Configuration Manager الداخلي للـ API Engine (`BE-C038`). |
| Internal Coverage | Application configuration validation؛ اختيار Deployment Profile خارج الكود؛ متغيرات البيئة `.env` و`.env.example`؛ تفاصيل ملفات المجلد الداخلية: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §3, §3.1, §4, §11, L72, L89–L90, L98, L119, L457 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G002 — Module Registration & Capabilities (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C004 | Module Registry | Functional Component | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §4.1 (Module Manager), §14 #8, §19, L136–L144, L510, L790 |
| BE-C005 | Module Registration | Functional Component | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §4.1, §14 #8, §20.3, §21.3, L138–L144, L903–L925, L1281 |
| BE-C006 | Capability Registry | Functional Component | Proposed | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — L4 (حالة التصميم المقترح), §4.1, §5.5, §14 #8, L140, L234, L510 |

#### BE-C004 — Module Registry

| Field | Value |
|---|---|
| Component ID | BE-C004 |
| Component Name | Module Registry |
| Group ID | BE-G002 |
| Component Type | Functional Component |
| Architecture Section | §4.1 Module Manager |
| Architecture Path | `src/core/module-manager/registry/` |
| Responsibility | الاحتفاظ بتعريفات الموديولات المعروفة والمسجلة (`Module Definitions`) بعد تحميلها. |
| Responsibility Boundaries | لا يعالج HTTP، لا ينفذ business logic، ولا يعرف internals كل موديول؛ تفاصيل manifest/registry النهائية ما زالت غير محسومة (§4.1, §14 #8, §19). |
| Internal Coverage | Module Definitions (`id`, `version`, `routes`, `imports`, `exports`, `required configuration`, `dependencies`, `lifecycle hooks` عند الحاجة)؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §4.1 (Module Manager), §14 #8, §19, L136–L144, L510, L790 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C005 — Module Registration

| Field | Value |
|---|---|
| Component ID | BE-C005 |
| Component Name | Module Registration |
| Group ID | BE-G002 |
| Component Type | Functional Component |
| Architecture Section | §4.1 Module Manager, §21.3 Module Registration |
| Architecture Path | `src/core/module-manager/registration/` |
| Responsibility | تحميل تعريفات الموديولات والتحقق من IDs والإصدارات، وجمع routes من `module-name/api` وتسجيلها في Gateway مع `featureId` ثابت وكشف تعارضات الـ routes. |
| Responsibility Boundaries | تعريفات التسجيل ثابتة قبل تحميل التنفيذ؛ لا يملك تنفيذ use cases؛ شكل manifest النهائي ومصدر routes النهائي ما زالا غير محسومين (§4.1, §14 #8, §20.3). |
| Internal Coverage | التحقق من Module IDs وVersions؛ جمع `module-name/api` routes مع `featureId` ثابت؛ إبقاء المسار معروفًا حتى إن كانت الوظيفة غير متاحة؛ كشف route conflicts؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §4.1, §14 #8, §20.3, §21.3, L138–L144, L903–L925, L1281 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C006 — Capability Registry

| Field | Value |
|---|---|
| Component ID | BE-C006 |
| Component Name | Capability Registry |
| Group ID | BE-G002 |
| Component Type | Functional Component |
| Architecture Section | §4.1 Module Manager, §5.5 Integration |
| Architecture Path | `src/core/module-manager/capabilities/` |
| Responsibility | تسجيل الوظائف والإمكانيات (`Capability Definitions`) التي تقدمها الموديولات، وربط `integration/imports` بـ `integration/exports` المصرح بها محليًا بعقود وإصدارات متوافقة. |
| Responsibility Boundaries | رفض المزوّدين المتعارضين وعدم استخدام Service Locator عام؛ عدم السماح بالربط لـ capability غير معلنة أو غير متوافقة في العقد والإصدار. |
| Internal Coverage | Capability Definitions؛ Import and Export Binding المصرح به محليًا عبر DI؛ التحقق من توافق العقود والإصدارات؛ رفض المزوّدين المتعارضين؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4 (حالة التصميم المقترح), §4.1, §5.5, §14 #8, L140, L234, L510 |
| Architecture Status | Proposed |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### BE-G003 — Dependency Resolution (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C007 | Dependency Collector | Functional Component | Proposed | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5.5, L141, L144, L234 |
| BE-C008 | Dependency Validator | Functional Component | Proposed | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §12, L141, L471 |
| BE-C009 | Dependency Resolver | Functional Component | Proposed | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §12, L141, L144, L471 |

#### BE-C007 — Dependency Collector

| Field | Value |
|---|---|
| Component ID | BE-C007 |
| Component Name | Dependency Collector |
| Group ID | BE-G003 |
| Component Type | Functional Component |
| Architecture Section | §4.1 Module Manager, §5.5 Integration |
| Architecture Path | `src/core/module-manager/dependencies/dependency-collector.ts` |
| Responsibility | تجميع تعريفات الاعتماديات (`Dependency Definitions`) من الموديولات عبر مستويات module/feature/workflow/capability/API. |
| Responsibility Boundaries | يجمع التعريفات من مصدر واحد لكل تعريف داخل الموديول؛ يشير الـ route إلى `featureId` بدل نسخ القائمة؛ لا يقرر الإتاحة النهائية. |
| Internal Coverage | تجميع Dependency Definitions على مستويات: module، feature، workflow، capability، API؛ دعم `dependsOn: []` (لا اعتماد إضافي) والقائمة غير الفارغة (تتطلب جميع عناصرها). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5.5, L141, L144, L234 |
| Architecture Status | Proposed |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C008 — Dependency Validator

| Field | Value |
|---|---|
| Component ID | BE-C008 |
| Component Name | Dependency Validator |
| Group ID | BE-G003 |
| Component Type | Functional Component |
| Architecture Section | §4.1 Module Manager, §12 Testing |
| Architecture Path | `src/core/module-manager/dependencies/dependency-validator.ts` |
| Responsibility | التحقق من صحة تعريفات الاعتماديات واكتشاف الاعتماديات غير المعروفة أو المتعارضة ورفض الحلقات الدائرية (`Circular Dependency Validation`) في graph الاعتماديات المطلوبة. |
| Responsibility Boundaries | يفحص صحة الرسم البياني وعقوده قبل النشر؛ لا يعدّل تعريفات الموديول ولا يستبدل فحص الجاهزية وقت التشغيل. |
| Internal Coverage | Circular Dependency Validation (رفض الحلقات في graph المطلوبة)؛ التحقق من وجود الاعتماديات المعلنة؛ التحقق من توافق عقود البدائل. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §12, L141, L471 |
| Architecture Status | Proposed |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C009 — Dependency Resolver

| Field | Value |
|---|---|
| Component ID | BE-C009 |
| Component Name | Dependency Resolver |
| Group ID | BE-G003 |
| Component Type | Functional Component |
| Architecture Section | §4.1 Module Manager |
| Architecture Path | `src/core/module-manager/dependencies/dependency-resolver.ts` |
| Responsibility | حساب الاعتماديات المباشرة والمتسلسلة (`Direct and Transitive Dependencies`) وبناء خريطة الاعتماديات الأمامية والعكسية (`Forward Dependency Graph` و`Reverse Dependency Graph`). |
| Responsibility Boundaries | لا يستخدم globals؛ يحدد المتأثرين عند غياب اعتماد دون تعطيل الوظائف المستقلة ذات القائمة الفارغة؛ الاعتماد الأساسي فقط يعطل الموديول كله. |
| Internal Coverage | Direct and Transitive Dependencies؛ Forward Dependency Graph وReverse Dependency Graph لمعرفة من يعتمد على من؛ رصد الوظائف المستقلة (`dependsOn: []`). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §12, L141, L144, L471 |
| Architecture Status | Proposed |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### BE-G004 — Availability & Module Coordination (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C010 | Availability Manager | Functional Component | Proposed | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §14 #8, §19, L142–L144, L510, L790 |
| BE-C011 | Availability Distributor | Functional Component | Proposed | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5.5, §9, L142, L144, L234, L385 |
| BE-C012 | Module Manager | Functional Component | Partially Approved | Very High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §3.1, §4.1, §14 #8, §19, §20.3, §21.3, L98, L135–L145, L790, L903–L925, L1281–L1285 |

#### BE-C010 — Availability Manager

| Field | Value |
|---|---|
| Component ID | BE-C010 |
| Component Name | Availability Manager |
| Group ID | BE-G004 |
| Component Type | Functional Component |
| Architecture Section | §4.1 Module Manager, §9 Security |
| Architecture Path | `src/core/module-manager/availability/availability-manager.ts` |
| Responsibility | تحديد حالة الإتاحة النهائية لكل موديول ووظيفة، والاحتفاظ بالنتيجة شاملة `Availability Revision` و`available` و`missing/reasons`، والتحقق من `Provider Readiness` بعد initialization. |
| Responsibility Boundaries | تعطيل الجزء المتأثر فقط عند غياب اعتماد أو عدم توافق عقده؛ الاعتماد الأساسي فقط يعطل الموديول كله؛ تأكيد جاهزية المزوّد بعد initialization شرط للنشر النهائي؛ منع التنفيذ أثناء حالة غير مؤكدة. |
| Internal Coverage | حساب Availability Snapshot وAvailability Revision؛ تتبع `available` و`missing/reasons`؛ تأكيد Provider Readiness بعد lifecycle initialization؛ إعادة الفحص عند تغير التكوين أو الجاهزية. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §14 #8, §19, L142–L144, L510, L790 |
| Architecture Status | Proposed |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C011 — Availability Distributor

| Field | Value |
|---|---|
| Component ID | BE-C011 |
| Component Name | Availability Distributor |
| Group ID | BE-G004 |
| Component Type | Functional Component |
| Architecture Section | §4.1 Module Manager, §5.5 Integration |
| Architecture Path | `src/core/module-manager/availability/availability-distributor.ts` |
| Responsibility | نشر وتوزيع `Availability Snapshot` غير القابل للتعديل (`read-only`) إلى الـ Module Availability Stores وتغذية `Availability Reader` في API Engine. |
| Responsibility Boundaries | لا يسمح للموديولات بتعديل نتائج الفحص بنفسها؛ ينشر فقط بعد نجاح تهيئة المزوّدين وعند التحديثات المعتمدة. |
| Internal Coverage | توزيع read-only Availability Snapshots إلى `modules/<name>/integration/state/availability.store.ts`؛ إتاحة القراءة لـ `BE-C108` (`Availability Reader`) و`BE-C110` (`GET /system/capabilities`). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5.5, §9, L142, L144, L234, L385 |
| Architecture Status | Proposed |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C012 — Module Manager

| Field | Value |
|---|---|
| Component ID | BE-C012 |
| Component Name | Module Manager |
| Group ID | BE-G004 |
| Component Type | Functional Component |
| Architecture Section | §3.1 Core, §4.1 Module Manager, §20.3 Gateway Bootstrap |
| Architecture Path | `src/core/module-manager/module-manager.ts` (وحدودها العامة `src/core/module-manager/index.ts`) |
| Responsibility | تنسيق عمل مكونات Module Manager التسعة، وإدارة lifecycle الخاص بالموديولات (initialization/shutdown عند وجود موارد يملكها الموديول)، وإعلان الحدود العامة عبر `index.ts`، وتزويد Application Core بالـ routes و`Availability Reader`. |
| Responsibility Boundaries | لا يعالج HTTP، لا ينفذ business logic، لا يعرف internals كل موديول، ولا يتصل به `gateway.bootstrap.ts` مباشرة (Application Core ينسق بينهما). تفاصيل الواجهات النهائية ومظهر الـ manifest غير محسومة (§19, §21.3). |
| Internal Coverage | تنسيق `BE-C004`..`BE-C011`؛ إدارة module initialization/shutdown؛ `getRoutes()` للـ Application Bootstrap؛ تزويد `Availability Reader`؛ الحدود العامة `index.ts`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §3.1, §4.1, §14 #8, §19, §20.3, §21.3, L98, L135–L145, L790, L903–L925, L1281–L1285 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

### BE-G005 — Request Reception & Identification (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C013 | Request Receiver | Functional Component | Approved | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — §7.4, §16.1, §16.6, §21.1, §22.1 (IN-01), L315, L556, L644, L677, L1190–L1197, L1314 |
| BE-C014 | Request Identifier | Functional Component | Approved | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — §7.4, §16.1, §16.4, §21.1, §22.1 (IN-02), L316, L557, L644, L1199–L1205, L1315 |

#### BE-C013 — Request Receiver

| Field | Value |
|---|---|
| Component ID | BE-C013 |
| Component Name | Request Receiver |
| Group ID | BE-G005 |
| Component Type | Functional Component |
| Architecture Section | §7.4 Inbound, §8 HTTP Flow, §16.1, §16.6, §21.1, §22.1 (IN-01) |
| Architecture Path | `src/infrastructure/api-engine/inbound/reception/request.receiver.ts` |
| Responsibility | فحص جاهزية البوابة (`lifecycle.getStatus() === "Running"`) ورفض الطلب عند عدم الجاهزية، وتسجيل وقت استقبال الطلب `runtime.receivedAt`. |
| Responsibility Boundaries | لا ينفذ authentication أو parsing أو routing؛ يستلم `RequestContract` و`RequestRuntime`. |
| Internal Coverage | فحص `LifecycleManager.getStatus()`؛ كتابة `runtime.receivedAt`؛ رفض بـ `Gateway unavailable` عند عدم التشغيل (مثال §21.1 توضيحي). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.4, §16.1, §16.6, §21.1, §22.1 (IN-01), L315, L556, L644, L677, L1190–L1197, L1314 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### BE-C014 — Request Identifier

| Field | Value |
|---|---|
| Component ID | BE-C014 |
| Component Name | Request Identifier |
| Group ID | BE-G005 |
| Component Type | Functional Component |
| Architecture Section | §7.4 Inbound, §8 HTTP Flow, §16.1, §16.4, §21.1, §22.1 (IN-02) |
| Architecture Path | `src/infrastructure/api-engine/inbound/identification/request.identifier.ts` |
| Responsibility | إنشاء `requestId` داخلي فريد (`randomUUID()`) وتخزينه في `runtime.id`. |
| Responsibility Boundaries | معرف تشغيلي داخلي غير موثوق كهوية أمنية وليس بديلًا عن `idempotencyKey`؛ يكتب `runtime.id` فقط. |
| Internal Coverage | توليد `randomUUID()` (مثال §21.1)؛ كتابة `runtime.id`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.4, §16.1, §16.4, §21.1, §22.1 (IN-02), L316, L557, L644, L1199–L1205, L1315 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### BE-G006 — Parsing & Validation (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C015 | Request Parser | Functional Component | Approved | Low | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.3, §7.4, §16.1, §16.5, §16.7, §20.5, §22.1 (IN-03), L309, L317, L558, L673, L687, L963, L1316 |
| BE-C016 | Request Validator | Functional Component | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.3, §7.4, §9, §14 #1, §16.4–16.5, §20.5, §22.1 (IN-04), L309, L318, L386, L503, L559, L648, L673, L964, L1317 |

#### BE-C015 — Request Parser

| Field | Value |
|---|---|
| Component ID | BE-C015 |
| Component Name | Request Parser |
| Group ID | BE-G006 |
| Component Type | Functional Component |
| Architecture Section | §7.4 Inbound, §8 HTTP Flow, §16.1, §16.6, §20.5, §22.1 (IN-03) |
| Architecture Path | `src/infrastructure/api-engine/inbound/parsing/request.parser.ts` |
| Responsibility | تنظيم بيانات الطلب (`body`, `query`, `path`) بناءً على `RequestContract` وتمريرها لـ `Request Validator`. |
| Responsibility Boundaries | لا يكرر JSON parsing الذي تم عند حدود النقل، ولا ينفذ business validation؛ ملكية معالجة أخطاء JSON parse وحدود body ما زالت غير نهائية (§16.7). |
| Internal Coverage | تنظيم body/query/path من `RequestContract`؛ معالجة path params غير محسومة نهائيًا (§7.3 L309, §16.5 L673). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §7.4, §16.1, §16.5, §16.7, §20.5, §22.1 (IN-03), L309, L317, L558, L673, L687, L963, L1316 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### BE-C016 — Request Validator

| Field | Value |
|---|---|
| Component ID | BE-C016 |
| Component Name | Request Validator |
| Group ID | BE-G006 |
| Component Type | Functional Component |
| Architecture Section | §7.3, §7.4 Inbound, §8 HTTP Flow, §16.4, §20.5, §22.1 (IN-04) |
| Architecture Path | `src/infrastructure/api-engine/inbound/validation/request.validator.ts` |
| Responsibility | تنفيذ runtime schema/type/shape validation للمدخلات المنظمة وفق schema المسار وكتابة `runtime.validatedData`. |
| Responsibility Boundaries | لا يتحقق من database state ولا ينفذ business rules؛ واجهات TypeScript وحدها لا تحمي بيانات الشبكة وقت التشغيل؛ validation schema النهائية وallowlist الحقول غير محسومة (§7.3, §14 #1, §16.5). |
| Internal Coverage | Runtime schema/type/shape validation على المدخلات المنظمة؛ كتابة `runtime.validatedData`؛ تغطية `allowlist` لحقول الإدخال (§9). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §7.4, §9, §14 #1, §16.4–16.5, §20.5, §22.1 (IN-04), L309, L318, L386, L503, L559, L648, L673, L964, L1317 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### BE-G007 — Security & Access (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C017 | Security Manager | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §9, §16.1, §16.7, §20.5, §22.1 (IN-05), L319, L361, L387, L560, L687, L954, L1318 |
| BE-C018 | Authentication Manager | Functional Component | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §9, §14 #2, §16.4, §20.5, §21, §22.1 (IN-06), §24 (M10), L320, L384, L504, L561, L647, L959, L973, L1150–L1158, L1185, L1319, L1434 |
| BE-C019 | Authorization Manager | Functional Component | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §9, §14 #2, §20.5, §21, §22.1 (IN-07), §24 (M10), L321, L378, L385, L504, L562, L960, L1160–L1164, L1320, L1434 |

#### BE-C017 — Security Manager

| Field | Value |
|---|---|
| Component ID | BE-C017 |
| Component Name | Security Manager |
| Group ID | BE-G007 |
| Component Type | Functional Component |
| Architecture Section | §7.4 Inbound, §8 HTTP Flow, §9 Security, §16.1, §20.5, §22.1 (IN-05) |
| Architecture Path | `src/infrastructure/api-engine/inbound/security/security.manager.ts` |
| Responsibility | تطبيق الفحوصات الأمنية المبكرة على الطلب: headers، size/content-type/method/path limits، وtrusted proxy. |
| Responsibility Boundaries | لا يعتمد على `Content-Length` وحده؛ ليس بديلًا عن defense ضد SQL injection (Parameterized SQL داخل repositories) أو authorization؛ حدود body وtrusted proxy في HTTP adapter غير محسومة نهائيًا (§16.7). |
| Internal Coverage | فحوصات headers/limits/content-type/method/path/trusted proxy مبكرًا قبل routing/auth. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §9, §16.1, §16.7, §20.5, §22.1 (IN-05), L319, L361, L387, L560, L687, L954, L1318 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C018 — Authentication Manager

| Field | Value |
|---|---|
| Component ID | BE-C018 |
| Component Name | Authentication Manager |
| Group ID | BE-G007 |
| Component Type | Functional Component |
| Architecture Section | §7.4 Inbound, §8 HTTP Flow, §9 Security, §16.4, §20.5, §22.1 (IN-06) |
| Architecture Path | `src/infrastructure/api-engine/inbound/authentication/authentication.manager.ts` |
| Responsibility | التحقق من الهوية عبر `AuthenticationContract` / `Authentication Provider` وإنتاج هوية موثوقة وكتابة `runtime.user`. |
| Responsibility Boundaries | لا يثق بـ `userId` أو `tenantId` أو `permission` أو `priority` في body أو headers من العميل؛ مزود المصادقة الفعلي ونطاق `tenant` ما زالا غير محسومين (§14 #2, §21). |
| Internal Coverage | استدعاء `AuthenticationContract.authenticate(request)`؛ كتابة `runtime.user`؛ دعم فحص استمرار صحة الجلسة قبل التنفيذ عند الحاجة (§20.5)؛ مستقبليًا service identity/delegation/audience/rotation (§24 M10). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §9, §14 #2, §16.4, §20.5, §21, §22.1 (IN-06), §24 (M10), L320, L384, L504, L561, L647, L959, L973, L1150–L1158, L1185, L1319, L1434 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C019 — Authorization Manager

| Field | Value |
|---|---|
| Component ID | BE-C019 |
| Component Name | Authorization Manager |
| Group ID | BE-G007 |
| Component Type | Functional Component |
| Architecture Section | §7.4 Inbound, §8 HTTP Flow, §9 Security, §20.5, §22.1 (IN-07) |
| Architecture Path | `src/infrastructure/api-engine/inbound/authorization/authorization.manager.ts` |
| Responsibility | تنفيذ route-level authorization عبر `AuthorizationContract` / `Authorization Provider` قبل الـ dispatch. |
| Responsibility Boundaries | مسؤول عن route-level access decision فقط؛ entity/record-level authorization وtenant scope مسؤولية الموديول والـ queries؛ يبقى مستقلًا عن فحص إتاحة الـ feature؛ مزود الصلاحيات الفعلي غير محسوم (§14 #2). |
| Internal Coverage | استدعاء `AuthorizationContract.authorize(userId, route)`؛ قرار السماح/المنع (`AuthorizationResult`)؛ مستقبليًا independent enforcement على كل خدمة مستدعاة (§24 M10). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §9, §14 #2, §20.5, §21, §22.1 (IN-07), §24 (M10), L321, L378, L385, L504, L562, L960, L1160–L1164, L1320, L1434 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### BE-G008 — Rate Limiting (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C020 | Rate Limiter | Functional Component | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §10.2, §14 #5, §19, §20.5, §21.4, §22.1 (IN-08), §24 (M05), L322, L361–L364, L412, L507, L563, L955, L961, L1287–L1305, L1321, L1429 |

#### BE-C020 — Rate Limiter

| Field | Value |
|---|---|
| Component ID | BE-C020 |
| Component Name | Rate Limiter |
| Group ID | BE-G008 |
| Component Type | Functional Component |
| Architecture Section | §7.4 Inbound, §8 HTTP Flow, §10.2, §20.5, §21.4, §22.1 (IN-08), §24 (M05) |
| Architecture Path | `src/infrastructure/api-engine/inbound/rate-limiting/rate.limiter.ts` |
| Responsibility | ضبط معدل الوصول على مرحلتين عند تهيئة السياسة: pre-auth rate limit ثم post-auth scoped rate limit عبر عقد `RateLimitStore`. |
| Responsibility Boundaries | مستقل تمامًا عن active concurrency؛ يفصل policy/algorithm/state؛ يستخدم Memory provider محلي في V1 ولا يفرض Redis الآن؛ الخوارزمية والقيم العددية غير محسومة (§14 #5, §19). |
| Internal Coverage | `check(request, runtime)` قبل المصادقة؛ `checkAuthenticatedScope(runtime)` بعد المصادقة؛ الاعتماد على `RateLimitStore` (`BE-C111`)؛ مستقبليًا atomic global store مع expiry/clock/fail policy (§24 M05). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §10.2, §14 #5, §19, §20.5, §21.4, §22.1 (IN-08), §24 (M05), L322, L361–L364, L412, L507, L563, L955, L961, L1287–L1305, L1321, L1429 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### BE-G009 — Execution Admission (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C021 | Concurrency Manager | Functional Component | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §14 #5, §16.4, §18.1, §20.5, §20.7, §22.1 (IN-09), §24 (M06), L323, L376, L507, L564, L650, L767, L973, L1037, L1322, L1430 |
| BE-C022 | Request Scheduler | Functional Component | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §10.4, §14 #5, §18.1, §19, §22.1 (IN-10), §24 (M07), L324, L376, L429, L507, L565, L767, L973, L1323, L1407, L1431 |
| BE-C023 | Admission Controller | Functional Component | Partially Approved | Very High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §14 #5, §18, §18.1, §20.4–20.5, §22.1 (IN-11), §24 (M08), L325, L368, L566, L746, L767, L939, L968, L973, L1324, L1432, L1442 |

#### BE-C021 — Concurrency Manager

| Field | Value |
|---|---|
| Component ID | BE-C021 |
| Component Name | Concurrency Manager |
| Group ID | BE-G009 |
| Component Type | Functional Component |
| Architecture Section | §7.4 Inbound, §16.4, §18.1, §22.1 (IN-09), §24 (M06) |
| Architecture Path | `src/infrastructure/api-engine/inbound/concurrency/concurrency.manager.ts` |
| Responsibility | إدارة execution permits المنطقية (`tryAcquire` / `release`) وتحديث `runtime.permit` بعد قرار admission. |
| Responsibility Boundaries | ذري (`atomic`)؛ يحرر الـ permit فقط بعد actual execution settlement في Completion Coordinator، ولا يحرره عند timeout response أو client disconnect إن استمر التنفيذ الداخلي؛ لا يختار من ينتظر في الصف؛ القيم العددية للحدود غير محسومة (§14 #5). |
| Internal Coverage | `tryAcquire` / `release` لـ logical permits محلية في RAM؛ كتابة `runtime.permit`؛ مستقبليًا distributed leases/fencing فقط للحد العام الضروري (§24 M06). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §14 #5, §16.4, §18.1, §20.5, §20.7, §22.1 (IN-09), §24 (M06), L323, L376, L507, L564, L650, L767, L973, L1037, L1322, L1430 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C022 — Request Scheduler

| Field | Value |
|---|---|
| Component ID | BE-C022 |
| Component Name | Request Scheduler |
| Group ID | BE-G009 |
| Component Type | Functional Component |
| Architecture Section | §7.4 Inbound, §18.1, §22.1 (IN-10), §24 (M07) |
| Architecture Path | `src/infrastructure/api-engine/inbound/scheduling/request.scheduler.ts` |
| Responsibility | إدارة صف الانتظار المحدود للطلبات (`bounded queue`) والـ fairness والـ priority وإزالة الطلبات عند الإلغاء أو انتهاء المهلة (`enqueue/remove/next`). |
| Responsibility Boundaries | الطلب في الـ queue لا يحجز execution permit؛ الطلب الملغى أو المنتهي المهلة لا يبدأ؛ تظل طابور HTTP محليًا في RAM ولا تتحول إلى durable job queue؛ الخوارزمية وأوزان الأولوية غير محسومة (§14 #5, §19). |
| Internal Coverage | `enqueue` / `remove` / `next` ضمن bounded local HTTP waiting queue؛ دعم priority وfairness وcancellation؛ إيقاظ المنتظرين عند التحرير. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §10.4, §14 #5, §18.1, §19, §22.1 (IN-10), §24 (M07), L324, L376, L429, L507, L565, L767, L973, L1323, L1407, L1431 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C023 — Admission Controller

| Field | Value |
|---|---|
| Component ID | BE-C023 |
| Component Name | Admission Controller |
| Group ID | BE-G009 |
| Component Type | Functional Component |
| Architecture Section | §7.4 Inbound, §8, §18.1, §20.5, §22.1 (IN-11), §24 (M08) |
| Architecture Path | `src/infrastructure/api-engine/inbound/admission/admission.controller.ts` |
| Responsibility | التنسيق الذري لقرار قبول الطلب: Execute فورًا، أو Queue عبر `Request Scheduler`، أو Reject، باستخدام السعة التنفيذية المحلية وسعة الصف وفحص deadline وcancellation. |
| Responsibility Boundaries | لا يستدعي module handler مباشرة؛ يمنع double admission وتسرّب partial acquisition؛ لا يخلط مسؤوليات Scheduler وConcurrency؛ يفحص الإيقاف (`Stopping` يمنع admission الجديد)؛ الخوارزمية النهائية غير محسومة (§14 #5, §19). |
| Internal Coverage | `admit(runtime)` بالتنسيق مع `Request Scheduler` و`Concurrency Manager` و`ExecutionPolicyContract`؛ ضمان عدم بدء queued/cancelled/expired request؛ مستقبليًا optional global capacity coordination فقط عند حد نظامي حقيقي (§24 M08). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.4, §8, §14 #5, §18, §18.1, §20.4–20.5, §22.1 (IN-11), §24 (M08), L325, L368, L566, L746, L767, L939, L968, L973, L1324, L1432, L1442 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

### BE-G010 — Routing & Dispatch (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C024 | Context Manager | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.2, §7.4, §16.4, §20.5, §22.1 (IN-12), L295, L326, L567, L649, L657, L965, L1325 |
| BE-C025 | Request Router | Functional Component | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §7.3–7.4, §16.4–16.5, §20.1, §20.5, §22.1 (IN-13), L139, L309, L327, L568, L646, L673, L837–L839, L957, L1326 |
| BE-C026 | Request Dispatcher | Functional Component | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §5.1, §7.4, §8, §16.6, §20.2–20.5, §21.1, §21.3, §22.1 (IN-14), L187, L328, L369, L378, L569, L677, L881, L924, L969, L973, L1207–L1210, L1282, L1327 |

#### BE-C024 — Context Manager

| Field | Value |
|---|---|
| Component ID | BE-C024 |
| Component Name | Context Manager |
| Group ID | BE-G010 |
| Component Type | Functional Component |
| Architecture Section | §7.2 Runtime, §7.4 Inbound, §16.4, §20.5, §22.1 (IN-12) |
| Architecture Path | `src/infrastructure/api-engine/inbound/context/context.manager.ts` |
| Responsibility | إنشاء `ExecutionContext` محدود وموثوق انطلاقًا من `RequestRuntime` وتخزينه في `runtime.context` قبل الـ dispatch. |
| Responsibility Boundaries | يحمل فقط validated data، identity/scope الموثوقان، deadline/signal/trace اللازمة؛ يُمنع تمرير `sendResponse` callback أو `permit` أو أسرار البوابة أو كامل Runtime إلى الموديول. |
| Internal Coverage | `create(runtime)` لإنتاج `ExecutionContext` (`BE-C072`)؛ كتابة `runtime.context`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.2, §7.4, §16.4, §20.5, §22.1 (IN-12), L295, L326, L567, L649, L657, L965, L1325 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C025 — Request Router

| Field | Value |
|---|---|
| Component ID | BE-C025 |
| Component Name | Request Router |
| Group ID | BE-G010 |
| Component Type | Functional Component |
| Architecture Section | §4.1, §7.4 Inbound, §16.4, §20.1, §20.5, §22.1 (IN-13) |
| Architecture Path | `src/infrastructure/api-engine/inbound/routing/request.router.ts` |
| Responsibility | تسجيل تعريفات `RouteContract` (`register`) وحل المسار (`resolve`) مع `featureId` metadata وكشف تعارضات المسارات وإرجاع 404/405، وتثبيت `runtime.route`. |
| Responsibility Boundaries | لا يستدعي business logic ولا يفحص الإتاحة التشغيلية (يبقى المسار معروفًا حتى عند عدم إتاحة الوظيفة)؛ handling لـ path parameters ما زال غير نهائي (§7.3, §16.5) وحقل `featureId` جزء من تحديث الاعتماديات المقترح (L4). |
| Internal Coverage | `register(route)` و`resolve(request)`؛ حفظ `featureId` metadata؛ كشف route conflicts؛ تمييز 404 مقابل 405؛ كتابة `runtime.route`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §7.3–7.4, §16.4–16.5, §20.1, §20.5, §22.1 (IN-13), L139, L309, L327, L568, L646, L673, L837–L839, L957, L1326 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C026 — Request Dispatcher

| Field | Value |
|---|---|
| Component ID | BE-C026 |
| Component Name | Request Dispatcher |
| Group ID | BE-G010 |
| Component Type | Functional Component |
| Architecture Section | §7.4 Inbound, §8, §16.6, §20.2–20.5, §21.1, §22.1 (IN-14) |
| Architecture Path | `src/infrastructure/api-engine/inbound/dispatching/request.dispatcher.ts` |
| Responsibility | التحقق من إتاحة الـ feature عبر `Availability Reader` المحقون (`assertAvailable(route.featureId, context)`) بعد admission ثم استدعاء `route.handler(context)` المسجل فقط. |
| Responsibility Boundaries | لا يعرف SQL ولا module implementation internals؛ لا يعتمد على Module Manager مباشرة وإنما عبر عقد محقون؛ يرفض بـ `FEATURE_UNAVAILABLE` عند غياب capability؛ الفحص هذا جزء من تحديث الاعتماديات المقترح (L4). |
| Internal Coverage | `dispatch(route, context)`؛ استدعاء `availabilityReader.assertAvailable(route.featureId, context)`؛ استدعاء `route.handler(context)`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §5.1, §7.4, §8, §16.6, §20.2–20.5, §21.1, §21.3, §22.1 (IN-14), L187, L328, L369, L378, L569, L677, L881, L924, L969, L973, L1207–L1210, L1282, L1327 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G011 — Response Reception & Validation (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C027 | Response Receiver | Functional Component | Approved | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — §7.5, §16.4, §20.6, §21.1, §22.2 (OUT-15), L334, L571, L645, L982–L985, L1212–L1216, L1333 |
| BE-C028 | Response Validator | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.5, §14 #1, §16.6, §20.6, §22.2 (OUT-16), L335, L572, L679, L986–L989, L1334 |

#### BE-C027 — Response Receiver

| Field | Value |
|---|---|
| Component ID | BE-C027 |
| Component Name | Response Receiver |
| Group ID | BE-G011 |
| Component Type | Functional Component |
| Architecture Section | §7.5 Outbound, §16.4, §20.6, §21.1, §22.2 (OUT-15) |
| Architecture Path | `src/infrastructure/api-engine/outbound/reception/response.receiver.ts` |
| Responsibility | استلام نتيجة التنفيذ من الموديول وتسجيل وقت عودتها `runtime.resultReceivedAt` وتمرير النتيجة كما هي. |
| Responsibility Boundaries | لا يعدّل محتوى النتيجة (`result`)؛ يكتب `runtime.resultReceivedAt` فقط. |
| Internal Coverage | `receive(result, runtime)`؛ تعيين `runtime.resultReceivedAt = Date.now()` (مثال §21.1). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.5, §16.4, §20.6, §21.1, §22.2 (OUT-15), L334, L571, L645, L982–L985, L1212–L1216, L1333 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### BE-C028 — Response Validator

| Field | Value |
|---|---|
| Component ID | BE-C028 |
| Component Name | Response Validator |
| Group ID | BE-G011 |
| Component Type | Functional Component |
| Architecture Section | §7.5 Outbound, §16.6, §20.6, §22.2 (OUT-16) |
| Architecture Path | `src/infrastructure/api-engine/outbound/validation/response.validator.ts` |
| Responsibility | التحقق من توافق مخرجات الموديول مع output/final response contracts. |
| Responsibility Boundaries | مخرج الموديول غير الصالح يُعامل كـ internal failure؛ لا يعدل قواعد البزنس. |
| Internal Coverage | `validate(data, runtime)` مقابل عقود الاستجابة؛ schemas النهائية ما زالت غير محسومة (§14 #1). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.5, §14 #1, §16.6, §20.6, §22.2 (OUT-16), L335, L572, L679, L986–L989, L1334 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G012 — Error Handling (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C029 | Error Handler | Functional Component | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.5, §8, §9, §16.2, §16.5, §20.6, §22.2 (OUT-17), L336, L378, L388, L573, L622, L667, L1030–L1033, L1335 |

#### BE-C029 — Error Handler

| Field | Value |
|---|---|
| Component ID | BE-C029 |
| Component Name | Error Handler |
| Group ID | BE-G012 |
| Component Type | Functional Component |
| Architecture Section | §7.5 Outbound, §8, §9, §16.2, §20.6, §22.2 (OUT-17) |
| Architecture Path | `src/infrastructure/api-engine/outbound/error-handling/error.handler.ts` |
| Responsibility | تصنيف الأخطاء وتحويلها إلى safe logical error response وفق `ErrorContract` دون تسريب stack traces أو SQL، بما في ذلك خطأ `FEATURE_UNAVAILABLE`. |
| Responsibility Boundaries | ليس مرحلة إجبارية في مسار النجاح (يُستدعى في error path فقط)؛ Diagnostics التفصيلية تذهب إلى logs/traces المقيدة فقط؛ لا يعرض internal dependency graph لمستخدم غير مصرح؛ الشكل النهائي للأخطاء وتعطيل الوظيفة الدائم مقابل 503 المؤقت غير محسومين (§8, §16.5). |
| Internal Coverage | تحويل الأخطاء إلى `ErrorContract` (`code`, `message`, `statusCode`, `safe details`)؛ التعامل مع `FEATURE_UNAVAILABLE`؛ التحضير الطبيعي للاستجابة مع مراعاة حالة التسليم (`delivery state`). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.5, §8, §9, §16.2, §16.5, §20.6, §22.2 (OUT-17), L336, L378, L388, L573, L622, L667, L1030–L1033, L1335 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### BE-G013 — Response Preparation (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C030 | Response Processor | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.5, §16.6, §20.6, §22.2 (OUT-18), L337, L574, L679, L990–L993, L1336 |
| BE-C031 | Response Sanitizer | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.5, §16.6, §20.6, §22.2 (OUT-19), L338, L575, L679, L994–L997, L1337 |
| BE-C032 | Response Formatter | Functional Component | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.3, §7.5, §16.6, §20.6, §22.2 (OUT-20), L309, L339, L576, L679, L998–L1001, L1338 |

#### BE-C030 — Response Processor

| Field | Value |
|---|---|
| Component ID | BE-C030 |
| Component Name | Response Processor |
| Group ID | BE-G013 |
| Component Type | Functional Component |
| Architecture Section | §7.5 Outbound, §16.6, §20.6, §22.2 (OUT-18) |
| Architecture Path | `src/infrastructure/api-engine/outbound/processing/response.processor.ts` |
| Responsibility | معالجة metadata والـ pagination العامة على بيانات الاستجابة وفق السياسة. |
| Responsibility Boundaries | بلا أي business logic أو حسابات تجارية. |
| Internal Coverage | `process(data, runtime)` لمعالجة metadata/pagination العامة. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.5, §16.6, §20.6, §22.2 (OUT-18), L337, L574, L679, L990–L993, L1336 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C031 — Response Sanitizer

| Field | Value |
|---|---|
| Component ID | BE-C031 |
| Component Name | Response Sanitizer |
| Group ID | BE-G013 |
| Component Type | Functional Component |
| Architecture Section | §7.5 Outbound, §16.6, §20.6, §22.2 (OUT-19) |
| Architecture Path | `src/infrastructure/api-engine/outbound/sanitization/response.sanitizer.ts` |
| Responsibility | تطبيق allowlist/field policy لتعقيم حقول الاستجابة كطبقة دفاع إضافية. |
| Responsibility Boundaries | طبقة دفاع إضافية فقط وليست بديلًا عن DB projection أو record-level authorization داخل الموديولات. |
| Internal Coverage | `sanitize(data, runtime)` وفق field policy / allowlist. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.5, §16.6, §20.6, §22.2 (OUT-19), L338, L575, L679, L994–L997, L1337 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C032 — Response Formatter

| Field | Value |
|---|---|
| Component ID | BE-C032 |
| Component Name | Response Formatter |
| Group ID | BE-G013 |
| Component Type | Functional Component |
| Architecture Section | §7.3, §7.5 Outbound, §16.6, §20.6, §22.2 (OUT-20) |
| Architecture Path | `src/infrastructure/api-engine/outbound/formatting/response.formatter.ts` |
| Responsibility | تجهيز success/error envelope المناسب للبيانات مع مراعاة حالات مثل 204 والملفات والـ streams. |
| Responsibility Boundaries | ينتج الشكل المنطقي لـ body قبل الـ wire serialization؛ الشكل النهائي للـ wire response envelope ما زال غير محسوم (§7.3 L309). |
| Internal Coverage | `format(data, runtime)` لبناء success/error envelope ومراعاة 204/files/streams. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §7.5, §16.6, §20.6, §22.2 (OUT-20), L309, L339, L576, L679, L998–L1001, L1338 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G014 — HTTP Status & Headers (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C033 | Status Manager | Functional Component | Approved | Low | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.5, §16.6, §20.6, §22.2 (OUT-21), L340, L577, L679, L1002–L1004, L1339 |
| BE-C034 | Headers Manager | Functional Component | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.5, §14 #4, §16.6–16.7, §20.6, §22.2 (OUT-22), L341, L506, L578, L679, L687, L1005–L1007, L1033, L1340 |

#### BE-C033 — Status Manager

| Field | Value |
|---|---|
| Component ID | BE-C033 |
| Component Name | Status Manager |
| Group ID | BE-G014 |
| Component Type | Functional Component |
| Architecture Section | §7.5 Outbound, §16.6, §20.6, §22.2 (OUT-21) |
| Architecture Path | `src/infrastructure/api-engine/outbound/status/status.manager.ts` |
| Responsibility | تحديد HTTP status code الصحيح بناءً على نتيجة التنفيذ أو خريطة الأخطاء. |
| Responsibility Boundaries | لا يحوّل كل النتائج إلى 200 أو 500 بشكل أعمى. |
| Internal Coverage | `resolve(runtime)` لتحديد `statusCode`؛ يغطي حالات النجاح والأخطاء المصنفة. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.5, §16.6, §20.6, §22.2 (OUT-21), L340, L577, L679, L1002–L1004, L1339 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### BE-C034 — Headers Manager

| Field | Value |
|---|---|
| Component ID | BE-C034 |
| Component Name | Headers Manager |
| Group ID | BE-G014 |
| Component Type | Functional Component |
| Architecture Section | §7.5 Outbound, §16.6–16.7, §20.6, §22.2 (OUT-22) |
| Architecture Path | `src/infrastructure/api-engine/outbound/headers/headers.manager.ts` |
| Responsibility | بناء ترويسات HTTP مثل content-type، request ID، cache، security، retry headers وتنسيق type/length/encoding. |
| Responsibility Boundaries | تحديد ownership النهائي لـ `content-length` و`encoding` مع Serializer/Compression/Adapter ما زال غير محسوم (§14 #4, §16.7, §20.6). |
| Internal Coverage | `build(runtime)` لبناء `headers` record ضمن `ResponseContract`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.5, §14 #4, §16.6–16.7, §20.6, §22.2 (OUT-22), L341, L506, L578, L679, L687, L1005–L1007, L1033, L1340 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G015 — Serialization & Delivery (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C035 | Response Serializer | Functional Component | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.5, §14 #4, §16.6–16.7, §20.6, §22.2 (OUT-23), L342, L506, L579, L679, L687, L1014–L1016, L1033, L1341 |
| BE-C036 | Compression Manager | Functional Component | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.5, §14 #4, §16.6–16.7, §20.6, §22.2 (OUT-24), L343, L506, L580, L679, L687, L1017–L1020, L1033, L1342 |
| BE-C037 | Response Sender | Functional Component | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.5, §14 #4, §16.4, §16.6, §20.1, §20.6, §21.1, §22.2 (OUT-25), L344, L506, L581, L654, L679, L860, L1021–L1024, L1218–L1221, L1343 |

#### BE-C035 — Response Serializer

| Field | Value |
|---|---|
| Component ID | BE-C035 |
| Component Name | Response Serializer |
| Group ID | BE-G015 |
| Component Type | Functional Component |
| Architecture Section | §7.5 Outbound, §14 #4, §16.6–16.7, §20.6, §22.2 (OUT-23) |
| Architecture Path | `src/infrastructure/api-engine/outbound/serialization/response.serializer.ts` |
| Responsibility | تحويل logical response body إلى bytes/string مرة واحدة فقط. |
| Responsibility Boundaries | ممنوع double serialization (لا تتكرر في HTTP Adapter بعد تجهيزها هنا)؛ ملكية wire serialization/body bytes النهائية ما زالت غير محسومة (§14 #4, §16.7, §20.6). |
| Internal Coverage | `serialize(response)` لتحويل `ResponseContract` المنطقي إلى payload متسلسل قبل الضغط. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.5, §14 #4, §16.6–16.7, §20.6, §22.2 (OUT-23), L342, L506, L579, L679, L687, L1014–L1016, L1033, L1341 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C036 — Compression Manager

| Field | Value |
|---|---|
| Component ID | BE-C036 |
| Component Name | Compression Manager |
| Group ID | BE-G015 |
| Component Type | Functional Component |
| Architecture Section | §7.5 Outbound, §14 #4, §16.6–16.7, §20.6, §22.2 (OUT-24) |
| Architecture Path | `src/infrastructure/api-engine/outbound/compression/compression.manager.ts` |
| Responsibility | ضغط الاستجابة المتسلسلة مشروطًا فقط حين تسمح policy ونوع المحتوى وحجمه بذلك. |
| Responsibility Boundaries | ممنوع double compression (لا تتكرر في adapter) وممنوع الضغط غير المفيد؛ ownership النهائي للضغط غير محسوم (§14 #4, §16.7, §20.6). |
| Internal Coverage | `compress(response, runtime)` وفق encoding policy ونوع/حجم المحتوى. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.5, §14 #4, §16.6–16.7, §20.6, §22.2 (OUT-24), L343, L506, L580, L679, L687, L1017–L1020, L1033, L1342 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C037 — Response Sender

| Field | Value |
|---|---|
| Component ID | BE-C037 |
| Component Name | Response Sender |
| Group ID | BE-G015 |
| Component Type | Functional Component |
| Architecture Section | §7.5 Outbound, §14 #4, §16.4, §16.6, §20.1, §20.6, §21.1, §22.2 (OUT-25) |
| Architecture Path | `src/infrastructure/api-engine/outbound/sending/response.sender.ts` |
| Responsibility | تنفيذ إرسال الاستجابة النهائية باستدعاء `runtime.sendResponse(response)` callback وتحديث `deliveryOutcome`. |
| Responsibility Boundaries | لا يعرف `Express.Response` مباشرة؛ يلزم `single-delivery guard` لمنع إرسال response ثانية (والتحقق من disconnection قبل الإرسال) — وتصميم الـ guard النهائي ما زال مطلوبًا قبل الإنتاج (§14 #4, §20.1). |
| Internal Coverage | `send(response, runtime)` عبر `SendResponse` closure؛ single-delivery guard؛ disconnect awareness؛ تسجيل `deliveryOutcome`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.5, §14 #4, §16.4, §16.6, §20.1, §20.6, §21.1, §22.2 (OUT-25), L344, L506, L581, L654, L679, L860, L1021–L1024, L1218–L1221, L1343 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### BE-G016 — Configuration & Policy (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C038 | Configuration Manager | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.6, §10.4, §16.1, §16.6, §20.2, §22.3 (SH-26), L348, L436, L583, L681, L870, L1349 |
| BE-C039 | Policy Resolver | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.6, §16.1, §16.4, §16.6, §20.5, §22.3 (SH-27), L348, L584, L646, L681, L958, L1350 |

#### BE-C038 — Configuration Manager

| Field | Value |
|---|---|
| Component ID | BE-C038 |
| Component Name | Configuration Manager |
| Group ID | BE-G016 |
| Component Type | Functional Component |
| Architecture Section | §7.6 Shared Services, §16.1, §16.6, §20.2, §22.3 (SH-26) |
| Architecture Path | `src/infrastructure/api-engine/shared/configuration/configuration.manager.ts` |
| Responsibility | تحميل وفحص وتوفير validated configuration snapshots لمكونات API Engine والـ `Lifecycle Manager`. |
| Responsibility Boundaries | لا يقرر route policy وحده (يعمل مع `Policy Resolver`)؛ محليًا snapshot validated، ومستقبليًا versioned provider وخطة rollout (§10.4). |
| Internal Coverage | `load` / `get` / `snapshot` لإعدادات المحرك؛ مصدر بيانات `BE-C039` و`BE-C051`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.6, §10.4, §16.1, §16.6, §20.2, §22.3 (SH-26), L348, L436, L583, L681, L870, L1349 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C039 — Policy Resolver

| Field | Value |
|---|---|
| Component ID | BE-C039 |
| Component Name | Policy Resolver |
| Group ID | BE-G016 |
| Component Type | Functional Component |
| Architecture Section | §7.6 Shared Services, §16.4, §16.6, §20.5, §22.3 (SH-27) |
| Architecture Path | `src/infrastructure/api-engine/shared/policy/policy.resolver.ts` |
| Responsibility | دمج global/module/route policies لإنتاج policy snapshot ثابتة للطلب في `runtime.policy`. |
| Responsibility Boundaries | لا يسمح بتجاوز hard limits للنظام عند الدمج؛ ينتج snapshot للطلب فقط دون تعديل مسار البزنس. |
| Internal Coverage | `resolve(route)` بدمج سياسات config + route؛ كتابة `runtime.policy`؛ احترام hard limits. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.6, §16.1, §16.4, §16.6, §20.5, §22.3 (SH-27), L348, L584, L646, L681, L958, L1350 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G017 — Request Registry (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C040 | Request Registry | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.2, §7.6, §10.2, §10.4, §16.4, §16.6, §20.5, §20.7, §22.3 (SH-28), §24 (M09), L293, L348, L414, L434, L585, L657, L681, L952, L1351, L1405, L1433 |

#### BE-C040 — Request Registry

| Field | Value |
|---|---|
| Component ID | BE-C040 |
| Component Name | Request Registry |
| Group ID | BE-G017 |
| Component Type | Functional Component |
| Architecture Section | §7.2, §7.6, §10.2, §16.4, §22.3 (SH-28), §24 (M09) |
| Architecture Path | `src/infrastructure/api-engine/shared/registry/request.registry.ts` |
| Responsibility | تسجيل metadata/state التشغيلية للطلبات (`register/update/complete`) بحد احتفاظ (retention) لتتبع حالة الطلبات النشطة والمنتهية. |
| Responsibility Boundaries | محدود السعة والاحتفاظ؛ لا ينسخ كامل `RequestRuntime` ولا يخزن tokens أو raw sensitive bodies أو Express connection references؛ مستقبليًا instance/service/trace aware lookup عند حاجة تشغيلية (§24 M09). |
| Internal Coverage | `register(id)` / `update` / `complete`؛ bounded local metadata فقط. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.2, §7.6, §10.2, §10.4, §16.4, §16.6, §20.5, §20.7, §22.3 (SH-28), §24 (M09), L293, L348, L414, L434, L585, L657, L681, L952, L1351, L1405, L1433 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G018 — Performance & Adaptation (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C041 | Performance Monitor | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.6, §12, §16.1, §16.6, §20.7, §22.3 (SH-29), L348, L482, L586, L681, L890, L1352 |
| BE-C042 | Adaptive Controller | Functional Component | Partially Approved | High | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.6, §13 #9, §16.1, §22.3 (SH-30), L348–L350, L496, L587, L1353 |

#### BE-C041 — Performance Monitor

| Field | Value |
|---|---|
| Component ID | BE-C041 |
| Component Name | Performance Monitor |
| Group ID | BE-G018 |
| Component Type | Functional Component |
| Architecture Section | §7.6, §16.1, §16.6, §20.7, §22.3 (SH-29) |
| Architecture Path | `src/infrastructure/api-engine/shared/performance/performance.monitor.ts` |
| Responsibility | تسجيل مدد التنفيذ ومؤشرات الأداء (`record/snapshot`) باستخدام monotonic timing. |
| Responsibility Boundaries | low cardinality فقط؛ لا يغير حدود النظام أو permits؛ استخدام monotonic clock للمدد؛ أرقام p95/p99/RPS غير محددة حاليًا (§12). |
| Internal Coverage | `record` / `snapshot` بقياسات monotonic clock؛ تغذية `Adaptive Controller` عند الحاجة. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.6, §12, §16.1, §16.6, §20.7, §22.3 (SH-29), L348, L482, L586, L681, L890, L1352 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C042 — Adaptive Controller

| Field | Value |
|---|---|
| Component ID | BE-C042 |
| Component Name | Adaptive Controller |
| Group ID | BE-G018 |
| Component Type | Functional Component |
| Architecture Section | §7.6, §13 #9, §16.1, §22.3 (SH-30) |
| Architecture Path | `src/infrastructure/api-engine/shared/adaptive/adaptive.controller.ts` |
| Responsibility | تقييم مؤشرات الأداء وإنتاج توصية/قرار حدود تكيفية لـ admission. |
| Responsibility Boundaries | لا يحجز permits ولا يغيّر قواعد الأمن؛ ينتج قرار حد فقط، ولا يُفعّل إلا بعد قياس metrics وإجراء اختبارات واقعية (§7.6, §13 #9). |
| Internal Coverage | `evaluate limits` انطلاقًا من `Performance Monitor`؛ تأجيل التفعيل العملي لما بعد القياس (§13 #9). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.6, §13 #9, §16.1, §22.3 (SH-30), L348–L350, L496, L587, L1353 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Standard Technical Design |

### BE-G019 — Logging & Tracing (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C043 | Logging Manager | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.2, §7.6, §9, §10.1, §10.4, §16.6, §22.3 (SH-31), §24 (M13), L293, L348–L350, L388, L407, L435, L588, L681, L1354, L1437 |
| BE-C049 | Tracing Manager | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.6, §10.1–10.2, §10.4, §16.4, §16.6, §20.7, §22.3 (SH-37), §24 (M13), L348–L350, L407, L416, L435, L594, L652, L681, L1037, L1360, L1437 |

#### BE-C043 — Logging Manager

| Field | Value |
|---|---|
| Component ID | BE-C043 |
| Component Name | Logging Manager |
| Group ID | BE-G019 |
| Component Type | Functional Component |
| Architecture Section | §7.6, §10.1, §16.6, §22.3 (SH-31), §24 (M13) |
| Architecture Path | `src/infrastructure/api-engine/shared/logging/logging.manager.ts` |
| Responsibility | تسجيل السجلات المهيكلة (`info/warn/error`) مع redaction للبيانات الحساسة. |
| Responsibility Boundaries | لا تفشل logging العادية الطلب التجاري؛ لا تخزن tokens أو raw sensitive bodies أو stack/SQL عامة للعميل؛ ليست بديلًا عن tracing أو metrics؛ محلية في V1 ومستقبليًا central sink اختياري. |
| Internal Coverage | Structured logging (`info/warn/error`)؛ redaction؛ تضمين correlation/trace و`InstanceIdentity`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.2, §7.6, §9, §10.1, §10.4, §16.6, §22.3 (SH-31), §24 (M13), L293, L348–L350, L388, L407, L435, L588, L681, L1354, L1437 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C049 — Tracing Manager

| Field | Value |
|---|---|
| Component ID | BE-C049 |
| Component Name | Tracing Manager |
| Group ID | BE-G019 |
| Component Type | Functional Component |
| Architecture Section | §7.6, §10.1–10.2, §16.4, §22.3 (SH-37), §24 (M13) |
| Architecture Path | `src/infrastructure/api-engine/shared/tracing/tracing.manager.ts` |
| Responsibility | بدء وإنهاء الـ spans (`start/end spans`) وإدارة سياق التتبع (`runtime.trace`) محليًا. |
| Responsibility Boundaries | لا تفشل tracing العادية الطلب التجاري؛ لا تسرب أسرارًا؛ ليست بديلًا عن logging؛ التوزيع (W3C/OTel propagation وcollector) مؤجل. |
| Internal Coverage | إنشاء وإدارة `runtime.trace` (`correlationId`, `traceId`, `parentSpanId` عند الانتقال الموزع)؛ إغلاق spans في Completion Coordinator. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.6, §10.1–10.2, §10.4, §16.4, §16.6, §20.7, §22.3 (SH-37), §24 (M13), L348–L350, L407, L416, L435, L594, L652, L681, L1037, L1360, L1437 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G020 — Timeout & Cancellation (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C044 | Timeout Manager | Functional Component | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §2 #9, §6, §7.6, §8, §14 #5, §16.4, §16.6, §20.7, §22.3 (SH-32), L59, L250, L348, L376, L507, L589, L651, L681, L1037, L1355 |
| BE-C045 | Cancellation Manager | Functional Component | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §2 #9, §7.6, §8, §10.1, §10.3–10.4, §16.4, §16.6, §20.4, §20.7, §22.3 (SH-33), §24 (M11), L59, L348, L376, L422, L590, L651, L681, L749, L943, L1037, L1356, L1410, L1435 |

#### BE-C044 — Timeout Manager

| Field | Value |
|---|---|
| Component ID | BE-C044 |
| Component Name | Timeout Manager |
| Group ID | BE-G020 |
| Component Type | Functional Component |
| Architecture Section | §7.6, §8, §16.4, §16.6, §20.7, §22.3 (SH-32) |
| Architecture Path | `src/infrastructure/api-engine/shared/timeout/timeout.manager.ts` |
| Responsibility | بدء ومسح المهل الزمنية وحساب الزمن المتبقي (`start/clear/remaining`) وكتابة `runtime.deadline`. |
| Responsibility Boundaries | انتهاء المهلة يرسل إشارة إلغاء تعاوني ولا يوقف التنفيذ الداخلي بالقوة ولا يفترض DB rollback ولا يحرر permit قبل settlement؛ القيم العددية للـ timeouts غير محسومة (§14 #5, §19). |
| Internal Coverage | `start` / `clear` / `remaining`؛ كتابة `runtime.deadline`؛ إيقاف timers في `Completion Coordinator` دون double disposal. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §2 #9, §6, §7.6, §8, §14 #5, §16.4, §16.6, §20.7, §22.3 (SH-32), L59, L250, L348, L376, L507, L589, L651, L681, L1037, L1355 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C045 — Cancellation Manager

| Field | Value |
|---|---|
| Component ID | BE-C045 |
| Component Name | Cancellation Manager |
| Group ID | BE-G020 |
| Component Type | Functional Component |
| Architecture Section | §7.6, §8, §16.4, §16.6, §20.7, §22.3 (SH-33), §24 (M11) |
| Architecture Path | `src/infrastructure/api-engine/shared/cancellation/cancellation.manager.ts` |
| Responsibility | إدارة الإلغاء التعاوني المحلي للطلب عبر `AbortController` (`cancel/dispose`) وكتابة `runtime.cancellation`. |
| Responsibility Boundaries | محلي للـ instance فقط (لا يُنقل `AbortController` عبر الشبكة)؛ الإلغاء تعاوني ولا يعني DB rollback أو early release للـ permit؛ تنظيف listeners في Completion Coordinator؛ مستقبليًا authorized remote cancel command فقط. |
| Internal Coverage | إنشاء وإدارة `AbortController` المحلي في `runtime.cancellation`؛ `cancel` و`dispose` وإزالة listeners عند الاكتمال. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §2 #9, §7.6, §8, §10.1, §10.3–10.4, §16.4, §16.6, §20.4, §20.7, §22.3 (SH-33), §24 (M11), L59, L348, L376, L422, L590, L651, L681, L749, L943, L1037, L1356, L1410, L1435 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### BE-G021 — Circuit Breaker (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C046 | Circuit Breaker | Functional Component | Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.6, §9, §13 #8, §16.1, §16.6, §22.3 (SH-34), §23.2, L348, L391, L495, L591, L681, L1357, L1413 |

#### BE-C046 — Circuit Breaker

| Field | Value |
|---|---|
| Component ID | BE-C046 |
| Component Name | Circuit Breaker |
| Group ID | BE-G021 |
| Component Type | Functional Component |
| Architecture Section | §7.6, §9, §16.6, §22.3 (SH-34) |
| Architecture Path | `src/infrastructure/api-engine/shared/circuit-breaker/circuit.breaker.ts` |
| Responsibility | عزل الاعتماديات المتعثرة (`allow/record`) ومنع إغراق dependency متعثرة بالطلبات دون تعطيل التطبيق كله. |
| Responsibility Boundaries | لكل dependency على حدة (`per dependency`)؛ مستقل عن retry manager ولا يعيد عمليات write غير آمنة؛ حالة الدائرة محلية في V1. |
| Internal Coverage | `allow` / `record` لحالة الاعتمادية؛ العزل per dependency. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.6, §9, §13 #8, §16.1, §16.6, §22.3 (SH-34), §23.2, L348, L391, L495, L591, L681, L1357, L1413 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### BE-G022 — Idempotency (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C047 | Idempotency Manager | Functional Component | Partially Approved | Very High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §2 #10, §7.6, §8, §9, §10.1, §10.4, §14 #6, §16.4, §20.5, §22.3 (SH-35), §24 (M12), L60, L348, L367, L389–L390, L405, L431, L508, L592, L652, L967, L1358, L1412, L1436 |

#### BE-C047 — Idempotency Manager

| Field | Value |
|---|---|
| Component ID | BE-C047 |
| Component Name | Idempotency Manager |
| Group ID | BE-G022 |
| Component Type | Functional Component |
| Architecture Section | §2 #10, §7.6, §8, §9, §10.1, §14 #6, §20.5, §22.3 (SH-35), §24 (M12) |
| Architecture Path | `src/infrastructure/api-engine/shared/idempotency/idempotency.manager.ts` |
| Responsibility | فحص أو حجز مفاتيح الـ idempotency (`checkOrReserveWhenRequired` / `reserve` / `complete`) للعمليات الحساسة التي تشترط السياسة لها idempotency. |
| Responsibility Boundaries | الذاكرة المحلية ليست مصدرًا وحيدًا للـ idempotency الحساسة؛ يعتمد على durable store وتنسيق مع transaction قدر الإمكان؛ لا يدعي `exactly-once` بـ Redis lock وحده؛ schema الـ idempotency وعلاقتها transactionally بعمليات البزنس ما زالت غير محسومة (§14 #6). |
| Internal Coverage | تركيب `key + caller/tenant scope + operation + canonical fingerprint + atomic reservation + durable result reference` (§9 L389)؛ كتابة metadata في `runtime.idempotency`؛ الاعتماد على `IdempotencyStore` (`BE-C112`). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §2 #10, §7.6, §8, §9, §10.1, §10.4, §14 #6, §16.4, §20.5, §22.3 (SH-35), §24 (M12), L60, L348, L367, L389–L390, L405, L431, L508, L592, L652, L967, L1358, L1412, L1436 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

### BE-G023 — Health & Resources (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C048 | Health Monitor | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.6, §10.2, §16.1, §16.6, §22.3 (SH-36), L348, L415, L593, L681, L1359 |
| BE-C050 | Resource Manager | Functional Component | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.6, §16.1, §16.6, §20.2, §22.3 (SH-38), L348, L595, L681, L892, L1361 |

#### BE-C048 — Health Monitor

| Field | Value |
|---|---|
| Component ID | BE-C048 |
| Component Name | Health Monitor |
| Group ID | BE-G023 |
| Component Type | Functional Component |
| Architecture Section | §7.6, §16.1, §16.6, §22.3 (SH-36) |
| Architecture Path | `src/infrastructure/api-engine/shared/health/health.monitor.ts` |
| Responsibility | فحص الحالة الصحية للنظام والاعتماديات (`check`) مع الفصل بين liveness وreadiness وdependency health. |
| Responsibility Boundaries | `liveness ≠ readiness`؛ يقرأ من `LifecycleManager` و`Database Health` و`InstanceIdentity` دون تنفيذ business logic. |
| Internal Coverage | فحص liveness، readiness، dependency health. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.6, §10.2, §16.1, §16.6, §22.3 (SH-36), L348, L415, L593, L681, L1359 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C050 — Resource Manager

| Field | Value |
|---|---|
| Component ID | BE-C050 |
| Component Name | Resource Manager |
| Group ID | BE-G023 |
| Component Type | Functional Component |
| Architecture Section | §7.6, §16.1, §16.6, §20.2, §22.3 (SH-38) |
| Architecture Path | `src/infrastructure/api-engine/shared/resources/resource.manager.ts` |
| Responsibility | تتبع وإدارة تحرير الموارد التشغيلية المملوكة للـ API Engine (`track/release`). |
| Responsibility Boundaries | لا يغلق موردًا لا يملكه؛ ينسق مع `Lifecycle Manager` أثناء التهيئة والإيقاف. |
| Internal Coverage | `track` و`release` للموارد المملوكة للمحرك فقط. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.6, §16.1, §16.6, §20.2, §22.3 (SH-38), L348, L595, L681, L892, L1361 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G024 — Gateway Lifecycle & Composition (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C051 | Lifecycle Manager (physical Core) | Functional Component | Partially Approved | Very High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.1, §7.6, §14 #7, §16.1, §16.3, §20.4, §22.3 (SH-39), L284, L348, L509, L534–L536, L607, L633, L892, L926–L943, L1362 |
| BE-C052 | Gateway | Composition Unit | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.1, §16.1–16.3, §20.1, §21.3, L281, L531, L620, L630, L638, L802–L860, L1261–L1266, L1285 |
| BE-C053 | Gateway Factory | Composition Unit | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.1, §16.1, §16.3, §20.2, §24 (M02), L282, L532, L631, L862–L900, L1426 |
| BE-C054 | Gateway Bootstrap | Composition Unit | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.1, §16.1, §16.3, §20.3, L283, L533, L632, L901–L925 |

#### BE-C051 — Lifecycle Manager (physical Core)

| Field | Value |
|---|---|
| Component ID | BE-C051 |
| Component Name | Lifecycle Manager (physical Core) |
| Group ID | BE-G024 |
| Component Type | Functional Component |
| Architecture Section | §7.1, §7.6, §16.1, §16.3, §20.4, §22.3 (SH-39) |
| Architecture Path | `src/infrastructure/api-engine/core/lifecycle/lifecycle.manager.ts` (مع `lifecycle.types.ts`) |
| Responsibility | إدارة حالات دورة حياة البوابة (`Created → Initializing → Ready → Running → Stopping → Stopped` و`Failed`) وتنفيذ `initialize/start/stop/getStatus` وإدارة التوقف وتنظيف الموارد بأمان. |
| Responsibility Boundaries | يُحسب وظيفيًا مرة واحدة ضمن المكونات الـ 14 المشتركة (المكوّن 39) ومكانه الفعلي داخل `core/lifecycle/`؛ لا ينفذ business handling؛ لا يحرر موردًا ما زال يستخدمه request فعليًا؛ قيم drain وforce termination في graceful shutdown غير محسومة (§14 #7, §20.4). |
| Internal Coverage | حالات الحياة السبعة (`Created`, `Initializing`, `Ready`, `Running`, `Stopping`, `Stopped`, `Failed`)؛ `lifecycle.types.ts`؛ التنسيق مع `ConfigurationManager`, `TransportContract`, `ResourceManager`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.1, §7.6, §14 #7, §16.1, §16.3, §20.4, §22.3 (SH-39), L284, L348, L509, L534–L536, L607, L633, L892, L926–L943, L1362 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

#### BE-C052 — Gateway

| Field | Value |
|---|---|
| Component ID | BE-C052 |
| Component Name | Gateway |
| Group ID | BE-G024 |
| Component Type | Composition Unit |
| Architecture Section | §7.1, §16.1–16.3, §20.1, §21.3 |
| Architecture Path | `src/infrastructure/api-engine/core/gateway.ts` (وحدود المحرك العامة `src/infrastructure/api-engine/index.ts`) |
| Responsibility | الواجهة العامة (public façade) للـ API Engine: تفويض `initialize`, `start`, `stop`, `getStatus`, `registerRoute`, و`handleRequest` (إنشاء Runtime، تخزين `sendResponse`, تنفيذ request orchestration ثم response orchestration أو error handling، وCompletion في `finally`). |
| Responsibility Boundaries | يفوض ولا ينفذ تفاصيل الـ pipelines؛ `index.ts` يصدّر الواجهة العامة المحدودة فقط ولا يصدر `RuntimeStore` أو `Sender`؛ قبل الإنتاج يلزم ربط `single-delivery guard` وفحص بدء الـ delivery وفصل انتهاء التسليم عن انتهاء التنفيذ (§20.1). |
| Internal Coverage | دوال `GatewayContract` الست؛ التفويض إلى `LifecycleManager`, `RequestRouter`, `RequestOrchestrator`, `ResponseOrchestrator`, `CompletionCoordinator`؛ التصدير العام عبر `api-engine/index.ts`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.1, §16.1–16.3, §20.1, §21.3, L281, L531, L620, L630, L638, L802–L860, L1261–L1266, L1285 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C053 — Gateway Factory

| Field | Value |
|---|---|
| Component ID | BE-C053 |
| Component Name | Gateway Factory |
| Group ID | BE-G024 |
| Component Type | Composition Unit |
| Architecture Section | §7.1, §16.1, §16.3, §20.2, §24 (M02) |
| Architecture Path | `src/infrastructure/api-engine/core/gateway.factory.ts` |
| Responsibility | الـ composition root الداخلي لـ API Engine: إنشاء جميع الـ shared services مرة واحدة لكل engine instance وحقنها صراحة عبر DI في المستهلكين (بما فيها `availabilityReader` في `RequestDispatcher`). |
| Responsibility Boundaries | لا ينشئ request-specific data داخل classes مشتركة ولا ينشئ مكونات جديدة لكل request؛ لا يتحول إلى Service Locator؛ تواقيع الـ constructors النهائية ما زالت غير محسومة (§20.2 L868). |
| Internal Coverage | `createGateway(...)`؛ ربط مكونات Core وInbound وOutbound وShared بالحقن الصريح؛ مستقبليًا قابلية حقن shared store provider بعقد guarantees موثق (§24 M02). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.1, §16.1, §16.3, §20.2, §24 (M02), L282, L532, L631, L862–L900, L1426 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C054 — Gateway Bootstrap

| Field | Value |
|---|---|
| Component ID | BE-C054 |
| Component Name | Gateway Bootstrap |
| Group ID | BE-G024 |
| Component Type | Composition Unit |
| Architecture Section | §7.1, §16.1, §16.3, §20.3 |
| Architecture Path | `src/infrastructure/api-engine/core/gateway.bootstrap.ts` |
| Responsibility | تهيئة المحرك (`gateway.initialize()`)، تسجيل routes الممرّرة من التطبيق (`gateway.registerRoute(route)`)، ثم تشغيل المحرك (`gateway.start()`). |
| Responsibility Boundaries | مختلف عن `src/core/bootstrap.ts`؛ لا يعتمد داخليًا على concrete `ModuleManager` ولا يستورد موديولات البزنس؛ التوقيع النهائي لمصدر routes ما زال غير محسوم (§20.3 L903). |
| Internal Coverage | `bootstrapGateway(gateway, routes)`؛ التنفيذ فقط بعد إنشاء gateway عبر Factory وقبل بدء HTTP Transport. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.1, §16.1, §16.3, §20.3, L283, L533, L632, L901–L925 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G025 — Request & Response Orchestration (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C055 | Request Orchestrator | Design Unit | Partially Approved | Very High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.1, §8, §16.1–16.3, §20.5, L285, L538, L613, L621, L634, L945–L974 |
| BE-C056 | Response Orchestrator | Design Unit | Partially Approved | Very High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.1, §8, §16.1–16.3, §20.6, L286, L539, L614, L622, L635, L975–L1034 |

#### BE-C055 — Request Orchestrator

| Field | Value |
|---|---|
| Component ID | BE-C055 |
| Component Name | Request Orchestrator |
| Group ID | BE-G025 |
| Component Type | Design Unit |
| Architecture Section | §7.1, §8, §16.1–16.3, §20.5 |
| Architecture Path | `src/infrastructure/api-engine/core/orchestration/request.orchestrator.ts` |
| Responsibility | تنسيق تسلسل مراحل Inbound حتى dispatch: استقبال وتعريف الطلب، التسجيل في RuntimeStore/Registry، الفحص الأمني وpre-auth rate limit، التوجيه وتثبيت السياسة، المصادقة والصلاحيات وpost-auth rate limit، التحليل والتحقق، إنشاء Context، حجز Idempotency عند اللزوم، Admission، ثم Dispatch. |
| Responsibility Boundaries | ينسق ولا ينفذ منطق المصادقة أو التحقق أو الجدولة بنفسه؛ تسلسل المثال في §20.5 توضيحي وقابل لربط deadlines/cancellation/session validity وفق السياسة. |
| Internal Coverage | `execute(request, runtime)` وتنسيق مكونات Inbound الـ 14 ومكونات Shared ذات الصلة. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.1, §8, §16.1–16.3, §20.5, L285, L538, L613, L621, L634, L945–L974 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

#### BE-C056 — Response Orchestrator

| Field | Value |
|---|---|
| Component ID | BE-C056 |
| Component Name | Response Orchestrator |
| Group ID | BE-G025 |
| Component Type | Design Unit |
| Architecture Section | §7.1, §8, §16.1–16.3, §20.6 |
| Architecture Path | `src/infrastructure/api-engine/core/orchestration/response.orchestrator.ts` |
| Responsibility | تنسيق مسار النجاح (`execute`) ومسار الخطأ (`handleError`) عبر مكونات Outbound لتحويل result أو error إلى استجابة آمنة وإرسالها. |
| Responsibility Boundaries | لا يستدعي Error Handler في مسار النجاح؛ يفصل بين الاستجابة المنطقية والـ wire response؛ لا يرسل استجابة ثانية عند بدء headers/body بالفعل؛ ownership النهائي للـ wire format/serialization/compression ما زال غير محسوم (§20.6 L1033). |
| Internal Coverage | مسار النجاح (`Receiver → Validator → Processor → Sanitizer → Formatter → Status → Headers → Serializer → Compression → Sender`)؛ مسار الخطأ (`handleError`: `Error Handler → safe logical error response → normal preparation subject to delivery state`). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.1, §8, §16.1–16.3, §20.6, L286, L539, L614, L622, L635, L975–L1034 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

### BE-G026 — Completion Coordination (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C057 | Completion Coordinator | Design Unit | Approved | Very High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.1, §8, §16.1–16.4, §20.7, §21.2, L287, L373–L376, L540, L623, L636, L655, L854, L888–L891, L1035–L1038, L1257 |

#### BE-C057 — Completion Coordinator

| Field | Value |
|---|---|
| Component ID | BE-C057 |
| Component Name | Completion Coordinator |
| Group ID | BE-G026 |
| Component Type | Design Unit |
| Architecture Section | §7.1, §8, §16.1–16.4, §20.7 |
| Architecture Path | `src/infrastructure/api-engine/core/orchestration/completion.coordinator.ts` |
| Responsibility | إنهاء الطلب idempotently داخل `finally` بعد التنفيذ والتسليم: إيقاف timers، تنظيف cancellation listeners، تحديث Registry، تسجيل metrics/final events، إنهاء traces، تحرير `permit` بعد actual settlement، إيقاظ/إعادة جدولة المنتظرين، ثم حذف Runtime reference من `RuntimeStore`. |
| Responsibility Boundaries | `complete()` idempotent (لا double permit release، لا double timer disposal، لا تلف بيانات عند التكرار عبر حقل `runtime.completed`)؛ فشل خطوة تنظيف مستقلة لا يمنع إكمال خطوات التنظيف المستقلة الأخرى؛ لا يحرر permit أو يحذف Runtime لمجرد timeout أو disconnect قبل انتهاء التنفيذ الفعلي. |
| Internal Coverage | `complete(runtime)` بالترتيب المنسق عبر `concurrency`, `scheduler`, `timeout`, `cancellation`, `registry`, `runtimeStore`, `performance`, `tracing`, `logger`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.1, §8, §16.1–16.4, §20.7, §21.2, L287, L373–L376, L540, L623, L636, L655, L854, L888–L891, L1035–L1038, L1257 |
| Architecture Status | Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

### BE-G027 — Runtime & Store (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C058 | Request Runtime / createRuntime | Data Structure | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.2, §10.4, §16.1, §16.4, §21.1–21.2, §23.2, L291–L295, L428, L542–L543, L640–L658, L1224–L1257, L1403 |
| BE-C059 | Runtime Store | Design Unit | Approved | Low | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.2, §10.4, §16.1, §16.4, §21.2, §23.2, L293, L428, L544, L657, L1251–L1257, L1404 |

#### BE-C058 — Request Runtime / createRuntime

| Field | Value |
|---|---|
| Component ID | BE-C058 |
| Component Name | Request Runtime / createRuntime |
| Group ID | BE-G027 |
| Component Type | Data Structure |
| Architecture Section | §7.2, §16.1, §16.4, §21.2 |
| Architecture Path | `src/infrastructure/api-engine/core/runtime/request-runtime-context.ts` (مع `gateway-runtime.types.ts`) |
| Responsibility | تمثيل الحالة المؤقتة المحلية للـ instance لكل HTTP request طوال دورة حياته. |
| Responsibility Boundaries | محلي في RAM للـ instance فقط (لا يُوزّع أبدًا عبر الشبكة ولا يُنسخ في Registry)؛ يملك كل حقل كاتبًا وحيدًا معرفًا في §16.4؛ الأنواع الإنتاجية النهائية ما زالت غير محسومة (§21.1 L1224). |
| Internal Coverage | الحقول الـ 17 المستعادة في §21.2 وملاكها في §16.4: `id` (Identifier), `receivedAt` (Receiver), `resultReceivedAt` (Response Receiver), `user` (Authentication), `route` (Router), `policy` (Policy Resolver), `validatedData` (Validator), `context` (Context Manager), `permit` (Concurrency), `deadline` (Timeout), `cancellation` (Cancellation), `trace` (Tracing), `idempotency` (Idempotency), `sendResponse` (Adapter/Gateway), `executionOutcome` & `deliveryOutcome` (orchestration/sender), `completed` (Completion Coordinator)؛ مرفق معها `gateway-runtime.types.ts`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.2, §10.4, §16.1, §16.4, §21.1–21.2, §23.2, L291–L295, L428, L542–L543, L640–L658, L1224–L1257, L1403 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C059 — Runtime Store

| Field | Value |
|---|---|
| Component ID | BE-C059 |
| Component Name | Runtime Store |
| Group ID | BE-G027 |
| Component Type | Design Unit |
| Architecture Section | §7.2, §16.1, §16.4, §21.2, §23.2 |
| Architecture Path | `src/infrastructure/api-engine/core/runtime/request-runtime.store.ts` |
| Responsibility | تخزين مراجع `RequestRuntime` النشطة محليًا داخل `Map` (`set/get/delete`) لترى المكونات المصرح لها تغييرات نفس الكائن. |
| Responsibility Boundaries | يحتفظ بالمرجع نفسه لا نسخة (clone)؛ يبقى محليًا في RAM دائمًا؛ لا يتحول إلى قاعدة بيانات أو سجل auditing؛ يُحذف منه المرجع فقط بعد actual execution settlement والتنظيف. |
| Internal Coverage | عمليات `Map` المحلية: `add`/`set(runtime.id, runtime)`، `get(runtime.id)`، `delete(runtime.id)`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.2, §10.4, §16.1, §16.4, §21.2, §23.2, L293, L428, L544, L657, L1251–L1257, L1404 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### BE-G028 — HTTP Transport (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C060 | Express Adapter | Design Unit | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7, §16.1, §16.7, §20.8, L261, L597, L685–L687, L1043–L1076, L1093 |
| BE-C061 | Request Mapper | Design Unit | Partially Approved | Low | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §16.1, §16.7, §20.8, L262, L598, L685, L1078–L1081, L1093 |
| BE-C062 | Response Mapper | Design Unit | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §14 #4, §16.1, §16.7, §20.8, L263, L506, L599, L685–L687, L1083–L1093 |

#### BE-C060 — Express Adapter

| Field | Value |
|---|---|
| Component ID | BE-C060 |
| Component Name | Express Adapter |
| Group ID | BE-G028 |
| Component Type | Design Unit |
| Architecture Section | §7, §16.1, §16.7, §20.8 |
| Architecture Path | `src/infrastructure/api-engine/adapters/http/express.adapter.ts` |
| Responsibility | ربط إطار Express بـ `GatewayContract` (`initialize`, `start`, `stop`) وإنشاء `sendResponse` callback كـ closure تحتفظ بـ `res` الصحيح لكل طلب وتمريرها مع `RequestContract` إلى `gateway.handleRequest`. |
| Responsibility Boundaries | الوحيد الذي يعرف Express (لا يستورد Core أو Modules Express أبدًا)؛ لا يكرر serialization أو compression؛ أمثلة §20.8 تعليمية، وتبقى body limits وأخطاء JSON parse وclient disconnect وtrusted proxy وتواقيع start/stop النهائية غير محسومة (§16.7, §20.8). |
| Internal Coverage | `initialize()`, `start(port)`, `stop()`؛ `express.json()` المبدئي؛ إنشاء `sendResponse` closure لـ `mapResponse`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7, §16.1, §16.7, §20.8, L261, L597, L685–L687, L1043–L1076, L1093 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C061 — Request Mapper

| Field | Value |
|---|---|
| Component ID | BE-C061 |
| Component Name | Request Mapper |
| Group ID | BE-G028 |
| Component Type | Design Unit |
| Architecture Section | §16.1, §16.7, §20.8 |
| Architecture Path | `src/infrastructure/api-engine/adapters/http/request.mapper.ts` |
| Responsibility | تحويل `Express.Request` إلى `RequestContract` مستقل عن Express. |
| Responsibility Boundaries | تعيين الحقول فقط دون auth أو business logic؛ خضوع حدود body وأخطاء التحليل لقرارات الإنتاج النهائية (§16.7). |
| Internal Coverage | `mapRequest(req)` لإرجاع `{ method, path, headers, body, query, ip }` (مثال §20.8). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §16.1, §16.7, §20.8, L262, L598, L685, L1078–L1081, L1093 |
| Architecture Status | Partially Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### BE-C062 — Response Mapper

| Field | Value |
|---|---|
| Component ID | BE-C062 |
| Component Name | Response Mapper |
| Group ID | BE-G028 |
| Component Type | Design Unit |
| Architecture Section | §16.1, §16.7, §20.8 |
| Architecture Path | `src/infrastructure/api-engine/adapters/http/response.mapper.ts` |
| Responsibility | تحويل `ResponseContract` إلى إرسال فعلي على `Express.Response` بعد التحقق من `headersSent` و`writableEnded` و`destroyed`. |
| Responsibility Boundaries | لا يكرر serialization أو compression؛ يفحص حالة الـ stream قبل الإرسال؛ ملكية wire format و`content-length` وencoding النهائية ما زالت غير محسومة (§14 #4, §16.7). |
| Internal Coverage | `mapResponse(response, res)` لضبط status وheaders وإرسال body بعد فحص الجاهزية. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §14 #4, §16.1, §16.7, §20.8, L263, L506, L599, L685–L687, L1083–L1093 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G029 — Gateway & Route Contracts (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C063 | Gateway Contract | Contract | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.3, §16.1, §16.5, §21, L299, L546, L663, L1099–L1110, L1185 |
| BE-C064 | Route Contract | Contract | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.3, §16.1, §16.5, §21, §21.3, L300, L547, L664, L673, L1112–L1122, L1185, L1285 |
| BE-C073 | GatewayStatus | Data Structure | Unresolved | N/A — Pending Decision | Pending Decision | Final_Backend_Architecture_Report_Updated.md — §7.3, §16.5, §20.1, §21, L309, L673, L833, L1107 |

#### BE-C063 — Gateway Contract

| Field | Value |
|---|---|
| Component ID | BE-C063 |
| Component Name | Gateway Contract |
| Group ID | BE-G029 |
| Component Type | Contract |
| Architecture Section | §7.3, §16.1, §16.5, §21 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/gateway.contract.ts` |
| Responsibility | تحديد واجهة العقد العام لـ Gateway التي يتعامل معها التطبيق والـ HTTP Adapter (العقد الأساسي 1 من 9). |
| Responsibility Boundaries | العقد المذكور في §21 توضيحي (`illustrative`) وليس توقيع إنتاج نهائي. |
| Internal Coverage | الخصائص/الدوال المذكورة في §21: `initialize(): Promise<void>`, `start(): Promise<void>`, `stop(): Promise<void>`, `getStatus(): GatewayStatus`, `registerRoute(route: RouteContract): void`, `handleRequest(request: RequestContract, sendResponse: SendResponse): Promise<void>`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §16.1, §16.5, §21, L299, L546, L663, L1099–L1110, L1185 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C064 — Route Contract

| Field | Value |
|---|---|
| Component ID | BE-C064 |
| Component Name | Route Contract |
| Group ID | BE-G029 |
| Component Type | Contract |
| Architecture Section | §7.3, §16.1, §16.5, §21 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/route.contract.ts` |
| Responsibility | تحديد عقد تعريف المسار المسجل داخل البوابة (العقد الأساسي 2 من 9) ليربط Router وDispatcher وModule Registration. |
| Responsibility Boundaries | تعريف §21 توضيحي؛ يتطلب لاحقًا ربط validation schema وصيغة path params وإخراج `ExecutionContext` النهائي (§7.3, §16.5, §21.3). |
| Internal Coverage | الخصائص المذكورة في §21: `id: string`, `module: string`, `featureId: string`, `path: string`, `method: string`, `authenticationRequired: boolean`, `permission: string \| null`, `policy: ExecutionPolicyContract`, `handler: (context: ExecutionContext) => Promise<unknown>`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §16.1, §16.5, §21, §21.3, L300, L547, L664, L673, L1112–L1122, L1185, L1285 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C073 — GatewayStatus

| Field | Value |
|---|---|
| Component ID | BE-C073 |
| Component Name | GatewayStatus |
| Group ID | BE-G029 |
| Component Type | Data Structure |
| Architecture Section | §7.3, §16.5, §20.1, §21 |
| Architecture Path | `Unspecified in Architecture` (مُرجع في `interfaces/gateway.contract.ts` و`core/lifecycle/`) |
| Responsibility | تمثيل نوع حالة البوابة المعاد من `Gateway.getStatus()` و`LifecycleManager.getStatus()`. |
| Responsibility Boundaries | نوع تصميم إضافي وليس عقدًا أساسيًا عاشرًا؛ شكله النهائي (ومدى تطابقه مع حالات Lifecycle السبعة أو تفاصيل إضافية) غير محسوم صراحة في المصدر (§7.3 L309, §16.5 L673). |
| Internal Coverage | يُستخدم كقيمة مرجعة لـ `getStatus()` في `BE-C051` و`BE-C052` و`BE-C063`؛ الحقول التفصيلية: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §16.5, §20.1, §21, L309, L673, L833, L1107 |
| Architecture Status | Unresolved |
| Design Complexity | N/A — Pending Decision |
| Required Design Level | Pending Decision |

### BE-G030 — Request & Response Contracts (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C065 | Request Contract | Contract | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.3, §16.1, §16.5, §21, L301, L309, L548, L665, L1124–L1132, L1185 |
| BE-C066 | Response Contract | Contract | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.3, §14 #4, §16.1, §16.5, §20.6, §21, L302, L309, L549, L666, L673, L1033, L1134–L1140, L1185 |
| BE-C067 | Error Contract | Contract | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.3, §8, §16.1, §16.5, §21, §21.1, L303, L378, L550, L667, L1142–L1148, L1185, L1224 |

#### BE-C065 — Request Contract

| Field | Value |
|---|---|
| Component ID | BE-C065 |
| Component Name | Request Contract |
| Group ID | BE-G030 |
| Component Type | Contract |
| Architecture Section | §7.3, §16.1, §16.5, §21 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/request.contract.ts` |
| Responsibility | تحديد نموذج الطلب الموحد المستقل عن Express المستخدم عبر البوابة وInbound (العقد الأساسي 3 من 9). |
| Responsibility Boundaries | وجود `body: unknown` لا يغني عن runtime validation؛ تعريف §21 توضيحي؛ path params ما زالت غير محسومة (§7.3, §21). |
| Internal Coverage | الخصائص المذكورة في §21: `method: string`, `path: string`, `headers: Record<string, string \| string[] \| undefined>`, `query: Record<string, unknown>`, `body: unknown`, `ip: string`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §16.1, §16.5, §21, L301, L309, L548, L665, L1124–L1132, L1185 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C066 — Response Contract

| Field | Value |
|---|---|
| Component ID | BE-C066 |
| Component Name | Response Contract |
| Group ID | BE-G030 |
| Component Type | Contract |
| Architecture Section | §7.3, §16.1, §16.5, §21 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/response.contract.ts` |
| Responsibility | تحديد نموذج الاستجابة المنطقية قبل التحويل النهائي على الشبكة (العقد الأساسي 4 من 9). |
| Responsibility Boundaries | تعريف §21 توضيحي؛ التمييز النهائي بين logical body والـ serialized/compressed wire bytes وشكل envelope النهائي غير محسوم (§7.3, §14 #4, §16.5, §20.6). |
| Internal Coverage | الخصائص المذكورة في §21: `requestId: string`, `statusCode: number`, `headers: Record<string, string>`, `body: unknown`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §14 #4, §16.1, §16.5, §20.6, §21, L302, L309, L549, L666, L673, L1033, L1134–L1140, L1185 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C067 — Error Contract

| Field | Value |
|---|---|
| Component ID | BE-C067 |
| Component Name | Error Contract |
| Group ID | BE-G030 |
| Component Type | Contract |
| Architecture Section | §7.3, §8, §16.1, §16.5, §21 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/error.contract.ts` |
| Responsibility | تحديد بنية الخطأ الآمن داخل المحرك واستجابات الخطأ للعميل (العقد الأساسي 5 من 9). |
| Responsibility Boundaries | `details` لا تعني إفشاء عامًا لمعلومات حساسة؛ تعريف §21 توضيحي؛ error taxonomy النهائي وحالة تعطيل الوظيفة الدائم لـ `FEATURE_UNAVAILABLE` ما زالا غير محسومين (§8, §21.1). |
| Internal Coverage | الخصائص المذكورة في §21: `code: string`, `message: string`, `statusCode: number`, `details?: unknown`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §8, §16.1, §16.5, §21, §21.1, L303, L378, L550, L667, L1142–L1148, L1185, L1224 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G031 — Security Contracts (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C068 | Authentication Contract | Contract | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.3, §14 #2, §16.1, §16.5, §21, L304, L504, L551, L668, L1150–L1158, L1185 |
| BE-C069 | Authorization Contract | Contract | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.3, §14 #2, §16.1, §16.5, §21, L305, L504, L552, L669, L1160–L1164, L1185 |
| BE-C072 | ExecutionContext | Data Structure | Unresolved | N/A — Pending Decision | Pending Decision | Final_Backend_Architecture_Report_Updated.md — §7.2–7.3, §14 #1, §16.4–16.5, §21.3, L295, L309, L503, L649, L657, L673, L1285 |

#### BE-C068 — Authentication Contract

| Field | Value |
|---|---|
| Component ID | BE-C068 |
| Component Name | Authentication Contract |
| Group ID | BE-G031 |
| Component Type | Contract |
| Architecture Section | §7.3, §14 #2, §16.1, §16.5, §21 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/authentication.contract.ts` |
| Responsibility | تحديد واجهة التحقق من الهوية ونتيجة المصادقة بين المحرك ومزود الهوية (العقد الأساسي 6 من 9). |
| Responsibility Boundaries | تعريف §21 توضيحي؛ يلزم حسم auth context الأوسع و`tenant` scope ومزود المصادقة قبل الإنتاج (§14 #2, §21 L1185). |
| Internal Coverage | الأنواع المذكورة في §21: `AuthenticationResult { authenticated: boolean; userId: string \| null; sessionId: string \| null }` و`AuthenticationContract { authenticate(request: RequestContract): Promise<AuthenticationResult> }`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §14 #2, §16.1, §16.5, §21, L304, L504, L551, L668, L1150–L1158, L1185 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C069 — Authorization Contract

| Field | Value |
|---|---|
| Component ID | BE-C069 |
| Component Name | Authorization Contract |
| Group ID | BE-G031 |
| Component Type | Contract |
| Architecture Section | §7.3, §14 #2, §16.1, §16.5, §21 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/authorization.contract.ts` |
| Responsibility | تحديد واجهة قرار الصلاحية على مستوى المسار (العقد الأساسي 7 من 9). |
| Responsibility Boundaries | قرار route-level فقط وليس record-level؛ تعريف §21 توضيحي؛ يلزم حسم مزود الصلاحيات وتمرير tenant/scope في التوقيع النهائي (§14 #2, §21). |
| Internal Coverage | الأنواع المذكورة في §21: `AuthorizationResult { allowed: boolean; reason?: string }` و`AuthorizationContract { authorize(userId: string, route: RouteContract): Promise<AuthorizationResult> }`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §14 #2, §16.1, §16.5, §21, L305, L504, L552, L669, L1160–L1164, L1185 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C072 — ExecutionContext

| Field | Value |
|---|---|
| Component ID | BE-C072 |
| Component Name | ExecutionContext |
| Group ID | BE-G031 |
| Component Type | Data Structure |
| Architecture Section | §7.2–7.3, §14 #1, §16.4–16.5, §21, §21.3 |
| Architecture Path | `Unspecified in Architecture` (ينشئه `Context Manager` وتستقبله handlers الموديولات) |
| Responsibility | نقل سياق التنفيذ الموثوق والمقلص إلى handler الموديول دون كشف internals البوابة. |
| Responsibility Boundaries | نوع تصميم إضافي وليس ضمن العقود الأساسية التسعة؛ أصغر من `RequestRuntime` ولا يحوي `sendResponse` أو `permit`؛ توقيعه النهائي وحقوله الدقيقة ما زالت غير محسومة صراحة (§7.3, §14 #1, §16.5, §21.3). |
| Internal Coverage | الحدود الموصوفة في §7.2: validated data، identity/scope الموثوقان، deadline/signal/trace اللازمة؛ التوقيع النهائي: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.2–7.3, §14 #1, §16.4–16.5, §21.3, L295, L309, L503, L649, L657, L673, L1285 |
| Architecture Status | Unresolved |
| Design Complexity | N/A — Pending Decision |
| Required Design Level | Pending Decision |

### BE-G032 — Policy & Transport Contracts (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C070 | Execution Policy Contract | Contract | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.3, §14 #5, §16.1, §16.5, §21, §21.3, L306, L507, L553, L670, L1166–L1174, L1285 |
| BE-C071 | Transport Contract | Contract | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §7.3, §16.1, §16.5, §16.7, §20.8, §21, L307, L554, L671, L1093, L1176–L1185 |

#### BE-C070 — Execution Policy Contract

| Field | Value |
|---|---|
| Component ID | BE-C070 |
| Component Name | Execution Policy Contract |
| Group ID | BE-G032 |
| Component Type | Contract |
| Architecture Section | §7.3, §14 #5, §16.1, §16.5, §21 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/execution-policy.contract.ts` |
| Responsibility | تحديد سياسة التنفيذ على مستوى المسار والسياسات المدمجة (العقد الأساسي 8 من 9). |
| Responsibility Boundaries | تعريف §21 توضيحي؛ القيم الرقمية والخوارزميات وموازين الأولوية وحدود الإهمال لا تُخمن وتنتظر القياس (§14 #5, §19, §21.3). |
| Internal Coverage | الخصائص المذكورة في §21: `timeoutMs: number`, `priority: number`, `rateLimitEnabled: boolean`, `concurrencyEnabled: boolean`, `maxConcurrentRequests: number`, `idempotencyRequired: boolean`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §14 #5, §16.1, §16.5, §21, §21.3, L306, L507, L553, L670, L1166–L1174, L1285 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C071 — Transport Contract

| Field | Value |
|---|---|
| Component ID | BE-C071 |
| Component Name | Transport Contract |
| Group ID | BE-G032 |
| Component Type | Contract |
| Architecture Section | §7.3, §16.1, §16.5, §21 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/transport.contract.ts` |
| Responsibility | تحديد عقد طبقة النقل ودورة حياتها ودالة إرسال الاستجابة `SendResponse` (العقد الأساسي 9 من 9). |
| Responsibility Boundaries | تعريف §21 توضيحي؛ إعدادات المنفذ (`port`) وتواقيع `start/stop` وملكية wire bytes ما زالت بحاجة لحسم (§16.7, §20.8, §21). |
| Internal Coverage | الأنواع المذكورة في §21: `SendResponse = (response: ResponseContract) => void \| Promise<void>` و`TransportContract { initialize(): void \| Promise<void>; start(): Promise<void>; stop(): Promise<void> }`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.3, §16.1, §16.5, §16.7, §20.8, §21, L307, L554, L671, L1093, L1176–L1185 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G033 — Database Connections & Queries (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C074 | Connection Pools | Design Unit | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §3, §6, §14 #3, §19, L76, L240, L505, L789 |
| BE-C075 | Query Execution | Design Unit | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §2 #7, §6, §9, §14 #3, §19, L57, L240, L386, L505, L789 |

#### BE-C074 — Connection Pools

| Field | Value |
|---|---|
| Component ID | BE-C074 |
| Component Name | Connection Pools |
| Group ID | BE-G033 |
| Component Type | Design Unit |
| Architecture Section | §6 Database Infrastructure, §14 #3, §19 |
| Architecture Path | `src/infrastructure/database/` (تفصيل الملفات الداخلية: `Unspecified in Architecture`) |
| Responsibility | امتلاك وإدارة connection pools لقاعدة بيانات PostgreSQL على مستوى البنية التحتية. |
| Responsibility Boundaries | لا يعتمد على أي موديول بزنس؛ أحجام الـ pool وتفاصيل الـ API النهائية غير معتمدة وتنتظر الحسم قبل الإنتاج (§14 #3, §19). |
| Internal Coverage | PostgreSQL connection pool management؛ pool sizing النهائي: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §3, §6, §14 #3, §19, L76, L240, L505, L789 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C075 — Query Execution

| Field | Value |
|---|---|
| Component ID | BE-C075 |
| Component Name | Query Execution |
| Group ID | BE-G033 |
| Component Type | Design Unit |
| Architecture Section | §2 #7, §6 Database Infrastructure, §14 #3, §19 |
| Architecture Path | `src/infrastructure/database/` (تفصيل الملفات الداخلية: `Unspecified in Architecture`) |
| Responsibility | تنفيذ الاستعلامات المهيكلة (`Raw SQL Parameterized`) على PostgreSQL لصالح repositories الموديولات. |
| Responsibility Boundaries | لا ORM ولا Persistence Models؛ كل الموديولات تستخدم parameterized SQL وallowlist للأسماء الديناميكية؛ Database API النهائية غير محسومة (§14 #3, §19). |
| Internal Coverage | Parameterized Raw SQL execution interface؛ قواعد منع cross-module SQL وتطبيق DB constraints/unique indexes (§6). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §2 #7, §6, §9, §14 #3, §19, L57, L240, L386, L505, L789 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### BE-G034 — Database Transactions (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C076 | Transaction Executor | Design Unit | Partially Approved | Very High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §2 #9, §6, §14 #3, §19, L59, L240–L250, L505, L789 |

#### BE-C076 — Transaction Executor

| Field | Value |
|---|---|
| Component ID | BE-C076 |
| Component Name | Transaction Executor |
| Group ID | BE-G034 |
| Component Type | Design Unit |
| Architecture Section | §6 Database Infrastructure, §14 #3, §19 |
| Architecture Path | `src/infrastructure/database/` (تفصيل الملفات الداخلية: `Unspecified in Architecture`) |
| Responsibility | توفير `database.transaction(tx)` لتنفيذ خطوات متعدد الـ repositories داخل نفس الموديول على نفس الاتصال (`COMMIT` أو `ROLLBACK`). |
| Responsibility Boundaries | البنية التحتية تملك الآلية، بينما الموديول (Operations) يملك حدود المعاملة (`transaction boundary`)؛ لا تستخدم خطوات transaction اتصالات عشوائية مختلفة؛ client disconnect أو timeout لا يعنيان rollback تلقائيًا؛ isolation وlocking policies غير محسومة (§14 #3). |
| Internal Coverage | `database.transaction(tx)` وتمرير `tx` لـ repositories الموديول؛ isolation levels وlocking policies: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §2 #9, §6, §14 #3, §19, L59, L240–L250, L505, L789 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

### BE-G035 — Database Lifecycle & Migrations (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C077 | Database Lifecycle | Design Unit | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §4, §6, L119–L133, L240 |
| BE-C078 | Database Health | Design Unit | Partially Approved | Low | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §6, §14 #3, L240, L505 |
| BE-C079 | Migration Runner (unresolved) | Design Unit | Unresolved | N/A — Pending Decision | Pending Decision | Final_Backend_Architecture_Report_Updated.md — §5.4, §14 #3, §19, L219, L505, L789 |

#### BE-C077 — Database Lifecycle

| Field | Value |
|---|---|
| Component ID | BE-C077 |
| Component Name | Database Lifecycle |
| Group ID | BE-G035 |
| Component Type | Design Unit |
| Architecture Section | §4 Application Bootstrap, §6 Database Infrastructure |
| Architecture Path | `src/infrastructure/database/` (تفصيل الملفات الداخلية: `Unspecified in Architecture`) |
| Responsibility | إدارة تهيئة وإغلاق اتصالات قاعدة البيانات ضمن دورة حياة التطبيق (عند `startup`، وreverse cleanup عند الفشل، وبعد settlement عند `shutdown`). |
| Responsibility Boundaries | لا تغلق قاعدة البيانات قبل تسوية الطلبات النشطة أو انتهاء مهلة الإغلاق في shutdown. |
| Internal Coverage | Initialization في Bootstrap؛ graceful shutdown closing بعد settlement؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §4, §6, L119–L133, L240 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C078 — Database Health

| Field | Value |
|---|---|
| Component ID | BE-C078 |
| Component Name | Database Health |
| Group ID | BE-G035 |
| Component Type | Design Unit |
| Architecture Section | §6 Database Infrastructure, §16.6 |
| Architecture Path | `src/infrastructure/database/` (تفصيل الملفات الداخلية: `Unspecified in Architecture`) |
| Responsibility | توفير فحص الحالة الصحية لقاعدة البيانات لتغذية `Health Monitor` (readiness/dependency health). |
| Responsibility Boundaries | فحص تقني لحالة الاتصال فقط دون أي منطق بزنس. |
| Internal Coverage | Health check hook لقاعدة البيانات؛ التفاصيل النهائية للـ Database API: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §6, §14 #3, L240, L505 |
| Architecture Status | Partially Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### BE-C079 — Migration Runner (unresolved)

| Field | Value |
|---|---|
| Component ID | BE-C079 |
| Component Name | Migration Runner (unresolved) |
| Group ID | BE-G035 |
| Component Type | Design Unit |
| Architecture Section | §5.4 Data Gateway, §14 #3, §19 |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | تشغيل migrations الخاصة بجداول الموديولات مركزيًا. |
| Responsibility Boundaries | الموديول يملك تغييرات schema جداوله (`migrations/`)، بينما الآلية المركزية لتشغيلها غير مصممة بعد ومُؤجلة للحسم (§5.4 L219, §14 #3, §19 L789). |
| Internal Coverage | تفاصيل التصميم، الآلية، وترتيب التشغيل: `Unspecified in Architecture` (تُصمم لاحقًا). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5.4, §14 #3, §19, L219, L505, L789 |
| Architecture Status | Unresolved |
| Design Complexity | N/A — Pending Decision |
| Required Design Level | Pending Decision |

### BE-G036 — Module API & Operations (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C080 | Module API / Handler | Module Template | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §5, §5.1, §17.1, §21.3, §23, L152, L183–L188, L697, L1268–L1285, L1373 |
| BE-C081 | Features | Module Template | Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §5, §5.2, §17.1, §23, L154, L189–L194, L698–L716, L1374–L1385 |
| BE-C082 | Workflows | Module Template | Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §5, §5.2, §17.1–17.2, §23, L155, L194, L698, L716, L729 |

#### BE-C080 — Module API / Handler

| Field | Value |
|---|---|
| Component ID | BE-C080 |
| Component Name | Module API / Handler |
| Group ID | BE-G036 |
| Component Type | Module Template |
| Architecture Section | §5.1 `api/`, §17.1, §21.3, §23 |
| Architecture Path | `src/modules/<module-name>/api/` |
| Responsibility | نقطة دخول الموديول من API Engine: تعريف metadata المسارات وتحويل `ExecutionContext` الموثوق إلى مدخلات use case وإرجاع نتيجة منطقية. |
| Responsibility Boundaries | لا تستقبل `Express.Request` أو `Express.Response` ولا ترسل HTTP response؛ تشير إلى `featureId` الثابت دون تكرار قائمة الاعتماديات؛ validation schema النهائية للـ route غير محسومة (§21.3 L1285). |
| Internal Coverage | تعريف `routes` (`id`, `module`, `featureId`, `method`, `path`, `authenticationRequired`, `permission`, `policy`, `handler`)؛ مثال `modules/customers/api/routes.ts`؛ فحص الإتاحة قبل dispatch ثم داخل مدخل العملية. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §5.1, §17.1, §21.3, §23, L152, L183–L188, L697, L1268–L1285, L1373 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C081 — Features

| Field | Value |
|---|---|
| Component ID | BE-C081 |
| Component Name | Features |
| Group ID | BE-G036 |
| Component Type | Module Template |
| Architecture Section | §5.2 `operations/`, §17.1, §23 |
| Architecture Path | `src/modules/<module-name>/operations/features/` |
| Responsibility | تنفيذ use cases المستقلة للموديول وتنسيق الفروع الثلاثة: `business/` و`data-gateway/internal/` و`integration/`، مع تحديد `transaction boundary` عند اللزوم. |
| Responsibility Boundaries | لا تكتب SQL ولا تعيد تنفيذ auth أو rate limits؛ تعيد فحص الإتاحة داخل العملية قبل أي side effect لحماية الاستدعاءات الداخلية أيضًا؛ لا تعامل الإتاحة كبديل عن authorization أو business rules. |
| Internal Coverage | تنسيق Business Rules/Calculations/Functions + Internal Data Gateway + Integration Imports + `database.transaction(tx)`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §5.2, §17.1, §23, L154, L189–L194, L698–L716, L1374–L1385 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C082 — Workflows

| Field | Value |
|---|---|
| Component ID | BE-C082 |
| Component Name | Workflows |
| Group ID | BE-G036 |
| Component Type | Module Template |
| Architecture Section | §5.2 `operations/`, §17.1–17.2, §23 |
| Architecture Path | `src/modules/<module-name>/operations/workflows/` |
| Responsibility | تنسيق خطوات متعددة أو عبر موديولات عند وجود تعقيد حقيقي، مع تحديد `transaction boundary` والـ owner وسلوك failure بوضوح. |
| Responsibility Boundaries | لا يُنشأ wrapper مفروض لكل feature؛ لا يفترض distributed transaction أو event bus أو compensation دون تصميم خاص بالحالة. |
| Internal Coverage | تنسيق multi-step features؛ تحديد transaction boundary وowner وسلوك الفشل؛ تغطية `workflows.dependencies.ts`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §5.2, §17.1–17.2, §23, L155, L194, L698, L716, L729 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### BE-G037 — Module Business Layer (6)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C083 | Business Entities | Module Template | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §5, §5.3, §23, L157, L198–L200, L1384 |
| BE-C084 | Business Rules | Module Template | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §5, §5.3, §17.1, L158, L198–L201, L700 |
| BE-C085 | Business Calculations | Module Template | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §5, §5.3, §17.1, L159, L198–L202, L701 |
| BE-C086 | Business Functions | Module Template | Approved | Low | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §5, §5.3, §17.1, L160, L198–L203, L702, L716 |
| BE-C087 | Business Types | Module Template | Approved | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — §5, §5.3, L161, L204 |
| BE-C088 | Business Errors | Module Template | Approved | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — §5, §5.3, L162, L204 |

#### BE-C083 — Business Entities

| Field | Value |
|---|---|
| Component ID | BE-C083 |
| Component Name | Business Entities |
| Group ID | BE-G037 |
| Component Type | Module Template |
| Architecture Section | §5.3 `business/`, §23 |
| Architecture Path | `src/modules/<module-name>/business/entities/` |
| Responsibility | تمثيل المفاهيم والكيانات التجارية الخالصة داخل الموديول. |
| Responsibility Boundaries | ليست ORM models ولا طبقة persistence؛ خالية تمامًا من I/O أو SQL أو HTTP أو Express أو استدعاء موديول آخر. |
| Internal Coverage | Domain entities الخالصة للموديول؛ بلا dependencies علوية أو I/O. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §5.3, §23, L157, L198–L200, L1384 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C084 — Business Rules

| Field | Value |
|---|---|
| Component ID | BE-C084 |
| Component Name | Business Rules |
| Group ID | BE-G037 |
| Component Type | Module Template |
| Architecture Section | §5.3 `business/`, §17.1 |
| Architecture Path | `src/modules/<module-name>/business/rules/` |
| Responsibility | تحديد شروط السماح والمنع والقواعد التجارية الخالصة للعمليات. |
| Responsibility Boundaries | خالية من I/O (لا DB/HTTP/Express/other modules)؛ يتم استدعاؤها من `Operations` فقط. |
| Internal Coverage | Domain allow/deny conditions and invariants checks. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §5.3, §17.1, L158, L198–L201, L700 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C085 — Business Calculations

| Field | Value |
|---|---|
| Component ID | BE-C085 |
| Component Name | Business Calculations |
| Group ID | BE-G037 |
| Component Type | Module Template |
| Architecture Section | §5.3 `business/`, §17.1 |
| Architecture Path | `src/modules/<module-name>/business/calculations/` |
| Responsibility | تنفيذ الحسابات التجارية الخالصة داخل الموديول. |
| Responsibility Boundaries | خالية من I/O؛ للأموال تُحدد العملة والدقة والتقريب وتمثيل القيم صراحة قبل التنفيذ. |
| Internal Coverage | Domain formulas & monetary calculations (currency, precision, rounding, value representation). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §5.3, §17.1, L159, L198–L202, L701 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C086 — Business Functions

| Field | Value |
|---|---|
| Component ID | BE-C086 |
| Component Name | Business Functions |
| Group ID | BE-G037 |
| Component Type | Module Template |
| Architecture Section | §5.3 `business/`, §17.1 |
| Architecture Path | `src/modules/<module-name>/business/functions/` |
| Responsibility | تنفيذ المنطق التجاري الخالص الذي لا يندرج تحت entities أو rules أو calculations. |
| Responsibility Boundaries | خالية من I/O؛ يجب عدم خلطها مع `data-gateway/internal/functions/` المخصصة للوصول للبيانات. |
| Internal Coverage | Pure domain helper logic. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §5.3, §17.1, L160, L198–L203, L702, L716 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### BE-C087 — Business Types

| Field | Value |
|---|---|
| Component ID | BE-C087 |
| Component Name | Business Types |
| Group ID | BE-G037 |
| Component Type | Module Template |
| Architecture Section | §5.3 `business/` |
| Architecture Path | `src/modules/<module-name>/business/types/` |
| Responsibility | تعريف الأنواع التجارية الخاصة بالموديول. |
| Responsibility Boundaries | خاصة بالموديول؛ لا تنتقل إلى `shared/types/` إلا إذا كانت عامة ومستقرة فعلًا. |
| Internal Coverage | Module-scoped domain types. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §5.3, L161, L204 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### BE-C088 — Business Errors

| Field | Value |
|---|---|
| Component ID | BE-C088 |
| Component Name | Business Errors |
| Group ID | BE-G037 |
| Component Type | Module Template |
| Architecture Section | §5.3 `business/` |
| Architecture Path | `src/modules/<module-name>/business/errors/` |
| Responsibility | تعريف الأخطاء التجارية الخاصة بالموديول. |
| Responsibility Boundaries | خاصة بالموديول؛ لا تنتقل إلى `shared/` إلا إن كانت عامة فعلًا؛ يحوّلها `Error Handler` عند الخروج إلى استجابة آمنة. |
| Internal Coverage | Module-scoped domain errors. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §5.3, L162, L204 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### BE-G038 — Module Persistence (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C089 | Internal Functions | Module Template | Approved | Low | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §5, §5.4, §17.1, L165, L208–L216, L706, L716 |
| BE-C090 | Repositories | Module Template | Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — §2 #4, §5, §5.4, §6, §9, §17.1, L54, L166, L212, L217, L221, L245–L250, L386, L707 |
| BE-C091 | Mappers | Module Template | Approved | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — §5, §5.4, §17.1, L167, L218, L708, L716 |
| BE-C092 | Migrations | Module Template | Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §5, §5.4, L168, L219, L221 |

#### BE-C089 — Internal Functions

| Field | Value |
|---|---|
| Component ID | BE-C089 |
| Component Name | Internal Functions |
| Group ID | BE-G038 |
| Component Type | Module Template |
| Architecture Section | §5.4 `data-gateway/internal/`, §17.1 |
| Architecture Path | `src/modules/<module-name>/data-gateway/internal/functions/` |
| Responsibility | تجميع وصول البيانات أو التحويل أو العزل المفيد للعملية بين Operations وRepositories. |
| Responsibility Boundaries | لا تُنشأ وظيفة تطابق repository call بلا قيمة؛ لا تُخلط مع `business/functions/`. |
| Internal Coverage | تنسيق data access أو mapping/isolation عند وجود قيمة مضافة فقط. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §5.4, §17.1, L165, L208–L216, L706, L716 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### BE-C090 — Repositories

| Field | Value |
|---|---|
| Component ID | BE-C090 |
| Component Name | Repositories |
| Group ID | BE-G038 |
| Component Type | Module Template |
| Architecture Section | §2 #4, §5.4 `data-gateway/internal/`, §6, §17.1 |
| Architecture Path | `src/modules/<module-name>/data-gateway/internal/repositories/` |
| Responsibility | امتلاك وتنفيذ Raw SQL Parameterized الخاص بجداول الموديول فقط باستخدام `executor/transaction` وبيانات محددة، مع projection للحقول اللازمة. |
| Responsibility Boundaries | ممنوع استيراد repository موديول آخر أو تنفيذ cross-module SQL؛ لا يستقبل request/runtime كاملًا؛ يلتزم بـ allowlist للأسماء الديناميكية وDB constraints/unique indexes. |
| Internal Coverage | Parameterized Raw SQL لجداول الموديول؛ استقبال `tx`/executor محدد؛ projection؛ استعلامات tenant-scoped حيث يلزم. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §2 #4, §5, §5.4, §6, §9, §17.1, L54, L166, L212, L217, L221, L245–L250, L386, L707 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C091 — Mappers

| Field | Value |
|---|---|
| Component ID | BE-C091 |
| Component Name | Mappers |
| Group ID | BE-G038 |
| Component Type | Module Template |
| Architecture Section | §5.4 `data-gateway/internal/`, §17.1 |
| Architecture Path | `src/modules/<module-name>/data-gateway/internal/mappers/` |
| Responsibility | تحويل row/storage representation العائد من PostgreSQL إلى module representation. |
| Responsibility Boundaries | لا تنفذ SQL ولا تصل إلى PostgreSQL مباشرة ولا تحتوي authorization complex. |
| Internal Coverage | Row-to-module data transformation. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §5.4, §17.1, L167, L218, L708, L716 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### BE-C092 — Migrations

| Field | Value |
|---|---|
| Component ID | BE-C092 |
| Component Name | Migrations |
| Group ID | BE-G038 |
| Component Type | Module Template |
| Architecture Section | §5.4 `data-gateway/internal/` |
| Architecture Path | `src/modules/<module-name>/data-gateway/internal/migrations/` |
| Responsibility | امتلاك ملفات تغييرات الـ schema الخاصة بجداول الموديول فقط. |
| Responsibility Boundaries | ممنوع تعديل tables موديول آخر بدون قرار تكامل معلن؛ آلية التشغيل المركزية (`BE-C079`) غير مصممة بعد. |
| Internal Coverage | Module-owned PostgreSQL schema migration scripts. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §5.4, L168, L219, L221 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G039 — Module Integration Boundary (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C093 | Integration Imports | Module Template | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, §17.2, §23.1, §24 (M14), L140, L170, L223–L235, L721, L1386–L1397, L1438 |
| BE-C094 | Integration Exports | Module Template | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, §17.2, §23.1, L140, L171, L223–L235, L723, L1392 |
| BE-C095 | Integration Contracts | Module Template | Partially Approved | High | Full Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §5, §5.5, §14 #8, §17.2, L172, L175, L234, L510, L727 |

#### BE-C093 — Integration Imports

| Field | Value |
|---|---|
| Component ID | BE-C093 |
| Component Name | Integration Imports |
| Group ID | BE-G039 |
| Component Type | Module Template |
| Architecture Section | §4.1, §5.5 `integration/`, §17.2, §23.1 |
| Architecture Path | `src/modules/<module-name>/integration/imports/` |
| Responsibility | تعريف واستهلاك الوظائف والعمليات الخارجية المطلوبة من موديولات أخرى عبر functions محقونة مربوطة بعقد مصرح به. |
| Responsibility Boundaries | تستبدل `data-gateway/external/` القديمة؛ تمر عبر `availability guard → authorized contract binding`؛ لا تفترض HTTP داخليًا ولا تقرأ جداول/repositories المزوّد؛ تحافظ على caller/tenant context و`tx` المصرح به. |
| Internal Coverage | Injected local import functions (مثل `getCustomerSummary(customerId)` في مثال Accounting ← Customers)؛ قابلة للاستبدال مستقبليًا بـ remote adapter (`BE-C118`, `M14`). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, §17.2, §23.1, §24 (M14), L140, L170, L223–L235, L721, L1386–L1397, L1438 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C094 — Integration Exports

| Field | Value |
|---|---|
| Component ID | BE-C094 |
| Component Name | Integration Exports |
| Group ID | BE-G039 |
| Component Type | Module Template |
| Architecture Section | §4.1, §5.5 `integration/`, §17.2, §23.1 |
| Architecture Path | `src/modules/<module-name>/integration/exports/` |
| Responsibility | تحديد وتقديم الوظائف والعمليات المسموح بتصديرها من الموديول لباقي النظام عبر عقود معلنة. |
| Responsibility Boundaries | لا تعرض repositories أو جداول داخلية مباشرة؛ الربط يتم مركزيًا عبر Module Manager مع رفض المزوّدين المتعارضين. |
| Internal Coverage | Exported capabilities bound to provider internal functions/operations (مثل export `customers.getSummary`). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, §17.2, §23.1, L140, L171, L223–L235, L723, L1392 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### BE-C095 — Integration Contracts

| Field | Value |
|---|---|
| Component ID | BE-C095 |
| Component Name | Integration Contracts |
| Group ID | BE-G039 |
| Component Type | Module Template |
| Architecture Section | §5.5 `integration/`, §14 #8, §18.1, §25 (A02) |
| Architecture Path | `src/modules/<module-name>/integration/contracts/` (مع `src/modules/<module-name>/integration/index.ts`) |
| Responsibility | تحديد عقود التكامل المصرح بها للوظائف المستوردة والمصدرة: `input`, `output`, `errors`, `caller scope`, `side effects`, و`versioning`. |
| Responsibility Boundaries | لا يسمح binding باستدعاء capability غير معلنة؛ تفاصيل التوقيعات والإصدار النهائية ما زالت غير محسومة (§14 #8). |
| Internal Coverage | حقول العقد الستة: `input`, `output`, `errors`, `caller scope`, `side effects`, `versioning`؛ بوابة `integration/index.ts`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §5, §5.5, §14 #8, §17.2, L172, L175, L234, L510, L727 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### BE-G040 — Module Dependency Definitions (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C096 | Module Dependencies | Module Template | Proposed | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, L144, L173, L234 |
| BE-C097 | Features Dependencies | Module Template | Proposed | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, §23.1, L144, L173, L234, L1397 |
| BE-C098 | Workflows Dependencies | Module Template | Proposed | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, L144, L173, L234 |
| BE-C099 | API Dependencies | Module Template | Proposed | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, L144, L173, L234 |

#### BE-C096 — Module Dependencies

| Field | Value |
|---|---|
| Component ID | BE-C096 |
| Component Name | Module Dependencies |
| Group ID | BE-G040 |
| Component Type | Module Template |
| Architecture Section | §4.1, §5.5 `integration/dependencies/` |
| Architecture Path | `src/modules/<module-name>/integration/dependencies/module.dependencies.ts` |
| Responsibility | تعريف الاعتماديات الأساسية على مستوى الموديول بالكامل (`dependsOn`). |
| Responsibility Boundaries | الاعتماد الأساسي فقط يعطل الموديول كله عند غيابه؛ `dependsOn: []` يعني لا اعتماد إضافي؛ مصدر واحد لكل تعريف. |
| Internal Coverage | Module-level `dependsOn` declarations المستوردة إلى `BE-C007` (`Dependency Collector`). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, L144, L173, L234 |
| Architecture Status | Proposed |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### BE-C097 — Features Dependencies

| Field | Value |
|---|---|
| Component ID | BE-C097 |
| Component Name | Features Dependencies |
| Group ID | BE-G040 |
| Component Type | Module Template |
| Architecture Section | §4.1, §5.5 `integration/dependencies/`, §23.1 |
| Architecture Path | `src/modules/<module-name>/integration/dependencies/features.dependencies.ts` |
| Responsibility | تعريف الاعتماديات على مستوى كل Feature (`dependsOn`), مثل `accounting.createInvoice: { dependsOn: ["customers.getSummary"] }` مقابل `accounting.readInvoices: { dependsOn: [] }`. |
| Responsibility Boundaries | مصدر واحد لكل تعريف؛ عند غياب اعتماد فرعي تتوقف الوظيفة المتأثرة فقط دون باقي الموديول. |
| Internal Coverage | Feature-level `dependsOn` map. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, §23.1, L144, L173, L234, L1397 |
| Architecture Status | Proposed |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### BE-C098 — Workflows Dependencies

| Field | Value |
|---|---|
| Component ID | BE-C098 |
| Component Name | Workflows Dependencies |
| Group ID | BE-G040 |
| Component Type | Module Template |
| Architecture Section | §4.1, §5.5 `integration/dependencies/` |
| Architecture Path | `src/modules/<module-name>/integration/dependencies/workflows.dependencies.ts` |
| Responsibility | تعريف الاعتماديات على مستوى الـ Workflows المركبة داخل الموديول (`dependsOn`). |
| Responsibility Boundaries | مصدر واحد لكل تعريف؛ يتطلب جميع العناصر في القائمة غير الفارغة. |
| Internal Coverage | Workflow-level `dependsOn` map. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, L144, L173, L234 |
| Architecture Status | Proposed |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### BE-C099 — API Dependencies

| Field | Value |
|---|---|
| Component ID | BE-C099 |
| Component Name | API Dependencies |
| Group ID | BE-G040 |
| Component Type | Module Template |
| Architecture Section | §4.1, §5.1, §5.5 `integration/dependencies/` |
| Architecture Path | `src/modules/<module-name>/integration/dependencies/api.dependencies.ts` |
| Responsibility | تجميع/ربط اعتماديات نقاط الـ API والـ capabilities حيث يشير الـ route إلى `featureId` بدل نسخ القائمة. |
| Responsibility Boundaries | الـ route يشير إلى `featureId` فقط دون تكرار قائمة `dependsOn` في كل مكان. |
| Internal Coverage | API/capability-level dependency definitions ضمن مصدر تعريف موحد. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, L144, L173, L234 |
| Architecture Status | Proposed |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### BE-G041 — Module Availability State (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C100 | Availability Store | Module Template | Proposed | Low | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, L144, L174, L234 |
| BE-C101 | Availability Selectors | Module Template | Proposed | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — L4, §5, §5.2, §5.5, L174, L191, L234 |

#### BE-C100 — Availability Store

| Field | Value |
|---|---|
| Component ID | BE-C100 |
| Component Name | Availability Store |
| Group ID | BE-G041 |
| Component Type | Module Template |
| Architecture Section | §4.1, §5.5 `integration/state/` |
| Architecture Path | `src/modules/<module-name>/integration/state/availability.store.ts` |
| Responsibility | استقبال وحفظ `Availability Snapshot` غير القابل للتعديل (read-only) الموزع مركزيًا من `Availability Distributor`. |
| Responsibility Boundaries | لا يعدّل الموديول هذا المخزن بنفسه؛ لا يعيد بناء graph الاعتماديات محليًا. |
| Internal Coverage | تخزين read-only snapshot محليًا شاملة `revision`, `available`, `missing/reasons`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5, §5.5, L144, L174, L234 |
| Architecture Status | Proposed |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### BE-C101 — Availability Selectors

| Field | Value |
|---|---|
| Component ID | BE-C101 |
| Component Name | Availability Selectors |
| Group ID | BE-G041 |
| Component Type | Module Template |
| Architecture Section | §5.2, §5.5 `integration/state/` |
| Architecture Path | `src/modules/<module-name>/integration/state/availability.selectors.ts` |
| Responsibility | قراءة حالة الإتاحة وأسباب المنع من `Availability Store` لصالح Operations وModule guards. |
| Responsibility Boundaries | قراءة فقط؛ لا تُعامل نتيجة الإتاحة كبديل عن authorization أو business rules. |
| Internal Coverage | Selectors لاستعلام إتاحة feature/workflow/capability وأسباب عدم الإتاحة. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §5, §5.2, §5.5, L174, L191, L234 |
| Architecture Status | Proposed |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### BE-G042 — Module Configuration & Definition (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C102 | Module Config | Module Template | Approved | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — §4.1, §5, L142–L144, L176 |
| BE-C103 | Module Definition / module.ts | Module Template | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §4.1, §5, §14 #8, §19, §21.3, L144, L177–L180, L510, L790, L1285 |
| BE-C104 | Public Interface / index.ts | Module Template | Approved | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — §5, §21.3, L181, L1285 |

#### BE-C102 — Module Config

| Field | Value |
|---|---|
| Component ID | BE-C102 |
| Component Name | Module Config |
| Group ID | BE-G042 |
| Component Type | Module Template |
| Architecture Section | §4.1, §5 |
| Architecture Path | `src/modules/<module-name>/config/` |
| Responsibility | تحديد إعدادات الموديول ومتطلبات التكوين الخاصة به (`required configuration`). |
| Responsibility Boundaries | لا يحتوي على إعدادات Core العامة؛ تغير التكوين يستدعي إعادة فحص الإتاحة في Module Manager؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Internal Coverage | Module-specific settings & required configuration declarations. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §4.1, §5, L142–L144, L176 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### BE-C103 — Module Definition / module.ts

| Field | Value |
|---|---|
| Component ID | BE-C103 |
| Component Name | Module Definition / module.ts |
| Group ID | BE-G042 |
| Component Type | Module Template |
| Architecture Section | §4.1, §5, §14 #8, §21.3 |
| Architecture Path | `src/modules/<module-name>/module.ts` |
| Responsibility | تعريف وتركيب الموديول للتسجيل في `Module Manager` (`id`, `version`, `routes`, `imports`, `exports`, `required configuration`, `dependencies`, و`lifecycle hooks` عند الحاجة). |
| Responsibility Boundaries | تفاصيل manifest/registry النهائية وواجهات Module Manager ما زالت غير محسومة (§4.1 L144, §14 #8, §19, §21.3). |
| Internal Coverage | تعريفات التسجيل وربط `api/`, `integration/`, `config/`, ومجلدات الاختبارات الداخلية `tests/unit/` و`tests/integration/` (§5 L177–L179). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §4.1, §5, §14 #8, §19, §21.3, L144, L177–L180, L510, L790, L1285 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C104 — Public Interface / index.ts

| Field | Value |
|---|---|
| Component ID | BE-C104 |
| Component Name | Public Interface / index.ts |
| Group ID | BE-G042 |
| Component Type | Module Template |
| Architecture Section | §5, §21.3 |
| Architecture Path | `src/modules/<module-name>/index.ts` |
| Responsibility | نقطة الدخول العامة الوحيدة للموديول لتصدير definition المسموح بها للخارج. |
| Responsibility Boundaries | لا يصدر internals أو repositories أو مكونات داخلية؛ لا يُستورد منه مباشرًة من موديول آخر لتخطي `integration/`. |
| Internal Coverage | إعادة تصدير الـ module definition والحدود العامة المسموح بها فقط. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §5, §21.3, L181, L1285 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### BE-G043 — Shared Resources (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C105 | Shared Types | Data Structure | Approved | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — §2 #5, §3, §3.1–3.2, §5.3, L55, L83, L101, L110, L204 |
| BE-C106 | Shared Contracts | Contract | Approved | Low | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §2 #5, §3, §3.1–3.2, L55, L84, L101, L110 |
| BE-C107 | Shared Utils | Utility | Approved | Low | Basic Specification | Final_Backend_Architecture_Report_Updated.md — §2 #5, §3, §3.1–3.2, L55, L85, L101, L110 |

#### BE-C105 — Shared Types

| Field | Value |
|---|---|
| Component ID | BE-C105 |
| Component Name | Shared Types |
| Group ID | BE-G043 |
| Component Type | Data Structure |
| Architecture Section | §2 #5, §3, §3.1–3.2, §5.3 |
| Architecture Path | `src/shared/types/` |
| Responsibility | توفير الأنواع العامة والمستقرة المشتركة بين Core وInfrastructure وModules. |
| Responsibility Boundaries | لا يعتمد `shared` على `core` أو `infrastructure` أو `modules`؛ لا يُنقل إليه نوع من موديول إلا إذا كان عامًا حقًا. |
| Internal Coverage | General stable TypeScript types؛ تفاصيل الملفات الفرعية: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §2 #5, §3, §3.1–3.2, §5.3, L55, L83, L101, L110, L204 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### BE-C106 — Shared Contracts

| Field | Value |
|---|---|
| Component ID | BE-C106 |
| Component Name | Shared Contracts |
| Group ID | BE-G043 |
| Component Type | Contract |
| Architecture Section | §2 #5, §3, §3.1–3.2 |
| Architecture Path | `src/shared/contracts/` |
| Responsibility | توفير العقود العامة المستقرة المشتركة عبر الطبقات دون business logic خاص. |
| Responsibility Boundaries | مستقل تمامًا عن الطبقات الأعلى؛ لا يكون مخزنًا لكود بزنس مشترك بالصدفة. |
| Internal Coverage | General cross-layer contracts؛ تفاصيل الملفات الفرعية: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §2 #5, §3, §3.1–3.2, L55, L84, L101, L110 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### BE-C107 — Shared Utils

| Field | Value |
|---|---|
| Component ID | BE-C107 |
| Component Name | Shared Utils |
| Group ID | BE-G043 |
| Component Type | Utility |
| Architecture Section | §2 #5, §3, §3.1–3.2 |
| Architecture Path | `src/shared/utils/` |
| Responsibility | توفير الدوال والأدوات المساعدة العامة المستقرة عبر التطبيق. |
| Responsibility Boundaries | خالية من business logic ومن الاعتماد على Core أو Infrastructure أو Modules. |
| Internal Coverage | General pure utilities؛ تفاصيل الملفات الفرعية: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §2 #5, §3, §3.1–3.2, L55, L85, L101, L110 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### BE-G044 — Availability & Capabilities Contracts (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C108 | Availability Reader | Interface | Proposed | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §7.4, §14 #8, §16.6, §19, §20.2–20.3, §21.1, §21.3, L328, L510, L677, L790, L869, L881, L924, L1209, L1282 |
| BE-C109 | Availability Snapshot | Data Structure | Proposed | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5.5, §9, §14 #8, §19, L142–L144, L234, L385, L510, L790 |
| BE-C110 | Capabilities API / GET /system/capabilities | Contract | Proposed | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — L4, §9, §12, §14 #8, §19, L385, L466, L510, L790 |

#### BE-C108 — Availability Reader

| Field | Value |
|---|---|
| Component ID | BE-C108 |
| Component Name | Availability Reader |
| Group ID | BE-G044 |
| Component Type | Interface |
| Architecture Section | §7.4 (IN-14), §16.6, §20.2–20.3, §21.1, §21.3 |
| Architecture Path | `Unspecified in Architecture` (يُحقن عبر GatewayFactory في `RequestDispatcher`) |
| Responsibility | واجهة قراءة إتاحة الميزات التي يستخدمها `RequestDispatcher` (`assertAvailable(route.featureId, context)`) للتحقق من الجاهزية قبل استدعاء handler المسجل. |
| Responsibility Boundaries | لا يعرف API Engine مصدر القراءة الداخلي (`ModuleManager`)؛ يرفض عند عدم الإتاحة بخطأ `FEATURE_UNAVAILABLE` آمن؛ عقده النهائي قيد التثبيت (§14 #8, §19). |
| Internal Coverage | `assertAvailable(featureId, context)` (مثال توضيحي §21.1 L1209). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §7.4, §14 #8, §16.6, §19, §20.2–20.3, §21.1, §21.3, L328, L510, L677, L790, L869, L881, L924, L1209, L1282 |
| Architecture Status | Proposed |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C109 — Availability Snapshot

| Field | Value |
|---|---|
| Component ID | BE-C109 |
| Component Name | Availability Snapshot |
| Group ID | BE-G044 |
| Component Type | Data Structure |
| Architecture Section | §4.1, §5.5, §9, §14 #8, §19 |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | تمثيل لقطة الإتاحة غير القابلة للتعديل الموزعة على الموديولات والمحفوظة في `ModuleManager` (تحتفظ بـ `revision`, `available`, `missing/reasons` وخريطة forward/reverse). |
| Responsibility Boundaries | read-only داخل الموديولات؛ شكله النهائي غير محسوم (§14 #8, §19 L790). |
| Internal Coverage | الحقول الموصوفة في §4.1 و§9: `revision`, `available`, `missing/reasons`, `forward/reverse` map (في Core)، و`modules`/`capabilities` في استجابة `/system/capabilities`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §4.1, §5.5, §9, §14 #8, §19, L142–L144, L234, L385, L510, L790 |
| Architecture Status | Proposed |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C110 — Capabilities API / GET /system/capabilities

| Field | Value |
|---|---|
| Component ID | BE-C110 |
| Component Name | Capabilities API / GET /system/capabilities |
| Group ID | BE-G044 |
| Component Type | Contract |
| Architecture Section | §9 Security, §12, §14 #8, §19 |
| Architecture Path | `Unspecified in Architecture` (HTTP Endpoint: `GET /system/capabilities`) |
| Responsibility | توفير حالة الموديولات والوظائف العامة للفرونت إند بعد التحقق من الهوية والنطاق (`tenant/user` والصلاحيات) لمزامنة الإتاحة. |
| Responsibility Boundaries | لا يعرض internals أو dependency graph لمستخدم غير مصرح؛ الـ snapshot ليس تصريحًا أمنيًا (الباك يظل المرجع النهائي)؛ شكل المزامنة النهائي والعقد غير محسومين (§14 #8, §19). |
| Internal Coverage | المثال التوضيحي في §9 L385: `{ revision: 12, modules: { accounting: true }, capabilities: { "accounting.createInvoice": false } }`؛ إعادة الجلب عند التهيئة أو تغير السياق/الـ revision أو خطأ عدم الإتاحة. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — L4, §9, §12, §14 #8, §19, L385, L466, L510, L790 |
| Architecture Status | Proposed |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G045 — Durable / Operational Store Contracts (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C111 | RateLimitStore | Contract | Proposed | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1, §21.4, L412, L758, L1287–L1305 |
| BE-C112 | IdempotencyStore | Contract | Unresolved | N/A — Pending Decision | Pending Decision | Final_Backend_Architecture_Report_Updated.md — §2 #10, §9, §10.1, §10.4, §14 #6, §18.1, §22.3 (SH-35), L60, L389–L390, L405, L431, L508, L758, L1358 |

#### BE-C111 — RateLimitStore

| Field | Value |
|---|---|
| Component ID | BE-C111 |
| Component Name | RateLimitStore |
| Group ID | BE-G045 |
| Component Type | Contract |
| Architecture Section | §10.2, §18.1 (A01), §21.4 |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | فصل `Rate Limiter` عن آلية التخزين عبر عقد ذري (`consume(key, policy)`) يدعم Memory provider محلي في V1 وprovider موزع مستقبليًا عند الحاجة للحد العام. |
| Responsibility Boundaries | عقد متخصص لمشكلة rate limiting فقط (لا generic KV abstraction)؛ لا يفرض Redis في V1؛ ضمانات atomicity وexpiry وسلوك الفشل توثق قبل أي مزوّد موزع (§21.4). |
| Internal Coverage | المثال التوضيحي في §21.4: `consume(key: string, policy: RateLimitPolicy): Promise<RateLimitDecision>`؛ تطبيقات: Local Memory الآن، Future Distributed لاحقًا. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1, §21.4, L412, L758, L1287–L1305 |
| Architecture Status | Proposed |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C112 — IdempotencyStore

| Field | Value |
|---|---|
| Component ID | BE-C112 |
| Component Name | IdempotencyStore |
| Group ID | BE-G045 |
| Component Type | Contract |
| Architecture Section | §9, §10.1, §10.4, §14 #6, §18.1 (A01), §22.3 (SH-35) |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | توفير تخزين دائم (durable) لعمليات الـ idempotency الحساسة عبر PostgreSQL في V1 وقابل للمشاركة عبر instances لاحقًا. |
| Responsibility Boundaries | لا يجوز الاعتماد على الذاكرة المحلية وحدها أو Redis lock وحده؛ schema الـ idempotency وعلاقتها transactionally بعمليات البزنس ما زالت قرارًا معلقًا (§14 #6). |
| Internal Coverage | حفظ key + caller/tenant scope + operation + canonical fingerprint + atomic reservation + durable result reference؛ التفاصيل النهائية للـ schema: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §2 #10, §9, §10.1, §10.4, §14 #6, §18.1, §22.3 (SH-35), L60, L389–L390, L405, L431, L508, L758, L1358 |
| Architecture Status | Unresolved |
| Design Complexity | N/A — Pending Decision |
| Required Design Level | Pending Decision |

### BE-G046 — Security Providers (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C113 | Authentication Provider | Design Unit | Unresolved | N/A — Pending Decision | Pending Decision | Final_Backend_Architecture_Report_Updated.md — §7.4, §14 #2, §14 #9, §21, L320, L504, L511, L1185 |
| BE-C114 | Authorization Provider | Design Unit | Unresolved | N/A — Pending Decision | Pending Decision | Final_Backend_Architecture_Report_Updated.md — §7.4, §9, §14 #2, §14 #9, §21, L321, L385, L504, L511, L1185 |

#### BE-C113 — Authentication Provider

| Field | Value |
|---|---|
| Component ID | BE-C113 |
| Component Name | Authentication Provider |
| Group ID | BE-G046 |
| Component Type | Design Unit |
| Architecture Section | §7.4 (IN-06), §14 #2, §21 |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | المزوّد الفعلي الذي ينفذ `AuthenticationContract` للتحقق من بيانات الاعتماد/الجلسة وإنتاج هوية المستخدم الموثوقة. |
| Responsibility Boundaries | معلق قبل الإنتاج: اختيار آلية ومزوّد المصادقة ومصادر `scope/tenant` ونموذج الجلسات (§14 #2, #9). |
| Internal Coverage | تحديد آلية المصادقة وtoken/session validation ومصادر tenant/scope: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.4, §14 #2, §14 #9, §21, L320, L504, L511, L1185 |
| Architecture Status | Unresolved |
| Design Complexity | N/A — Pending Decision |
| Required Design Level | Pending Decision |

#### BE-C114 — Authorization Provider

| Field | Value |
|---|---|
| Component ID | BE-C114 |
| Component Name | Authorization Provider |
| Group ID | BE-G046 |
| Component Type | Design Unit |
| Architecture Section | §7.4 (IN-07), §14 #2, §21 |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | المزوّد الفعلي الذي ينفذ `AuthorizationContract` لاتخاذ قرار السماح أو المنع على مستوى المسار. |
| Responsibility Boundaries | لا يستبدل record-level authorization داخل الموديول؛ مزود الصلاحيات ونطاقات tenant/roles ما زالت غير محسومة (§14 #2, #9). |
| Internal Coverage | مصدر الصلاحيات والـ permissions model: `Unspecified in Architecture`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §7.4, §9, §14 #2, §14 #9, §21, L321, L385, L504, L511, L1185 |
| Architecture Status | Unresolved |
| Design Complexity | N/A — Pending Decision |
| Required Design Level | Pending Decision |

### BE-G047 — Deployment & Test Architecture (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C115 | Deployment Profiles | Design Unit | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §10.1, §11, §14 #10, §24 (M03), §25.2, L406, L447–L458, L512, L1427, L1495–L1504 |
| BE-C116 | Test Architecture | Testing Unit | Partially Approved | Medium | Standard Technical Design | Final_Backend_Architecture_Report_Updated.md — §3, §5, §12, §14 #10, §16.1, L86, L177–L179, L461–L483, L512, L600–L603 |

#### BE-C115 — Deployment Profiles

| Field | Value |
|---|---|
| Component ID | BE-C115 |
| Component Name | Deployment Profiles |
| Group ID | BE-G047 |
| Component Type | Design Unit |
| Architecture Section | §10.1, §11 Deployment Profiles, §14 #10, §24 (M03), §25.2 |
| Architecture Path | `Unspecified in Architecture` (تُدار عبر `src/core/bootstrap.ts` و`src/core/config/`) |
| Responsibility | تعريف أنماط التشغيل الخمسة التي يختارها Bootstrap واحد عبر configuration خارج الكود مع التحقق من المزوّدين المطلوبين. |
| Responsibility Boundaries | الأنماط المعتمدة لـ V1 هي `Local Development` و`Single Instance Production` فقط؛ أما `Multi-Instance Production`, `Standalone Service`, و`Distributed Worker` فهي مؤجلة حتى وجود trigger تشغيلي حقيقي؛ خطة النشر والـ CI/CD وSLAs غير محسومة (§14 #10). |
| Internal Coverage | 5 Profiles (§11): Local Development (V1)، Single Instance Production (V1)، Multi-Instance Production (Deferred)، Standalone Service (Deferred)، Distributed Worker (Deferred)؛ خريطة التطور من 6 مراحل (§25.2). |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §10.1, §11, §14 #10, §24 (M03), §25.2, L406, L447–L458, L512, L1427, L1495–L1504 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### BE-C116 — Test Architecture

| Field | Value |
|---|---|
| Component ID | BE-C116 |
| Component Name | Test Architecture |
| Group ID | BE-G047 |
| Component Type | Testing Unit |
| Architecture Section | §3, §12 Testing, §14 #10, §16.1 |
| Architecture Path | `tests/` (E2E وعبر الموديولات)، `src/infrastructure/api-engine/tests/{unit,integration,e2e}/`، `src/modules/<module-name>/tests/{unit,integration}/` |
| Responsibility | تغطية مستويات الاختبار المعتمدة الآن (Unit، Integration مع PostgreSQL، E2E، Security، Concurrency، Resilience، وArchitecture/Dependencies) وربطها بمعايير القبول. |
| Responsibility Boundaries | لا توجد أرقام RPS أو p95/p99 أو memory/SLA معتمدة الآن (تُحدد بعد baseline وload tests واقعية)؛ اختبارات Multi-instance/distributed مؤجلة مع خصائصها (§12, §25 A08). |
| Internal Coverage | اختبارات V1 السبعة (§12 L465–L471) شاملة اختبارات الاعتماديات الفارغة والفرعية والأساسية والمتسلسلة والدائرية ومنع direct invocation وعزل المستخدمين/الشركات؛ اختبارات الموزع المؤجلة في `BE-C124`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §3, §5, §12, §14 #10, §16.1, L86, L177–L179, L461–L483, L512, L600–L603 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### BE-G048 — Distributed Contracts & Versioning (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C117 | Storage Contracts | Deferred Item | Future Evolution | N/A — Reference Only | Reference Only | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1, §25 (A01), L408, L412, L758, L1450 |
| BE-C118 | Communication Contracts | Deferred Item | Future Evolution | N/A — Reference Only | Reference Only | Final_Backend_Architecture_Report_Updated.md — §10.2, §10.5, §18.1, §24 (M14), §25 (A02), L417, L441, L759, L1438, L1451 |
| BE-C119 | Contract Versioning | Deferred Item | Future Evolution | N/A — Reference Only | Reference Only | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1, §25 (A03), L418, L760, L1452 |

#### BE-C117 — Storage Contracts

| Field | Value |
|---|---|
| Component ID | BE-C117 |
| Component Name | Storage Contracts |
| Group ID | BE-G048 |
| Component Type | Deferred Item |
| Architecture Section | §10.2, §18.1 (A01), §25 (A01) |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | مرجع تطور مستقبلي: عقود تخزين محددة لكل مشكلة تناسق (`RateLimitStore`, `IdempotencyStore`, إلخ) دون خلق generic KV abstraction مضللة. |
| Responsibility Boundaries | مرجع تطور مستقبلي؛ في V1 تُطبق العقود المحلية الأساسية فقط حيث توجد correctness boundary ولا يُشغل distributed store الآن. |
| Internal Coverage | الإضافة المعمارية A01؛ محلي أولًا، مشترك لاحقًا عند إثبات الحاجة. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1, §25 (A01), L408, L412, L758, L1450 |
| Architecture Status | Future Evolution |
| Design Complexity | N/A — Reference Only |
| Required Design Level | Reference Only |

#### BE-C118 — Communication Contracts

| Field | Value |
|---|---|
| Component ID | BE-C118 |
| Component Name | Communication Contracts |
| Group ID | BE-G048 |
| Component Type | Deferred Item |
| Architecture Section | §10.2, §10.5, §18.1 (A02), §24 (M14), §25 (A02) |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | مرجع تطور مستقبلي: عقود تواصل asynchronous-friendly (input/output/error/context/deadline/security) تفصل بين local binding في V1 وremote adapter (HTTP/gRPC/messaging) عند استخراج خدمة. |
| Responsibility Boundaries | الاستدعاء المحلي في V1 لا يصبح HTTP؛ شبكة وتنفيذ remote مؤجلان لحين extraction الفعلي. |
| Internal Coverage | الإضافة المعمارية A02؛ التمييز الدلالي بين local call وremote call. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §10.2, §10.5, §18.1, §24 (M14), §25 (A02), L417, L441, L759, L1438, L1451 |
| Architecture Status | Future Evolution |
| Design Complexity | N/A — Reference Only |
| Required Design Level | Reference Only |

#### BE-C119 — Contract Versioning

| Field | Value |
|---|---|
| Component ID | BE-C119 |
| Component Name | Contract Versioning |
| Group ID | BE-G048 |
| Component Type | Deferred Item |
| Architecture Section | §10.2, §18.1 (A03), §25 (A03) |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | مرجع تطور مستقبلي: سياسة إصدار العقود عند حدود النشر المستقلة والواجهات العامة والـ remote/events فقط (وليس لكل function داخلية) مع runtime validation للبيانات الشبكية. |
| Responsibility Boundaries | الاستراتيجية التفصيلية مؤجلة لحين وجود independent compatibility boundary. |
| Internal Coverage | الإضافة المعمارية A03. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1, §25 (A03), L418, L760, L1452 |
| Architecture Status | Future Evolution |
| Design Complexity | N/A — Reference Only |
| Required Design Level | Reference Only |

### BE-G049 — Distributed Context & Events (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C120 | Distributed Context | Deferred Item | Future Evolution | N/A — Reference Only | Reference Only | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1–18.2, §25 (A04), §25.1, L416, L761, L769–L780, L1453, L1461–L1494 |
| BE-C121 | Domain Event Contracts | Deferred Item | Future Evolution | N/A — Reference Only | Reference Only | Final_Backend_Architecture_Report_Updated.md — §10.3–10.5, §18.1, §25 (A05), L422, L437, L443, L762, L1454 |
| BE-C122 | Instance Identity | Deferred Item | Future Evolution | N/A — Reference Only | Reference Only | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1, §25 (A06), §25.1, L415, L763, L1455, L1471–L1480 |

#### BE-C120 — Distributed Context

| Field | Value |
|---|---|
| Component ID | BE-C120 |
| Component Name | Distributed Context |
| Group ID | BE-G049 |
| Component Type | Deferred Item |
| Architecture Section | §10.2, §18.1–18.2, §25 (A04), §25.1 |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | مرجع تطور مستقبلي: عقد سياق صغير قابل للتسلسل يُمرّر عبر حدود التواصل المستقلة دون نقل `RequestRuntime` المحلي. |
| Responsibility Boundaries | توضيحي فقط (`illustrative`)؛ يُسمح بـ `correlationId`, `traceId`, `parentSpanId`, `caller`, `identity`, `deadline`, `idempotencyKey`؛ ويُمنع نقل Express `req/res`, `SendResponse`, `AbortController`, timers, permits, credentials غير مصرح بها أو كامل Runtime. |
| Internal Coverage | الإضافة A04؛ حقول مثال §25.1: `correlationId: string`, `traceId: string`, `parentSpanId?: string`, `caller: { serviceId: string; instanceId?: string }`, `identity?: { userId?: string; tenantId?: string }`, `execution?: { deadline?: number; idempotencyKey?: string }`؛ ومثال Server A ↔ Server B. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1–18.2, §25 (A04), §25.1, L416, L761, L769–L780, L1453, L1461–L1494 |
| Architecture Status | Future Evolution |
| Design Complexity | N/A — Reference Only |
| Required Design Level | Reference Only |

#### BE-C121 — Domain Event Contracts

| Field | Value |
|---|---|
| Component ID | BE-C121 |
| Component Name | Domain Event Contracts |
| Group ID | BE-G049 |
| Component Type | Deferred Item |
| Architecture Section | §10.3, §10.5, §18.1 (A05), §25 (A05) |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | مرجع تطور مستقبلي: عقود أحداث مملوكة للموديول تفصل بين domain events وintegration events وoperational events، مع دراسة Transactional Outbox + consumer deduplication بعد commit عند الحاجة. |
| Responsibility Boundaries | لا يُفرض message broker أو Transactional Outbox أو Inbox في V1. |
| Internal Coverage | الإضافة المعمارية A05؛ قاعدة Outbox بعد commit لا قبل commit. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §10.3–10.5, §18.1, §25 (A05), L422, L437, L443, L762, L1454 |
| Architecture Status | Future Evolution |
| Design Complexity | N/A — Reference Only |
| Required Design Level | Reference Only |

#### BE-C122 — Instance Identity

| Field | Value |
|---|---|
| Component ID | BE-C122 |
| Component Name | Instance Identity |
| Group ID | BE-G049 |
| Component Type | Deferred Item |
| Architecture Section | §10.2, §18.1 (A06), §25 (A06), §25.1 |
| Architecture Path | `Unspecified in Architecture` (تُنتج في Bootstrap) |
| Responsibility | بيانات هوية تشغيلية للـ instance (`applicationId`, `serviceId`, `instanceId`, `environment`, `version`) تُنتج في Bootstrap وتُوفر لـ Registry وLogging وTracing وHealth وPerformance وLifecycle. |
| Responsibility Boundaries | بيانات تشغيلية فقط وليست authentication credential؛ تُفعّل بالكامل عندما يتطلبها الـ profile؛ التعريف في §25.1 توضيحي. |
| Internal Coverage | الإضافة A06؛ حقول مثال §25.1: `applicationId`, `serviceId`, `instanceId`, `environment`, `version`. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1, §25 (A06), §25.1, L415, L763, L1455, L1471–L1480 |
| Architecture Status | Future Evolution |
| Design Complexity | N/A — Reference Only |
| Required Design Level | Reference Only |

### BE-G050 — Distributed Failure & Testing (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| BE-C123 | Failure & Consistency Policies | Deferred Item | Future Evolution | N/A — Reference Only | Reference Only | Final_Backend_Architecture_Report_Updated.md — §10.5, §18.1, §25 (A07), L443, L764, L1456 |
| BE-C124 | Distributed Readiness Tests | Deferred Item | Future Evolution | N/A — Reference Only | Reference Only | Final_Backend_Architecture_Report_Updated.md — §12, §18.1, §25 (A08), L473–L480, L765, L1457 |

#### BE-C123 — Failure & Consistency Policies

| Field | Value |
|---|---|
| Component ID | BE-C123 |
| Component Name | Failure & Consistency Policies |
| Group ID | BE-G050 |
| Component Type | Deferred Item |
| Architecture Section | §10.5, §18.1 (A07), §25 (A07) |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | سياسات التعامل مع الفشل والاتساق عند حدود المالك (timeout، unknown outcome، retry budget، backoff، partial failure، reconciliation). |
| Responsibility Boundaries | القواعد المحلية ذات الصلة (عدم افتراض rollback عند timeout، retry لا يعيد write غير آمن) تُطبق الآن، أما التفعيل الموزع (saga/reconciliation) فمؤجل؛ لا fallback يخرق الأمن أو المال. |
| Internal Coverage | الإضافة المعمارية A07؛ تصنيف الحاجة لـ strong consistency مقابل eventual consistency عند التوزيع. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §10.5, §18.1, §25 (A07), L443, L764, L1456 |
| Architecture Status | Future Evolution |
| Design Complexity | N/A — Reference Only |
| Required Design Level | Reference Only |

#### BE-C124 — Distributed Readiness Tests

| Field | Value |
|---|---|
| Component ID | BE-C124 |
| Component Name | Distributed Readiness Tests |
| Group ID | BE-G050 |
| Component Type | Deferred Item |
| Architecture Section | §12, §18.1 (A08), §25 (A08) |
| Architecture Path | `Unspecified in Architecture` |
| Responsibility | مرجع تطور مستقبلي: اختبارات الجاهزية الموزعة (contract compatibility، provider atomicity، multi-instance auth/idempotency/scopes، instance crash/stale lease/lost-cancellation، delegated identity/tenant isolation، load/stress/soak/horizontal scaling). |
| Responsibility Boundaries | لا تُنفذ كمتطلبات V1 إلا عند إدخال الخصائص الموزعة فعليًا. |
| Internal Coverage | الإضافة المعمارية A08؛ قائمة اختبارات §12 L473–L480. |
| Source Reference | Final_Backend_Architecture_Report_Updated.md — §12, §18.1, §25 (A08), L473–L480, L765, L1457 |
| Architecture Status | Future Evolution |
| Design Complexity | N/A — Reference Only |
| Required Design Level | Reference Only |

## 7. Cross-System Integration & Coverage Reference

### 7.1 Backend ↔ Frontend Integration Reference Matrix
| Integration Point | Backend Components & Refs | Frontend Counterpart & Refs | Documentation Status / Cross-Doc Gap |
|---|---|---|---|
| Authentication | `BE-C018`, `BE-C068`, `BE-C113` (§7.4, §14 #2, §21) | `FE-C022`, `FE-C030` (FE §6, §25.3, §28) | Covered on both sides; Backend Auth Provider & full auth context remain `Unresolved` (§14 #2). |
| Authorization | `BE-C019`, `BE-C069`, `BE-C114` (§7.4, §9, §14 #2, §21) | `FE-C023` (FE §6, §21, §28.3) | Route authz in BE Engine & record/tenant authz in BE Modules; FE enforces UX only. BE Provider `Unresolved` (§14 #2). |
| Token Management | `BE-C018`, `BE-C068` (§7.2, §9, §21 — tokens redacted from Registry/logs) | `FE-C051` Token Manager, `FE-C094` Token Data (FE §25.5, §25.7) | Gap: FE explicitly lists Token Manager & token renewal (`تجديدها وفق العقد`), while token issuance/storage protocol is `Unspecified in Architecture` on BE. |
| Token Refresh | `Unspecified in Architecture` | `FE-C051` (`إدارة رموز المصادقة وتجديدها وفق العقد` FE §25.5 L2649) | Cross-Doc Gap: Mentioned as a contract responsibility in FE §25.5; refresh endpoint/flow is `Unspecified in Architecture` in BE. |
| Request Contracts | `BE-C015`, `BE-C016`, `BE-C065`, `BE-C070`, `BE-C072` (§7.3, §14 #1, §21) | `FE-C029`, `FE-C066`, `FE-C070`–`FE-C073` (FE §25.3, §25.6–25.7) | Mutual coverage; final shared HTTP wire request schemas pending (§14 #1, FE §37.1). |
| Response Contracts | `BE-C028`, `BE-C032`, `BE-C066` (§7.3, §14 #4, §20.6, §21) | `FE-C040`, `FE-C042`, `FE-C077`–`FE-C082` (FE §25.4, §25.7) | Mutual coverage; final BE wire envelope & FE shared response contract pending (§14 #1/#4, FE §37.1). |
| Error Contracts | `BE-C029`, `BE-C067` (§7.5, §8, §16.5, §21) | `FE-C027`, `FE-C041`, `FE-C081`, `FE-C209` (FE §6, §14.1, §25.4, §28.1) | Mutual coverage; final shared error taxonomy pending (BE §8/§21, FE §37.1). |
| Pagination | `BE-C030` (`metadata/pagination عامة` §7.5 L337, §22.2) | `FE-C155`, `FE-C183`, `FE-C204`, `FE-C206` (FE §11.02, §12.30, §14.1) | Gap: FE defines Pagination Types & Contract folders (`FE-C204`, `FE-C206`), whereas BE only mentions generic response pagination in `Response Processor` (`BE-C030`); shared wire contract `Unspecified in Architecture`. |
| Sorting | `Unspecified in Architecture` | `FE-C155`, `FE-C183`, `FE-C207` (FE §11.02, §12.30, §14.1) | Cross-Doc Gap: FE defines `Sorting` contract (`FE-C207`) & table/dataview sorting props; BE has no explicit sorting query contract. |
| Filtering | `Unspecified in Architecture` | `FE-C155`, `FE-C164`, `FE-C183`, `FE-C208` (FE §11.02, §11.11, §14.1) | Cross-Doc Gap: FE defines `Filtering` contract (`FE-C208`) & Filter component; BE has no explicit filtering query contract. |
| Capabilities API | `BE-C110` (`GET /system/capabilities` §9 L385, §14 #8) | `FE-C013`–`FE-C021`, `FE-C240`–`FE-C242` (FE §4, §20.6, §37.1) | Cross-Doc Gap: BE proposes `GET /system/capabilities` (§9 L385); FE §4/§20.6 expects backend sync but has no named API endpoint (`Unspecified in Architecture` in FE; FE §37.1 lists Backend Capability Synchronization as pending). |
| Availability Snapshot | `BE-C010`, `BE-C011`, `BE-C100`, `BE-C109`, `BE-C110` (§4.1, §5.5, §9) | `FE-C019`, `FE-C020`, `FE-C240`–`FE-C242` (FE §4.5, §20.6) | Mutual concept; BE includes `revision`, `available`, `missing/reasons`; FE includes `moduleId`, `status`, `capabilities`, `features`; unified sync contract pending (BE §14 #8, FE §37.1). |
| Availability Revision | `BE-C010`, `BE-C109`, `BE-C110` (§4.1 L144, §9 L385: `revision: 12`) | `Unspecified in Architecture` (FE §20.6 snapshot example omits `revision`) | Cross-Doc Gap: BE explicitly defines `revision` for snapshot & refetch triggers (§4.1, §9); FE does not mention `revision`. |
| FEATURE_UNAVAILABLE | `BE-C026`, `BE-C029`, `BE-C108` (§7.5 L336, §8 L378: 503/permanent error contract pending) | `Unspecified in Architecture` (FE §21/§30.2 handle unavailable features locally/before request) | Cross-Doc Gap: BE explicitly defines `FEATURE_UNAVAILABLE` error code; FE does not reference `FEATURE_UNAVAILABLE` error code explicitly. |
| Realtime Transport | `Unspecified in Architecture` (not part of BE V1 architecture) | `FE-C108`–`FE-C113` (FE §27 Realtime Infrastructure) | Cross-Doc Gap: FE defines Realtime Infrastructure (`§27`); BE has no Realtime server/protocol in V1 (`Unspecified in Architecture`). |

### 7.2 Distributed Readiness Scope Distinction (M01–M16 & A01–A08)
- **V1 Required Scope (`BE-C001`–`BE-C116`):** Single-instance Modular Monolith, PostgreSQL Raw SQL, local RAM Runtime/Scheduler/Concurrency, durable sensitive-operation Idempotency contract (`BE-C112` unresolved), local Module Manager + Integration DI binding + `GET /system/capabilities` (`BE-C110`), `Local Development` & `Single Instance Production` profiles.
- **Architectural Readiness Designed Locally Now (§10.2):** `RateLimitStore` contract (`BE-C111`) with Memory provider first; local Concurrency coordinator; optional instance-aware Request Registry metadata; `InstanceIdentity` (`BE-C122`); minimal `DistributedContext` boundary (`BE-C120`); async-friendly integration contracts (`BE-C118`).
- **Deferred Distributed Execution (§10.3, §24 M01–M16, §25.2):** Multi-instance Load Balancing, Distributed rate limits, global concurrency leases, shared registry, remote cancellation, remote module HTTP/gRPC clients, durable job workers, message broker/Outbox/Inbox, central OTel logs/traces, Kubernetes/mesh/multi-region (`BE-C117`–`BE-C124`).
- **Unresolved Decisions (§14):** لا يتم تحويل أي بند من بنود الجاهزية المستقبلية إلى متطلب تنفيذ حالي؛ والبنود العشرة المعلقة في القسم 8 أدناه لا تُحسم في الحصر.

## 8. Pending Decisions Register

| Decision ID | Decision Title | Source Reference | Related Component IDs | Current Status | Original Unresolved Description |
|---|---|---|---|---|---|
| BE-PD-01 | Final Core Contracts, ExecutionContext & Runtime Schemas | Final_Backend_Architecture_Report_Updated.md — §7.3, §14 #1, §16.5, §19, §21 | `BE-C016`, `BE-C028`, `BE-C058`, `BE-C063`–`BE-C073` | Unresolved | الشكل النهائي للعقود التسعة و`ExecutionContext` و`GatewayStatus` و`RequestRuntime` وpath parameters والـ runtime validation schemas غير معتمد بعد؛ التعريفات في §21 توضيحية فقط. |
| BE-PD-02 | Authentication & Authorization Providers and Tenant/Scope Sources | Final_Backend_Architecture_Report_Updated.md — §14 #2, §21 | `BE-C018`, `BE-C019`, `BE-C068`, `BE-C069`, `BE-C113`, `BE-C114` | Unresolved | لم يُحدد مزوّد Authentication ومزوّد Authorization الفعليان، ولا مصادر `scope`/`tenant` أو توسيع `auth context`. |
| BE-PD-03 | Database API, Pool Sizing, Migration Runner & Locking/Isolation Policies | Final_Backend_Architecture_Report_Updated.md — §5.4, §6, §14 #3, §19 | `BE-C074`, `BE-C075`, `BE-C076`, `BE-C077`, `BE-C078`, `BE-C079` | Unresolved | Database Infrastructure API النهائي، أحجام connection pools، تصميم `Migration Runner` المركزي، وسياسات isolation/locking غير محسومة. |
| BE-PD-04 | Single Final Response Guard & Wire Serialization/Compression Ownership | Final_Backend_Architecture_Report_Updated.md — §14 #4, §16.7, §20.1, §20.6, §20.8 | `BE-C032`, `BE-C034`, `BE-C035`, `BE-C036`, `BE-C037`, `BE-C052`, `BE-C056`, `BE-C060`, `BE-C062`, `BE-C066` | Unresolved | لم يُحسم التصميم النهائي لـ single final response delivery guard، ولا ownership النهائية لـ wire serialization/compression و`content-length`/encoding وbody limits وJSON parse errors وclient disconnect وtrusted proxy. |
| BE-PD-05 | Admission Algorithm, Queue Fairness & Numeric Limits/Timeouts | Final_Backend_Architecture_Report_Updated.md — §12, §14 #5, §19, §21.3 | `BE-C020`, `BE-C021`, `BE-C022`, `BE-C023`, `BE-C041`, `BE-C044`, `BE-C070` | Unresolved | خوارزمية Admission وأوزان/limits/queue fairness وقيم timeouts/concurrency/rate لا تُخمّن ولم تُعتمد بعد؛ تتطلب baseline واختبارات قياس واقعية. |
| BE-PD-06 | Idempotency Schema & Transactional Business Relationship | Final_Backend_Architecture_Report_Updated.md — §9, §14 #6 | `BE-C047`, `BE-C112` | Unresolved | تصميم `IdempotencyStore` schema النهائي وعلاقتها transactionally بعمليات البزنس الحساسة غير محسوم. |
| BE-PD-07 | Graceful Shutdown Policy & Queued/Active Drain Behaviour | Final_Backend_Architecture_Report_Updated.md — §4, §14 #7, §20.4 | `BE-C002`, `BE-C022`, `BE-C023`, `BE-C051`, `BE-C077` | Unresolved | سياسة graceful shutdown النهائية وقيم drain / force termination وسلوك queued وactive requests لم تُحدد بعد. |
| BE-PD-08 | Module Manifest, Import-Export Binding/Versioning, Availability Contracts & FE Sync | Final_Backend_Architecture_Report_Updated.md — §4.1, §5.5, §8, §9, §14 #8, §19, §20.3, §21.3 | `BE-C004`, `BE-C005`, `BE-C006`, `BE-C010`, `BE-C011`, `BE-C012`, `BE-C025`, `BE-C026`, `BE-C029`, `BE-C093`–`BE-C101`, `BE-C103`, `BE-C108`–`BE-C110` | Unresolved | الشكل النهائي لـ module manifest/registry، binding/versioning للـ imports/exports، عقود dependency/availability snapshots، سياسة التعطيل أثناء التنفيذ (و503 مقابل التعطيل الدائم)، ومزامنة `/system/capabilities` مع الفرونت. |
| BE-PD-09 | Tenant Model Scope & Multi-Tenancy Requirement | Final_Backend_Architecture_Report_Updated.md — §9, §14 #9 | `BE-C018`, `BE-C019`, `BE-C090`, `BE-C093`, `BE-C110`, `BE-C113`, `BE-C114` | Unresolved | لم يُحسم نموذج الـ multi-tenancy النهائي وما إذا كان مطلوبًا على مستوى النظام بأكمله وكيفية ربطه بالهوية والصلاحيات. |
| BE-PD-10 | Deployment Strategy, CI/CD & Performance/Availability SLA Targets | Final_Backend_Architecture_Report_Updated.md — §12, §14 #10, §19 | `BE-C115`, `BE-C116` | Unresolved | لا توجد أرقام RPS أو p95/p99 أو memory أو availability/SLA معتمدة، ولا خطة deployment/CI/CD نهائية قبل الإنتاج. |
| BE-PD-11 | Cross-Doc Alignment Gaps (Token Refresh, Pagination/Sorting/Filtering, Realtime) | Final_Backend_Architecture_Report_Updated.md — §7.5 (L337); FE Master §14.1, §25.5, §27 | `BE-C030`, `BE-C065`, `BE-C066` | Unresolved | نقاط موجودة في وثيقة الفرونت (Token Refresh، Sorting/Filtering contracts، Pagination contract مفصل، Realtime server) وغير محددة في وثيقة الباك إند (`Unspecified in Architecture`). |

## 9. Deferred Items Register

| Item ID | Name | Group ID | Architecture Status | Deferred Scope / Condition in Source | Source Reference |
|---|---|---|---|---|---|
| BE-C117 | Storage Contracts | BE-G048 | Future Evolution | مرجع تطور مستقبلي: عقود تخزين محددة لكل مشكلة تناسق (`RateLimitStore`, `IdempotencyStore`, إلخ) دون خلق generic KV abstraction مضللة. (مرجع تطور مستقبلي؛ في V1 تُطبق العقود المحلية الأساسية فقط حيث توجد correctness boundary ولا يُشغل distributed store الآن.) | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1, §25 (A01), L408, L412, L758, L1450 |
| BE-C118 | Communication Contracts | BE-G048 | Future Evolution | مرجع تطور مستقبلي: عقود تواصل asynchronous-friendly (input/output/error/context/deadline/security) تفصل بين local binding في V1 وremote adapter (HTTP/gRPC/messaging) عند استخراج خدمة. (الاستدعاء المحلي في V1 لا يصبح HTTP؛ شبكة وتنفيذ remote مؤجلان لحين extraction الفعلي.) | Final_Backend_Architecture_Report_Updated.md — §10.2, §10.5, §18.1, §24 (M14), §25 (A02), L417, L441, L759, L1438, L1451 |
| BE-C119 | Contract Versioning | BE-G048 | Future Evolution | مرجع تطور مستقبلي: سياسة إصدار العقود عند حدود النشر المستقلة والواجهات العامة والـ remote/events فقط (وليس لكل function داخلية) مع runtime validation للبيانات الشبكية. (الاستراتيجية التفصيلية مؤجلة لحين وجود independent compatibility boundary.) | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1, §25 (A03), L418, L760, L1452 |
| BE-C120 | Distributed Context | BE-G049 | Future Evolution | مرجع تطور مستقبلي: عقد سياق صغير قابل للتسلسل يُمرّر عبر حدود التواصل المستقلة دون نقل `RequestRuntime` المحلي. (توضيحي فقط (`illustrative`)؛ يُسمح بـ `correlationId`, `traceId`, `parentSpanId`, `caller`, `identity`, `deadline`, `idempotencyKey`؛ ويُمنع نقل Express `req/res`, `SendResponse`, `AbortController`, timers, permits, credentials غير مصرح بها أو كامل Runtime.) | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1–18.2, §25 (A04), §25.1, L416, L761, L769–L780, L1453, L1461–L1494 |
| BE-C121 | Domain Event Contracts | BE-G049 | Future Evolution | مرجع تطور مستقبلي: عقود أحداث مملوكة للموديول تفصل بين domain events وintegration events وoperational events، مع دراسة Transactional Outbox + consumer deduplication بعد commit عند الحاجة. (لا يُفرض message broker أو Transactional Outbox أو Inbox في V1.) | Final_Backend_Architecture_Report_Updated.md — §10.3–10.5, §18.1, §25 (A05), L422, L437, L443, L762, L1454 |
| BE-C122 | Instance Identity | BE-G049 | Future Evolution | بيانات هوية تشغيلية للـ instance (`applicationId`, `serviceId`, `instanceId`, `environment`, `version`) تُنتج في Bootstrap وتُوفر لـ Registry وLogging وTracing وHealth وPerformance وLifecycle. (بيانات تشغيلية فقط وليست authentication credential؛ تُفعّل بالكامل عندما يتطلبها الـ profile؛ التعريف في §25.1 توضيحي.) | Final_Backend_Architecture_Report_Updated.md — §10.2, §18.1, §25 (A06), §25.1, L415, L763, L1455, L1471–L1480 |
| BE-C123 | Failure & Consistency Policies | BE-G050 | Future Evolution | سياسات التعامل مع الفشل والاتساق عند حدود المالك (timeout، unknown outcome، retry budget، backoff، partial failure، reconciliation). (القواعد المحلية ذات الصلة (عدم افتراض rollback عند timeout، retry لا يعيد write غير آمن) تُطبق الآن، أما التفعيل الموزع (saga/reconciliation) فمؤجل؛ لا fallback يخرق الأمن أو المال.) | Final_Backend_Architecture_Report_Updated.md — §10.5, §18.1, §25 (A07), L443, L764, L1456 |
| BE-C124 | Distributed Readiness Tests | BE-G050 | Future Evolution | مرجع تطور مستقبلي: اختبارات الجاهزية الموزعة (contract compatibility، provider atomicity، multi-instance auth/idempotency/scopes، instance crash/stale lease/lost-cancellation، delegated identity/tenant isolation، load/stress/soak/horizontal scaling). (لا تُنفذ كمتطلبات V1 إلا عند إدخال الخصائص الموزعة فعليًا.) | Final_Backend_Architecture_Report_Updated.md — §12, §18.1, §25 (A08), L473–L480, L765, L1457 |

### 9.1 Additional Infrastructure Deferred by §10.3 & §24 (M01–M16)
- البنية الموزعة المؤجلة حتى وجود trigger تشغيلي حقيقي: Distributed rate limits (`M05`), global concurrency leases (`M06`), shared Request Registry (`M09`), remote cancellation commands (`M11`), remote module HTTP/gRPC clients (`M14`), durable background jobs (`M07`), message broker / Transactional Outbox / Inbox (`A05`), central logs/traces (`M13`), multi-instance deployment & load-balanced shared providers (`M01`–`M03`), service extraction (`M15`–`M16`), Kubernetes، service mesh، multi-region.

## 10. Traceability Results

### 10.1 Forward Traceability (Source Sections → Inventory IDs)
| Source Section | Source Subject | Mapped Inventory IDs | Match Status |
|---|---|---|---|
| §1–§2 | الهدف والمبادئ الـ 10 | حاكمة لحدود `BE-C001`–`BE-C124` (لا مكونات مستقلة) | Fully Covered |
| §3 | الهيكل النهائي واتجاه الاعتماديات | `BE-C001`–`BE-C003`, `BE-C012`, `BE-C052`, `BE-C074`–`BE-C078`, `BE-C080`–`BE-C107`, `BE-C116` | Fully Covered |
| §4 & §4.1 | Bootstrap وModule Manager (9 مكونات) | `BE-C001`–`BE-C012`, `BE-C103`, `BE-C109` | Fully Covered |
| §5 & §17 | الهيكل القياسي للموديول (25 وحدة قالب) | `BE-C080`–`BE-C104` (وتغطية `tests/unit`, `tests/integration` داخليًا) | Fully Covered |
| §6 | Database Infrastructure & Transactions | `BE-C074`–`BE-C079` | Partially Covered (DB API/pool/Migration Runner unresolved in source) |
| §7 & §16 & §20–§22 | API Engine (39 مكوّن، Core، Runtime، 9 عقود، Adapter) | `BE-C013`–`BE-C073`, `BE-C108`, `BE-C111` | Fully Covered |
| §8–§9 | مسار HTTP والأمن و`GET /system/capabilities` | `BE-C013`–`BE-C062`, `BE-C108`–`BE-C114` | Fully Covered |
| §10 & §18 & §24–§25 | Distributed Readiness (`M01`–`M16`, `A01`–`A08`) | `BE-C117`–`BE-C124` + ربط `M01`–`M16` بالمكونات المقابلة | Fully Covered |
| §11–§12 | Deployment Profiles & Test Architecture | `BE-C115`, `BE-C116`, `BE-C124` | Fully Covered |
| §13–§15 & §19 & §26 | خارطة التنفيذ، القرارات المعلقة الـ 10، وسجل الاكتمال | القسم 8 (Pending Decisions Register) والقسم 10 | Fully Covered |

### 10.2 Backward Traceability Summary (Inventory IDs → Source)
| Classification Category | Count | Details |
|---|---:|---|
| Fully Covered | 65 | عناصر معتمدة أو مقترحة أو مرجعية بوضوح ومطابقة بالكامل للمصدر (`Approved`: 41، `Proposed`: 16، `Future Evolution`: 8). |
| Partially Covered / Unresolved in Source | 59 | عناصر موجودة في المصدر مع وجود بنود معلقة صراحةً في §4/§14/§19/§21 (`Partially Approved`: 53، `Unresolved`: 6). |
| Missing from Inventory | 0 | لا توجد مكونات أو أنظمة معتمدة في المصدر مفقودة من الحصر. |
| Duplicate | 0 | `Lifecycle Manager` (`BE-C051`) محسوب مرة واحدة؛ صفر تكرارات في المعرفات أو المجموعات. |
| Unsupported by Architecture | 0 | صفر عناصر مخترعة أو مضافة من خارج الوثيقة المرجعية. |
| Incorrectly Classified | 0 | تم تصحيح جميع التصنيفات العربية الأولية إلى التصنيف القياسي ذي الـ 15 نوعًا. |

## 11. Validation Results

- **Source Document Non-Modification Check:** SHA-256 verified identical before and after inventory update (`Final_Backend_Architecture_Report_Updated.md`).
- **Unique IDs Check:** 124/124 (`BE-C001`..`BE-C124`), 0 duplicates, 0 gaps.
- **Groups Integrity Check:** 50/50 (`BE-G001`..`BE-G050`), max group size = 6 (`BE-G037`), 0 duplicate items across groups, Index counts == Group header counts == Item block counts.
- **13-Field Schema Completeness:** 124/124 items contain all 13 required fields; fields absent in source explicitly marked `Unspecified in Architecture`.
- **Enum & Boundary Validation:** 100% of `Component Type`, `Architecture Status`, `Design Complexity`, and `Required Design Level` values match allowed taxonomies; 39 API Engine components + 9 base contracts + 25 module template units verified exact; `BE-C117`–`BE-C124` preserved as `Future Evolution`.
- **Traceability & Cross-Reference Integrity:** All cross-references (`BE-xxx`, `BE-Gxx`) resolve cleanly; all `Source Reference` lines verified within `L1–L1541`.
- **Limitation Noted:** `Technical_Inventory_V1.md` (pre-grouping inventory) is not present in the workspace, so validation was conducted directly against `Final_Backend_Architecture_Report_Updated.md` and the prior `Backend_Technical_Inventory_Grouped_V1.md`.

## 12. Change Log

| Change ID | Affected IDs | Change Type | Reason & Justification | Source Reference |
|---|---|---|---|---|
| BE-CHG-01 | `BE-C001`–`BE-C124` | Schema Enrichment | استكمال الحقول الـ 13 لكل عنصر (المسار، المسؤولية، الحدود، التغطية الداخلية، المرجع بالأسطر، حالة الاعتماد، والتصنيف التنظيمي للتعقيد ومستوى التصميم). | `Final_Backend_Architecture_Report_Updated.md` §1–§26 |
| BE-CHG-02 | `BE-C001`–`BE-C124` | Type Standardization | توحيد التصنيفات العربية الخمسة السابقة (`وحدة تصميم`, `مكون وظيفي`, `عقد`, `وحدة قالب`, `مرجع تطور`) إلى التصنيف القياسي (Composition Unit, Design Unit, Functional Component, Contract, Interface, Data Structure, Configuration, Utility, Module Template, Testing Unit, Deferred Item) دون تغيير الأسماء أو المعرفات أو الأعداد. | `Final_Backend_Architecture_Report_Updated.md` §3–§25 |
| BE-CHG-03 | `BE-C006`–`BE-C011`, `BE-C096`–`BE-C101`, `BE-C108`–`BE-C111` | Status Alignment | تمييز العناصر المقترحة ضمن تحديث الاعتماديات بحالة `Proposed` (أو `Partially Approved` للعناصر الهجينة) وفق تنصيص المصدر الصريح في السطر 4 و§19. | `Final_Backend_Architecture_Report_Updated.md` L4, §4.1, §5.5, §19 |
| BE-CHG-04 | `BE-C072`, `BE-C073`, `BE-C079`, `BE-C112`, `BE-C113`, `BE-C114` | Unresolved Isolation | ضبط حالة العناصر المعلقة صراحةً في المصدر كـ `Unresolved` و`Pending Decision` دون اختراع تواقيع أو مزودين. | `Final_Backend_Architecture_Report_Updated.md` §7.3, §14, §16.5, §19 |
| BE-CHG-05 | `BE-C117`–`BE-C124` (`BE-G048`–`BE-G050`) | Future Evolution Preservation | حفظ الإضافات المعمارية الثمانية (`A01`–`A08`) بحالة `Future Evolution` و`Reference Only` مع استكمال الحقول التوضيحية المذكورة لـ `DistributedContext` و`InstanceIdentity`. | `Final_Backend_Architecture_Report_Updated.md` §18, §25 |
| BE-CHG-06 | `BE-G009` & All Groups | Structural & Cross-System Audit | إضافة تقييم حجم المجموعة `BE-G009`، مصفوفة التكامل المتبادلة مع الفرونت، سجل القرارات المعلقة الـ 10 (+ فجوات الفرونت)، سجل المؤجلات، التتبع الثنائي، ونتائج التحقق. | `Final_Backend_Architecture_Report_Updated.md` §9, §12, §14, §18, §24–§26 |
