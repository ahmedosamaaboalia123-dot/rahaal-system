# Frontend Technical Inventory — Grouped V1.0

> **ملاحظة حوكمة:** هذا الملف هو **الحصر الهندسي المُستكمل والمُتحقق منه** لجانب الفرونت إند. لا يُعد اعتمادًا لتصميم تقني تفصيلي جديد ولا يحسم أي قرار معلق، ولا يُنشئ مكونات أو عقودًا غير موجودة في الوثيقة المرجعية. تصنيفا **Design Complexity** و**Required Design Level** هما **تصنيفان تنظيميان فقط**.

## 1. Document Information

| Field | Value |
|---|---|
| Document Title | Frontend Technical Inventory — Grouped V1.0 |
| Document Role | Complete & Audited Technical Inventory (Pre-Detailed Design Stage) |
| Total Groups | 91 (`FE-G001` – `FE-G091`) |
| Total Items | 256 (`FE-C001` – `FE-C256`) |
| Max Group Size | 6 items (`FE-G029`, `FE-G041`, `FE-G042`, `FE-G043`) |
| Upstream Intermediate File Note | `Technical_Inventory_V1.md` غير موجود داخل مساحة العمل الحالية؛ تم إجراء التحقق والمطابقة مباشرة بين الوثيقة المعمارية الأصلية وملف الحصر المجمّع الحالي. |
| Organizational Classifications Notice | حقلا `Design Complexity` و`Required Design Level` تصنيفان تنظيميان فقط ولا يمثلان قرارات معمارية أو التزامات تنفيذية. |

## 2. Architecture Source

| Field | Value |
|---|---|
| Primary Exclusive Source | `# Frontend Architecture — Master.txt` (3,816 lines, 37 sections) |
| Source Title & Version | Frontend Architecture — Master Technical Catalog V1.0 |
| Source Status | التصميم المعماري العام مكتمل، وليس كودًا منفذًا أو مختبرًا؛ المكونات الـ 25 الأولى معتمدة العقود، والـ 8 المتقدمة مقترحة L2/L3، والتفاصيل التنفيذية العشرة في §37.1 معلقة للحسم. |
| Core Architectural Numbers in Source | 4 أقسام رئيسية، 5 طبقات للموديول، 33 Shared Components، 27 مكونًا للـ API Engine + 32 Data Shape، 23 قسمًا للـ Identifier، 11 قسمًا للـ Foundation، 3 أنظمة Infrastructure، نظام مركزي واحد للاعتماديات. |
| Source Integrity Rule | الوثيقة المعمارية ثابتة المرجع ولم يتم تعديل أي حرف أو سطر فيها. |

## 3. Inventory Summary

### 3.1 Scope Breakdown
| Scope Category | Groups | Items | Item Range |
|---|---:|---:|---|
| V1 Active Architecture Scope (Approved & Partially Approved) | 89 | 253 | `FE-C001` – `FE-C253` (`FE-G001` – `FE-G089`) |
| Deferred to V2 (`§25.11`, `§36`) | 1 | 2 | `FE-C254` – `FE-C255` (`FE-G090`) |
| Pending Decision / Unresolved Count (`§25.5`, `§37.1`) | 1 | 1 | `FE-C256` (`FE-G091`) |
| **Total** | **91** | **256** | **`FE-C001` – `FE-C256`** |

### 3.2 Counts by Component Type
| Component Type | Count |
|---|---:|
| Functional Component | 53 |
| Configuration | 39 |
| Data Structure | 35 |
| UI Component | 33 |
| Design Unit | 31 |
| Module Template | 25 |
| Composition Unit | 9 |
| Utility | 9 |
| Hook | 7 |
| Contract | 4 |
| Interface | 4 |
| Organizational File | 3 |
| Deferred Item | 2 |
| Pending Decision | 1 |
| Testing Unit | 1 |

### 3.3 Counts by Architecture Status
| Architecture Status | Count |
|---|---:|
| Approved | 220 |
| Partially Approved | 33 |
| Deferred to V2 | 2 |
| Unresolved | 1 |

### 3.4 Counts by Required Design Level (Organizational Only)
| Required Design Level | Count |
|---|---:|
| Standard Technical Design | 128 |
| Basic Specification | 74 |
| Full Technical Design | 48 |
| Pending Decision | 4 |
| Reference Only | 2 |

## 4. Classification Rules

### 4.1 Component Types (Taxonomy)
- `Functional Component`: مكونات `Module Manager` (9)، `Core Services` (7)، `Frontend API Engine` الـ 27 المعتمدة (10 Request + 5 Response + 11 Shared + 1 Lifecycle Manager في Core)، `Storage` (5)، و`Identifier Runtime` (5).
- `UI Component`: المكونات الـ 33 المعتمدة في مكتبة `Shared Components` (`FE-C154`–`FE-C186`) شاملة الـ 25 الأساسية والـ 8 المتقدمة.
- `Composition Unit`: وحدات التجميع العليا (`main.jsx`, `Bootstrap`, `Providers`, `Application`, `ApplicationShell`, و`API Gateway`/`Factory`/`Container`/`Orchestrator`).
- `Design Unit`: وحدات التصميم الأخرى (`Routing`, `Lifecycle`, `Shell Controllers & State`, `Pipelines`, `Realtime` الـ 5، `Foundation` الـ 11، `Module Generator`, `Standard Module Template`, `Build & Deployment Strategy`).
- `Interface`: الواجهات العامة الأربع لـ API Engine (`FE-C066`–`FE-C069`).
- `Data Structure`: أشكال البيانات الـ 32 داخل API Engine (`FE-C070`–`FE-C101`) + `Shared Types` (`FE-C203`–`FE-C205`).
- `Contract`: العقود المشتركة (`FE-C206`–`FE-C209`).
- `Configuration`: `Core Configuration`، `Storage/Realtime/Infrastructure Config`، الـ 23 قسمًا للهوية البصرية، `Shared Constants`، `Shared Styles`، وإعدادات `Module Config` الخمسة.
- `Hook` / `Utility` / `Organizational File`: الـ 7 Shared Hooks (`FE-C187`–`FE-C193`)، الـ 9 Shared Utilities (`FE-C194`–`FE-C202`)، و`Shared Assets` الـ 3 (`FE-C217`–`FE-C219`).
- `Module Template`: وحدات الطبقات الخمسة والتعريف والواجهة العامة في `Universal Standard Module` (`FE-C220`–`FE-C244`).
- `Testing Unit`: `Testing Architecture` (`FE-C253`).
- `Deferred Item`: عناصر V2 المؤجلة (`FE-C254`, `FE-C255`).
- `Pending Decision`: القرار المعلق غير المعتمد كعدّ إضافي (`FE-C256`).

### 4.2 Original Counting Boundaries & Status Policy
- Frontend API Engine: **27 مكونًا وظيفيًا في V1** (10 Request + 5 Response + 12 Shared شاملة `Gateway Lifecycle Manager` المحسوب مرة واحدة رغم وجوده الفعلي في `core/`). وحدات Composition وPipelines منفصلة ولا تُزاد على الـ 27.
- `Independent Admission Controller` (`FE-C256`) غير معتمد كمكون رقم 28 ويظل `Pending Decision` / `Unresolved`.
- `Stale Response Manager` (`FE-C254`) و`Request Policy Manager` (`FE-C255`) مؤجلان إلى V2 (`Deferred to V2` / `Reference Only`).
- مكتبة الـ **33 UI Component**: الـ 25 الأولى `Approved` (مع تثبيت الأنواع والقيم الافتراضية في §37.1)، والـ 8 المتقدمة (`FE-C179`–`FE-C186`) أسماؤها ومسؤولياتها معتمدة وعقود L2/L3 الخاصة بها مقترحة (`Partially Approved`).
- العناصر المدمجة (`DocumentViewer` داخل `File`, `Planner` داخل `Scheduler`, `Command Palette` داخل `Search`, و`Comparison` كتركيب `Table + Layout`) ليست مكونات مستقلة.
- دوال Foundation المسماة (`resolveConfig`, `resolveToken`, `resolveLayout`, `resolveAppearance`, `resolveTypography`, `resolveStyles`) وملفات `index.js`/`index.css` ومجلدات الاختبار الفرعية تغطى ضمن `Internal Coverage` لوحداتها الأم.
- أي معلومة غير مذكورة في الوثيقة تُكتب حرفيًا: `Unspecified in Architecture`.

## 5. Groups Index

| Group ID | Group | Items | Status | Component IDs |
|---|---|---:|---|---|
| FE-G001 | Application Entry & Configuration | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C001`, `FE-C002`, `FE-C003` |
| FE-G002 | Routing & Application Composition | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C004`, `FE-C005`, `FE-C006`, `FE-C007` |
| FE-G003 | Application Shell | 5 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C008`, `FE-C009`, `FE-C010`, `FE-C011`, `FE-C012` |
| FE-G004 | Module Registration & Capabilities | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C013`, `FE-C014`, `FE-C015` |
| FE-G005 | Dependency Resolution | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C016`, `FE-C017`, `FE-C018` |
| FE-G006 | Availability & Module Coordination | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C019`, `FE-C020`, `FE-C021` |
| FE-G007 | Authentication, Authorization & Session | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C022`, `FE-C023`, `FE-C024` |
| FE-G008 | Core Application Services | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C025`, `FE-C026`, `FE-C027`, `FE-C028` |
| FE-G009 | Request Preparation | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C029`, `FE-C030`, `FE-C037` |
| FE-G010 | Request Execution Capacity | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C031`, `FE-C032`, `FE-C033` |
| FE-G011 | HTTP Client | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C034` |
| FE-G012 | Priority & Rate Limiting | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C035`, `FE-C036` |
| FE-G013 | Deduplication | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C038` |
| FE-G014 | Response Reception & Validation | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C039`, `FE-C040` |
| FE-G015 | Response Errors & Processing | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C041`, `FE-C042`, `FE-C043` |
| FE-G016 | Gateway Configuration & Registry | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C044`, `FE-C047` |
| FE-G017 | Performance & Adaptation | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C045`, `FE-C046` |
| FE-G018 | Retry & Circuit Breaker | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C048`, `FE-C053` |
| FE-G019 | Cancellation & Timeout | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C049`, `FE-C050` |
| FE-G020 | Token Management | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C051` |
| FE-G021 | Logging & Network State | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C052`, `FE-C054` |
| FE-G022 | Gateway Lifecycle & Composition | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C055`, `FE-C056`, `FE-C057`, `FE-C058` |
| FE-G023 | Gateway Orchestration | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C059` |
| FE-G024 | Request Pipeline | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C060`, `FE-C061`, `FE-C062` |
| FE-G025 | Response Pipeline | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C063`, `FE-C064`, `FE-C065` |
| FE-G026 | Gateway Public Interfaces | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C066`, `FE-C067`, `FE-C068`, `FE-C069` |
| FE-G027 | Request Data Contracts | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C070`, `FE-C071`, `FE-C072`, `FE-C073` |
| FE-G028 | Execution & Deduplication Data | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C074`, `FE-C075`, `FE-C076` |
| FE-G029 | Response Data Contracts | 6 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C077`, `FE-C078`, `FE-C079`, `FE-C080`, `FE-C081`, `FE-C082` |
| FE-G030 | Configuration & Registry Data | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C083`, `FE-C084`, `FE-C085`, `FE-C086` |
| FE-G031 | Execution & Performance Data | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C087`, `FE-C088`, `FE-C089`, `FE-C090` |
| FE-G032 | Reliability Data | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C091`, `FE-C092`, `FE-C093` |
| FE-G033 | Token, Logging & Rate Data | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C094`, `FE-C095`, `FE-C096` |
| FE-G034 | Network & Error Data | 5 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C097`, `FE-C098`, `FE-C099`, `FE-C100`, `FE-C101` |
| FE-G035 | Storage Adapters | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C102`, `FE-C103`, `FE-C104`, `FE-C105` |
| FE-G036 | Storage Management | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C106`, `FE-C107` |
| FE-G037 | Realtime Connection & Adapters | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C108`, `FE-C111` |
| FE-G038 | Realtime Subscriptions & Messages | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C109`, `FE-C110` |
| FE-G039 | Realtime Management & Configuration | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C112`, `FE-C113`, `FE-C114` |
| FE-G040 | Brand & Visual Tokens | 5 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C115`, `FE-C116`, `FE-C117`, `FE-C118`, `FE-C119` |
| FE-G041 | Visual Effects & Imagery | 6 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C120`, `FE-C121`, `FE-C122`, `FE-C123`, `FE-C124`, `FE-C125` |
| FE-G042 | Layout & Interaction Tokens | 6 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C126`, `FE-C127`, `FE-C128`, `FE-C129`, `FE-C130`, `FE-C131` |
| FE-G043 | Component & Theme Tokens | 6 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C132`, `FE-C133`, `FE-C134`, `FE-C135`, `FE-C136`, `FE-C137` |
| FE-G044 | Identifier Runtime | 5 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C138`, `FE-C139`, `FE-C140`, `FE-C141`, `FE-C142` |
| FE-G045 | Foundation Configuration & Tokens | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C143`, `FE-C144`, `FE-C149` |
| FE-G046 | Foundation Styling & Responsiveness | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C145`, `FE-C146` |
| FE-G047 | Foundation State & Composition | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C147`, `FE-C148` |
| FE-G048 | Foundation Primitives & Utilities | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C150`, `FE-C153` |
| FE-G049 | Foundation Accessibility & Availability | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C151`, `FE-C152` |
| FE-G050 | Form & Input | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C154`, `FE-C159` |
| FE-G051 | Table | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C155` |
| FE-G052 | Card & Display | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C156`, `FE-C166` |
| FE-G053 | Popup & Button | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C157`, `FE-C158` |
| FE-G054 | Layout & Page | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C160`, `FE-C168` |
| FE-G055 | Navigation & Search | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C161`, `FE-C186` |
| FE-G056 | Notification & Feedback | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C162`, `FE-C167` |
| FE-G057 | Chart & Dashboard | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C163`, `FE-C184` |
| FE-G058 | Filter & DataView | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C164`, `FE-C183` |
| FE-G059 | File & Editor | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C165`, `FE-C174` |
| FE-G060 | Calendar & Scheduler | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C169`, `FE-C180` |
| FE-G061 | Map | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C170` |
| FE-G062 | Board & Timeline | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C171`, `FE-C172` |
| FE-G063 | Tree & List | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C173`, `FE-C175` |
| FE-G064 | Shell UI Components | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C176`, `FE-C177`, `FE-C178` |
| FE-G065 | Stepper | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C179` |
| FE-G066 | Gantt | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C181` |
| FE-G067 | Spreadsheet | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C182` |
| FE-G068 | Diagram | 1 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C185` |
| FE-G069 | Timing & State Hooks | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C187`, `FE-C188`, `FE-C189`, `FE-C191` |
| FE-G070 | Browser & Responsive Hooks | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C190`, `FE-C192`, `FE-C193` |
| FE-G071 | Date & Numeric Utilities | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C194`, `FE-C195`, `FE-C196` |
| FE-G072 | Collection & String Utilities | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C197`, `FE-C198`, `FE-C199` |
| FE-G073 | Validation & Formatting Utilities | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C200`, `FE-C201`, `FE-C202` |
| FE-G074 | Shared Types | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C203`, `FE-C204`, `FE-C205` |
| FE-G075 | Shared Contracts | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C206`, `FE-C207`, `FE-C208`, `FE-C209` |
| FE-G076 | Shared Constants | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C210`, `FE-C211`, `FE-C212` |
| FE-G077 | Shared Styles | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C213`, `FE-C214`, `FE-C215`, `FE-C216` |
| FE-G078 | Shared Assets | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C217`, `FE-C218`, `FE-C219` |
| FE-G079 | Module Presentation | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C220`, `FE-C221`, `FE-C222`, `FE-C223` |
| FE-G080 | Module Operations | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C224`, `FE-C225` |
| FE-G081 | Module Business Layer | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C226`, `FE-C227`, `FE-C228` |
| FE-G082 | Module Data Gateway | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C229`, `FE-C230`, `FE-C231`, `FE-C232` |
| FE-G083 | Module Integration Boundary | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C233`, `FE-C234`, `FE-C235` |
| FE-G084 | Module Dependency Definitions | 4 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C236`, `FE-C237`, `FE-C238`, `FE-C239` |
| FE-G085 | Module Availability State | 3 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C240`, `FE-C241`, `FE-C242` |
| FE-G086 | Module Definition & Public Interface | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C243`, `FE-C244` |
| FE-G087 | Module Configuration | 5 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C245`, `FE-C246`, `FE-C247`, `FE-C248`, `FE-C249` |
| FE-G088 | Module Generation & Templates | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C250`, `FE-C251` |
| FE-G089 | Build & Testing | 2 | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر | `FE-C252`, `FE-C253` |
| FE-G090 | Deferred V2 | 2 | مرجع تطور / مؤجل أو معلق | `FE-C254`, `FE-C255` |
| FE-G091 | Unresolved Admission Controller | 1 | مرجع تطور / مؤجل أو معلق | `FE-C256` |

### 5.1 Audited Group Size & Cohesion Evaluation
| Group ID | Group Name | Items | Evaluation & Decision |
|---|---|---:|---|
| `FE-G050` | Form & Input | 2 (`FE-C154`, `FE-C159`) | **Keep Intact (تماسك قوي):** عدديًا 2 عنصر (≤ 6). رغم أن كلًّا منهما يتطلب `Full Technical Design`، فإن `Form` يعتمد داخليًا وبصورة مباشرة على `Input` (§11.01 L989, §13.2 L1619) ويشتركان في حقول الإدخال والتحقق والتخطيط. الإبقاء في مجموعة واحدة يخدم تصميم عقدهما المتكامل. |
| `FE-G057` | Chart & Dashboard | 2 (`FE-C163`, `FE-C184`) | **Keep Group ID Intact Now / Flag Design Split Candidate:** عدديًا 2 عنصر، لكن توجد فجوة اعتماد وحجم: `Chart` (`FE-C163`) من الـ 25 الأساسية (`Approved`) بينما `Dashboard` (`FE-C184`) من الـ 8 المتقدمة (`Partially Approved`) وهو حاوية widgets متكاملة تدمج `Card`, `Chart`, `Table`, `Layout` وحفظ التخطيط. يُحفظ التجميع الآن لمنع تغيير المعرفات دون أمر، مع توصية بفتح ملف تصميم فرعي مستقل لكل منهما أثناء مرحلة التصميم التفصيلي. |
| `FE-G059` | File & Editor | 2 (`FE-C165`, `FE-C174`) | **Keep Group ID Intact Now / Flag Design Split Candidate:** عدديًا 2 عنصر، وكلاهما `Approved`، لكن كلًا منهما مجال تقني ثقيل ومستقل وظيفيًا: `File` يضم رفع ومعاينة وإمكانيات `DocumentViewer` (صور/PDF §11.12)، و`Editor` يضم تنسيق نصوص/جداول/صور/تاريخ وتعقيم محتوى غير موثوق (§11.21). يُحفظ Group ID الآن مع توصية بفصل التصميم التفصيلي لكل منهما عند التنفيذ. |
| `FE-G060` | Calendar & Scheduler | 2 (`FE-C169`, `FE-C180`) | **Keep Group ID Intact Now / Flag Design Split Candidate:** عدديًا 2 عنصر، لكن `Calendar` (`FE-C169`) أساسي (`Approved`) يركز على الأحداث والمواعيد، بينما `Scheduler` (`FE-C180`) متقدم (`Partially Approved`) يركز على الموارد والقدرات الاستيعابية والقيود ويدمج `Planner` (§12.27, §13.3). يُحفظ Group ID الآن مع توصية بفصلهما في مرحلة التصميم التقني التفصيلي بعد اعتماد L2/L3 لـ `Scheduler`. |

## 6. Detailed Groups, Component Responsibilities, Internal Coverage & Source References

### FE-G001 — Application Entry & Configuration (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C001 | main.jsx | Composition Unit | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §2.1–2.2 (Project Structure), §33, L99, L133, L3502 |
| FE-C002 | Bootstrap | Composition Unit | Approved | Very High | Full Technical Design | # Frontend Architecture — Master.txt — §3.1–3.2 (Bootstrap), §31.1 (دورة تشغيل التطبيق), §33, L146, L183–L198, L3048–L3114, L3312 |
| FE-C003 | Core Configuration | Configuration | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §3.1, §3.3 (Core Configuration), §33, L147, L199–L212, L3313 |

#### FE-C001 — main.jsx

| Field | Value |
|---|---|
| Component ID | FE-C001 |
| Component Name | main.jsx |
| Group ID | FE-G001 |
| Component Type | Composition Unit |
| Architecture Section | §02 Project Structure, §33 Consolidated Structure |
| Architecture Path | `src/main.jsx` |
| Responsibility | نقطة بدء تشغيل تطبيق الفرونت إند. |
| Responsibility Boundaries | تفويض البدء لـ `Bootstrap` و`Application` فقط دون منطق تجاري. |
| Internal Coverage | نقطة الدخول الجذرية داخل `src/`؛ التفاصيل الداخلية للربط بـ DOM: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §2.1–2.2 (Project Structure), §33, L99, L133, L3502 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C002 — Bootstrap

| Field | Value |
|---|---|
| Component ID | FE-C002 |
| Component Name | Bootstrap |
| Group ID | FE-G001 |
| Component Type | Composition Unit |
| Architecture Section | §03 Core Architecture (§3.2), §31 Application Lifecycle (§31.1) |
| Architecture Path | `src/core/bootstrap/` (تفصيل الملفات الداخلية: `Unspecified in Architecture`) |
| Responsibility | بدء تشغيل التطبيق بالترتيب الصحيح عبر تحميل الإعدادات، تهيئة الهوية البصرية والبنية التقنية، استعادة الجلسة، تسجيل الموديولات وحل الاعتماديات وتوزيع الإتاحة، ثم تهيئة التطبيق والتعامل مع فشل التهيئة. |
| Responsibility Boundaries | لا يحتوي على business logic للموديولات؛ لا تُعتبر الوظائف جاهزة للتنفيذ بمجرد التسجيل بل بعد استكمال التهيئة والتأكد من جاهزية الاعتماديات المطلوبة (§31.1 L3114). |
| Internal Coverage | مسؤوليات §3.2 التسع: `Configuration Loading`, `Identity Initialization`, `Infrastructure Initialization`, `Session Restoration`, `Module Registration`, `Dependency Resolution`, `Availability Distribution`, `Application Initialization`, `Fatal Error Handling`؛ وخطوات §31.1 الإحدى عشرة: (01) Load Configuration → (02) Initialize Identifier → (03) Initialize Infrastructure → (04) Initialize Core Services → (05) Register Modules → (06) Register Capabilities → (07) Resolve Dependencies → (08) Distribute Availability → (09) Initialize Modules → (10) Build Routes & Navigation → (11) Render Application. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1–3.2 (Bootstrap), §31.1 (دورة تشغيل التطبيق), §33, L146, L183–L198, L3048–L3114, L3312 |
| Architecture Status | Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

#### FE-C003 — Core Configuration

| Field | Value |
|---|---|
| Component ID | FE-C003 |
| Component Name | Core Configuration |
| Group ID | FE-G001 |
| Component Type | Configuration |
| Architecture Section | §03 Core Architecture (§3.3) |
| Architecture Path | `src/core/config/` (تفصيل الملفات الداخلية: `Unspecified in Architecture`) |
| Responsibility | إدارة إعدادات التطبيق العامة عبر خمس فئات: Application, Environment, Modules, Infrastructure, وFeature Configuration. |
| Responsibility Boundaries | لا يحتوي على إعدادات البزنس الخاصة بكل موديول (كل موديول يمتلك `config/` خاصًا به §3.3 L211). |
| Internal Coverage | الأقسام الخمسة في §3.3: `Application Configuration` (اسم وإصدار وإعدادات عامة)، `Environment Configuration`، `Modules Configuration` (المفعّلة)، `Infrastructure Configuration`، `Feature Configuration`. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §3.3 (Core Configuration), §33, L147, L199–L212, L3313 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G002 — Routing & Application Composition (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C004 | Routing | Design Unit | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §3.1, §6.1, §29.1, §31.1, §33, L157, L452–L455, L2917, L3104–L3107, L3320 |
| FE-C005 | Providers | Composition Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §3.1, §6.2, §33, L158, L456–L459, L3321 |
| FE-C006 | Application | Composition Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §3.1, §6.3, §33, L178, L180, L460–L463, L3335, L3337 |
| FE-C007 | Lifecycle | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §3.1, §6.4, §31.2, §33, L179, L464–L467, L3116–L3119, L3336 |

#### FE-C004 — Routing

| Field | Value |
|---|---|
| Component ID | FE-C004 |
| Component Name | Routing |
| Group ID | FE-G002 |
| Component Type | Design Unit |
| Architecture Section | §06 Core Services (§6.1 Routing), §29.1, §31.1 |
| Architecture Path | `src/core/routing/` |
| Responsibility | تسجيل المسارات، التحميل عند الحاجة (lazy loading)، التنقل بين الصفحات، حماية الوصول للصفحات غير المتاحة، والتعامل مع الصفحات غير الموجودة. |
| Responsibility Boundaries | يعتمد على نتائج الإتاحة والصلاحيات؛ لا يضع business logic؛ اختيار `React Router` ما زال مقترحًا (§29.1, §37.1). |
| Internal Coverage | Route registration؛ lazy route loading؛ availability/permission route guards؛ 404/not-found handling؛ تفاصيل الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §6.1, §29.1, §31.1, §33, L157, L452–L455, L2917, L3104–L3107, L3320 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C005 — Providers

| Field | Value |
|---|---|
| Component ID | FE-C005 |
| Component Name | Providers |
| Group ID | FE-G002 |
| Component Type | Composition Unit |
| Architecture Section | §06 Core Services (§6.2 Providers) |
| Architecture Path | `src/core/providers/` |
| Responsibility | توفير الخدمات والحالات العامة لتطبيق React مثل الهوية والثيم واللغة والجلسة والصلاحيات وبيانات الإتاحة. |
| Responsibility Boundaries | توفير سياق التطبيق العام فقط دون تنفيذ منطق تجاري أو اتصال مباشر بالسيرفر. |
| Internal Coverage | React context providers لـ Identity, Theme, Localization, Session, Authorization, Availability؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §6.2, §33, L158, L456–L459, L3321 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C006 — Application

| Field | Value |
|---|---|
| Component ID | FE-C006 |
| Component Name | Application |
| Group ID | FE-G002 |
| Component Type | Composition Unit |
| Architecture Section | §06 Core Services (§6.3 Application) |
| Architecture Path | `src/core/application/` |
| Responsibility | تجميع `Providers` و`Routing` و`Application Shell` وتشغيلها باعتبارها تطبيقًا واحدًا (مع `src/core/index.js`). |
| Responsibility Boundaries | طبقة تجميع وتشغيل عليا لا تحتوي على بزنس لوجيك. |
| Internal Coverage | تجميع Providers + Router + ApplicationShell؛ `src/core/index.js`؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §6.3, §33, L178, L180, L460–L463, L3335, L3337 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C007 — Lifecycle

| Field | Value |
|---|---|
| Component ID | FE-C007 |
| Component Name | Lifecycle |
| Group ID | FE-G002 |
| Component Type | Design Unit |
| Architecture Section | §06 Core Services (§6.4 Lifecycle), §31.2 |
| Architecture Path | `src/core/lifecycle/` |
| Responsibility | إدارة التهيئة والتشغيل والإيقاف وتنظيف الموارد والاشتراكات بالتنسيق مع `Module Manager` و`Infrastructure`. |
| Responsibility Boundaries | مستقل عن `Gateway Lifecycle Manager` الخاص بـ API Engine (`FE-C055`)؛ يعالج فشل تهيئة الموديول بتسجيل السبب وإبقاء المتأثر غير متاح (§31.2). |
| Internal Coverage | Startup/shutdown coordination؛ subscription & resource cleanup؛ module initialization failure handling. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §6.4, §31.2, §33, L179, L464–L467, L3116–L3119, L3336 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G003 — Application Shell (5)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C008 | ApplicationShell | Composition Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §3.1, §5.1, §5.6, §33, L160, L165–L166, L373–L397, L3322 |
| FE-C009 | Header Controller | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §5.1, §5.3, §5.6, §33, L382–L384, L401–L404, L417–L418, L3323 |
| FE-C010 | Sidebar Controller | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §5.1, §5.4, §5.6, §33, L386–L388, L405–L408, L419–L420, L3324 |
| FE-C011 | Main Content Controller | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §5.1, §5.5, §5.6, §33, L390–L392, L409–L412, L421–L422, L3325 |
| FE-C012 | Application Shell State | Design Unit | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §3.1, §5.1, §33, L164, L394, L3326 |

#### FE-C008 — ApplicationShell

| Field | Value |
|---|---|
| Component ID | FE-C008 |
| Component Name | ApplicationShell |
| Group ID | FE-G003 |
| Component Type | Composition Unit |
| Architecture Section | §05 Application Shell |
| Architecture Path | `src/core/application-shell/ApplicationShell.jsx` (مع `src/core/application-shell/index.js`) |
| Responsibility | تجميع الهيكل العام لواجهة التطبيق من `HeaderController` و`SidebarController` و`MainContentController` و`Application Shell State`. |
| Responsibility Boundaries | لا يحتوي على تفاصيل البزنس الخاصة بالموديولات؛ يعتمد على الفصل بين Controllers (`FE-C009`–`FE-C011`) والـ Shared UI Components (`FE-C176`–`FE-C178`). |
| Internal Coverage | `ApplicationShell.jsx` و`index.js`؛ تركيب مناطق Header وSidebar وMainContent. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §5.1, §5.6, §33, L160, L165–L166, L373–L397, L3322 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C009 — Header Controller

| Field | Value |
|---|---|
| Component ID | FE-C009 |
| Component Name | Header Controller |
| Group ID | FE-G003 |
| Component Type | Design Unit |
| Architecture Section | §05 Application Shell (§5.3, §5.6) |
| Architecture Path | `src/core/application-shell/header/HeaderController.jsx` (مع `header.config.js`) |
| Responsibility | تجهيز وربط بيانات الشريط العلوي لتمريرها لمكوّن `Header` المشترك (`FE-C176`): اسم التطبيق، بيانات المستخدم، الإشعارات، الإجراءات العامة، اللغة، الثيم، والتنقل العلوي. |
| Responsibility Boundaries | مفصول عن المكون البصري `Shared Header` (`FE-C176`) لتمكين إعادة استخدام المكون البصري عبر المشاريع (§5.6). |
| Internal Coverage | `HeaderController.jsx` + `header.config.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §5.1, §5.3, §5.6, §33, L382–L384, L401–L404, L417–L418, L3323 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C010 — Sidebar Controller

| Field | Value |
|---|---|
| Component ID | FE-C010 |
| Component Name | Sidebar Controller |
| Group ID | FE-G003 |
| Component Type | Design Unit |
| Architecture Section | §05 Application Shell (§5.4, §5.6) |
| Architecture Path | `src/core/application-shell/sidebar/SidebarController.jsx` (مع `sidebar.config.js`) |
| Responsibility | تجميع الموديولات والصفحات المتاحة وعناصر التنقل وترتيبها، والتحقق من إتاحتها وفقًا للاعتماديات والصلاحيات قبل تمريرها لمكون `Sidebar` (`FE-C177`). |
| Responsibility Boundaries | مفصول عن `Shared Sidebar` (`FE-C177`)؛ لا يقرر الصلاحيات بنفسه بل يقرأها من Core Authorization وModule Availability. |
| Internal Coverage | `SidebarController.jsx` + `sidebar.config.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §5.1, §5.4, §5.6, §33, L386–L388, L405–L408, L419–L420, L3324 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C011 — Main Content Controller

| Field | Value |
|---|---|
| Component ID | FE-C011 |
| Component Name | Main Content Controller |
| Group ID | FE-G003 |
| Component Type | Design Unit |
| Architecture Section | §05 Application Shell (§5.5, §5.6) |
| Architecture Path | `src/core/application-shell/main-content/MainContentController.jsx` (مع `content.config.js`) |
| Responsibility | ربط مساحة المحتوى (`MainContent` `FE-C178`) بالصفحات والمسارات الفعلية، وإدارة عرض الصفحة النشطة وحالات التحميل وأخطاء عرض الصفحات والتنقل بين الموديولات. |
| Responsibility Boundaries | مفصول عن `Shared MainContent` (`FE-C178`)؛ لا يضع business logic. |
| Internal Coverage | `MainContentController.jsx` + `content.config.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §5.1, §5.5, §5.6, §33, L390–L392, L409–L412, L421–L422, L3325 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C012 — Application Shell State

| Field | Value |
|---|---|
| Component ID | FE-C012 |
| Component Name | Application Shell State |
| Group ID | FE-G003 |
| Component Type | Design Unit |
| Architecture Section | §05 Application Shell (§5.1) |
| Architecture Path | `src/core/application-shell/state/` (تفصيل الملفات الداخلية: `Unspecified in Architecture`) |
| Responsibility | إدارة الحالة التشغيلية المشتركة لـ Application Shell (مثل حالة الـ Sidebar والـ Shell UI). |
| Responsibility Boundaries | تغطي حالة الـ shell البصرية/التنقلية فقط لا بيانات الموديولات التجارية؛ التفاصيل الداخلية غير مفصلة في المصدر: `Unspecified in Architecture`. |
| Internal Coverage | Shell UI state management؛ الملفات الفرعية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §5.1, §33, L164, L394, L3326 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G004 — Module Registration & Capabilities (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C013 | Module Registry | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §4.1–4.2, §23.1, §33, L222, L243, L3315 |
| FE-C014 | Module Registration | Functional Component | Partially Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §4.1–4.3, §4.5, §21.6, §37.1, L223, L244, L253–L270, L304–L306, L2355, L3777 |
| FE-C015 | Capability Registry | Functional Component | Partially Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §4.2, §4.5–4.6, §20.3–20.4, §37.1, L224, L245, L298–L300, L310–L312, L366, L2154, L2167, L3778 |

#### FE-C013 — Module Registry

| Field | Value |
|---|---|
| Component ID | FE-C013 |
| Component Name | Module Registry |
| Group ID | FE-G004 |
| Component Type | Functional Component |
| Architecture Section | §04 Module Manager (§4.1–4.2) |
| Architecture Path | `src/core/module-manager/registry/` (تفصيل الملفات الداخلية: `Unspecified in Architecture`) |
| Responsibility | الاحتفاظ بتعريفات الموديولات المسجلة داخل النظام. |
| Responsibility Boundaries | لا ينفذ منطقًا تجاريًا ولا يعرف تفاصيل التنفيذ الداخلي للموديول. |
| Internal Coverage | حفظ Module Definitions المسجلة (`id`, `name`, `version`, `platformVersion`, `routes`, `navigation`, `capabilities`, `dependencies`, `permissions`, `settings`, `lifecycle`). |
| Source Reference | # Frontend Architecture — Master.txt — §4.1–4.2, §23.1, §33, L222, L243, L3315 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C014 — Module Registration

| Field | Value |
|---|---|
| Component ID | FE-C014 |
| Component Name | Module Registration |
| Group ID | FE-G004 |
| Component Type | Functional Component |
| Architecture Section | §04 Module Manager (§4.1–4.3, §4.5) |
| Architecture Path | `src/core/module-manager/registration/` (تفصيل الملفات الداخلية: `Unspecified in Architecture`) |
| Responsibility | تسجيل الموديولات والتحقق من صحة تعريفاتها وعناصرها المسجلة قبل تشغيل فحص الاعتماديات. |
| Responsibility Boundaries | الطريقة النهائية لتسجيل `dependsOn` الخاصة بعناصر الواجهة قبل تحميل الواجهات ما زالت معلقة للحسم (§21.6 L2355, §37.1 L3777). |
| Internal Coverage | التحقق من Module Definition وتوافق `platformVersion`؛ تغطية الـ 12 نوع عنصر المسجلة (§4.3): Module, Feature, Workflow, Page, Component, Form Field, Table Column, Action, Navigation Item, Data Query, Settings, Capability. |
| Source Reference | # Frontend Architecture — Master.txt — §4.1–4.3, §4.5, §21.6, §37.1, L223, L244, L253–L270, L304–L306, L2355, L3777 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C015 — Capability Registry

| Field | Value |
|---|---|
| Component ID | FE-C015 |
| Component Name | Capability Registry |
| Group ID | FE-G004 |
| Component Type | Functional Component |
| Architecture Section | §04 Module Manager (§4.2, §4.5), §20.3–20.4, §37.1 |
| Architecture Path | `src/core/module-manager/capabilities/` (تفصيل الملفات الداخلية: `Unspecified in Architecture`) |
| Responsibility | تسجيل الوظائف والإمكانيات (`capabilities`) التي تقدمها الموديولات للنظام والتحقق من توافق العقود والإصدارات للوظائف البديلة. |
| Responsibility Boundaries | تعريف الـ Capability يجب أن يكون متاحًا وقت التسجيل حتى لو حُمل الـ handler لاحقًا (§20.3 L2154)؛ آلية توافق الإصدارات والعقود والموديولات البديلة معلقة للحسم (§37.1 L3778). |
| Internal Coverage | تسجيل Capability Contracts (`Input`, `Output`, `Error`, `Capability` + `version`)؛ دعم استبدال موديول بآخر متوافق العقد. |
| Source Reference | # Frontend Architecture — Master.txt — §4.2, §4.5–4.6, §20.3–20.4, §37.1, L224, L245, L298–L300, L310–L312, L366, L2154, L2167, L3778 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G005 — Dependency Resolution (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C016 | Dependency Collector | Functional Component | Partially Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §4.1–4.5, §21.6, §37.1, L227, L246, L316–L318, L2355, L3777 |
| FE-C017 | Dependency Validator | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §4.1–4.2, §4.5–4.6, §21.6, L228, L247, L322–L324, L364, L366, L2357 |
| FE-C018 | Dependency Resolver | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §4.1–4.2, §4.5–4.6, §21.6, L229, L248, L328–L330, L358–L367, L2355 |

#### FE-C016 — Dependency Collector

| Field | Value |
|---|---|
| Component ID | FE-C016 |
| Component Name | Dependency Collector |
| Group ID | FE-G005 |
| Component Type | Functional Component |
| Architecture Section | §04 Module Manager (§4.1–4.6), §21.6, §37.1 |
| Architecture Path | `src/core/module-manager/dependencies/dependency-collector.js` |
| Responsibility | تجميع جميع تعريفات `dependsOn` من الموديولات عبر العناصر الـ 12 المدعومة. |
| Responsibility Boundaries | لا يحلل الدورات ولا يحسب الإتاحة؛ آلية التسجيل الديناميكي لـ `dependsOn` المكتوبة داخل Components ما زالت معلقة (§21.6 L2355, §37.1 L3777). |
| Internal Coverage | تجميع `features.dependencies.js`, `workflows.dependencies.js`, `ui.dependencies.js`, `data.dependencies.js` و`dependsOn` على العناصر. |
| Source Reference | # Frontend Architecture — Master.txt — §4.1–4.5, §21.6, §37.1, L227, L246, L316–L318, L2355, L3777 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C017 — Dependency Validator

| Field | Value |
|---|---|
| Component ID | FE-C017 |
| Component Name | Dependency Validator |
| Group ID | FE-G005 |
| Component Type | Functional Component |
| Architecture Section | §04 Module Manager (§4.1–4.6) |
| Architecture Path | `src/core/module-manager/dependencies/dependency-validator.js` |
| Responsibility | اكتشاف الأخطاء والتعارضات والاعتماديات غير المعروفة ورفض الاعتماد الدائري (`Circular Dependency`) والتحقق من صحة العقود. |
| Responsibility Boundaries | أي اعتماد غير معروف لا يُعتبر متاحًا افتراضيًا (§21.6 L2357)؛ يرفض التعريف غير الصحيح عند وجود حلقة دائرية. |
| Internal Coverage | تطبيق قواعد §4.6: Unknown dependency rejection, Circular Dependency detection, Contract Compatibility validation. |
| Source Reference | # Frontend Architecture — Master.txt — §4.1–4.2, §4.5–4.6, §21.6, L228, L247, L322–L324, L364, L366, L2357 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C018 — Dependency Resolver

| Field | Value |
|---|---|
| Component ID | FE-C018 |
| Component Name | Dependency Resolver |
| Group ID | FE-G005 |
| Component Type | Functional Component |
| Architecture Section | §04 Module Manager (§4.1–4.6) |
| Architecture Path | `src/core/module-manager/dependencies/dependency-resolver.js` |
| Responsibility | فحص الاعتماديات المباشرة وغير المباشرة (المتسلسلة) وحساب نتائج الحل مركزيًا. |
| Responsibility Boundaries | مركزي: لا يُعاد بناء شبكة الاعتماديات داخل كل Component في كل Render؛ المصفوفة الفارغة `[]` تعني لا اعتماد إضافي؛ القائمة غير الفارغة تتطلب جميع عناصرها افتراضيًا. |
| Internal Coverage | تطبيق قواعد §4.6: Empty Dependencies, Multiple Dependencies, Indirect Dependency, Optional Integration, Central Resolution. |
| Source Reference | # Frontend Architecture — Master.txt — §4.1–4.2, §4.5–4.6, §21.6, L229, L248, L328–L330, L358–L367, L2355 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G006 — Availability & Module Coordination (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C019 | Availability Manager | Functional Component | Partially Approved | Very High | Full Technical Design | # Frontend Architecture — Master.txt — §4.1–4.2, §4.5–4.6, §21.1–21.3, §37.1, L232, L249, L334–L336, L362, L369–L370, L2226–L2264, L3779 |
| FE-C020 | Availability Distributor | Functional Component | Partially Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §4.1–4.2, §4.5–4.6, §20.6, §37.1, L233, L250, L340–L355, L368–L371, L2218, L3779 |
| FE-C021 | Module Manager | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §4.1–4.2, §31.1–31.2, §33, L235–L236, L251, L3116–L3119, L3314 |

#### FE-C019 — Availability Manager

| Field | Value |
|---|---|
| Component ID | FE-C019 |
| Component Name | Availability Manager |
| Group ID | FE-G006 |
| Component Type | Functional Component |
| Architecture Section | §04 Module Manager (§4.1–4.6), §21, §37.1 |
| Architecture Path | `src/core/module-manager/availability/availability-manager.js` |
| Responsibility | تحديد حالة الإتاحة النهائية (`Pending`, `Available`, `Unavailable`) للوظائف والعناصر بدمج الاعتماديات والصلاحيات والإعدادات العامة ومزامنة الباك إند. |
| Responsibility Boundaries | لا يقيّم قواعد البزنس المعتمدة على سجل معين (تُقيّم وقت الاستخدام §21.1)؛ عقود التحديث أثناء التشغيل والتعامل مع العمليات النشطة ومزامنة الباك إند معلقة (§37.1 L3779, L3782)؛ آلية مزامنة الإتاحة مع الباك في وثيقة الفرونت: `Unspecified in Architecture`. |
| Internal Coverage | دمج الشروط المركزية الثلاثة من §21.1 (`Dependencies`, `Permissions`, `Settings`)؛ حالات §21.3 (`Pending`, `Available`, `Unavailable`)؛ قاعدة `Unknown Availability` (منع لحين التأكد) و`Runtime Update`. |
| Source Reference | # Frontend Architecture — Master.txt — §4.1–4.2, §4.5–4.6, §21.1–21.3, §37.1, L232, L249, L334–L336, L362, L369–L370, L2226–L2264, L3779 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

#### FE-C020 — Availability Distributor

| Field | Value |
|---|---|
| Component ID | FE-C020 |
| Component Name | Availability Distributor |
| Group ID | FE-G006 |
| Component Type | Functional Component |
| Architecture Section | §04 Module Manager (§4.1–4.6), §20.6, §37.1 |
| Architecture Path | `src/core/module-manager/availability/availability-distributor.js` |
| Responsibility | توزيع نتائج الإتاحة النهائية على `Availability Store` داخل كل موديول بشكل غير قابل للتعديل (`Read-Only Results`). |
| Responsibility Boundaries | لا يُسمح للموديولات بتعديل نتائج الفحص بنفسها (§4.6 L371)؛ عقود تحديث النتائج عند تغير حالة الموديولات ما زالت غير محسومة (§37.1 L3779). |
| Internal Coverage | تطبيق قواعد §4.6: `State Distribution`, `Runtime Update`, `Read-Only Results`؛ تغذية `FE-C240` (`Availability Store`). |
| Source Reference | # Frontend Architecture — Master.txt — §4.1–4.2, §4.5–4.6, §20.6, §37.1, L233, L250, L340–L355, L368–L371, L2218, L3779 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C021 — Module Manager

| Field | Value |
|---|---|
| Component ID | FE-C021 |
| Component Name | Module Manager |
| Group ID | FE-G006 |
| Component Type | Functional Component |
| Architecture Section | §04 Module Manager, §31.1–31.2 |
| Architecture Path | `src/core/module-manager/module-manager.js` (وحدودها العامة `src/core/module-manager/index.js`) |
| Responsibility | تنسيق وتشغيل جميع مكونات إدارة الموديولات والاعتماديات والإتاحة الثمانية (`FE-C013`–`FE-C020`) وإدارة دورة حياة الموديولات. |
| Responsibility Boundaries | لا يعالج بزنس الموديولات الداخلي؛ يتكامل مع `Core Lifecycle` (`FE-C007`) للتعامل مع فشل تهيئة الموديول (§31.2). |
| Internal Coverage | تنسيق `registry`, `registration`, `capabilities`, `dependencies`, `availability`؛ واجهة `index.js` العامة. |
| Source Reference | # Frontend Architecture — Master.txt — §4.1–4.2, §31.1–31.2, §33, L235–L236, L251, L3116–L3119, L3314 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G007 — Authentication, Authorization & Session (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C022 | Authentication | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §3.1, §6, §28, §28.3, L169, L430, L442, L450, L2876, L2901–L2906 |
| FE-C023 | Authorization | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §3.1, §6, §21.1, §21.6, §28, §28.3, L170, L431, L443, L2231, L2359, L2877, L2901–L2906 |
| FE-C024 | Session | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §3.1–3.2, §6, §26, §27, §28, L171, L192, L432, L444, L2829–L2831, L2868, L2878 |

#### FE-C022 — Authentication

| Field | Value |
|---|---|
| Component ID | FE-C022 |
| Component Name | Authentication |
| Group ID | FE-G007 |
| Component Type | Functional Component |
| Architecture Section | §06 Core Services, §28 Cross-Cutting Concerns (§28.3) |
| Architecture Path | `src/core/services/authentication/` (مع `src/core/services/index.js`) |
| Responsibility | إدارة حالة تسجيل الدخول والمستخدم الحالي في الواجهة. |
| Responsibility Boundaries | لا يدير رموز المصادقة التقنية وتجديدها مباشرة (يتكامل مع `Token Manager` `FE-C051` في API Engine)؛ لا يعيد تنفيذ مسؤوليات API Engine ولا يمثل مرجعًا أمنيًا نهائيًا (§6, §28.3). |
| Internal Coverage | Auth state & current user management؛ التكامل مع `API Engine` و`Session`؛ ملفات داخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §6, §28, §28.3, L169, L430, L442, L450, L2876, L2901–L2906 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C023 — Authorization

| Field | Value |
|---|---|
| Component ID | FE-C023 |
| Component Name | Authorization |
| Group ID | FE-G007 |
| Component Type | Functional Component |
| Architecture Section | §06 Core Services, §21, §28 Cross-Cutting Concerns (§28.3) |
| Architecture Path | `src/core/services/authorization/` |
| Responsibility | توفير نتائج الصلاحيات للواجهة والوظائف لتغذية `Module Availability` و`Sidebar/Routing`. |
| Responsibility Boundaries | إخفاء العناصر في الفرونت تجربة مستخدم فقط وليس إجراءً أمنيًا بديلًا عن الباك إند (§21.6 L2359, §28.3). |
| Internal Coverage | Permissions state & evaluation provider؛ تغذية `Availability Manager` (`FE-C019`)؛ ملفات داخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §6, §21.1, §21.6, §28, §28.3, L170, L431, L443, L2231, L2359, L2877, L2901–L2906 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C024 — Session

| Field | Value |
|---|---|
| Component ID | FE-C024 |
| Component Name | Session |
| Group ID | FE-G007 |
| Component Type | Functional Component |
| Architecture Section | §06 Core Services, §26 Storage, §28 |
| Architecture Path | `src/core/services/session/` |
| Responsibility | إدارة دورة حياة جلسة المستخدم واستعادتها أثناء Bootstrap وتنظيف بيانات الجلسة عند انتهائها. |
| Responsibility Boundaries | يتكامل مع `API Engine` و`Storage Infrastructure` (`FE-C106`) وإلغاء اشتراكات `Realtime` (`FE-C112`) عند الانتهاء؛ لا يحفظ أسرارًا في `localStorage` (§26 L2831). |
| Internal Coverage | Session restoration (§3.2), lifecycle management, scope cleanup on session end. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1–3.2, §6, §26, §27, §28, L171, L192, L432, L444, L2829–L2831, L2868, L2878 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G008 — Core Application Services (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C025 | Settings | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §3.1, §6, §21.1, §22, §28, L172, L433, L445, L2232, L2381, L2887 |
| FE-C026 | Notifications | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §3.1, §6, §11.09, §28, L173, L434, L446, L1112, L2880 |
| FE-C027 | Error Management | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §3.1, §6, §28, §28.1, L174, L435, L447, L2881, L2891–L2893 |
| FE-C028 | Localization | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §3.1, §6, §28, L175, L436, L448, L2884 |

#### FE-C025 — Settings

| Field | Value |
|---|---|
| Component ID | FE-C025 |
| Component Name | Settings |
| Group ID | FE-G008 |
| Component Type | Functional Component |
| Architecture Section | §06 Core Services, §21.1, §22, §28 |
| Architecture Path | `src/core/services/settings/` |
| Responsibility | تحميل وتوفير إعدادات التطبيق والموديولات لتغذية التطبيق ونظام الإتاحة. |
| Responsibility Boundaries | يعمل مع `Module Config` (`FE-C245`)؛ لا يحتوي على منطق البزنس. |
| Internal Coverage | App & module settings loading/serving؛ ملفات داخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §6, §21.1, §22, §28, L172, L433, L445, L2232, L2381, L2887 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C026 — Notifications

| Field | Value |
|---|---|
| Component ID | FE-C026 |
| Component Name | Notifications |
| Group ID | FE-G008 |
| Component Type | Functional Component |
| Architecture Section | §06 Core Services, §11.09, §28 |
| Architecture Path | `src/core/services/notifications/` |
| Responsibility | إدارة الإشعارات التي يعرضها التطبيق وتغذية مكوّن العرض البصري `Notification` (`FE-C162`). |
| Responsibility Boundaries | المكون البصري `Notification` مسؤول عن العرض فقط، بينما إدارة مصدر الإشعارات وحالتها مسؤولية هذه الخدمة (§11.09 L1112). |
| Internal Coverage | Application notification queue/state management؛ ملفات داخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §6, §11.09, §28, L173, L434, L446, L1112, L2880 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C027 — Error Management

| Field | Value |
|---|---|
| Component ID | FE-C027 |
| Component Name | Error Management |
| Group ID | FE-G008 |
| Component Type | Functional Component |
| Architecture Section | §06 Core Services, §28, §28.1 |
| Architecture Path | `src/core/services/error-management/` |
| Responsibility | إدارة الأخطاء العامة للتطبيق والتكامل مع React Error Boundaries. |
| Responsibility Boundaries | لا يعالج أخطاء الشبكة داخل API Engine (`FE-C041`) ولا الأخطاء التجارية داخل Operations بشكل مكرر (§28.1 L2891–2893). |
| Internal Coverage | Global application & rendering error management؛ ملفات داخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §6, §28, §28.1, L174, L435, L447, L2881, L2891–L2893 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C028 — Localization

| Field | Value |
|---|---|
| Component ID | FE-C028 |
| Component Name | Localization |
| Group ID | FE-G008 |
| Component Type | Functional Component |
| Architecture Section | §06 Core Services, §8.2, §22, §28 |
| Architecture Path | `src/core/services/localization/` |
| Responsibility | إدارة اللغة والتواريخ والعملات واتجاه العرض (`RTL`/`LTR`) بالتكامل مع `Shared Identifier` (`FE-C136`) و`Shared Utilities` (`FE-C194`, `FE-C196`). |
| Responsibility Boundaries | لا يحوي نصوص الموديول المخصصة (`FE-C249`) وإنما يدير اللغة والاتجاه العامين. |
| Internal Coverage | Locale, date/currency format coordination, RTL/LTR direction؛ ملفات داخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §3.1, §6, §28, L175, L436, L448, L2884 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G009 — Request Preparation (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C029 | Request Validation | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.3 (#1), §25.10, §37.1, L2550, L2574, L2711, L3781 |
| FE-C030 | Authentication & Headers | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §19.1, §25.1, §25.3 (#2), §25.8, L2039, L2551, L2575, L2723 |
| FE-C037 | Request Context Manager | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.3 (#9), §25.8, L2560, L2587, L2711 |

#### FE-C029 — Request Validation

| Field | Value |
|---|---|
| Component ID | FE-C029 |
| Component Name | Request Validation |
| Group ID | FE-G009 |
| Component Type | Functional Component |
| Architecture Section | §25.3 Request Layer (#1) |
| Architecture Path | `src/infrastructure/api-engine/request/components/request-validation/` |
| Responsibility | التحقق من صحة الطلب والعنوان والبيانات والخيارات قبل التمرير لمراحل التنفيذ. |
| Responsibility Boundaries | تحقق تقني من شكل الطلب لا business rules الموديول (§25.10)؛ اللغة النهائية للمحرك (JS vs TS) معلقة (§37.1 L3781). |
| Internal Coverage | Request component #1 of 27؛ يستقبل `Request Data` و`Request Options` وينتج `Validation Result` / `Internal Error Data`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.3 (#1), §25.10, §37.1, L2550, L2574, L2711, L3781 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C030 — Authentication & Headers

| Field | Value |
|---|---|
| Component ID | FE-C030 |
| Component Name | Authentication & Headers |
| Group ID | FE-G009 |
| Component Type | Functional Component |
| Architecture Section | §25.3 Request Layer (#2) |
| Architecture Path | `src/infrastructure/api-engine/request/components/authentication-headers/` |
| Responsibility | تجهيز بيانات المصادقة والترويسات (headers) على الطلب قبل الإرسال عبر `HTTP Client`. |
| Responsibility Boundaries | يتولى ذلك بدل Data Gateway API (`§19.1 L2039`)؛ يعتمد على `Token Manager` (`FE-C051`)؛ لا يدير حالة الجلسة نفسها. |
| Internal Coverage | Request component #2 of 27؛ يجهز `Prepared Request` بالتعاون مع `Token Manager`. |
| Source Reference | # Frontend Architecture — Master.txt — §19.1, §25.1, §25.3 (#2), §25.8, L2039, L2551, L2575, L2723 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C037 — Request Context Manager

| Field | Value |
|---|---|
| Component ID | FE-C037 |
| Component Name | Request Context Manager |
| Group ID | FE-G009 |
| Component Type | Functional Component |
| Architecture Section | §25.3 Request Layer (#9) |
| Architecture Path | `src/infrastructure/api-engine/request/systems/request-context-manager/` |
| Responsibility | إدارة السياق المصاحب للطلب (`Request Context`) عبر دورة حياة الطلب داخل المحرك. |
| Responsibility Boundaries | سياق تقني للطلب داخل Frontend API Engine فقط دون معرفات أو منطق بزنس الموديول. |
| Internal Coverage | Request auxiliary system #9 of 27؛ ينتج/يدير `Request Context` (`FE-C072`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.3 (#9), §25.8, L2560, L2587, L2711 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G010 — Request Execution Capacity (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C031 | Concurrency Manager | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.3 (#3), §25.9, L2552, L2576, L2764–L2766 |
| FE-C032 | Request Scheduler | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.3 (#4), §25.8–25.9, L2553, L2577, L2719, L2767 |
| FE-C033 | Execution Pool | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.3 (#5), L2554, L2578 |

#### FE-C031 — Concurrency Manager

| Field | Value |
|---|---|
| Component ID | FE-C031 |
| Component Name | Concurrency Manager |
| Group ID | FE-G010 |
| Component Type | Functional Component |
| Architecture Section | §25.3 Request Layer (#3), §25.9 |
| Architecture Path | `src/infrastructure/api-engine/request/components/concurrency-manager/` |
| Responsibility | التحكم في عدد الطلبات التي يمكن تنفيذها بالتزامن تحت حدود مدارة أو تكيفية (`Concurrency Data`). |
| Responsibility Boundaries | يعمل بالتنسيق مع `Adaptive Engine` (`FE-C046`) و`Request Scheduler` (`FE-C032`)؛ تفاصيل ارتباطه بالـ `Admission Controller` المقترح غير محسومة (`FE-C256`). |
| Internal Coverage | Request component #3 of 27؛ بياناته: `Concurrency Data` (`FE-C088`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.3 (#3), §25.9, L2552, L2576, L2764–L2766 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C032 — Request Scheduler

| Field | Value |
|---|---|
| Component ID | FE-C032 |
| Component Name | Request Scheduler |
| Group ID | FE-G010 |
| Component Type | Functional Component |
| Architecture Section | §25.3 Request Layer (#4), §25.9 |
| Architecture Path | `src/infrastructure/api-engine/request/components/request-scheduler/` |
| Responsibility | جدولة الطلبات وتنظيم انتظارها وترتيبها حسب الأولوية والإمكانية (`Queued Request`). |
| Responsibility Boundaries | يعمل مع `Priority Manager` (`FE-C035`) و`Request Admission` (`FE-C061`)؛ قرار فصل `Admission Controller` كمكون مستقل ما زال معلقًا (`FE-C256`). |
| Internal Coverage | Request component #4 of 27؛ بياناته: `Queued Request` (`FE-C074`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.3 (#4), §25.8–25.9, L2553, L2577, L2719, L2767 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C033 — Execution Pool

| Field | Value |
|---|---|
| Component ID | FE-C033 |
| Component Name | Execution Pool |
| Group ID | FE-G010 |
| Component Type | Functional Component |
| Architecture Section | §25.3 Request Layer (#5) |
| Architecture Path | `src/infrastructure/api-engine/request/components/execution-pool/` |
| Responsibility | إدارة أماكن التنفيذ والمحاولات النشطة (`Execution Data`, `Attempt Data`). |
| Responsibility Boundaries | يتتبع التنفيذ النشط فقط؛ الإرسال الشبكي الفعلي يتم عبر `HTTP Client` (`FE-C034`). |
| Internal Coverage | Request component #5 of 27؛ بياناته: `Execution Data` (`FE-C075`), `Attempt Data` (`FE-C087`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.3 (#5), L2554, L2578 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G011 — HTTP Client (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C034 | HTTP Client | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.3 (#6), §25.8, L2555, L2579, L2727 |

#### FE-C034 — HTTP Client

| Field | Value |
|---|---|
| Component ID | FE-C034 |
| Component Name | HTTP Client |
| Group ID | FE-G011 |
| Component Type | Functional Component |
| Architecture Section | §25.3 Request Layer (#6) |
| Architecture Path | `src/infrastructure/api-engine/request/components/http-client/` |
| Responsibility | إرسال الطلبات المجهزة واستقبال نتائج الاتصال الخام (`Transport Result`, `Raw Response`). |
| Responsibility Boundaries | طبقة النقل التنفيذية داخل المحرك؛ لا تدير التزامن أو إعادة المحاولات أو المعالجة بنفسها. |
| Internal Coverage | Request component #6 of 27؛ تنفيذ الإرسال الفعلي وإرجاع `Transport Result` / `Raw Response`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.3 (#6), §25.8, L2555, L2579, L2727 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G012 — Priority & Rate Limiting (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C035 | Priority Manager | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.3 (#7), §25.9, L2558, L2585, L2767 |
| FE-C036 | Rate Limiter | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.3 (#8), §25.9, L2559, L2586, L2768 |

#### FE-C035 — Priority Manager

| Field | Value |
|---|---|
| Component ID | FE-C035 |
| Component Name | Priority Manager |
| Group ID | FE-G012 |
| Component Type | Functional Component |
| Architecture Section | §25.3 Request Layer (#7) |
| Architecture Path | `src/infrastructure/api-engine/request/systems/priority-manager/` |
| Responsibility | تحديد وتقييم أولويات الطلبات لتوجيه `Request Scheduler`. |
| Responsibility Boundaries | أولويات تقنية لجدولة الشبكة فقط لا قواعد تجارية. |
| Internal Coverage | Request auxiliary system #7 of 27. |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.3 (#7), §25.9, L2558, L2585, L2767 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C036 — Rate Limiter

| Field | Value |
|---|---|
| Component ID | FE-C036 |
| Component Name | Rate Limiter |
| Group ID | FE-G012 |
| Component Type | Functional Component |
| Architecture Section | §25.3 Request Layer (#8), §25.9 |
| Architecture Path | `src/infrastructure/api-engine/request/systems/rate-limiter/` |
| Responsibility | التحكم في معدل إرسال الطلبات الصادرة من الواجهة (`Rate Limiting Data`). |
| Responsibility Boundaries | تحكم محلي في معدل الإرسال من المتصفح ولا يغني عن Rate Limiter الباك إند (`BE-C020`). |
| Internal Coverage | Request auxiliary system #8 of 27؛ بياناته: `Rate Limiting Data` (`FE-C096`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.3 (#8), §25.9, L2559, L2586, L2768 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G013 — Deduplication (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C038 | Deduplication Manager | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.3 (#10), §25.9, L2561, L2588, L2769 |

#### FE-C038 — Deduplication Manager

| Field | Value |
|---|---|
| Component ID | FE-C038 |
| Component Name | Deduplication Manager |
| Group ID | FE-G013 |
| Component Type | Functional Component |
| Architecture Section | §25.3 Request Layer (#10), §25.9 |
| Architecture Path | `src/infrastructure/api-engine/request/systems/deduplication-manager/` |
| Responsibility | مشاركة نتائج الطلبات المتطابقة المؤهلة بدل تكرار إرسالها بالتوازي (`Deduplication Data`). |
| Responsibility Boundaries | تُطبق للطلبات المؤهلة فقط مع احترام سياق المستخدم (`§25.9 L2769`)؛ لا تدمج عمليات كتابة غير مؤهلة. |
| Internal Coverage | Request auxiliary system #10 of 27؛ بياناته: `Deduplication Data` (`FE-C076`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.3 (#10), §25.9, L2561, L2588, L2769 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G014 — Response Reception & Validation (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C039 | HTTP Response Receiver | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.4 (#11), §25.8, L2601, L2616, L2739 |
| FE-C040 | Response Validation | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.4 (#12), §25.8, §37.1, L2602, L2617, L2743, L3782 |

#### FE-C039 — HTTP Response Receiver

| Field | Value |
|---|---|
| Component ID | FE-C039 |
| Component Name | HTTP Response Receiver |
| Group ID | FE-G014 |
| Component Type | Functional Component |
| Architecture Section | §25.4 Response Layer (#11) |
| Architecture Path | `src/infrastructure/api-engine/response/components/http-response-receiver/` |
| Responsibility | استقبال نتيجة الاتصال الخام وربطها بالطلب والمحاولة الصحيحة داخل المحرك. |
| Responsibility Boundaries | لا يعالج الأخطاء ولا يعدل حمولة الاستجابة المنطقية. |
| Internal Coverage | Response component #11 of 27؛ يستلم `Raw Response` / `Transport Result`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.4 (#11), §25.8, L2601, L2616, L2739 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C040 — Response Validation

| Field | Value |
|---|---|
| Component ID | FE-C040 |
| Component Name | Response Validation |
| Group ID | FE-G014 |
| Component Type | Functional Component |
| Architecture Section | §25.4 Response Layer (#12) |
| Architecture Path | `src/infrastructure/api-engine/response/components/response-validation/` |
| Responsibility | التحقق من شكل وصحة الاستجابة العائدة من الباك إند (`Validation Result`). |
| Responsibility Boundaries | تحقق تقني من شكل الاستجابة فقط؛ توافق العقود النهائية مع الباك إند ما زال قيد التثبيت (§37.1 L3782). |
| Internal Coverage | Response component #12 of 27؛ ينتج `Validation Result` (`FE-C078`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.4 (#12), §25.8, §37.1, L2602, L2617, L2743, L3782 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G015 — Response Errors & Processing (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C041 | Error Handling | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.4 (#13), §25.8, §28, §28.1, L2603, L2618, L2743, L2882, L2893 |
| FE-C042 | Response Processing | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.4 (#14), §25.8–25.9, L2604, L2619, L2747, L2775 |
| FE-C043 | Response Dispatcher | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.4 (#15), §25.8, L2605, L2620, L2751–L2757 |

#### FE-C041 — Error Handling

| Field | Value |
|---|---|
| Component ID | FE-C041 |
| Component Name | Error Handling |
| Group ID | FE-G015 |
| Component Type | Functional Component |
| Architecture Section | §25.4 Response Layer (#13), §28.1 |
| Architecture Path | `src/infrastructure/api-engine/response/components/error-handling/` |
| Responsibility | تصنيف أخطاء الاستجابة والشبكة وتحديد مسار التعامل معها (`Response Error`, `Internal Error Data`). |
| Responsibility Boundaries | يتولى الأخطاء التقنية وأخطاء الشبكة في المحرك؛ لا يستبدل المعالجة التجارية داخل Operations ولا Error Boundaries في React (§28.1). |
| Internal Coverage | Response component #13 of 27؛ بياناته: `Response Error` (`FE-C081`), `Internal Error Data` (`FE-C100`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.4 (#13), §25.8, §28, §28.1, L2603, L2618, L2743, L2882, L2893 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C042 — Response Processing

| Field | Value |
|---|---|
| Component ID | FE-C042 |
| Component Name | Response Processing |
| Group ID | FE-G015 |
| Component Type | Functional Component |
| Architecture Section | §25.4 Response Layer (#14), §25.9 |
| Architecture Path | `src/infrastructure/api-engine/response/components/response-processing/` |
| Responsibility | معالجة وتجهيز الاستجابة واستخراج `Processed Response` و`Response Metadata`. |
| Responsibility Boundaries | معالجة تقنية عامة؛ تحويل بيانات الـ API إلى نموذج الموديول التجاري يتم داخل `Module Mappers` (`FE-C232`). |
| Internal Coverage | Response component #14 of 27؛ بياناته: `Processed Response` (`FE-C079`), `Response Metadata` (`FE-C080`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.4 (#14), §25.8–25.9, L2604, L2619, L2747, L2775 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C043 — Response Dispatcher

| Field | Value |
|---|---|
| Component ID | FE-C043 |
| Component Name | Response Dispatcher |
| Group ID | FE-G015 |
| Component Type | Functional Component |
| Architecture Section | §25.4 Response Layer (#15) |
| Architecture Path | `src/infrastructure/api-engine/response/components/response-dispatcher/` |
| Responsibility | تسليم النتيجة النهائية (`Final Response`) إلى مصدر الطلب (`Module Data Gateway`). |
| Responsibility Boundaries | لا يحدث Store/Cache الموديول بنفسه بل يسلم النتيجة لـ `Data Gateway` (§25.8 L2755). |
| Internal Coverage | Response component #15 of 27؛ بياناته: `Final Response` (`FE-C082`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.4 (#15), §25.8, L2605, L2620, L2751–L2757 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G016 — Gateway Configuration & Registry (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C044 | Configuration Manager | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.5 (#16), L2627, L2642 |
| FE-C047 | Request Registry | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.5 (#19), §25.8, L2630, L2645, L2715 |

#### FE-C044 — Configuration Manager

| Field | Value |
|---|---|
| Component ID | FE-C044 |
| Component Name | Configuration Manager |
| Group ID | FE-G016 |
| Component Type | Functional Component |
| Architecture Section | §25.5 Shared Systems (#16) |
| Architecture Path | `src/infrastructure/api-engine/shared/systems/configuration-manager/` |
| Responsibility | إدارة إعدادات الـ API Engine وتوفير `Configuration Data` عبر واجهة الإدارة. |
| Responsibility Boundaries | إعدادات تقنية للمحرك فقط؛ منفصل عن `Core Configuration` (`FE-C003`) وعن `Request Policy Manager` المؤجل لـ V2 (`FE-C255`). |
| Internal Coverage | Shared system #16 of 27؛ بياناته: `Configuration Data` (`FE-C083`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.5 (#16), L2627, L2642 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C047 — Request Registry

| Field | Value |
|---|---|
| Component ID | FE-C047 |
| Component Name | Request Registry |
| Group ID | FE-G016 |
| Component Type | Functional Component |
| Architecture Section | §25.5 Shared Systems (#19) |
| Architecture Path | `src/infrastructure/api-engine/shared/systems/request-registry/` |
| Responsibility | الاحتفاظ بحالة الطلبات والمحاولات النشطة داخل المحرك (`Registry Data`, `Request State`). |
| Responsibility Boundaries | يتتبع حالة الطلبات التشغيلية؛ لا يحل محل `Data Gateway State` أو `Cache` الموديول. |
| Internal Coverage | Shared system #19 of 27؛ بياناته: `Registry Data` (`FE-C084`), `Request State` (`FE-C085`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.5 (#19), §25.8, L2630, L2645, L2715 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G017 — Performance & Adaptation (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C045 | Performance Monitor | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.5 (#17), §28, §28.2, L2628, L2643, L2885 |
| FE-C046 | Adaptive Engine | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.5 (#18), §25.9, L2629, L2644, L2766 |

#### FE-C045 — Performance Monitor

| Field | Value |
|---|---|
| Component ID | FE-C045 |
| Component Name | Performance Monitor |
| Group ID | FE-G017 |
| Component Type | Functional Component |
| Architecture Section | §25.5 Shared Systems (#17), §28.2 |
| Architecture Path | `src/infrastructure/api-engine/shared/systems/performance-monitor/` |
| Responsibility | مراقبة أزمنة الطلبات ومؤشرات الأداء (`Performance Metrics`) وتغذية `Adaptive Engine` و`Monitoring Interface`. |
| Responsibility Boundaries | قياس ومراقبة فقط لا يعدّل الحدود مباشرة. |
| Internal Coverage | Shared system #17 of 27؛ بياناته: `Performance Metrics` (`FE-C089`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.5 (#17), §28, §28.2, L2628, L2643, L2885 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C046 — Adaptive Engine

| Field | Value |
|---|---|
| Component ID | FE-C046 |
| Component Name | Adaptive Engine |
| Group ID | FE-G017 |
| Component Type | Functional Component |
| Architecture Section | §25.5 Shared Systems (#18), §25.9 |
| Architecture Path | `src/infrastructure/api-engine/shared/systems/adaptive-engine/` |
| Responsibility | التحكم التكيفي في مستوى التزامن (`Adaptive Concurrency`) استنادًا إلى مؤشرات الأداء (`Adaptive Engine Data`). |
| Responsibility Boundaries | دعم التحكم التكيفي أو الإعدادات الثابتة؛ لا يعيد تعريف صلاحيات أو سياسات بزنس. |
| Internal Coverage | Shared system #18 of 27؛ بياناته: `Adaptive Engine Data` (`FE-C090`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.5 (#18), §25.9, L2629, L2644, L2766 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G018 — Retry & Circuit Breaker (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C048 | Retry Manager | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.5 (#20), §25.9, L2631, L2646, L2770 |
| FE-C053 | Circuit Breaker | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.5 (#25), §25.9, L2636, L2651, L2773 |

#### FE-C048 — Retry Manager

| Field | Value |
|---|---|
| Component ID | FE-C048 |
| Component Name | Retry Manager |
| Group ID | FE-G018 |
| Component Type | Functional Component |
| Architecture Section | §25.5 Shared Systems (#20), §25.9 |
| Architecture Path | `src/infrastructure/api-engine/shared/systems/retry-manager/` |
| Responsibility | إدارة إعادة المحاولات وفق السياسات المناسبة لطبيعة العملية (`Retry Data`). |
| Responsibility Boundaries | لا يعيد عمليات حساسة بشكل عشوائي (§25.9 L2770)؛ يعمل بالتنسيق مع `Circuit Breaker` و`Network State`. |
| Internal Coverage | Shared system #20 of 27؛ بياناته: `Retry Data` (`FE-C091`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.5 (#20), §25.9, L2631, L2646, L2770 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C053 — Circuit Breaker

| Field | Value |
|---|---|
| Component ID | FE-C053 |
| Component Name | Circuit Breaker |
| Group ID | FE-G018 |
| Component Type | Functional Component |
| Architecture Section | §25.5 Shared Systems (#25), §25.9 |
| Architecture Path | `src/infrastructure/api-engine/shared/systems/circuit-breaker/` |
| Responsibility | الحد من تكرار الطلبات نحو وجهات متعثرة وتقليل الضغط عليها (`Circuit Breaker Data`). |
| Responsibility Boundaries | حماية تقنية في العميل لا تغير قواعد البزنس. |
| Internal Coverage | Shared system #25 of 27؛ بياناته: `Circuit Breaker Data` (`FE-C097`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.5 (#25), §25.9, L2636, L2651, L2773 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G019 — Cancellation & Timeout (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C049 | Cancellation Manager | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.5 (#21), §25.9, L2632, L2647, L2771 |
| FE-C050 | Timeout Manager | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §19.1, §25.1, §25.5 (#22), §25.9, L2039, L2633, L2648, L2772 |

#### FE-C049 — Cancellation Manager

| Field | Value |
|---|---|
| Component ID | FE-C049 |
| Component Name | Cancellation Manager |
| Group ID | FE-G019 |
| Component Type | Functional Component |
| Architecture Section | §25.5 Shared Systems (#21), §25.9 |
| Architecture Path | `src/infrastructure/api-engine/shared/systems/cancellation-manager/` |
| Responsibility | إلغاء الطلبات والاشتراكات المتأثرة وتنظيفها (`Cancellation Data`). |
| Responsibility Boundaries | إلغاء محلي لطلب المتصفح ولا يضمن تراجع المعاملة في الباك إند بعد بدء التنفيذ. |
| Internal Coverage | Shared system #21 of 27؛ بياناته: `Cancellation Data` (`FE-C092`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.5 (#21), §25.9, L2632, L2647, L2771 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C050 — Timeout Manager

| Field | Value |
|---|---|
| Component ID | FE-C050 |
| Component Name | Timeout Manager |
| Group ID | FE-G019 |
| Component Type | Functional Component |
| Architecture Section | §25.5 Shared Systems (#22), §25.9 |
| Architecture Path | `src/infrastructure/api-engine/shared/systems/timeout-manager/` |
| Responsibility | إدارة المهل الزمنية للطلبات (`Timeout Data`) بالتنسيق مع `Cancellation Manager`. |
| Responsibility Boundaries | يتولى ذلك بدل Data Gateway API (`§19.1 L2039`). |
| Internal Coverage | Shared system #22 of 27؛ بياناته: `Timeout Data` (`FE-C093`). |
| Source Reference | # Frontend Architecture — Master.txt — §19.1, §25.1, §25.5 (#22), §25.9, L2039, L2633, L2648, L2772 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G020 — Token Management (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C051 | Token Manager | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.5 (#23), §28, L2634, L2649, L2879 |

#### FE-C051 — Token Manager

| Field | Value |
|---|---|
| Component ID | FE-C051 |
| Component Name | Token Manager |
| Group ID | FE-G020 |
| Component Type | Functional Component |
| Architecture Section | §25.5 Shared Systems (#23), §28 |
| Architecture Path | `src/infrastructure/api-engine/shared/systems/token-manager/` |
| Responsibility | إدارة رموز المصادقة وتجديدها وفق العقد (`Token Data`) وتزويد `Authentication & Headers`. |
| Responsibility Boundaries | يتكامل مع `Core Authentication Service` (`FE-C022`)؛ عقد تجديد الـ token في الباك إند: `Unspecified in Architecture` في تقرير الباك. |
| Internal Coverage | Shared system #23 of 27؛ بياناته: `Token Data` (`FE-C094`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.5 (#23), §28, L2634, L2649, L2879 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G021 — Logging & Network State (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C052 | Logging Manager | Functional Component | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.5 (#24), §25.9, L2635, L2650, L2774 |
| FE-C054 | Network State Manager | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.5 (#26), L2637, L2652 |

#### FE-C052 — Logging Manager

| Field | Value |
|---|---|
| Component ID | FE-C052 |
| Component Name | Logging Manager |
| Group ID | FE-G021 |
| Component Type | Functional Component |
| Architecture Section | §25.5 Shared Systems (#24), §25.9 |
| Architecture Path | `src/infrastructure/api-engine/shared/systems/logging-manager/` |
| Responsibility | تسجيل أحداث وأخطاء التشغيل الخاصة بالمحرك (`Logging Data`). |
| Responsibility Boundaries | تسجيل التشغيل بدون كشف بيانات حساسة (`§25.9 L2774`). |
| Internal Coverage | Shared system #24 of 27؛ بياناته: `Logging Data` (`FE-C095`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.5 (#24), §25.9, L2635, L2650, L2774 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C054 — Network State Manager

| Field | Value |
|---|---|
| Component ID | FE-C054 |
| Component Name | Network State Manager |
| Group ID | FE-G021 |
| Component Type | Functional Component |
| Architecture Section | §25.5 Shared Systems (#26) |
| Architecture Path | `src/infrastructure/api-engine/shared/systems/network-state-manager/` |
| Responsibility | متابعة حالة الاتصال الشبكي وتأثيرها على الطلبات (`Network State Data`). |
| Responsibility Boundaries | تعمل على مستوى محرك HTTP؛ تختلف عن `useOnlineStatus` Hook العام في واجهة React (`FE-C193`). |
| Internal Coverage | Shared system #26 of 27؛ بياناته: `Network State Data` (`FE-C098`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.5 (#26), L2637, L2652 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G022 — Gateway Lifecycle & Composition (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C055 | Gateway Lifecycle Manager (physical Core) | Functional Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1–25.2, §25.5 (#27), L2491, L2535, L2653 |
| FE-C056 | API Gateway | Composition Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1–25.2, §25.10, L2487, L2522, L2531, L2537, L2779 |
| FE-C057 | Gateway Factory | Composition Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1–25.2, L2488, L2532, L2537 |
| FE-C058 | Gateway Container | Composition Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1–25.2, L2489, L2533, L2537 |

#### FE-C055 — Gateway Lifecycle Manager (physical Core)

| Field | Value |
|---|---|
| Component ID | FE-C055 |
| Component Name | Gateway Lifecycle Manager (physical Core) |
| Group ID | FE-G022 |
| Component Type | Functional Component |
| Architecture Section | §25.1–25.2, §25.5 (#27) |
| Architecture Path | `src/infrastructure/api-engine/core/gateway-lifecycle-manager/` |
| Responsibility | إدارة تشغيل محرك API Engine وإيقافه وتنظيف موارده (`Gateway State`). |
| Responsibility Boundaries | مكانه الفعلي داخل `api-engine/core/` ويُحسب مرة واحدة ضمن المكونات الـ 27 المعتمدة لـ API Engine؛ منفصل عن `Core Lifecycle` (`FE-C007`). |
| Internal Coverage | Shared/Core component #27 of 27؛ يدعم `Lifecycle Interface` (`FE-C069`)؛ بياناته: `Gateway State` (`FE-C086`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1–25.2, §25.5 (#27), L2491, L2535, L2653 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C056 — API Gateway

| Field | Value |
|---|---|
| Component ID | FE-C056 |
| Component Name | API Gateway |
| Group ID | FE-G022 |
| Component Type | Composition Unit |
| Architecture Section | §25.1–25.2 |
| Architecture Path | `src/infrastructure/api-engine/core/api-gateway` (مع `src/infrastructure/api-engine/index`) |
| Responsibility | الواجهة الرئيسية والمنفذ الوحيد للمحرك أمام `Data Gateway` والموديولات (تقديم واجهات `FE-C066`–`FE-C069`). |
| Responsibility Boundaries | ملف تنسيق وتفويض لا يُضاف لعدد المكونات الوظيفية الـ 27 (§25.2 L2537)؛ لا يعرف طبيعة الموديولات التجارية (§25.10). |
| Internal Coverage | Public gateway façade؛ يجمع واجهات `Request`, `Management`, `Monitoring`, `Lifecycle`؛ يصدّر عبر `api-engine/index`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.1–25.2, §25.10, L2487, L2522, L2531, L2537, L2779 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C057 — Gateway Factory

| Field | Value |
|---|---|
| Component ID | FE-C057 |
| Component Name | Gateway Factory |
| Group ID | FE-G022 |
| Component Type | Composition Unit |
| Architecture Section | §25.1–25.2 |
| Architecture Path | `src/infrastructure/api-engine/core/gateway-factory` |
| Responsibility | إنشاء نسخة من `API Gateway` وتهيئتها بالتعاون مع `Gateway Container`. |
| Responsibility Boundaries | ملف إنشاء وتجميع؛ ليس مكونًا وظيفيًا إضافيًا في العدد المعتمد الـ 27 (§25.2 L2537). |
| Internal Coverage | Factory initialization & instantiation. |
| Source Reference | # Frontend Architecture — Master.txt — §25.1–25.2, L2488, L2532, L2537 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C058 — Gateway Container

| Field | Value |
|---|---|
| Component ID | FE-C058 |
| Component Name | Gateway Container |
| Group ID | FE-G022 |
| Component Type | Composition Unit |
| Architecture Section | §25.1–25.2 |
| Architecture Path | `src/infrastructure/api-engine/core/gateway-container` |
| Responsibility | إنشاء مكونات المحرك وربط اعتمادياتها الداخلية. |
| Responsibility Boundaries | ملف تركيب/ربط (DI/wiring container)؛ ليس مكونًا وظيفيًا إضافيًا في الـ 27 (§25.2 L2537). |
| Internal Coverage | Internal dependency wiring لمكونات Request وResponse وShared. |
| Source Reference | # Frontend Architecture — Master.txt — §25.1–25.2, L2489, L2533, L2537 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G023 — Gateway Orchestration (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C059 | Gateway Orchestrator | Composition Unit | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1–25.2, §25.8, L2490, L2534, L2537, L2759 |

#### FE-C059 — Gateway Orchestrator

| Field | Value |
|---|---|
| Component ID | FE-C059 |
| Component Name | Gateway Orchestrator |
| Group ID | FE-G023 |
| Component Type | Composition Unit |
| Architecture Section | §25.1–25.2 |
| Architecture Path | `src/infrastructure/api-engine/core/gateway-orchestrator` |
| Responsibility | تنسيق مسارات الطلب (`Request Pipeline`) والاستجابة (`Response Pipeline`) والمحاولات داخل المحرك. |
| Responsibility Boundaries | ملف تنسيق وتشغيل؛ ليس مكونًا وظيفيًا إضافيًا في العدد المعتمد الـ 27 (§25.2 L2537). |
| Internal Coverage | تنسيق المسارين والربط مع الأنظمة المشتركة (retry/timeout/cancellation/monitoring). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1–25.2, §25.8, L2490, L2534, L2537, L2759 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G024 — Request Pipeline (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C060 | Request Pipeline | Design Unit | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.3, §25.8, L2544–L2545, L2709–L2727 |
| FE-C061 | Request Admission | Design Unit | Partially Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.3, §25.5, §25.8, §37.1, L2546, L2655, L2715–L2719, L3780 |
| FE-C062 | Request Dispatch | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.3, §25.8, L2547, L2727 |

#### FE-C060 — Request Pipeline

| Field | Value |
|---|---|
| Component ID | FE-C060 |
| Component Name | Request Pipeline |
| Group ID | FE-G024 |
| Component Type | Design Unit |
| Architecture Section | §25.3, §25.8 |
| Architecture Path | `src/infrastructure/api-engine/request/pipeline/request-pipeline` |
| Responsibility | وحدة تدفق مراحل مسار الذهاب للطلب (Validation & Context → Registration & Eligibility → Scheduling & Admission → Auth & Headers → Execution & Transport). |
| Responsibility Boundaries | تدفق pipeline تنسيقي وليس مكوّنًا وظيفيًا إضافيًا للـ 27. |
| Internal Coverage | تنسيق `Request Admission` و`Request Dispatch` عبر مكونات `request/components/` و`request/systems/`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.3, §25.8, L2544–L2545, L2709–L2727 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C061 — Request Admission

| Field | Value |
|---|---|
| Component ID | FE-C061 |
| Component Name | Request Admission |
| Group ID | FE-G024 |
| Component Type | Design Unit |
| Architecture Section | §25.3, §25.5, §25.8, §37.1 |
| Architecture Path | `src/infrastructure/api-engine/request/pipeline/request-admission` |
| Responsibility | تنفيذ مرحلة القبول والجدولة قبل إرسال الطلب (`Scheduling & Admission`). |
| Responsibility Boundaries | مرتبط بقرار معلق حول فصل `Independent Admission Controller` كمكون #28 أم إبقائه ضمن التنسيق الحالي (`FE-C256`, §25.5 L2655, §37.1 L3780). |
| Internal Coverage | تنسيق التسجيل وفحص الأهلية والجدولة والقبول مع `Concurrency Manager` و`Request Scheduler`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.3, §25.5, §25.8, §37.1, L2546, L2655, L2715–L2719, L3780 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C062 — Request Dispatch

| Field | Value |
|---|---|
| Component ID | FE-C062 |
| Component Name | Request Dispatch |
| Group ID | FE-G024 |
| Component Type | Design Unit |
| Architecture Section | §25.3, §25.8 |
| Architecture Path | `src/infrastructure/api-engine/request/pipeline/request-dispatch` |
| Responsibility | توجيه الطلب المقبول إلى التنفيذ والنقل عبر `Execution Pool` و`HTTP Client`. |
| Responsibility Boundaries | جزء من تدفق الطلب داخل المحرك؛ لا يعرف قواعد الموديول. |
| Internal Coverage | تسليم الطلب المجهز للتنفيذ الشبكي. |
| Source Reference | # Frontend Architecture — Master.txt — §25.3, §25.8, L2547, L2727 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G025 — Response Pipeline (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C063 | Response Pipeline | Design Unit | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.4, §25.8, L2595–L2596, L2737–L2751 |
| FE-C064 | Response Routing | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.4, §25.8, L2597, L2743 |
| FE-C065 | Response Finalization | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.4, §25.8, L2598, L2751 |

#### FE-C063 — Response Pipeline

| Field | Value |
|---|---|
| Component ID | FE-C063 |
| Component Name | Response Pipeline |
| Group ID | FE-G025 |
| Component Type | Design Unit |
| Architecture Section | §25.4, §25.8 |
| Architecture Path | `src/infrastructure/api-engine/response/pipeline/response-pipeline` |
| Responsibility | وحدة تدفق مراحل مسار العودة للاستجابة (Reception → Validation & Error Routing → Processing → Finalization & Dispatch). |
| Responsibility Boundaries | تدفق pipeline تنسيقي وليس مكوّنًا وظيفيًا إضافيًا للـ 27. |
| Internal Coverage | تنسيق `Response Routing` و`Response Finalization` عبر مكونات `response/components/`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.4, §25.8, L2595–L2596, L2737–L2751 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C064 — Response Routing

| Field | Value |
|---|---|
| Component ID | FE-C064 |
| Component Name | Response Routing |
| Group ID | FE-G025 |
| Component Type | Design Unit |
| Architecture Section | §25.4, §25.8 |
| Architecture Path | `src/infrastructure/api-engine/response/pipeline/response-routing` |
| Responsibility | توجيه الاستجابة بعد التحقق إلى مسار النجاح (`Response Processing`) أو مسار الخطأ (`Error Handling` / إعادة المحاولة). |
| Responsibility Boundaries | توجيه تقني داخل مسار العودة فقط. |
| Internal Coverage | `Validation & Error Routing` في §25.8 L2743. |
| Source Reference | # Frontend Architecture — Master.txt — §25.4, §25.8, L2597, L2743 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C065 — Response Finalization

| Field | Value |
|---|---|
| Component ID | FE-C065 |
| Component Name | Response Finalization |
| Group ID | FE-G025 |
| Component Type | Design Unit |
| Architecture Section | §25.4, §25.8 |
| Architecture Path | `src/infrastructure/api-engine/response/pipeline/response-finalization` |
| Responsibility | إنهاء تجهيز الاستجابة وتسليمها عبر `Response Dispatcher` وتنظيف حالة الطلب. |
| Responsibility Boundaries | إنهاء تقني داخل المحرك دون تعديل بيانات الموديول مباشرة. |
| Internal Coverage | `Finalization & Dispatch` في §25.8 L2751. |
| Source Reference | # Frontend Architecture — Master.txt — §25.4, §25.8, L2598, L2751 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G026 — Gateway Public Interfaces (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C066 | Request Interface | Interface | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.6, §37.1, L2661, L2669, L3781 |
| FE-C067 | Management Interface | Interface | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.6, L2662, L2670, L2674 |
| FE-C068 | Monitoring Interface | Interface | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.6, L2663, L2671, L2674 |
| FE-C069 | Lifecycle Interface | Interface | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.1, §25.6, L2664, L2672 |

#### FE-C066 — Request Interface

| Field | Value |
|---|---|
| Component ID | FE-C066 |
| Component Name | Request Interface |
| Group ID | FE-G026 |
| Component Type | Interface |
| Architecture Section | §25.1, §25.6 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/request.interface` |
| Responsibility | الواجهة العامة للمحرك المسؤولة عن إرسال الطلبات واستقبال النتائج من قبل `Module Data Gateway`. |
| Responsibility Boundaries | لا تكشف تفاصيل التنفيذ الداخلية للمحرك؛ اللغة النهائية (JS vs TS) معلقة (§37.1 L3781). |
| Internal Coverage | واجهة إرسال الطلبات واستقبال النتائج (1 من 4 واجهات عامة للمحرك). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.6, §37.1, L2661, L2669, L3781 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C067 — Management Interface

| Field | Value |
|---|---|
| Component ID | FE-C067 |
| Component Name | Management Interface |
| Group ID | FE-G026 |
| Component Type | Interface |
| Architecture Section | §25.1, §25.6 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/management.interface` |
| Responsibility | الواجهة العامة للتحكم في إعدادات المحرك (ويمكن ربطها لاحقًا بصفحات إعدادات التطبيق §25.6 L2674). |
| Responsibility Boundaries | تحكم في إعدادات المحرك التقنية فقط لا قواعد الموديولات. |
| Internal Coverage | واجهة إدارة الإعدادات (2 من 4 واجهات عامة). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.6, L2662, L2670, L2674 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C068 — Monitoring Interface

| Field | Value |
|---|---|
| Component ID | FE-C068 |
| Component Name | Monitoring Interface |
| Group ID | FE-G026 |
| Component Type | Interface |
| Architecture Section | §25.1, §25.6 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/monitoring.interface` |
| Responsibility | الواجهة العامة لقراءة مؤشرات وحالات التشغيل في المحرك (ويمكن ربطها بصفحات التطبيق لاحقًا). |
| Responsibility Boundaries | قراءة فقط للمؤشرات والحالات. |
| Internal Coverage | واجهة المراقبة (3 من 4 واجهات عامة). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.6, L2663, L2671, L2674 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C069 — Lifecycle Interface

| Field | Value |
|---|---|
| Component ID | FE-C069 |
| Component Name | Lifecycle Interface |
| Group ID | FE-G026 |
| Component Type | Interface |
| Architecture Section | §25.1, §25.6 |
| Architecture Path | `src/infrastructure/api-engine/interfaces/lifecycle.interface` |
| Responsibility | الواجهة العامة للتهيئة والتشغيل والإيقاف الخاصة بالـ API Engine. |
| Responsibility Boundaries | يديرها `Gateway Lifecycle Manager` (`FE-C055`)؛ متصلة بـ Core Bootstrap/Lifecycle. |
| Internal Coverage | واجهة دورة الحياة (4 من 4 واجهات عامة). |
| Source Reference | # Frontend Architecture — Master.txt — §25.1, §25.6, L2664, L2672 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G027 — Request Data Contracts (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C070 | Request Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #1), L2676–L2699 |
| FE-C071 | Request Options | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #2), L2676–L2699 |
| FE-C072 | Request Context | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #3), L2676–L2699 |
| FE-C073 | Prepared Request | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #4), L2676–L2699 |

#### FE-C070 — Request Data

| Field | Value |
|---|---|
| Component ID | FE-C070 |
| Component Name | Request Data |
| Group ID | FE-G027 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#1 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #1 من 32 المتبادل بين مكونات API Engine: بيانات الطلب الواردة من مصدر الطلب. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C029؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #1), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C071 — Request Options

| Field | Value |
|---|---|
| Component ID | FE-C071 |
| Component Name | Request Options |
| Group ID | FE-G027 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#2 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #2 من 32 المتبادل بين مكونات API Engine: خيارات تنفيذ الطلب الممرّرة مع الطلب. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C029؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #2), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C072 — Request Context

| Field | Value |
|---|---|
| Component ID | FE-C072 |
| Component Name | Request Context |
| Group ID | FE-G027 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#3 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #3 من 32 المتبادل بين مكونات API Engine: السياق المصاحب للطلب داخل المحرك. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C037؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #3), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C073 — Prepared Request

| Field | Value |
|---|---|
| Component ID | FE-C073 |
| Component Name | Prepared Request |
| Group ID | FE-G027 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#4 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #4 من 32 المتبادل بين مكونات API Engine: الطلب المجهز بالترويسات والمصادقة قبل الإرسال. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C030؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #4), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G028 — Execution & Deduplication Data (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C074 | Queued Request | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #5), L2676–L2699 |
| FE-C075 | Execution Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #6), L2676–L2699 |
| FE-C076 | Deduplication Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #7), L2676–L2699 |

#### FE-C074 — Queued Request

| Field | Value |
|---|---|
| Component ID | FE-C074 |
| Component Name | Queued Request |
| Group ID | FE-G028 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#5 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #5 من 32 المتبادل بين مكونات API Engine: بيانات الطلب المجدول في صف الانتظار. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C032؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #5), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C075 — Execution Data

| Field | Value |
|---|---|
| Component ID | FE-C075 |
| Component Name | Execution Data |
| Group ID | FE-G028 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#6 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #6 من 32 المتبادل بين مكونات API Engine: بيانات التنفيذ النشط للطلب. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C033؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #6), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C076 — Deduplication Data

| Field | Value |
|---|---|
| Component ID | FE-C076 |
| Component Name | Deduplication Data |
| Group ID | FE-G028 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#7 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #7 من 32 المتبادل بين مكونات API Engine: بيانات مطابقة ومشاركة الطلبات المتطابقة. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C038؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #7), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G029 — Response Data Contracts (6)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C077 | Raw Response | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #8), L2676–L2699 |
| FE-C078 | Validation Result | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #9), L2676–L2699 |
| FE-C079 | Processed Response | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #10), L2676–L2699 |
| FE-C080 | Response Metadata | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #11), L2676–L2699 |
| FE-C081 | Response Error | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #12), L2676–L2699 |
| FE-C082 | Final Response | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #13), L2676–L2699 |

#### FE-C077 — Raw Response

| Field | Value |
|---|---|
| Component ID | FE-C077 |
| Component Name | Raw Response |
| Group ID | FE-G029 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#8 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #8 من 32 المتبادل بين مكونات API Engine: الاستجابة الخام العائدة من النقل. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C034 / FE-C039؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #8), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C078 — Validation Result

| Field | Value |
|---|---|
| Component ID | FE-C078 |
| Component Name | Validation Result |
| Group ID | FE-G029 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#9 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #9 من 32 المتبادل بين مكونات API Engine: نتيجة فحص صحة الطلب أو الاستجابة. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C029 / FE-C040؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #9), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C079 — Processed Response

| Field | Value |
|---|---|
| Component ID | FE-C079 |
| Component Name | Processed Response |
| Group ID | FE-G029 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#10 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #10 من 32 المتبادل بين مكونات API Engine: الاستجابة بعد المعالجة والتجهيز. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C042؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #10), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C080 — Response Metadata

| Field | Value |
|---|---|
| Component ID | FE-C080 |
| Component Name | Response Metadata |
| Group ID | FE-G029 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#11 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #11 من 32 المتبادل بين مكونات API Engine: البيانات الوصفية للاستجابة. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C042؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #11), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C081 — Response Error

| Field | Value |
|---|---|
| Component ID | FE-C081 |
| Component Name | Response Error |
| Group ID | FE-G029 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#12 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #12 من 32 المتبادل بين مكونات API Engine: تمثيل خطأ الاستجابة المصنّف. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C041؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #12), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C082 — Final Response

| Field | Value |
|---|---|
| Component ID | FE-C082 |
| Component Name | Final Response |
| Group ID | FE-G029 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#13 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #13 من 32 المتبادل بين مكونات API Engine: الاستجابة النهائية المسلمة لمصدر الطلب. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C043؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #13), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G030 — Configuration & Registry Data (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C083 | Configuration Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #14), L2676–L2699 |
| FE-C084 | Registry Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #15), L2676–L2699 |
| FE-C085 | Request State | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #16), L2676–L2699 |
| FE-C086 | Gateway State | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #17), L2676–L2699 |

#### FE-C083 — Configuration Data

| Field | Value |
|---|---|
| Component ID | FE-C083 |
| Component Name | Configuration Data |
| Group ID | FE-G030 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#14 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #14 من 32 المتبادل بين مكونات API Engine: بيانات إعدادات المحرك. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C044؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #14), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C084 — Registry Data

| Field | Value |
|---|---|
| Component ID | FE-C084 |
| Component Name | Registry Data |
| Group ID | FE-G030 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#15 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #15 من 32 المتبادل بين مكونات API Engine: بيانات السجل الخاص بالطلبات والمحاولات. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C047؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #15), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C085 — Request State

| Field | Value |
|---|---|
| Component ID | FE-C085 |
| Component Name | Request State |
| Group ID | FE-G030 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#16 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #16 من 32 المتبادل بين مكونات API Engine: حالة الطلب التشغيلية. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C047؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #16), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C086 — Gateway State

| Field | Value |
|---|---|
| Component ID | FE-C086 |
| Component Name | Gateway State |
| Group ID | FE-G030 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#17 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #17 من 32 المتبادل بين مكونات API Engine: حالة تشغيل البوابة. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C055؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #17), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G031 — Execution & Performance Data (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C087 | Attempt Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #18), L2676–L2699 |
| FE-C088 | Concurrency Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #19), L2676–L2699 |
| FE-C089 | Performance Metrics | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #20), L2676–L2699 |
| FE-C090 | Adaptive Engine Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #21), L2676–L2699 |

#### FE-C087 — Attempt Data

| Field | Value |
|---|---|
| Component ID | FE-C087 |
| Component Name | Attempt Data |
| Group ID | FE-G031 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#18 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #18 من 32 المتبادل بين مكونات API Engine: بيانات محاولة التنفيذ النشطة. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C033؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #18), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C088 — Concurrency Data

| Field | Value |
|---|---|
| Component ID | FE-C088 |
| Component Name | Concurrency Data |
| Group ID | FE-G031 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#19 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #19 من 32 المتبادل بين مكونات API Engine: بيانات حدود وحالة التزامن. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C031؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #19), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C089 — Performance Metrics

| Field | Value |
|---|---|
| Component ID | FE-C089 |
| Component Name | Performance Metrics |
| Group ID | FE-G031 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#20 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #20 من 32 المتبادل بين مكونات API Engine: مؤشرات وأزمنة الأداء. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C045؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #20), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C090 — Adaptive Engine Data

| Field | Value |
|---|---|
| Component ID | FE-C090 |
| Component Name | Adaptive Engine Data |
| Group ID | FE-G031 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#21 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #21 من 32 المتبادل بين مكونات API Engine: بيانات التحكم التكيفي في التزامن. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C046؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #21), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G032 — Reliability Data (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C091 | Retry Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #22), L2676–L2699 |
| FE-C092 | Cancellation Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #23), L2676–L2699 |
| FE-C093 | Timeout Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #24), L2676–L2699 |

#### FE-C091 — Retry Data

| Field | Value |
|---|---|
| Component ID | FE-C091 |
| Component Name | Retry Data |
| Group ID | FE-G032 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#22 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #22 من 32 المتبادل بين مكونات API Engine: بيانات سياسة وحالة إعادة المحاولة. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C048؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #22), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C092 — Cancellation Data

| Field | Value |
|---|---|
| Component ID | FE-C092 |
| Component Name | Cancellation Data |
| Group ID | FE-G032 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#23 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #23 من 32 المتبادل بين مكونات API Engine: بيانات وحالة الإلغاء. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C049؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #23), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C093 — Timeout Data

| Field | Value |
|---|---|
| Component ID | FE-C093 |
| Component Name | Timeout Data |
| Group ID | FE-G032 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#24 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #24 من 32 المتبادل بين مكونات API Engine: بيانات وحالة المهلة الزمنية. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C050؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #24), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G033 — Token, Logging & Rate Data (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C094 | Token Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #25), L2676–L2699 |
| FE-C095 | Logging Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #26), L2676–L2699 |
| FE-C096 | Rate Limiting Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #27), L2676–L2699 |

#### FE-C094 — Token Data

| Field | Value |
|---|---|
| Component ID | FE-C094 |
| Component Name | Token Data |
| Group ID | FE-G033 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#25 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #25 من 32 المتبادل بين مكونات API Engine: بيانات رموز المصادقة وتجديدها. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C051؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #25), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C095 — Logging Data

| Field | Value |
|---|---|
| Component ID | FE-C095 |
| Component Name | Logging Data |
| Group ID | FE-G033 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#26 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #26 من 32 المتبادل بين مكونات API Engine: بيانات تسجيل التشغيل والأخطاء. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C052؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #26), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C096 — Rate Limiting Data

| Field | Value |
|---|---|
| Component ID | FE-C096 |
| Component Name | Rate Limiting Data |
| Group ID | FE-G033 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#27 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #27 من 32 المتبادل بين مكونات API Engine: بيانات معدل إرسال الطلبات. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C036؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #27), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G034 — Network & Error Data (5)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C097 | Circuit Breaker Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #28), L2676–L2699 |
| FE-C098 | Network State Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #29), L2676–L2699 |
| FE-C099 | Event Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #30), L2676–L2699 |
| FE-C100 | Internal Error Data | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #31), L2676–L2699 |
| FE-C101 | Transport Result | Data Structure | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #32), L2676–L2699 |

#### FE-C097 — Circuit Breaker Data

| Field | Value |
|---|---|
| Component ID | FE-C097 |
| Component Name | Circuit Breaker Data |
| Group ID | FE-G034 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#28 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #28 من 32 المتبادل بين مكونات API Engine: بيانات حالة قاطع الدائرة للوجهات. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C053؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #28), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C098 — Network State Data

| Field | Value |
|---|---|
| Component ID | FE-C098 |
| Component Name | Network State Data |
| Group ID | FE-G034 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#29 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #29 من 32 المتبادل بين مكونات API Engine: بيانات حالة الاتصال الشبكي. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C054؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #29), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C099 — Event Data

| Field | Value |
|---|---|
| Component ID | FE-C099 |
| Component Name | Event Data |
| Group ID | FE-G034 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#30 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #30 من 32 المتبادل بين مكونات API Engine: بيانات الأحداث التشغيلية للمحرك. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: Unspecified in Architecture؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #30), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C100 — Internal Error Data

| Field | Value |
|---|---|
| Component ID | FE-C100 |
| Component Name | Internal Error Data |
| Group ID | FE-G034 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#31 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #31 من 32 المتبادل بين مكونات API Engine: بيانات الأخطاء الداخلية داخل المحرك. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C041 / FE-C029؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #31), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C101 — Transport Result

| Field | Value |
|---|---|
| Component ID | FE-C101 |
| Component Name | Transport Result |
| Group ID | FE-G034 |
| Component Type | Data Structure |
| Architecture Section | §25.7 كتالوج البيانات الداخلية (#32 من 32) |
| Architecture Path | `Unspecified in Architecture` (ضمن مجلدات العقود `contracts/` في `api-engine/{request,response,shared}/` §25.1) |
| Responsibility | شكل البيانات الداخلي #32 من 32 المتبادل بين مكونات API Engine: نتيجة الاتصال الخام من طبقة النقل. |
| Responsibility Boundaries | يمتلك مسؤولًا واضحًا عن إنشائه وتحديثه، وتستخدمه باقي المكونات وفق العقد المحدد (§25.7 L2699)؛ الحقول والأنواع التفصيلية غير مذكورة في الكتالوج (`Unspecified in Architecture`). |
| Internal Coverage | المالك/المرجع التنظيمي التقريبي: FE-C034؛ الحقول والـ Schema التفصيلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §25.7 (كتالوج البيانات الداخلية #32), L2676–L2699 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G035 — Storage Adapters (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C102 | Local Storage Adapter | Functional Component | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §26, §33, L2799, L2810, L2831, L3372 |
| FE-C103 | Session Storage Adapter | Functional Component | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §26, §33, L2800, L2811, L2829, L3372 |
| FE-C104 | IndexedDB Adapter | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §26, §33, L2801, L2812, L3372 |
| FE-C105 | Memory Storage Adapter | Functional Component | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §26, §33, L2802, L2813, L3372 |

#### FE-C102 — Local Storage Adapter

| Field | Value |
|---|---|
| Component ID | FE-C102 |
| Component Name | Local Storage Adapter |
| Group ID | FE-G035 |
| Component Type | Functional Component |
| Architecture Section | §26 Storage Infrastructure |
| Architecture Path | `src/infrastructure/storage/adapters/local-storage.js` |
| Responsibility | توفير التخزين المستمر للتفضيلات والبيانات غير الحساسة عبر LocalStorage. |
| Responsibility Boundaries | لا يعتمد النظام على Local Storage باعتباره وسيلة آمنة لحفظ كلمات المرور أو الأسرار (§26 L2831). |
| Internal Coverage | Adapter لـ `window.localStorage` تحت إدارة `Storage Manager` (`FE-C106`). |
| Source Reference | # Frontend Architecture — Master.txt — §26, §33, L2799, L2810, L2831, L3372 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C103 — Session Storage Adapter

| Field | Value |
|---|---|
| Component ID | FE-C103 |
| Component Name | Session Storage Adapter |
| Group ID | FE-G035 |
| Component Type | Functional Component |
| Architecture Section | §26 Storage Infrastructure |
| Architecture Path | `src/infrastructure/storage/adapters/session-storage.js` |
| Responsibility | توفير التخزين المؤقت أثناء الجلسة عبر SessionStorage. |
| Responsibility Boundaries | يتم تنظيف البيانات المرتبطة بالجلسة عند انتهائها (§26 L2829). |
| Internal Coverage | Adapter لـ `window.sessionStorage` تحت إدارة `Storage Manager` (`FE-C106`). |
| Source Reference | # Frontend Architecture — Master.txt — §26, §33, L2800, L2811, L2829, L3372 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C104 — IndexedDB Adapter

| Field | Value |
|---|---|
| Component ID | FE-C104 |
| Component Name | IndexedDB Adapter |
| Group ID | FE-G035 |
| Component Type | Functional Component |
| Architecture Section | §26 Storage Infrastructure |
| Architecture Path | `src/infrastructure/storage/adapters/indexed-db.js` |
| Responsibility | إدارة البيانات المحلية الأكبر حجمًا عند الحاجة عبر IndexedDB. |
| Responsibility Boundaries | معزول حسب scope الموديول والمستخدم والشركة تحت إدارة `Storage Manager`. |
| Internal Coverage | Adapter لـ `IndexedDB`. |
| Source Reference | # Frontend Architecture — Master.txt — §26, §33, L2801, L2812, L3372 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C105 — Memory Storage Adapter

| Field | Value |
|---|---|
| Component ID | FE-C105 |
| Component Name | Memory Storage Adapter |
| Group ID | FE-G035 |
| Component Type | Functional Component |
| Architecture Section | §26 Storage Infrastructure |
| Architecture Path | `src/infrastructure/storage/adapters/memory-storage.js` |
| Responsibility | توفير التخزين المؤقت في الذاكرة المحلية (`RAM`). |
| Responsibility Boundaries | عمر البيانات مرتبط بالذاكرة الحالية والـ scope. |
| Internal Coverage | In-memory storage adapter. |
| Source Reference | # Frontend Architecture — Master.txt — §26, §33, L2802, L2813, L3372 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G036 — Storage Management (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C106 | Storage Manager | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §26, §26.1, §33, L2803, L2805, L2814, L2817–L2831, L3373 |
| FE-C107 | Storage Config | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §26, §33, L2804, L2815, L3374 |

#### FE-C106 — Storage Manager

| Field | Value |
|---|---|
| Component ID | FE-C106 |
| Component Name | Storage Manager |
| Group ID | FE-G036 |
| Component Type | Functional Component |
| Architecture Section | §26 Storage Infrastructure |
| Architecture Path | `src/infrastructure/storage/storage.manager.js` (مع `src/infrastructure/storage/index.js`) |
| Responsibility | الواجهة الموحدة للتخزين المحلي وإدارة المفاتيح وعزل النطاق (`scope` حسب الموديول والمستخدم والشركة) وتنظيف الجلسة. |
| Responsibility Boundaries | لا يخزن أسرارًا أو كلمات مرور في LocalStorage؛ يخدم الطبقات وفق حدود الاعتماديات. |
| Internal Coverage | الواجهات المذكورة في §26.1: `storage.set(scope, key, value)`, `storage.get(scope, key)`, `storage.remove(scope, key)`, `storage.clearScope(scope)`. |
| Source Reference | # Frontend Architecture — Master.txt — §26, §26.1, §33, L2803, L2805, L2814, L2817–L2831, L3373 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C107 — Storage Config

| Field | Value |
|---|---|
| Component ID | FE-C107 |
| Component Name | Storage Config |
| Group ID | FE-G036 |
| Component Type | Configuration |
| Architecture Section | §26 Storage Infrastructure |
| Architecture Path | `src/infrastructure/storage/storage.config.js` |
| Responsibility | تعريف سياسات وإعدادات التخزين المحلي وعزل النطاقات. |
| Responsibility Boundaries | إعدادات تقنية لـ Storage Infrastructure فقط. |
| Internal Coverage | Storage policies configuration. |
| Source Reference | # Frontend Architecture — Master.txt — §26, §33, L2804, L2815, L3374 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G037 — Realtime Connection & Adapters (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C108 | Connection | Design Unit | Partially Approved | High | Pending Decision | # Frontend Architecture — Master.txt — §27, §33, L2839, L2850, L2868, L3377 |
| FE-C111 | Adapters | Design Unit | Partially Approved | Medium | Pending Decision | # Frontend Architecture — Master.txt — §27, §33, L2842, L2853, L3380 |

#### FE-C108 — Connection

| Field | Value |
|---|---|
| Component ID | FE-C108 |
| Component Name | Connection |
| Group ID | FE-G037 |
| Component Type | Design Unit |
| Architecture Section | §27 Realtime Infrastructure |
| Architecture Path | `src/infrastructure/realtime/connection/` |
| Responsibility | إدارة الاتصال اللحظي وإعادة الاتصال باستخدام اتصال مشترك قدر الإمكان. |
| Responsibility Boundaries | بروتوكول الاتصال وآلية إعادة الاتصال والـ Backend Realtime Infrastructure غير محددة في الوثيقتين (`Unspecified in Architecture`). |
| Internal Coverage | Connection & reconnection lifecycle؛ تفاصيل البروتوكول: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §27, §33, L2839, L2850, L2868, L3377 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Pending Decision |

#### FE-C111 — Adapters

| Field | Value |
|---|---|
| Component ID | FE-C111 |
| Component Name | Adapters |
| Group ID | FE-G037 |
| Component Type | Design Unit |
| Architecture Section | §27 Realtime Infrastructure |
| Architecture Path | `src/infrastructure/realtime/adapters/` |
| Responsibility | عزل تفاصيل تقنية الاتصال اللحظي عن باقي النظام. |
| Responsibility Boundaries | التقنية/البروتوكول الفعلي (مثل WebSocket/SSE/غيره) غير محدد في المصدر (`Unspecified in Architecture`). |
| Internal Coverage | Transport abstraction adapters؛ نوع البروتوكول: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §27, §33, L2842, L2853, L3380 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Pending Decision |

### FE-G038 — Realtime Subscriptions & Messages (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C109 | Subscriptions | Design Unit | Partially Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §27, §33, L2840, L2851, L2860–L2868, L3378 |
| FE-C110 | Messages | Design Unit | Partially Approved | Medium | Pending Decision | # Frontend Architecture — Master.txt — §27, §33, L2841, L2852, L3379 |

#### FE-C109 — Subscriptions

| Field | Value |
|---|---|
| Component ID | FE-C109 |
| Component Name | Subscriptions |
| Group ID | FE-G038 |
| Component Type | Design Unit |
| Architecture Section | §27 Realtime Infrastructure |
| Architecture Path | `src/infrastructure/realtime/subscriptions/` |
| Responsibility | إدارة اشتراكات الموديولات في القنوات والأحداث اللحظية وإلغاء الاشتراكات عند توقف الموديول أو انتهاء الجلسة. |
| Responsibility Boundaries | لا تدير cache الموديول بنفسها وإنما تسلم الحدث للـ handler المسجل لتحديث/إبطال البيانات وفق العقد (§27 L2866). |
| Internal Coverage | Subscription registry & cleanup lifecycle (`unsubscribe`). |
| Source Reference | # Frontend Architecture — Master.txt — §27, §33, L2840, L2851, L2860–L2868, L3378 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C110 — Messages

| Field | Value |
|---|---|
| Component ID | FE-C110 |
| Component Name | Messages |
| Group ID | FE-G038 |
| Component Type | Design Unit |
| Architecture Section | §27 Realtime Infrastructure |
| Architecture Path | `src/infrastructure/realtime/messages/` |
| Responsibility | التحقق من الرسائل الواردة/الصادرة وتوجيهها للمشتركين المناسبين. |
| Responsibility Boundaries | توجيه تقني للرسائل دون منطق بزنس؛ شكل الرسائل النهائي يعتمد على بروتوكول الاتصال غير المحدد. |
| Internal Coverage | Message validation & routing؛ schema البروتوكول: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §27, §33, L2841, L2852, L3379 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Pending Decision |

### FE-G039 — Realtime Management & Configuration (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C112 | Realtime Manager | Design Unit | Partially Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §27, L2843–L2845, L2854, L2859–L2864 |
| FE-C113 | Configuration | Configuration | Partially Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §27, L2844, L2855 |
| FE-C114 | Infrastructure Config | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §24.1, §29.4, §33, L2464–L2465, L2473, L2980, L3382–L3383 |

#### FE-C112 — Realtime Manager

| Field | Value |
|---|---|
| Component ID | FE-C112 |
| Component Name | Realtime Manager |
| Group ID | FE-G039 |
| Component Type | Design Unit |
| Architecture Section | §27 Realtime Infrastructure |
| Architecture Path | `src/infrastructure/realtime/realtime.manager.js` (مع `src/infrastructure/realtime/index.js`) |
| Responsibility | توفير الواجهة العامة الموحدة لنظام Realtime أمام الموديولات والتطبيق (`realtime.subscribe(event, handler)`). |
| Responsibility Boundaries | لا يعرف طبيعة الموديولات التجارية؛ الاعتماد على بروتوكول غير محدد بعد. |
| Internal Coverage | Public façade: مثال §27 L2860 `const unsubscribe = realtime.subscribe("manufacturing.order.updated", handleOrderUpdate)`. |
| Source Reference | # Frontend Architecture — Master.txt — §27, L2843–L2845, L2854, L2859–L2864 |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C113 — Configuration

| Field | Value |
|---|---|
| Component ID | FE-C113 |
| Component Name | Configuration |
| Group ID | FE-G039 |
| Component Type | Configuration |
| Architecture Section | §27 Realtime Infrastructure |
| Architecture Path | `src/infrastructure/realtime/realtime.config.js` |
| Responsibility | إدارة إعدادات الاتصال الخاصة بنظام Realtime. |
| Responsibility Boundaries | إعدادات تقنية للاتصال فقط؛ تعتمد على البروتوكول غير المحدد. |
| Internal Coverage | Realtime connection configuration. |
| Source Reference | # Frontend Architecture — Master.txt — §27, L2844, L2855 |
| Architecture Status | Partially Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C114 — Infrastructure Config

| Field | Value |
|---|---|
| Component ID | FE-C114 |
| Component Name | Infrastructure Config |
| Group ID | FE-G039 |
| Component Type | Configuration |
| Architecture Section | §24 Infrastructure Architecture |
| Architecture Path | `src/infrastructure/config/` (مع `src/infrastructure/index.js`) |
| Responsibility | تعريف الإعدادات المشتركة للأنظمة التقنية داخل `infrastructure/`. |
| Responsibility Boundaries | لا يعتمد على الموديولات التجارية (§29.4 L2980). |
| Internal Coverage | Shared infrastructure technical configuration؛ الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §24.1, §29.4, §33, L2464–L2465, L2473, L2980, L3382–L3383 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G040 — Brand & Visual Tokens (5)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C115 | Brand | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #1), L502, L540, L564–L603, L614–L628 |
| FE-C116 | Colors | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #2), L503, L541, L564–L603, L614–L628 |
| FE-C117 | Typography | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #3), L504, L542, L564–L603, L614–L628 |
| FE-C118 | Dimensions | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #4), L505, L543, L564–L603, L614–L628 |
| FE-C119 | Spacing | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #5), L506, L544, L564–L603, L614–L628 |

#### FE-C115 — Brand

| Field | Value |
|---|---|
| Component ID | FE-C115 |
| Component Name | Brand |
| Group ID | FE-G040 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #1 من 23) |
| Architecture Path | `src/shared/identifier/brand/` |
| Responsibility | القسم البصري المركزي #1 من 23 داخل `Shared Identifier`: اسم المشروع، الاسم المختصر، الشعار، الأيقونة، العلامة المائية، نسخ الشعار. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: اسم المشروع، الاسم المختصر، الشعار، الأيقونة، العلامة المائية، نسخ الشعار.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #1), L502, L540, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C116 — Colors

| Field | Value |
|---|---|
| Component ID | FE-C116 |
| Component Name | Colors |
| Group ID | FE-G040 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #2 من 23) |
| Architecture Path | `src/shared/identifier/colors/` |
| Responsibility | القسم البصري المركزي #2 من 23 داخل `Shared Identifier`: الألوان الأساسية والثانوية والخلفيات والنصوص والحالات (تطبيق مستويات Primitive/Semantic/Component؛ مثال §8.3 توضيحي فقط لا يعتمد ألوانًا نهائية). |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: الألوان الأساسية والثانوية والخلفيات والنصوص والحالات (تطبيق مستويات Primitive/Semantic/Component؛ مثال §8.3 توضيحي فقط لا يعتمد ألوانًا نهائية).؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #2), L503, L541, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C117 — Typography

| Field | Value |
|---|---|
| Component ID | FE-C117 |
| Component Name | Typography |
| Group ID | FE-G040 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #3 من 23) |
| Architecture Path | `src/shared/identifier/typography/` |
| Responsibility | القسم البصري المركزي #3 من 23 داخل `Shared Identifier`: عائلات الخطوط والأحجام والأوزان والعناوين والمسافات بين السطور. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: عائلات الخطوط والأحجام والأوزان والعناوين والمسافات بين السطور.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #3), L504, L542, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C118 — Dimensions

| Field | Value |
|---|---|
| Component ID | FE-C118 |
| Component Name | Dimensions |
| Group ID | FE-G040 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #4 من 23) |
| Architecture Path | `src/shared/identifier/dimensions/` |
| Responsibility | القسم البصري المركزي #4 من 23 داخل `Shared Identifier`: العرض والارتفاع وأحجام الأيقونات والعناصر والحاويات ونسب الأبعاد. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: العرض والارتفاع وأحجام الأيقونات والعناصر والحاويات ونسب الأبعاد.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #4), L505, L543, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C119 — Spacing

| Field | Value |
|---|---|
| Component ID | FE-C119 |
| Component Name | Spacing |
| Group ID | FE-G040 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #5 من 23) |
| Architecture Path | `src/shared/identifier/spacing/` |
| Responsibility | القسم البصري المركزي #5 من 23 داخل `Shared Identifier`: الهوامش والمسافات الداخلية والخارجية والمسافات بين العناصر. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: الهوامش والمسافات الداخلية والخارجية والمسافات بين العناصر.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #5), L506, L544, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G041 — Visual Effects & Imagery (6)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C120 | Gradients | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #6), L507, L545, L564–L603, L614–L628 |
| FE-C121 | Borders | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #7), L508, L546, L564–L603, L614–L628 |
| FE-C122 | Shadows | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #8), L509, L547, L564–L603, L614–L628 |
| FE-C123 | Effects | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #9), L510, L548, L564–L603, L614–L628 |
| FE-C124 | Icons | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #10), L511, L549, L564–L603, L614–L628 |
| FE-C125 | Imagery | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #11), L512, L550, L564–L603, L614–L628 |

#### FE-C120 — Gradients

| Field | Value |
|---|---|
| Component ID | FE-C120 |
| Component Name | Gradients |
| Group ID | FE-G041 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #6 من 23) |
| Architecture Path | `src/shared/identifier/gradients/` |
| Responsibility | القسم البصري المركزي #6 من 23 داخل `Shared Identifier`: التدرجات اللونية المستخدمة في التصميم. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: التدرجات اللونية المستخدمة في التصميم.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #6), L507, L545, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C121 — Borders

| Field | Value |
|---|---|
| Component ID | FE-C121 |
| Component Name | Borders |
| Group ID | FE-G041 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #7 من 23) |
| Architecture Path | `src/shared/identifier/borders/` |
| Responsibility | القسم البصري المركزي #7 من 23 داخل `Shared Identifier`: ألوان الحدود وسُمكها وأنماطها واستدارة الحواف. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: ألوان الحدود وسُمكها وأنماطها واستدارة الحواف.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #7), L508, L546, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C122 — Shadows

| Field | Value |
|---|---|
| Component ID | FE-C122 |
| Component Name | Shadows |
| Group ID | FE-G041 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #8 من 23) |
| Architecture Path | `src/shared/identifier/shadows/` |
| Responsibility | القسم البصري المركزي #8 من 23 داخل `Shared Identifier`: مستويات وأنواع الظلال. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: مستويات وأنواع الظلال.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #8), L509, L547, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C123 — Effects

| Field | Value |
|---|---|
| Component ID | FE-C123 |
| Component Name | Effects |
| Group ID | FE-G041 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #9 من 23) |
| Architecture Path | `src/shared/identifier/effects/` |
| Responsibility | القسم البصري المركزي #9 من 23 داخل `Shared Identifier`: الشفافية والضبابية والمؤثرات البصرية. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: الشفافية والضبابية والمؤثرات البصرية.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #9), L510, L548, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C124 — Icons

| Field | Value |
|---|---|
| Component ID | FE-C124 |
| Component Name | Icons |
| Group ID | FE-G041 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #10 من 23) |
| Architecture Path | `src/shared/identifier/icons/` |
| Responsibility | القسم البصري المركزي #10 من 23 داخل `Shared Identifier`: نظام الأيقونات والأحجام والأشكال. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: نظام الأيقونات والأحجام والأشكال.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #10), L511, L549, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C125 — Imagery

| Field | Value |
|---|---|
| Component ID | FE-C125 |
| Component Name | Imagery |
| Group ID | FE-G041 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #11 من 23) |
| Architecture Path | `src/shared/identifier/imagery/` |
| Responsibility | القسم البصري المركزي #11 من 23 داخل `Shared Identifier`: قواعد عرض الصور ونسبها ومعالجتها بصريًا. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: قواعد عرض الصور ونسبها ومعالجتها بصريًا.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #11), L512, L550, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G042 — Layout & Interaction Tokens (6)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C126 | Layout | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #12), L513, L551, L564–L603, L614–L628 |
| FE-C127 | Breakpoints | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #13), L514, L552, L564–L603, L614–L628 |
| FE-C128 | Animations | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #14), L515, L553, L564–L603, L614–L628 |
| FE-C129 | Interactions | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #15), L516, L554, L564–L603, L614–L628 |
| FE-C130 | States | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #16), L517, L555, L564–L603, L614–L628 |
| FE-C131 | Layers | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #17), L518, L556, L564–L603, L614–L628 |

#### FE-C126 — Layout

| Field | Value |
|---|---|
| Component ID | FE-C126 |
| Component Name | Layout |
| Group ID | FE-G042 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #12 من 23) |
| Architecture Path | `src/shared/identifier/layout/` |
| Responsibility | القسم البصري المركزي #12 من 23 داخل `Shared Identifier`: القواعد العامة لتوزيع المساحات والحاويات. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: القواعد العامة لتوزيع المساحات والحاويات.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #12), L513, L551, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C127 — Breakpoints

| Field | Value |
|---|---|
| Component ID | FE-C127 |
| Component Name | Breakpoints |
| Group ID | FE-G042 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #13 من 23) |
| Architecture Path | `src/shared/identifier/breakpoints/` |
| Responsibility | القسم البصري المركزي #13 من 23 داخل `Shared Identifier`: نقاط تغير التصميم وفقًا لأحجام الشاشات. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: نقاط تغير التصميم وفقًا لأحجام الشاشات.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #13), L514, L552, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C128 — Animations

| Field | Value |
|---|---|
| Component ID | FE-C128 |
| Component Name | Animations |
| Group ID | FE-G042 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #14 من 23) |
| Architecture Path | `src/shared/identifier/animations/` |
| Responsibility | القسم البصري المركزي #14 من 23 داخل `Shared Identifier`: أنواع الحركة ومدتها وطريقة انتقالها. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: أنواع الحركة ومدتها وطريقة انتقالها.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #14), L515, L553, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C129 — Interactions

| Field | Value |
|---|---|
| Component ID | FE-C129 |
| Component Name | Interactions |
| Group ID | FE-G042 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #15 من 23) |
| Architecture Path | `src/shared/identifier/interactions/` |
| Responsibility | القسم البصري المركزي #15 من 23 داخل `Shared Identifier`: حالات Hover وFocus وPressed وغيرها. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: حالات Hover وFocus وPressed وغيرها.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #15), L516, L554, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C130 — States

| Field | Value |
|---|---|
| Component ID | FE-C130 |
| Component Name | States |
| Group ID | FE-G042 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #16 من 23) |
| Architecture Path | `src/shared/identifier/states/` |
| Responsibility | القسم البصري المركزي #16 من 23 داخل `Shared Identifier`: الشكل البصري لحالات النجاح والخطأ والتحميل والتعطيل. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: الشكل البصري لحالات النجاح والخطأ والتحميل والتعطيل.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #16), L517, L555, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C131 — Layers

| Field | Value |
|---|---|
| Component ID | FE-C131 |
| Component Name | Layers |
| Group ID | FE-G042 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #17 من 23) |
| Architecture Path | `src/shared/identifier/layers/` |
| Responsibility | القسم البصري المركزي #17 من 23 داخل `Shared Identifier`: ترتيب الطبقات والنوافذ والعناصر العائمة. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: ترتيب الطبقات والنوافذ والعناصر العائمة.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #17), L518, L556, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G043 — Component & Theme Tokens (6)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C132 | Charts | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #18), L519, L557, L564–L603, L614–L628 |
| FE-C133 | Components | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #19), L520, L558, L564–L603, L614–L628 |
| FE-C134 | Themes | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #20), L521, L559, L564–L603, L614–L628 |
| FE-C135 | Accessibility | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #21), L522, L560, L564–L603, L614–L628 |
| FE-C136 | Localization | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #22), L523, L561, L564–L603, L614–L628 |
| FE-C137 | Assets | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #23), L524, L562, L564–L603, L614–L628 |

#### FE-C132 — Charts

| Field | Value |
|---|---|
| Component ID | FE-C132 |
| Component Name | Charts |
| Group ID | FE-G043 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #18 من 23) |
| Architecture Path | `src/shared/identifier/charts/` |
| Responsibility | القسم البصري المركزي #18 من 23 داخل `Shared Identifier`: ألوان وأنماط الرسوم البيانية. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: ألوان وأنماط الرسوم البيانية.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #18), L519, L557, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C133 — Components

| Field | Value |
|---|---|
| Component ID | FE-C133 |
| Component Name | Components |
| Group ID | FE-G043 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #19 من 23) |
| Architecture Path | `src/shared/identifier/components/` |
| Responsibility | القسم البصري المركزي #19 من 23 داخل `Shared Identifier`: القيم البصرية الافتراضية لكل مكون من الـ 33. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: القيم البصرية الافتراضية لكل مكون من الـ 33.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #19), L520, L558, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C134 — Themes

| Field | Value |
|---|---|
| Component ID | FE-C134 |
| Component Name | Themes |
| Group ID | FE-G043 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #20 من 23) |
| Architecture Path | `src/shared/identifier/themes/` |
| Responsibility | القسم البصري المركزي #20 من 23 داخل `Shared Identifier`: Light وDark والثيمات المخصصة. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: Light وDark والثيمات المخصصة.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #20), L521, L559, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C135 — Accessibility

| Field | Value |
|---|---|
| Component ID | FE-C135 |
| Component Name | Accessibility |
| Group ID | FE-G043 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #21 من 23) |
| Architecture Path | `src/shared/identifier/accessibility/` |
| Responsibility | القسم البصري المركزي #21 من 23 داخل `Shared Identifier`: التباين البصري والتركيز وأحجام اللمس وتقليل الحركة. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: التباين البصري والتركيز وأحجام اللمس وتقليل الحركة.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #21), L522, L560, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C136 — Localization

| Field | Value |
|---|---|
| Component ID | FE-C136 |
| Component Name | Localization |
| Group ID | FE-G043 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #22 من 23) |
| Architecture Path | `src/shared/identifier/localization/` |
| Responsibility | القسم البصري المركزي #22 من 23 داخل `Shared Identifier`: القواعد البصرية للغات واتجاه RTL وLTR. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: القواعد البصرية للغات واتجاه RTL وLTR.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #22), L523, L561, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C137 — Assets

| Field | Value |
|---|---|
| Component ID | FE-C137 |
| Component Name | Assets |
| Group ID | FE-G043 |
| Component Type | Configuration |
| Architecture Section | §08 Shared Identifier (§8.1–8.3 قسم #23 من 23) |
| Architecture Path | `src/shared/identifier/assets/` |
| Responsibility | القسم البصري المركزي #23 من 23 داخل `Shared Identifier`: الملفات المرتبطة بالهوية البصرية. |
| Responsibility Boundaries | لا يعتمد `Identifier` على أي موديول تجاري ولا يعتمد عكسيًا على `Shared Components` (§29.4 L2981)؛ الألوان والـ tokens التوضيحية في §8.3 ليست قيمًا نهائية معتمدة لهوية مشروع محدد (§8.3 L602). |
| Internal Coverage | محتويات §8.2: الملفات المرتبطة بالهوية البصرية.؛ يُستهلك عبر مستويات Tokens الثلاثة (Level 1 Primitive → Level 2 Semantic → Level 3 Component) أو CSS Variables مثل `--color-surface`؛ أسماء الملفات الداخلية في المجلد: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1–8.3 (Shared Identifier #23), L524, L562, L564–L603, L614–L628 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G044 — Identifier Runtime (5)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C138 | Load Identity | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §8.1, §8.4 (Identifier Runtime), L526–L533, L604–L613 |
| FE-C139 | Resolve Tokens | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §8.1, §8.4 (Identifier Runtime), L526–L533, L604–L613 |
| FE-C140 | Generate Variables | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §8.1, §8.4 (Identifier Runtime), L526–L533, L604–L613 |
| FE-C141 | Apply Theme | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §8.1, §8.4 (Identifier Runtime), L526–L533, L604–L613 |
| FE-C142 | Validate Identity | Functional Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §8.1, §8.4 (Identifier Runtime), L526–L533, L604–L613 |

#### FE-C138 — Load Identity

| Field | Value |
|---|---|
| Component ID | FE-C138 |
| Component Name | Load Identity |
| Group ID | FE-G044 |
| Component Type | Functional Component |
| Architecture Section | §08 Shared Identifier (§8.4 Identifier Runtime) |
| Architecture Path | `src/shared/identifier/runtime/loadIdentity.js` (مع `src/shared/identifier/index.js`) |
| Responsibility | تحميل تعريفات الهوية البصرية. |
| Responsibility Boundaries | لا يخترع قيما بل يحمل تعريفات `src/shared/identifier/` فقط.؛ لا يعتمد عكسيًا على `Shared Components`. |
| Internal Coverage | وحدة runtime داخل `identifier/runtime/loadIdentity.js`؛ التواقيع البرمجية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1, §8.4 (Identifier Runtime), L526–L533, L604–L613 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C139 — Resolve Tokens

| Field | Value |
|---|---|
| Component ID | FE-C139 |
| Component Name | Resolve Tokens |
| Group ID | FE-G044 |
| Component Type | Functional Component |
| Architecture Section | §08 Shared Identifier (§8.4 Identifier Runtime) |
| Architecture Path | `src/shared/identifier/runtime/resolveTokens.js` (مع `src/shared/identifier/index.js`) |
| Responsibility | حل المراجع بين مستويات القيم الثلاثة (`Primitive Tokens` → `Semantic Tokens` → `Component Tokens`). |
| Responsibility Boundaries | لا يقبل مراجع دائرية؛ التواقيع التنفيذية التفصيلية: `Unspecified in Architecture`.؛ لا يعتمد عكسيًا على `Shared Components`. |
| Internal Coverage | وحدة runtime داخل `identifier/runtime/resolveTokens.js`؛ التواقيع البرمجية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1, §8.4 (Identifier Runtime), L526–L533, L604–L613 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C140 — Generate Variables

| Field | Value |
|---|---|
| Component ID | FE-C140 |
| Component Name | Generate Variables |
| Group ID | FE-G044 |
| Component Type | Functional Component |
| Architecture Section | §08 Shared Identifier (§8.4 Identifier Runtime) |
| Architecture Path | `src/shared/identifier/runtime/generateVariables.js` (مع `src/shared/identifier/index.js`) |
| Responsibility | إنشاء `CSS Variables` انطلاقًا من القيم المحلولة. |
| Responsibility Boundaries | تُستخدم المتغيرات في الـ Foundation والمكونات المخصصة (§8.5 L618–625).؛ لا يعتمد عكسيًا على `Shared Components`. |
| Internal Coverage | وحدة runtime داخل `identifier/runtime/generateVariables.js`؛ التواقيع البرمجية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1, §8.4 (Identifier Runtime), L526–L533, L604–L613 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C141 — Apply Theme

| Field | Value |
|---|---|
| Component ID | FE-C141 |
| Component Name | Apply Theme |
| Group ID | FE-G044 |
| Component Type | Functional Component |
| Architecture Section | §08 Shared Identifier (§8.4 Identifier Runtime) |
| Architecture Path | `src/shared/identifier/runtime/applyTheme.js` (مع `src/shared/identifier/index.js`) |
| Responsibility | تطبيق الثيم النشط (`Light`, `Dark`, والثيمات المخصصة). |
| Responsibility Boundaries | يبدّل الثيم من مصدر واحد دون تعديل المكونات (§8.5 L627).؛ لا يعتمد عكسيًا على `Shared Components`. |
| Internal Coverage | وحدة runtime داخل `identifier/runtime/applyTheme.js`؛ التواقيع البرمجية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1, §8.4 (Identifier Runtime), L526–L533, L604–L613 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C142 — Validate Identity

| Field | Value |
|---|---|
| Component ID | FE-C142 |
| Component Name | Validate Identity |
| Group ID | FE-G044 |
| Component Type | Functional Component |
| Architecture Section | §08 Shared Identifier (§8.4 Identifier Runtime) |
| Architecture Path | `src/shared/identifier/runtime/validateIdentity.js` (مع `src/shared/identifier/index.js`) |
| Responsibility | اكتشاف القيم المفقودة والمراجع الدائرية والأخطاء في تعريفات الهوية. |
| Responsibility Boundaries | تحقق بنيوي عند التهيئة قبل الاعتماد على الـ tokens.؛ لا يعتمد عكسيًا على `Shared Components`. |
| Internal Coverage | وحدة runtime داخل `identifier/runtime/validateIdentity.js`؛ التواقيع البرمجية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §8.1, §8.4 (Identifier Runtime), L526–L533, L604–L613 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G045 — Foundation Configuration & Tokens (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C143 | Configuration | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L666) |
| FE-C144 | Tokens | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L667) |
| FE-C149 | Contracts | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L672) |

#### FE-C143 — Configuration

| Field | Value |
|---|---|
| Component ID | FE-C143 |
| Component Name | Configuration |
| Group ID | FE-G045 |
| Component Type | Design Unit |
| Architecture Section | §09 Shared Components Foundation (§9.1–9.5) |
| Architecture Path | `src/shared/components/foundation/configuration/` |
| Responsibility | دمج الإعدادات الافتراضية (`Identifier` + `Component Defaults`) مع الإعدادات التي يحددها المطور (`Developer Configuration`). |
| Responsibility Boundaries | يتبع ترتيب §9.4 وقواعد الدمج التسع في §9.5؛ لا يعتمد على `Core Internals` (§29.4). |
| Internal Coverage | `resolveConfig.js` (§9.1 L640)؛ قواعد الدمج الـ 9 (§9.5 L796–808): احترام `false` و`0`، تجاهل `undefined`، قبول `null` حسب العقد، استبدال Arrays، حفظ Functions وReact Elements، دمج Nested Objects المعروفة. |
| Source Reference | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L666) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C144 — Tokens

| Field | Value |
|---|---|
| Component ID | FE-C144 |
| Component Name | Tokens |
| Group ID | FE-G045 |
| Component Type | Design Unit |
| Architecture Section | §09 Shared Components Foundation (§9.1–9.5) |
| Architecture Path | `src/shared/components/foundation/tokens/` |
| Responsibility | الوصول لقيم الهوية وحل المراجع باستخدام `Identifier Runtime`. |
| Responsibility Boundaries | لا يكرر دوال `Shared Resources` العامة (§14.4 L1731). |
| Internal Coverage | `resolveToken.js` (§9.1 L643). |
| Source Reference | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L667) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C149 — Contracts

| Field | Value |
|---|---|
| Component ID | FE-C149 |
| Component Name | Contracts |
| Group ID | FE-G045 |
| Component Type | Design Unit |
| Architecture Section | §09 Shared Components Foundation (§9.1–9.5) |
| Architecture Path | `src/shared/components/foundation/contracts/` |
| Responsibility | تعريف العقود والخصائص العامة وأنواع القيم المقبولة عبر مكونات المكتبة. |
| Responsibility Boundaries | لا يحتوي على عقود بزنس خاصة بالموديولات. |
| Internal Coverage | عقود الخصائص المشتركة في §9.3 (`Layout`, `Appearance`, `Typography`, `Responsive`, `Availability`, `Customization`). |
| Source Reference | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L672) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G046 — Foundation Styling & Responsiveness (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C145 | Styling | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L668) |
| FE-C146 | Responsive | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L669) |

#### FE-C145 — Styling

| Field | Value |
|---|---|
| Component ID | FE-C145 |
| Component Name | Styling |
| Group ID | FE-G046 |
| Component Type | Design Unit |
| Architecture Section | §09 Shared Components Foundation (§9.1–9.5) |
| Architecture Path | `src/shared/components/foundation/styling/` |
| Responsibility | معالجة خصائص المقاسات والتوزيع والألوان والخطوط والتنسيقات. |
| Responsibility Boundaries | كل مكون يدعم الخصائص المناسبة لطبيعته فقط (§9.3 L758). |
| Internal Coverage | `resolveLayout.js`, `resolveAppearance.js`, `resolveTypography.js`, `resolveStyles.js` (§9.1 L646–649)؛ خصائص `layout` (14 خاصية §9.3) و`appearance` (6 خصائص) و`typography` (5 خصائص). |
| Source Reference | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L668) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C146 — Responsive

| Field | Value |
|---|---|
| Component ID | FE-C146 |
| Component Name | Responsive |
| Group ID | FE-G046 |
| Component Type | Design Unit |
| Architecture Section | §09 Shared Components Foundation (§9.1–9.5) |
| Architecture Path | `src/shared/components/foundation/responsive/` |
| Responsibility | معالجة الخصائص المختلفة حسب حجم الشاشة (`mobile`, `tablet`, `desktop`). |
| Responsibility Boundaries | تطبيق خصائص الشاشة بعد حل الإعدادات (§9.4 L788). |
| Internal Coverage | خصائص `responsive: { mobile: {}, tablet: {}, desktop: {} }` (§9.3 L729–733). |
| Source Reference | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L669) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G047 — Foundation State & Composition (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C147 | State | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L670) |
| FE-C148 | Composition | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L671) |

#### FE-C147 — State

| Field | Value |
|---|---|
| Component ID | FE-C147 |
| Component Name | State |
| Group ID | FE-G047 |
| Component Type | Design Unit |
| Architecture Section | §09 Shared Components Foundation (§9.1–9.5) |
| Architecture Path | `src/shared/components/foundation/state/` |
| Responsibility | توفير آليات مشتركة للحالات الداخلية والخارجية للمكونات (controlled/uncontrolled). |
| Responsibility Boundaries | حالات واجهة عامة فقط، لا server state الموديول. |
| Internal Coverage | Shared UI state mechanisms؛ الملفات الفرعية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L670) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C148 — Composition

| Field | Value |
|---|---|
| Component ID | FE-C148 |
| Component Name | Composition |
| Group ID | FE-G047 |
| Component Type | Design Unit |
| Architecture Section | §09 Shared Components Foundation (§9.1–9.5) |
| Architecture Path | `src/shared/components/foundation/composition/` |
| Responsibility | دعم تداخل المكونات والمحتوى المخصص وRender Functions. |
| Responsibility Boundaries | تطبيق قواعد §13.1 (قبول React Elements، الحفاظ على أنواع primitives، منع circular imports). |
| Internal Coverage | خصائص `Customization { className, style, children }` (§9.3 L750–755)؛ دعم Render Functions. |
| Source Reference | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L671) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G048 — Foundation Primitives & Utilities (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C150 | Primitives | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L673) |
| FE-C153 | Utilities | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L676) |

#### FE-C150 — Primitives

| Field | Value |
|---|---|
| Component ID | FE-C150 |
| Component Name | Primitives |
| Group ID | FE-G048 |
| Component Type | Design Unit |
| Architecture Section | §09 Shared Components Foundation (§9.1–9.5) |
| Architecture Path | `src/shared/components/foundation/primitives/` |
| Responsibility | توفير العناصر الداخلية الصغيرة المستخدمة لبناء المكونات الـ 33. |
| Responsibility Boundaries | ليست مكونات عامة مستقلة في الكتالوج الـ 33؛ تدعم بناء المكونات من الداخل. |
| Internal Coverage | Internal building primitives؛ الملفات الفرعية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L673) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C153 — Utilities

| Field | Value |
|---|---|
| Component ID | FE-C153 |
| Component Name | Utilities |
| Group ID | FE-G048 |
| Component Type | Design Unit |
| Architecture Section | §09 Shared Components Foundation (§9.1–9.5) |
| Architecture Path | `src/shared/components/foundation/utilities/` |
| Responsibility | توفير الدوال المساعدة المشتركة الخاصة ببناء مكتبة المكونات فقط (مع `foundation/index.js`). |
| Responsibility Boundaries | لا يتم تكرار الدوال العامة الموجودة في `Shared Resources` (`shared/utils/`) — إن احتاجها Foundation يستخدمها من هناك (§14.4 L1731). |
| Internal Coverage | Component-library internal utilities + `foundation/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L676) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G049 — Foundation Accessibility & Availability (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C151 | Accessibility | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L674) |
| FE-C152 | Availability | Design Unit | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L675) |

#### FE-C151 — Accessibility

| Field | Value |
|---|---|
| Component ID | FE-C151 |
| Component Name | Accessibility |
| Group ID | FE-G049 |
| Component Type | Design Unit |
| Architecture Section | §09 Shared Components Foundation (§9.1–9.5) |
| Architecture Path | `src/shared/components/foundation/accessibility/` |
| Responsibility | إدارة التركيز (`focus`) ولوحة المفاتيح وخصائص الوصول عبر المكونات. |
| Responsibility Boundaries | معالجة تقنية لإمكانية الوصول لا تتدخل في بزنس الموديول. |
| Internal Coverage | Focus management, keyboard navigation, ARIA attributes؛ الملفات الفرعية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L674) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C152 — Availability

| Field | Value |
|---|---|
| Component ID | FE-C152 |
| Component Name | Availability |
| Group ID | FE-G049 |
| Component Type | Design Unit |
| Architecture Section | §09 Shared Components Foundation (§9.1–9.5) |
| Architecture Path | `src/shared/components/foundation/availability/` |
| Responsibility | قراءة نتائج الإتاحة وتطبيق الإخفاء والتعطيل والاستبدال (`hide`, `disable`, `replace`) على مستوى المكونات. |
| Responsibility Boundaries | المكون يقرأ النتيجة ولا يعيد بناء شبكة الاعتماديات في كل Render (§21.6)؛ لا يُعتبر بديلًا أمنيًا عن الباك إند؛ لو المكون لا يمتلك إجراءً تفاعليًا قابلًا للتعطيل يحدد عقده سلوكًا مناسبًا (§21.4 L2273). |
| Internal Coverage | خصائص §9.3 (`dependsOn`, `permissions`, `settings`, `fallback`, `fallbackContent`)؛ سياسات §21.4 (`hide`, `disable`, `replace`). |
| Source Reference | # Frontend Architecture — Master.txt — §9.1–9.5 (Foundation), L636–L808 (row L675) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G050 — Form & Input (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C154 | Form | UI Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.01 (Form), §13, L951–L990 |
| FE-C159 | Input | UI Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.06 (Input), §13, L1058–L1072 |

#### FE-C154 — Form

| Field | Value |
|---|---|
| Component ID | FE-C154 |
| Component Name | Form |
| Group ID | FE-G050 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.01) |
| Architecture Path | `src/shared/components/form/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن بناء وإدارة نماذج إدخال البيانات، سواء كانت بسيطة أو متعددة الأقسام، مع التحقق من المدخلات وإدارة عمليات الإرسال. |
| Responsibility Boundaries | يعتمد داخليًا على `Input`, `Button`, `Layout`, `Feedback` (§13.2)؛ لا يرسل الطلبات للباك إند بنفسه (§11.01 L989). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Form` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, columns, gap, padding`; **Header**: `title, description, content`; **Fields**: `name, type, label, placeholder, options, width, height, colSpan, required, disabled, readOnly, visible, validation, render`; **Sections**: `title, fields, columns, collapsible, content`; **Actions**: `label, type, variant, disabled, onClick`; **Behavior**: `initialValues, values, validation, loading, onChange, onReset, onSubmit`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.01 (Form), §13, L951–L990 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C159 — Input

| Field | Value |
|---|---|
| Component ID | FE-C159 |
| Component Name | Input |
| Group ID | FE-G050 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.06) |
| Architecture Path | `src/shared/components/input/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن مختلف أنواع إدخال البيانات. |
| Responsibility Boundaries | يدعم النصوص والأرقام وكلمات المرور والتواريخ والوقت والقوائم والاختيارات المتعددة وCheckbox/Radio/Switch (§11.06 L1071). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Input` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Content**: `name, label, placeholder, value, defaultValue, options, description`; **Layout**: `width, height, padding`; **Accessories**: `prefix, suffix, icon, actions`; **Validation**: `required, min, max, pattern, message`; **Behavior**: `type, disabled, readOnly, multiple, clearable, onChange, onFocus, onBlur`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.06 (Input), §13, L1058–L1072 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G051 — Table (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C155 | Table | UI Component | Approved | Very High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.02 (Table), §13, L991–L1012 |

#### FE-C155 — Table

| Field | Value |
|---|---|
| Component ID | FE-C155 |
| Component Name | Table |
| Group ID | FE-G051 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.02) |
| Architecture Path | `src/shared/components/table/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض وإدارة البيانات الجدولية، والبحث والترتيب والتصفية وتحديد الصفوف والإجراءات. |
| Responsibility Boundaries | يعتمد داخليًا على `Input`, `Filter`, `Button`, `Display`, `Feedback` (§13.2)؛ يدعم البيانات المحلية ومن السيرفر وVirtualization (§28.2)، وطلب البيانات مسؤولية الموديول (§11.02 L1011)؛ يشكل مع `Layout` تركيب `Comparison` (§13.3). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Table` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, overflow, padding`; **Header**: `title, content, actions`; **Columns**: `key, label, width, alignment, visible, sortable, editable, fixed, render`; **Rows**: `data, rowKey, height, expandable, renderExpanded, onClick`; **Search**: `enabled, fields, placeholder, onChange`; **Filters**: `enabled, fields, onChange`; **Pagination**: `enabled, page, pageSize, total, onChange`; **Selection**: `enabled, mode, selected, onChange`; **Actions**: `label, icon, visible, onClick`; **Behavior**: `loading, editable, dataMode, onSort, onEdit`; **Footer**: `content, actions` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.02 (Table), §13, L991–L1012 |
| Architecture Status | Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

### FE-G052 — Card & Display (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C156 | Card | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.03 (Card), §13, L1013–L1027 |
| FE-C166 | Display | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.13 (Display), §13, L1165–L1200 |

#### FE-C156 — Card

| Field | Value |
|---|---|
| Component ID | FE-C156 |
| Component Name | Card |
| Group ID | FE-G052 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.03) |
| Architecture Path | `src/shared/components/card/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن تجميع وعرض المحتوى داخل وحدة بصرية مستقلة. |
| Responsibility Boundaries | تجميع المحتوى بصريًا دون منطق بزنس. لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Card` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, padding, gap`; **Header**: `title, subtitle, icon, content, actions`; **Body**: `content`; **Footer**: `content, actions`; **Behavior**: `selectable, selected, expandable, expanded, onClick, onChange`; **Appearance**: `background, border, radius, shadow` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.03 (Card), §13, L1013–L1027 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C166 — Display

| Field | Value |
|---|---|
| Component ID | FE-C166 |
| Component Name | Display |
| Group ID | FE-G052 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.13) |
| Architecture Path | `src/shared/components/display/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض البيانات بمختلف أشكالها. |
| Responsibility Boundaries | عرض النصوص والأرقام والعملات والتواريخ والحالات والصور والأيقونات المنسقة (§11.13 L1199). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Display` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Content**: `type, value, label, icon, image, render`; **Format**: `locale, currency, precision, dateFormat, prefix, suffix`; **Layout**: `width, alignment, gap`; **Appearance**: `color, variant, fontSize, fontWeight`; **Behavior**: `copyable, truncate, onClick` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.13 (Display), §13, L1165–L1200 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G053 — Popup & Button (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C157 | Popup | UI Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.04 (Popup), §13, L1028–L1043 |
| FE-C158 | Button | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.05 (Button), §13, L1044–L1057 |

#### FE-C157 — Popup

| Field | Value |
|---|---|
| Component ID | FE-C157 |
| Component Name | Popup |
| Group ID | FE-G053 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.04) |
| Architecture Path | `src/shared/components/popup/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن النوافذ المنبثقة والمحتوى العائم. |
| Responsibility Boundaries | يدعم أنواع Modal, Confirm, Drawer, Alert, Popover, Fullscreen (§11.04 L1042)؛ يعتمد داخليًا على `Button`, `Layout`, `Feedback` (§13.2). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Popup` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, position, padding, gap`; **Header**: `title, icon, content, showClose`; **Body**: `content`; **Actions**: `label, variant, disabled, onClick`; **Overlay**: `enabled, color, opacity, blur`; **Behavior**: `type, open, closeOnOutsideClick, closeOnEscape, loading, onOpen, onClose`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.04 (Popup), §13, L1028–L1043 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C158 — Button

| Field | Value |
|---|---|
| Component ID | FE-C158 |
| Component Name | Button |
| Group ID | FE-G053 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.05) |
| Architecture Path | `src/shared/components/button/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض الأزرار والإجراءات والقوائم المرتبطة بها. |
| Responsibility Boundaries | يدعم الأزرار الأساسية والثانوية والأيقونات والخطرة وأزرار القوائم (§11.05 L1056). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Button` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Content**: `label, icon, iconPosition, children`; **Layout**: `width, height, padding, gap`; **Appearance**: `variant, color, radius, size`; **Menu**: `items, onSelect`; **Behavior**: `type, disabled, loading, selected, onClick` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.05 (Button), §13, L1044–L1057 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G054 — Layout & Page (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C160 | Layout | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.07 (Layout), §13, L1073–L1086 |
| FE-C168 | Page | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.15 (Page), §13, L1216–L1231 |

#### FE-C160 — Layout

| Field | Value |
|---|---|
| Component ID | FE-C160 |
| Component Name | Layout |
| Group ID | FE-G054 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.07) |
| Architecture Path | `src/shared/components/layout/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن توزيع وترتيب المكونات والمساحات داخل الواجهات. |
| Responsibility Boundaries | يدعم Grid وFlex وStack والتكيف مع العناصر المختفية بسبب الاعتماديات (§11.07 L1085)؛ يشكل مع `Table` تركيب `Comparison` (§13.3). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Layout` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Distribution**: `type, direction, columns, rows, wrap, alignment, justify`; **Dimensions**: `width, height, minWidth, maxWidth, padding, margin, gap`; **Items**: `content, colSpan, rowSpan, order, flex`; **Behavior**: `scrollable, resizable, collapsible`; **Responsive**: `mobile, tablet, desktop` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.07 (Layout), §13, L1073–L1086 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C168 — Page

| Field | Value |
|---|---|
| Component ID | FE-C168 |
| Component Name | Page |
| Group ID | FE-G054 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.15) |
| Architecture Path | `src/shared/components/page/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن بناء الهيكل العام لأي صفحة داخل الموديول. |
| Responsibility Boundaries | يعتمد داخليًا على `Layout`, `Navigation`, `Feedback` (§13.2)؛ لا يحدد البزنس أو البيانات بنفسه (§11.15 L1230). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Page` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, padding, gap`; **Header**: `title, description, icon, breadcrumb, content, actions`; **Toolbar**: `content, actions`; **Body**: `content`; **Footer**: `content`; **Behavior**: `loading, error, onRetry`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.15 (Page), §13, L1216–L1231 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G055 — Navigation & Search (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C161 | Navigation | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.08 (Navigation), §13, L1087–L1099 |
| FE-C186 | Search | UI Component | Partially Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §12.33 (Search), §13, L1542–L1560 |

#### FE-C161 — Navigation

| Field | Value |
|---|---|
| Component ID | FE-C161 |
| Component Name | Navigation |
| Group ID | FE-G055 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.08) |
| Architecture Path | `src/shared/components/navigation/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عناصر التنقل والتبويبات والقوائم. |
| Responsibility Boundaries | يدعم Tabs, Menu, Breadcrumbs, Navigation List والقوائم المتداخلة (§11.08 L1098). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Navigation` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `direction, width, gap`; **Items**: `id, label, icon, href, children, disabled, visible, content`; **Behavior**: `type, activeItem, collapsed, multiple, onSelect, onNavigate`; **Appearance**: `variant, color, background` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.08 (Navigation), §13, L1087–L1099 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C186 — Search

| Field | Value |
|---|---|
| Component ID | FE-C186 |
| Component Name | Search |
| Group ID | FE-G055 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§12.33) |
| Architecture Path | `src/shared/components/search/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن بناء واجهة بحث عامة أو متقدمة عبر مصادر متعددة. |
| Responsibility Boundaries | يتضمن إمكانية `Command Palette` المدمجة للإجراءات السريعة (§12.33 L1557, §13.3 L1639)؛ يعتمد على `Input`, `List`, `Popup`, `Display` (§13.2)؛ البحث الفعلي عبر وظائف الموديول/الخدمات لا اتصال مباشر بالسيرفر (§12.33 L1559). العقود L2/L3 مقترحة وتنتظر الاعتماد (§11 L949, §37.1 L3776). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Search` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Input**: `value, placeholder, clearable, autoFocus`; **Sources**: `id, label, icon, search, enabled`; **Results**: `id, title, description, icon, type, render`; **Grouping**: `enabled, groupKey, groupOrder`; **Suggestions**: `enabled, recent, recommended`; **Commands**: `id, label, shortcut, icon, action`; **Behavior**: `debounce, minLength, loading, keyboardNavigation, onSearch, onSelect, onCommand`; **Appearance**: `width, position, variant` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §12.33 (Search), §13, L1542–L1560 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G056 — Notification & Feedback (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C162 | Notification | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.09 (Notification), §13, L1100–L1113 |
| FE-C167 | Feedback | UI Component | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.14 (Feedback), §13, L1201–L1215 |

#### FE-C162 — Notification

| Field | Value |
|---|---|
| Component ID | FE-C162 |
| Component Name | Notification |
| Group ID | FE-G056 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.09) |
| Architecture Path | `src/shared/components/notification/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن العرض البصري للإشعارات والتنبيهات. |
| Responsibility Boundaries | العرض البصري لـ Toast وAlert وعناصر القائمة فقط؛ مصدر الإشعارات وإدارتها مسؤولية `Core Notifications Service` (`FE-C026`) (§11.09 L1112). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Notification` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Content**: `title, message, icon, timestamp, render`; **Layout**: `position, width, gap`; **Actions**: `label, icon, onClick`; **Behavior**: `type, severity, duration, dismissible, read, onRead, onClose`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.09 (Notification), §13, L1100–L1113 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C167 — Feedback

| Field | Value |
|---|---|
| Component ID | FE-C167 |
| Component Name | Feedback |
| Group ID | FE-G056 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.14) |
| Architecture Path | `src/shared/components/feedback/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن تقديم تغذية راجعة للمستخدم عن حالة الواجهة أو العملية. |
| Responsibility Boundaries | يدعم Loading, Skeleton, Progress, Empty State, Error State, Success State (§11.14 L1214). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Feedback` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Content**: `title, message, icon, content`; **Layout**: `width, alignment, padding`; **Progress**: `value, max, showPercentage`; **Actions**: `label, onClick`; **Behavior**: `type, visible, blocking`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.14 (Feedback), §13, L1201–L1215 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G057 — Chart & Dashboard (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C163 | Chart | UI Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.10 (Chart), §13, L1114–L1133 |
| FE-C184 | Dashboard | UI Component | Partially Approved | Very High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §12.31 (Dashboard), §13, L1508–L1525 |

#### FE-C163 — Chart

| Field | Value |
|---|---|
| Component ID | FE-C163 |
| Component Name | Chart |
| Group ID | FE-G057 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.10) |
| Architecture Path | `src/shared/components/chart/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض الرسوم البيانية والتحليلات البصرية. |
| Responsibility Boundaries | يدعم Line, Bar, Pie, Area, Scatter وفق مكتبة الرسم؛ لا يجلب البيانات بنفسه (§11.10 L1132). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Chart` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, padding`; **Data**: `source, labelKey, valueKey, series`; **Axes**: `x, y, labels, grid`; **Legend**: `visible, position`; **Tooltip**: `enabled, render`; **Appearance**: `colors, lineWidth, radius, animation`; **Behavior**: `type, zoom, loading, onSelect` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.10 (Chart), §13, L1114–L1133 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C184 — Dashboard

| Field | Value |
|---|---|
| Component ID | FE-C184 |
| Component Name | Dashboard |
| Group ID | FE-G057 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§12.31) |
| Architecture Path | `src/shared/components/dashboard/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن إدارة وتجميع وترتيب مكونات لوحات المعلومات. |
| Responsibility Boundaries | يعتمد داخليًا على `Card`, `Chart`, `Table`, `Layout` (§13.2)؛ يخفي Widgets التي فقدت اعتمادياتها ويعيد توزيع المساحة ولا يحسب الإحصائيات أو يجلب البيانات بنفسه (§12.31 L1522–1524). العقود L2/L3 مقترحة وتنتظر الاعتماد (§11 L949, §37.1 L3776). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Dashboard` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `columns, rows, gap, rowHeight, responsive`; **Widgets**: `id, title, content, render, position, width, height, minWidth, minHeight`; **Toolbar**: `title, filters, actions`; **Customization**: `editable, draggable, resizable, removable`; **Persistence**: `layoutKey, onLayoutSave, onLayoutRestore`; **Behavior**: `loading, onWidgetChange, onLayoutChange, onWidgetRemove`; **Appearance**: `background, spacing, widgetStyle` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §12.31 (Dashboard), §13, L1508–L1525 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

### FE-G058 — Filter & DataView (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C164 | Filter | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.11 (Filter), §13, L1134–L1147 |
| FE-C183 | DataView | UI Component | Partially Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §12.30 (DataView), §13, L1478–L1507 |

#### FE-C164 — Filter

| Field | Value |
|---|---|
| Component ID | FE-C164 |
| Component Name | Filter |
| Group ID | FE-G058 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.11) |
| Architecture Path | `src/shared/components/filter/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن بناء واجهات البحث والتصفية المتخصصة. |
| Responsibility Boundaries | يجمع شروط التصفية فقط، بينما الموديول يحدد معنى الشروط وتنفيذها (§11.11 L1146). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Filter` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `columns, direction, gap`; **Fields**: `name, label, type, options, placeholder, operators, defaultValue, render`; **Actions**: `label, type, onClick`; **Behavior**: `values, applyMode, debounce, onChange, onApply, onReset`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.11 (Filter), §13, L1134–L1147 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C183 — DataView

| Field | Value |
|---|---|
| Component ID | FE-C183 |
| Component Name | DataView |
| Group ID | FE-G058 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§12.30) |
| Architecture Path | `src/shared/components/data-view/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن توفير طرق متعددة لعرض نفس مجموعة البيانات. |
| Responsibility Boundaries | يجمع ويبدّل بين `Table`, `List`, `Card`, `Board` دون إعادة بنائها (§12.30 L1506, §13.2). العقود L2/L3 مقترحة وتنتظر الاعتماد (§11 L949, §37.1 L3776). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `DataView` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Data**: `source, itemKey, total`; **Views**: `id, type, label, icon, configuration, render`; **ActiveView**: `value, defaultValue, onChange`; **Toolbar**: `search, filters, sorting, actions`; **Pagination**: `enabled, page, pageSize, onChange`; **Behavior**: `loading, empty, preserveSelection, onSelect`; **Layout**: `width, height, gap` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §12.30 (DataView), §13, L1478–L1507 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G059 — File & Editor (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C165 | File | UI Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.12 (File), §13, L1148–L1164 |
| FE-C174 | Editor | UI Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.21 (Editor), §13, L1317–L1331 |

#### FE-C165 — File

| Field | Value |
|---|---|
| Component ID | FE-C165 |
| Component Name | File |
| Group ID | FE-G059 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.12) |
| Architecture Path | `src/shared/components/file/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن اختيار الملفات ورفعها وتحميلها ومعاينتها. |
| Responsibility Boundaries | يحتوي على إمكانيات `DocumentViewer` المدمجة (عرض الصور وPDF والتنقل والتكبير §11.12 L1161, §13.3 L1636)؛ لا يتصل بالسيرفر مباشرة بل يستدعي وظائف الموديول (§11.12 L1163). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `File` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, gap`; **Upload**: `acceptedTypes, maxSize, maxFiles, multiple, dragAndDrop`; **Preview**: `enabled, width, height, render`; **Items**: `files, name, size, type, progress`; **Actions**: `upload, download, preview, remove`; **Behavior**: `mode, disabled, onChange, onUpload, onDownload, onRemove` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.12 (File), §13, L1148–L1164 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C174 — Editor

| Field | Value |
|---|---|
| Component ID | FE-C174 |
| Component Name | Editor |
| Group ID | FE-G059 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.21) |
| Architecture Path | `src/shared/components/editor/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن تحرير النصوص والمحتوى. |
| Responsibility Boundaries | تحرير النصوص البسيطة والمنسقة مع وجوب معالجة المحتوى غير الموثوق قبل عرضه (§11.21 L1330). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Editor` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, padding`; **Content**: `value, defaultValue, placeholder, format`; **Toolbar**: `enabled, tools, position, content`; **Features**: `formatting, images, links, tables, history`; **Behavior**: `type, readOnly, disabled, onChange, onSave`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.21 (Editor), §13, L1317–L1331 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G060 — Calendar & Scheduler (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C169 | Calendar | UI Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.16 (Calendar), §13, L1232–L1245 |
| FE-C180 | Scheduler | UI Component | Partially Approved | Very High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §12.27 (Scheduler), §13, L1422–L1438 |

#### FE-C169 — Calendar

| Field | Value |
|---|---|
| Component ID | FE-C169 |
| Component Name | Calendar |
| Group ID | FE-G060 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.16) |
| Architecture Path | `src/shared/components/calendar/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض الأحداث والمواعيد والجداول الزمنية على هيئة تقويم. |
| Responsibility Boundaries | يدعم العرض اليومي والأسبوعي والشهري وقائمة المواعيد (§11.16 L1244). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Calendar` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, gap`; **Events**: `id, title, start, end, allDay, color, render`; **View**: `type, date, locale, timezone, startOfWeek, workingHours`; **Behavior**: `selectable, editable, draggable, onSelect, onEventClick, onEventChange, onViewChange`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.16 (Calendar), §13, L1232–L1245 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C180 — Scheduler

| Field | Value |
|---|---|
| Component ID | FE-C180 |
| Component Name | Scheduler |
| Group ID | FE-G060 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§12.27) |
| Architecture Path | `src/shared/components/scheduler/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن جدولة وتوزيع الموارد على الفترات الزمنية. |
| Responsibility Boundaries | يتضمن وظائف `Planner` المدمجة لتوزيع الموارد والقدرات الاستيعابية (§12.27 L1437, §13.3 L1637)؛ يعتمد على `Layout`, `Popup`, `Display` (§13.2) ويدعم Virtualization (§28.2)؛ لا يحل مسائل تخطيط الموارد التجارية تلقائيًا. العقود L2/L3 مقترحة وتنتظر الاعتماد (§11 L949, §37.1 L3776). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Scheduler` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, resourceWidth, rowHeight`; **Resources**: `id, name, group, capacity, availability, render`; **Events**: `id, resourceId, start, end, title, status, content, render`; **Time**: `startDate, endDate, timezone, interval, workingHours`; **View**: `type, zoom, grouping, currentDate`; **Constraints**: `visibleConflicts, blockedPeriods, capacityDisplay`; **Behavior**: `draggable, resizable, selectable, onAssign, onMove, onResize, onSelect`; **Appearance**: `colors, eventStyle, resourceStyle` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §12.27 (Scheduler), §13, L1422–L1438 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

### FE-G061 — Map (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C170 | Map | UI Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.17 (Map), §13, L1246–L1260 |

#### FE-C170 — Map

| Field | Value |
|---|---|
| Component ID | FE-C170 |
| Component Name | Map |
| Group ID | FE-G061 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.17) |
| Architecture Path | `src/shared/components/map/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض المواقع والبيانات الجغرافية. |
| Responsibility Boundaries | يفصل مزود الخرائط الخارجي قدر الإمكان؛ لا يتولى منطق التوجيه التجاري أو حساب تكلفة الرحلات (§11.17 L1259). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Map` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height`; **View**: `center, zoom, provider, mapType`; **Markers**: `id, latitude, longitude, icon, color, content`; **Layers**: `type, data, color, opacity, visible`; **Controls**: `zoom, fullscreen, search, location`; **Behavior**: `selectable, editable, draggable, onClick, onMarkerClick, onChange` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.17 (Map), §13, L1246–L1260 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G062 — Board & Timeline (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C171 | Board | UI Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.18 (Board), §13, L1261–L1290 |
| FE-C172 | Timeline | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.19 (Timeline), §13, L1291–L1303 |

#### FE-C171 — Board

| Field | Value |
|---|---|
| Component ID | FE-C171 |
| Component Name | Board |
| Group ID | FE-G062 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.18) |
| Architecture Path | `src/shared/components/board/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض وإدارة العناصر عبر مجموعات أو مراحل، مثل Kanban. |
| Responsibility Boundaries | يعرض ويدير Kanban؛ يبلغ الموديول بطلب نقل العنصر والموديول يقرر السماح طبقًا لقواعد البزنس (§11.18 L1289). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Board` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, gap`; **Columns**: `id, title, width, color, actions`; **Items**: `id, columnId, data, content, render`; **Behavior**: `draggable, sortable, selectable, onMove, onSort, onSelect`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.18 (Board), §13, L1261–L1290 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C172 — Timeline

| Field | Value |
|---|---|
| Component ID | FE-C172 |
| Component Name | Timeline |
| Group ID | FE-G062 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.19) |
| Architecture Path | `src/shared/components/timeline/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض الأحداث والعمليات بشكل متسلسل زمنيًا. |
| Responsibility Boundaries | عرض الأحداث والعمليات وسجلات التغييرات زمنيًا (§11.19 L1302). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Timeline` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `direction, gap, alignment`; **Items**: `id, title, description, timestamp, icon, color, content`; **Connector**: `visible, color, width, variant`; **Behavior**: `order, expandable, onSelect` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.19 (Timeline), §13, L1291–L1303 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G063 — Tree & List (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C173 | Tree | UI Component | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.20 (Tree), §13, L1304–L1316 |
| FE-C175 | List | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.22 (List), §13, L1332–L1344 |

#### FE-C173 — Tree

| Field | Value |
|---|---|
| Component ID | FE-C173 |
| Component Name | Tree |
| Group ID | FE-G063 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.20) |
| Architecture Path | `src/shared/components/tree/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض البيانات الهرمية والمتداخلة. |
| Responsibility Boundaries | عرض البيانات الهرمية (الهياكل التنظيمية، التصنيفات، المجلدات، شجرات الحسابات §11.20 L1315). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Tree` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, indentation`; **Nodes**: `id, label, icon, children, disabled, render`; **Selection**: `enabled, mode, selected, onChange`; **Behavior**: `expanded, searchable, draggable, editable, onExpand, onSelect, onMove` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.20 (Tree), §13, L1304–L1316 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C175 — List

| Field | Value |
|---|---|
| Component ID | FE-C175 |
| Component Name | List |
| Group ID | FE-G063 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.22) |
| Architecture Path | `src/shared/components/list/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض وإدارة قوائم العناصر. |
| Responsibility Boundaries | عرض وإدارة قوائم العناصر مع دعم virtualization عند الحاجة. لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `List` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `direction, gap, height`; **Header**: `title, content, actions`; **Items**: `data, itemKey, label, description, icon, height, render`; **Selection**: `enabled, mode, selected, onChange`; **Actions**: `label, icon, onClick`; **Behavior**: `searchable, sortable, draggable, virtualized, loading, onSelect, onSort` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.22 (List), §13, L1332–L1344 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G064 — Shell UI Components (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C176 | Header | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.23 (Header), §13, L1345–L1358 |
| FE-C177 | Sidebar | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.24 (Sidebar), §13, L1359–L1371 |
| FE-C178 | MainContent | UI Component | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §11.25 (MainContent), §13, L1372–L1389 |

#### FE-C176 — Header

| Field | Value |
|---|---|
| Component ID | FE-C176 |
| Component Name | Header |
| Group ID | FE-G064 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.23) |
| Architecture Path | `src/shared/components/header/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | المكون البصري العام للشريط العلوي. |
| Responsibility Boundaries | المكوّن البصري العام للشريط العلوي؛ مفصول عن `Header Controller` (`FE-C009`) الذي يمرر له بيانات التطبيق (§5.6). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Header` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, padding, gap`; **Brand**: `logo, title, content`; **Navigation**: `items, content`; **Actions**: `items, content`; **Profile**: `name, avatar, actions`; **Behavior**: `sticky, fixed, visible`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.23 (Header), §13, L1345–L1358 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C177 — Sidebar

| Field | Value |
|---|---|
| Component ID | FE-C177 |
| Component Name | Sidebar |
| Group ID | FE-G064 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.24) |
| Architecture Path | `src/shared/components/sidebar/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | المكون البصري العام للقائمة الجانبية. |
| Responsibility Boundaries | المكوّن البصري العام للقائمة الجانبية؛ مفصول عن `Sidebar Controller` (`FE-C010`) الذي يمرر له الموديولات المتاحة (§5.6). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Sidebar` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, collapsedWidth, padding, gap`; **Brand**: `logo, title, content`; **Items**: `id, label, icon, href, children, visible, render`; **Footer**: `content, actions`; **Behavior**: `collapsed, collapsible, activeItem, onCollapse, onSelect`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.24 (Sidebar), §13, L1359–L1371 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C178 — MainContent

| Field | Value |
|---|---|
| Component ID | FE-C178 |
| Component Name | MainContent |
| Group ID | FE-G064 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§11.25) |
| Architecture Path | `src/shared/components/main-content/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | المكون البصري المسؤول عن مساحة عرض المحتوى الرئيسية. |
| Responsibility Boundaries | المكوّن البصري لمساحة عرض المحتوى الرئيسية؛ مفصول عن `Main Content Controller` (`FE-C011`) (§5.6). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `MainContent` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, padding, gap, overflow`; **Header**: `content, actions`; **Body**: `content`; **Footer**: `content`; **Feedback**: `loading, error, empty, render`; **Behavior**: `scrollable, onScroll`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §11.25 (MainContent), §13, L1372–L1389 |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

### FE-G065 — Stepper (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C179 | Stepper | UI Component | Partially Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §12.26 (Stepper), §13, L1390–L1421 |

#### FE-C179 — Stepper

| Field | Value |
|---|---|
| Component ID | FE-C179 |
| Component Name | Stepper |
| Group ID | FE-G065 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§12.26) |
| Architecture Path | `src/shared/components/stepper/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض وإدارة التنقل بين خطوات عملية متعددة المراحل. |
| Responsibility Boundaries | يدير واجهة التنقل متعددة المراحل فقط ولا ينفذ Workflow التجاري بنفسه (§12.26 L1420)؛ يعتمد داخليًا على `Form`, `Button`, `Layout`, `Feedback` (§13.2). العقود L2/L3 مقترحة وتنتظر الاعتماد (§11 L949, §37.1 L3776). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Stepper` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `direction, orientation, gap, alignment`; **Steps**: `id, title, description, icon, content, render, optional, disabled`; **Progress**: `activeStep, completedSteps, showPercentage`; **Navigation**: `showPrevious, showNext, showFinish, actions`; **Validation**: `validateStep, errors, allowSkip`; **Behavior**: `linear, loading, onStepChange, onNext, onPrevious, onFinish`; **Appearance**: `indicatorSize, connector, variant` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §12.26 (Stepper), §13, L1390–L1421 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G066 — Gantt (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C181 | Gantt | UI Component | Partially Approved | Very High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §12.28 (Gantt), §13, L1439–L1457 |

#### FE-C181 — Gantt

| Field | Value |
|---|---|
| Component ID | FE-C181 |
| Component Name | Gantt |
| Group ID | FE-G066 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§12.28) |
| Architecture Path | `src/shared/components/gantt/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض وتعديل الخطط الزمنية والمشروعات والمهام واعتمادياتها. |
| Responsibility Boundaries | يركز على المهام ومددها واعتمادياتها (مختلف عن `Scheduler` وعن `dependsOn` الخاصة بالموديولات §12.28 L1454–1456). العقود L2/L3 مقترحة وتنتظر الاعتماد (§11 L949, §37.1 L3776). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Gantt` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, rowHeight, taskPanelWidth`; **Tasks**: `id, title, start, end, progress, parentId, milestone, render`; **Dependencies**: `sourceId, targetId, type, lag`; **TimeScale**: `unit, startDate, endDate, zoom, workingDays`; **Baseline**: `enabled, tasks`; **Controls**: `zoom, fit, expandAll, collapseAll`; **Behavior**: `editable, draggable, resizable, onTaskChange, onDependencyChange, onSelect`; **Appearance**: `taskColors, connectorStyle, milestoneStyle` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §12.28 (Gantt), §13, L1439–L1457 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

### FE-G067 — Spreadsheet (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C182 | Spreadsheet | UI Component | Partially Approved | Very High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §12.29 (Spreadsheet), §13, L1458–L1477 |

#### FE-C182 — Spreadsheet

| Field | Value |
|---|---|
| Component ID | FE-C182 |
| Component Name | Spreadsheet |
| Group ID | FE-G067 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§12.29) |
| Architecture Path | `src/shared/components/spreadsheet/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن إدخال وتعديل البيانات في شبكة خلايا شبيهة ببرامج الجداول الإلكترونية. |
| Responsibility Boundaries | يعتمد داخليًا على `Input`, `Display`, `Feedback` (§13.2) ويدعم Virtualization (§28.2)؛ ليس إعادة بناء Excel كاملًا بل واجهة ERP متقدمة (§12.29 L1476, §36 L3682). العقود L2/L3 مقترحة وتنتظر الاعتماد (§11 L949, §37.1 L3776). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Spreadsheet` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, rowHeight, columnWidth`; **Columns**: `key, title, type, width, format, validation, readOnly`; **Rows**: `data, rowKey, height`; **Cells**: `row, column, value, formula, format, validation`; **Selection**: `mode, selectedRange, onChange`; **Editing**: `enabled, copy, paste, fill, undo, redo`; **Toolbar**: `items, content, actions`; **Behavior**: `onChange, onCellEdit, onPaste, onRowAdd, onRowRemove`; **Appearance**: `gridLines, headerStyle, cellStyle` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §12.29 (Spreadsheet), §13, L1458–L1477 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

### FE-G068 — Diagram (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C185 | Diagram | UI Component | Partially Approved | Very High | Full Technical Design | # Frontend Architecture — Master.txt — §10.1–10.3, §12.32 (Diagram), §13, L1526–L1541 |

#### FE-C185 — Diagram

| Field | Value |
|---|---|
| Component ID | FE-C185 |
| Component Name | Diagram |
| Group ID | FE-G068 |
| Component Type | UI Component |
| Architecture Section | §10–§13 Shared Components (§12.32) |
| Architecture Path | `src/shared/components/diagram/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Responsibility | مسؤول عن عرض وتحرير العلاقات والعمليات والمخططات. |
| Responsibility Boundaries | عرض وتحرير العلاقات والمخططات؛ ليس Workflow Execution Engine (§12.32 L1540, §36 L3683). العقود L2/L3 مقترحة وتنتظر الاعتماد (§11 L949, §37.1 L3776). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1). |
| Internal Coverage | **Level 1:** `Diagram` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Nodes**: `id, type, position, size, label, data, ports, render`; **Edges**: `id, source, target, type, label, style`; **Canvas**: `width, height, zoom, pan, grid, snap`; **Controls**: `minimap, zoom, fullscreen, fitView`; **Layout**: `direction, algorithm, spacing`; **Behavior**: `editable, draggable, connectable, selectable, onNodeChange, onEdgeChange, onConnect`; **Appearance**: `nodeStyle, edgeStyle, background` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة). |
| Source Reference | # Frontend Architecture — Master.txt — §10.1–10.3, §12.32 (Diagram), §13, L1526–L1541 |
| Architecture Status | Partially Approved |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |

### FE-G069 — Timing & State Hooks (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C187 | useDebounce | Hook | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1705 |
| FE-C188 | useThrottle | Hook | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1706 |
| FE-C189 | useDisclosure | Hook | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1707 |
| FE-C191 | usePrevious | Hook | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1709 |

#### FE-C187 — useDebounce

| Field | Value |
|---|---|
| Component ID | FE-C187 |
| Component Name | useDebounce |
| Group ID | FE-G069 |
| Component Type | Hook |
| Architecture Section | §14 Shared General Resources (§14.1–14.2) |
| Architecture Path | `src/shared/hooks/useDebounce.js` (مع `src/shared/hooks/index.js`) |
| Responsibility | تأخير التعامل مع التغييرات المتتابعة. |
| Responsibility Boundaries | Hook عام خالٍ من منطق البزنس أو الاعتماد على موديولات تجارية. |
| Internal Coverage | `useDebounce.js` + التصدير عبر `shared/hooks/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1705 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C188 — useThrottle

| Field | Value |
|---|---|
| Component ID | FE-C188 |
| Component Name | useThrottle |
| Group ID | FE-G069 |
| Component Type | Hook |
| Architecture Section | §14 Shared General Resources (§14.1–14.2) |
| Architecture Path | `src/shared/hooks/useThrottle.js` (مع `src/shared/hooks/index.js`) |
| Responsibility | تحديد معدل تنفيذ الأحداث المتكررة. |
| Responsibility Boundaries | Hook عام خالٍ من منطق البزنس أو الاعتماد على موديولات تجارية. |
| Internal Coverage | `useThrottle.js` + التصدير عبر `shared/hooks/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1706 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C189 — useDisclosure

| Field | Value |
|---|---|
| Component ID | FE-C189 |
| Component Name | useDisclosure |
| Group ID | FE-G069 |
| Component Type | Hook |
| Architecture Section | §14 Shared General Resources (§14.1–14.2) |
| Architecture Path | `src/shared/hooks/useDisclosure.js` (مع `src/shared/hooks/index.js`) |
| Responsibility | إدارة حالات الفتح والإغلاق. |
| Responsibility Boundaries | Hook عام خالٍ من منطق البزنس أو الاعتماد على موديولات تجارية. |
| Internal Coverage | `useDisclosure.js` + التصدير عبر `shared/hooks/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1707 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C191 — usePrevious

| Field | Value |
|---|---|
| Component ID | FE-C191 |
| Component Name | usePrevious |
| Group ID | FE-G069 |
| Component Type | Hook |
| Architecture Section | §14 Shared General Resources (§14.1–14.2) |
| Architecture Path | `src/shared/hooks/usePrevious.js` (مع `src/shared/hooks/index.js`) |
| Responsibility | الاحتفاظ بالقيمة السابقة. |
| Responsibility Boundaries | Hook عام خالٍ من منطق البزنس أو الاعتماد على موديولات تجارية. |
| Internal Coverage | `usePrevious.js` + التصدير عبر `shared/hooks/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1709 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G070 — Browser & Responsive Hooks (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C190 | useMediaQuery | Hook | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1708 |
| FE-C192 | useEventListener | Hook | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1710 |
| FE-C193 | useOnlineStatus | Hook | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1711 |

#### FE-C190 — useMediaQuery

| Field | Value |
|---|---|
| Component ID | FE-C190 |
| Component Name | useMediaQuery |
| Group ID | FE-G070 |
| Component Type | Hook |
| Architecture Section | §14 Shared General Resources (§14.1–14.2) |
| Architecture Path | `src/shared/hooks/useMediaQuery.js` (مع `src/shared/hooks/index.js`) |
| Responsibility | معرفة حجم الشاشة والظروف البصرية. |
| Responsibility Boundaries | Hook عام خالٍ من منطق البزنس أو الاعتماد على موديولات تجارية. |
| Internal Coverage | `useMediaQuery.js` + التصدير عبر `shared/hooks/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1708 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C192 — useEventListener

| Field | Value |
|---|---|
| Component ID | FE-C192 |
| Component Name | useEventListener |
| Group ID | FE-G070 |
| Component Type | Hook |
| Architecture Section | §14 Shared General Resources (§14.1–14.2) |
| Architecture Path | `src/shared/hooks/useEventListener.js` (مع `src/shared/hooks/index.js`) |
| Responsibility | إدارة الاشتراك في الأحداث وتنظيفها. |
| Responsibility Boundaries | Hook عام خالٍ من منطق البزنس أو الاعتماد على موديولات تجارية. |
| Internal Coverage | `useEventListener.js` + التصدير عبر `shared/hooks/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1710 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C193 — useOnlineStatus

| Field | Value |
|---|---|
| Component ID | FE-C193 |
| Component Name | useOnlineStatus |
| Group ID | FE-G070 |
| Component Type | Hook |
| Architecture Section | §14 Shared General Resources (§14.1–14.2) |
| Architecture Path | `src/shared/hooks/useOnlineStatus.js` (مع `src/shared/hooks/index.js`) |
| Responsibility | متابعة حالة الاتصال بالشبكة من منظور الواجهة. |
| Responsibility Boundaries | Hook عام خالٍ من منطق البزنس أو الاعتماد على موديولات تجارية. |
| Internal Coverage | `useOnlineStatus.js` + التصدير عبر `shared/hooks/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1–14.2 (Shared Hooks), L1650–L1658, L1711 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G071 — Date & Numeric Utilities (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C194 | Date | Utility | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1717, L1727–L1732 |
| FE-C195 | Number | Utility | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1718, L1727–L1732 |
| FE-C196 | Currency | Utility | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1719, L1727–L1732 |

#### FE-C194 — Date

| Field | Value |
|---|---|
| Component ID | FE-C194 |
| Component Name | Date |
| Group ID | FE-G071 |
| Component Type | Utility |
| Architecture Section | §14 Shared General Resources (§14.1, §14.3–14.4) |
| Architecture Path | `src/shared/utils/date/` (مع `src/shared/utils/index.js`) |
| Responsibility | معالجة وتنسيق التواريخ. |
| Responsibility Boundaries | دوال عامة مستقرة تخدم التطبيق بالكامل ولا تتكرر داخل `Foundation Utilities` (`FE-C153`) (§14.4 L1731). |
| Internal Coverage | وحدة `date/` + التصدير عبر `shared/utils/index.js`؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1717, L1727–L1732 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C195 — Number

| Field | Value |
|---|---|
| Component ID | FE-C195 |
| Component Name | Number |
| Group ID | FE-G071 |
| Component Type | Utility |
| Architecture Section | §14 Shared General Resources (§14.1, §14.3–14.4) |
| Architecture Path | `src/shared/utils/number/` (مع `src/shared/utils/index.js`) |
| Responsibility | معالجة القيم الرقمية. |
| Responsibility Boundaries | دوال عامة مستقرة تخدم التطبيق بالكامل ولا تتكرر داخل `Foundation Utilities` (`FE-C153`) (§14.4 L1731). |
| Internal Coverage | وحدة `number/` + التصدير عبر `shared/utils/index.js`؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1718, L1727–L1732 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C196 — Currency

| Field | Value |
|---|---|
| Component ID | FE-C196 |
| Component Name | Currency |
| Group ID | FE-G071 |
| Component Type | Utility |
| Architecture Section | §14 Shared General Resources (§14.1, §14.3–14.4) |
| Architecture Path | `src/shared/utils/currency/` (مع `src/shared/utils/index.js`) |
| Responsibility | تنسيق العملات والمبالغ. |
| Responsibility Boundaries | دوال عامة مستقرة تخدم التطبيق بالكامل ولا تتكرر داخل `Foundation Utilities` (`FE-C153`) (§14.4 L1731). |
| Internal Coverage | وحدة `currency/` + التصدير عبر `shared/utils/index.js`؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1719, L1727–L1732 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G072 — Collection & String Utilities (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C197 | String | Utility | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1720, L1727–L1732 |
| FE-C198 | Array | Utility | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1721, L1727–L1732 |
| FE-C199 | Object | Utility | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1722, L1727–L1732 |

#### FE-C197 — String

| Field | Value |
|---|---|
| Component ID | FE-C197 |
| Component Name | String |
| Group ID | FE-G072 |
| Component Type | Utility |
| Architecture Section | §14 Shared General Resources (§14.1, §14.3–14.4) |
| Architecture Path | `src/shared/utils/string/` (مع `src/shared/utils/index.js`) |
| Responsibility | معالجة النصوص. |
| Responsibility Boundaries | دوال عامة مستقرة تخدم التطبيق بالكامل ولا تتكرر داخل `Foundation Utilities` (`FE-C153`) (§14.4 L1731). |
| Internal Coverage | وحدة `string/` + التصدير عبر `shared/utils/index.js`؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1720, L1727–L1732 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C198 — Array

| Field | Value |
|---|---|
| Component ID | FE-C198 |
| Component Name | Array |
| Group ID | FE-G072 |
| Component Type | Utility |
| Architecture Section | §14 Shared General Resources (§14.1, §14.3–14.4) |
| Architecture Path | `src/shared/utils/array/` (مع `src/shared/utils/index.js`) |
| Responsibility | معالجة المصفوفات. |
| Responsibility Boundaries | دوال عامة مستقرة تخدم التطبيق بالكامل ولا تتكرر داخل `Foundation Utilities` (`FE-C153`) (§14.4 L1731). |
| Internal Coverage | وحدة `array/` + التصدير عبر `shared/utils/index.js`؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1721, L1727–L1732 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C199 — Object

| Field | Value |
|---|---|
| Component ID | FE-C199 |
| Component Name | Object |
| Group ID | FE-G072 |
| Component Type | Utility |
| Architecture Section | §14 Shared General Resources (§14.1, §14.3–14.4) |
| Architecture Path | `src/shared/utils/object/` (مع `src/shared/utils/index.js`) |
| Responsibility | معالجة الكائنات. |
| Responsibility Boundaries | دوال عامة مستقرة تخدم التطبيق بالكامل ولا تتكرر داخل `Foundation Utilities` (`FE-C153`) (§14.4 L1731). |
| Internal Coverage | وحدة `object/` + التصدير عبر `shared/utils/index.js`؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1722, L1727–L1732 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G073 — Validation & Formatting Utilities (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C200 | Validation | Utility | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1723, L1727–L1732 |
| FE-C201 | File | Utility | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1724, L1727–L1732 |
| FE-C202 | Formatting | Utility | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1725, L1727–L1732 |

#### FE-C200 — Validation

| Field | Value |
|---|---|
| Component ID | FE-C200 |
| Component Name | Validation |
| Group ID | FE-G073 |
| Component Type | Utility |
| Architecture Section | §14 Shared General Resources (§14.1, §14.3–14.4) |
| Architecture Path | `src/shared/utils/validation/` (مع `src/shared/utils/index.js`) |
| Responsibility | عمليات التحقق العامة. |
| Responsibility Boundaries | دوال عامة مستقرة تخدم التطبيق بالكامل ولا تتكرر داخل `Foundation Utilities` (`FE-C153`) (§14.4 L1731). |
| Internal Coverage | وحدة `validation/` + التصدير عبر `shared/utils/index.js`؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1723, L1727–L1732 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C201 — File

| Field | Value |
|---|---|
| Component ID | FE-C201 |
| Component Name | File |
| Group ID | FE-G073 |
| Component Type | Utility |
| Architecture Section | §14 Shared General Resources (§14.1, §14.3–14.4) |
| Architecture Path | `src/shared/utils/file/` (مع `src/shared/utils/index.js`) |
| Responsibility | معالجة معلومات الملفات. |
| Responsibility Boundaries | دوال عامة مستقرة تخدم التطبيق بالكامل ولا تتكرر داخل `Foundation Utilities` (`FE-C153`) (§14.4 L1731). |
| Internal Coverage | وحدة `file/` + التصدير عبر `shared/utils/index.js`؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1724, L1727–L1732 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C202 — Formatting

| Field | Value |
|---|---|
| Component ID | FE-C202 |
| Component Name | Formatting |
| Group ID | FE-G073 |
| Component Type | Utility |
| Architecture Section | §14 Shared General Resources (§14.1, §14.3–14.4) |
| Architecture Path | `src/shared/utils/formatting/` (مع `src/shared/utils/index.js`) |
| Responsibility | تنسيق القيم والبيانات. |
| Responsibility Boundaries | دوال عامة مستقرة تخدم التطبيق بالكامل ولا تتكرر داخل `Foundation Utilities` (`FE-C153`) (§14.4 L1731). |
| Internal Coverage | وحدة `formatting/` + التصدير عبر `shared/utils/index.js`؛ أسماء الملفات الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1, §14.3–14.4 (Shared Utilities), L1660–L1670, L1725, L1727–L1732 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G074 — Shared Types (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C203 | Common | Data Structure | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1673 (block L1648–L1699) |
| FE-C204 | Pagination | Data Structure | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1674 (block L1648–L1699) |
| FE-C205 | Utility | Data Structure | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1675 (block L1648–L1699) |

#### FE-C203 — Common

| Field | Value |
|---|---|
| Component ID | FE-C203 |
| Component Name | Common |
| Group ID | FE-G074 |
| Component Type | Data Structure |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/types/common/` |
| Responsibility | الأنواع العامة المشتركة عبر تطبيق الفرونت إند. |
| Responsibility Boundaries | لا تعتمد على أي موديول تجاري؛ تفاصيل الحقول: `Unspecified in Architecture`. |
| Internal Coverage | التفاصيل الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1673 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C204 — Pagination

| Field | Value |
|---|---|
| Component ID | FE-C204 |
| Component Name | Pagination |
| Group ID | FE-G074 |
| Component Type | Data Structure |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/types/pagination/` |
| Responsibility | الأنواع المشتركة لتمثيل الترقيم (`Pagination`). |
| Responsibility Boundaries | لا تعتمد على موديول تجاري؛ التوافق النهائي مع الباك قيد التثبيت (§37.1 L3782). |
| Internal Coverage | التفاصيل الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1674 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C205 — Utility

| Field | Value |
|---|---|
| Component ID | FE-C205 |
| Component Name | Utility |
| Group ID | FE-G074 |
| Component Type | Data Structure |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/types/utility/` |
| Responsibility | الأنواع المساعدة العامة (`Utility Types`). |
| Responsibility Boundaries | أنواع عامة فقط؛ تفاصيل الحقول: `Unspecified in Architecture`. |
| Internal Coverage | التفاصيل الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1675 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G075 — Shared Contracts (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C206 | Pagination | Contract | Partially Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1678 (block L1648–L1699) |
| FE-C207 | Sorting | Contract | Partially Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1679 (block L1648–L1699) |
| FE-C208 | Filtering | Contract | Partially Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1680 (block L1648–L1699) |
| FE-C209 | Errors | Contract | Partially Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1681 (block L1648–L1699) |

#### FE-C206 — Pagination

| Field | Value |
|---|---|
| Component ID | FE-C206 |
| Component Name | Pagination |
| Group ID | FE-G075 |
| Component Type | Contract |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/contracts/pagination/` |
| Responsibility | عقد الترقيم المشترك بين الواجهات والبيانات. |
| Responsibility Boundaries | معلق للتوافق المشترك مع الباك إند (`BE-C030` يذكر pagination عامة فقط دون عقد طلب مفصل) (§37.1 L3782). |
| Internal Coverage | التفاصيل الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1678 (block L1648–L1699) |
| Architecture Status | Partially Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C207 — Sorting

| Field | Value |
|---|---|
| Component ID | FE-C207 |
| Component Name | Sorting |
| Group ID | FE-G075 |
| Component Type | Contract |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/contracts/sorting/` |
| Responsibility | عقد الترتيب المشترك لبيانات الجداول وقوائم العرض. |
| Responsibility Boundaries | فجوة مع الباك إند: غير محدد صراحة في وثيقة الباك إند؛ يحتاج تثبيت العقود المشتركة (§37.1 L3782). |
| Internal Coverage | التفاصيل الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1679 (block L1648–L1699) |
| Architecture Status | Partially Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C208 — Filtering

| Field | Value |
|---|---|
| Component ID | FE-C208 |
| Component Name | Filtering |
| Group ID | FE-G075 |
| Component Type | Contract |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/contracts/filtering/` |
| Responsibility | عقد التصفية المشترك بين `Filter`/`Table`/`DataView` وطلبات البيانات. |
| Responsibility Boundaries | فجوة مع الباك إند: غير محدد صراحة في وثيقة الباك إند؛ يحتاج تثبيت العقود المشتركة (§37.1 L3782). |
| Internal Coverage | التفاصيل الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1680 (block L1648–L1699) |
| Architecture Status | Partially Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C209 — Errors

| Field | Value |
|---|---|
| Component ID | FE-C209 |
| Component Name | Errors |
| Group ID | FE-G075 |
| Component Type | Contract |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/contracts/errors/` |
| Responsibility | عقد تمثيل الأخطاء المشترك في الفرونت إند. |
| Responsibility Boundaries | يحتاج مواءمة مع `ErrorContract` في الباك إند (`BE-C067`) (§37.1 L3782). |
| Internal Coverage | التفاصيل الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1681 (block L1648–L1699) |
| Architecture Status | Partially Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G076 — Shared Constants (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C210 | Common | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1684 (block L1648–L1699) |
| FE-C211 | Date | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1685 (block L1648–L1699) |
| FE-C212 | File | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1686 (block L1648–L1699) |

#### FE-C210 — Common

| Field | Value |
|---|---|
| Component ID | FE-C210 |
| Component Name | Common |
| Group ID | FE-G076 |
| Component Type | Configuration |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/constants/common/` |
| Responsibility | الثوابت العامة المشتركة على مستوى التطبيق. |
| Responsibility Boundaries | ثوابت عامة غير تجارية؛ القيم التفصيلية: `Unspecified in Architecture`. |
| Internal Coverage | التفاصيل الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1684 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C211 — Date

| Field | Value |
|---|---|
| Component ID | FE-C211 |
| Component Name | Date |
| Group ID | FE-G076 |
| Component Type | Configuration |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/constants/date/` |
| Responsibility | الثوابت العامة المرتبطة بالتواريخ. |
| Responsibility Boundaries | ثوابت عامة غير تجارية؛ القيم التفصيلية: `Unspecified in Architecture`. |
| Internal Coverage | التفاصيل الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1685 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C212 — File

| Field | Value |
|---|---|
| Component ID | FE-C212 |
| Component Name | File |
| Group ID | FE-G076 |
| Component Type | Configuration |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/constants/file/` |
| Responsibility | الثوابت العامة المرتبطة بالملفات. |
| Responsibility Boundaries | ثوابت عامة غير تجارية؛ القيم التفصيلية: `Unspecified in Architecture`. |
| Internal Coverage | التفاصيل الداخلية: `Unspecified in Architecture`. |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1686 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G077 — Shared Styles (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C213 | reset.css | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1689 (block L1648–L1699) |
| FE-C214 | global.css | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1690 (block L1648–L1699) |
| FE-C215 | utilities.css | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1691 (block L1648–L1699) |
| FE-C216 | responsive.css | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1692 (block L1648–L1699) |

#### FE-C213 — reset.css

| Field | Value |
|---|---|
| Component ID | FE-C213 |
| Component Name | reset.css |
| Group ID | FE-G077 |
| Component Type | Configuration |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/styles/reset.css` |
| Responsibility | إعادة ضبط أنماط المتصفح الافتراضية (`CSS Reset`). |
| Responsibility Boundaries | لا يعتمد على موديول تجاري؛ يُجمّع عبر `shared/styles/index.css`. |
| Internal Coverage | مشمول مع `src/shared/styles/index.css` (§14.1 L1693). |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1689 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C214 — global.css

| Field | Value |
|---|---|
| Component ID | FE-C214 |
| Component Name | global.css |
| Group ID | FE-G077 |
| Component Type | Configuration |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/styles/global.css` |
| Responsibility | الأنماط العامة للتطبيق. |
| Responsibility Boundaries | يرتبط بالمتغيرات المولّدة من `Identifier Runtime`؛ يُجمّع عبر `shared/styles/index.css`. |
| Internal Coverage | مشمول مع `src/shared/styles/index.css` (§14.1 L1693). |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1690 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C215 — utilities.css

| Field | Value |
|---|---|
| Component ID | FE-C215 |
| Component Name | utilities.css |
| Group ID | FE-G077 |
| Component Type | Configuration |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/styles/utilities.css` |
| Responsibility | فئات التنسيق المساعدة العامة (`CSS Utilities`). |
| Responsibility Boundaries | عامة بدون تبعية لموديول؛ تُجمّع عبر `shared/styles/index.css`. |
| Internal Coverage | مشمول مع `src/shared/styles/index.css` (§14.1 L1693). |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1691 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C216 — responsive.css

| Field | Value |
|---|---|
| Component ID | FE-C216 |
| Component Name | responsive.css |
| Group ID | FE-G077 |
| Component Type | Configuration |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/styles/responsive.css` |
| Responsibility | قواعد التنسيق الاستجابية العامة. |
| Responsibility Boundaries | تتسق مع `Breakpoints` في Identifier؛ تُجمّع عبر `shared/styles/index.css`. |
| Internal Coverage | مشمول مع `src/shared/styles/index.css` (§14.1 L1693). |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1692 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G078 — Shared Assets (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C217 | Images | Organizational File | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1696 (block L1648–L1699) |
| FE-C218 | Illustrations | Organizational File | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1697 (block L1648–L1699) |
| FE-C219 | Files | Organizational File | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1698 (block L1648–L1699) |

#### FE-C217 — Images

| Field | Value |
|---|---|
| Component ID | FE-C217 |
| Component Name | Images |
| Group ID | FE-G078 |
| Component Type | Organizational File |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/assets/images/` |
| Responsibility | مجلد الصور العامة المشتركة في التطبيق. |
| Responsibility Boundaries | أصول ثابتة غير خاصة بموديول تجاري معين؛ ملفات `shared/index.js` تغطي التصدير العام. |
| Internal Coverage | مشمول مع `src/shared/index.js` (§7.1 L486). |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1696 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C218 — Illustrations

| Field | Value |
|---|---|
| Component ID | FE-C218 |
| Component Name | Illustrations |
| Group ID | FE-G078 |
| Component Type | Organizational File |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/assets/illustrations/` |
| Responsibility | مجلد الرسوم التوضيحية العامة (مثل حالات Empty/Error). |
| Responsibility Boundaries | أصول ثابتة غير خاصة بموديول تجاري معين. |
| Internal Coverage | مشمول مع `src/shared/index.js` (§7.1 L486). |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1697 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C219 — Files

| Field | Value |
|---|---|
| Component ID | FE-C219 |
| Component Name | Files |
| Group ID | FE-G078 |
| Component Type | Organizational File |
| Architecture Section | §14 Shared General Resources (§14.1) |
| Architecture Path | `src/shared/assets/files/` |
| Responsibility | مجلد الملفات العامة المشتركة. |
| Responsibility Boundaries | أصول ثابتة غير خاصة بموديول تجاري معين. |
| Internal Coverage | مشمول مع `src/shared/index.js` (§7.1 L486). |
| Source Reference | # Frontend Architecture — Master.txt — §14.1 (Shared Resources), §33, L1698 (block L1648–L1699) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G079 — Module Presentation (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C220 | Pages | Module Template | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1848) |
| FE-C221 | Components | Module Template | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1849) |
| FE-C222 | Configurations | Module Template | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1850) |
| FE-C223 | Hooks | Module Template | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1851) |

#### FE-C220 — Pages

| Field | Value |
|---|---|
| Component ID | FE-C220 |
| Component Name | Pages |
| Group ID | FE-G079 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/presentation/pages/` |
| Responsibility | تجميع المكونات وبناء الصفحات الفعلية للموديول وتحديد المحتوى المطلوب عرضه وربطه بالبيانات والوظائف. |
| Responsibility Boundaries | لا تتصل بـ `API Engine` مباشرة (§29.4 L2968)؛ تُحمل عند الحاجة via `Routing`. |
| Internal Coverage | أمثلة §16.1: `ProductionOrdersPage.jsx`, `ProductionDetailsPage.jsx`, `CreateProductionOrderPage.jsx`, `ProductionDashboardPage.jsx` + `presentation/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1848) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C221 — Components

| Field | Value |
|---|---|
| Component ID | FE-C221 |
| Component Name | Components |
| Group ID | FE-G079 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/presentation/components/` |
| Responsibility | بناء المكونات المخصصة لطبيعة الموديول التي لا تعتبر مكونات عامة لجميع المشاريع. |
| Responsibility Boundaries | تستفيد من `Identifier` و`Shared Components` و`Foundation`؛ لا تحتوي بزنس لوجيك معقد. |
| Internal Coverage | أمثلة §16.2: `ProductionSummary.jsx`, `MaterialRequirements.jsx`, `ProductionStatus.jsx`. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1849) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C222 — Configurations

| Field | Value |
|---|---|
| Component ID | FE-C222 |
| Component Name | Configurations |
| Group ID | FE-G079 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/presentation/configurations/` |
| Responsibility | تحديد إعدادات استخدام الـ `Shared Components` في كل صفحة أو وظيفة (أعمدة الجداول، ترقيم الصفحات، حقول النماذج مع `dependsOn`). |
| Responsibility Boundaries | لا يُنشأ ملف configuration لكل استخدام بسيط، وإنما للإعدادات الكبيرة أو المعاد استخدامها (§16.3 L1914). |
| Internal Coverage | مثال §16.3: `productionTableConfig` مع `dependsOn: ["accounting.readCosts"]` على عمود. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1850) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C223 — Hooks

| Field | Value |
|---|---|
| Component ID | FE-C223 |
| Component Name | Hooks |
| Group ID | FE-G079 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/presentation/hooks/` |
| Responsibility | ربط واجهة React بعمليات الموديول وبياناته وحالاته. |
| Responsibility Boundaries | ممنوع وضع البزنس لوجيك التجاري داخل الـ Hook (§16.4 L1918). |
| Internal Coverage | Presentation hooks الخاصة بالموديول. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1851) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

### FE-G080 — Module Operations (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C224 | Features | Module Template | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1933) |
| FE-C225 | Workflows | Module Template | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1948) |

#### FE-C224 — Features

| Field | Value |
|---|---|
| Component ID | FE-C224 |
| Component Name | Features |
| Group ID | FE-G080 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/operations/features/` |
| Responsibility | تنفيذ Use Case مستقل داخل الموديول وتنسيق Business وData Gateway وIntegration. |
| Responsibility Boundaries | مستقلة عن React Components؛ تتحقق من الإتاحة قبل التنفيذ؛ لا تستبدل التنفيذ الموثوق في الباك إند (§17.3). |
| Internal Coverage | أمثلة §17.1: `createProductionOrder.js`, `updateProductionOrder.js`, `startProduction.js`, `completeProduction.js`, `getProductionOrders.js` + `operations/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1933) |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C225 — Workflows

| Field | Value |
|---|---|
| Component ID | FE-C225 |
| Component Name | Workflows |
| Group ID | FE-G080 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/operations/workflows/` |
| Responsibility | تجميع وتنسيق مجموعة Features لتنفيذ عملية متعددة المراحل على مستوى تجربة المستخدم. |
| Responsibility Boundaries | مسؤولة عن تنسيق UX والعمليات الآمنة في الفرونت؛ العمليات التي تحتاج ضمانًا ذريًا تُدار في الباك إند (§17.2 L1957). |
| Internal Coverage | أمثلة §17.2: `prepareProduction.js`, `executeProduction.js`, `closeProductionOrder.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1948) |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G081 — Module Business Layer (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C226 | Business Rules | Module Template | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1985) |
| FE-C227 | Business Calculations | Module Template | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1986) |
| FE-C228 | Business Functions | Module Template | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1987) |

#### FE-C226 — Business Rules

| Field | Value |
|---|---|
| Component ID | FE-C226 |
| Component Name | Business Rules |
| Group ID | FE-G081 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/business/rules/` |
| Responsibility | التحقق من شروط وقواعد العمليات الخاصة بالموديول على مستوى الفرونت إند. |
| Responsibility Boundaries | مستقلة عن React والاتصال بالسيرفر؛ تقييم مبدئي في الواجهة والباك إند يعيد التحقق الفعلي قبل التنفيذ (§18 L2001). |
| Internal Coverage | دوال pure بدون آثار جانبية (مثال §18: `canStartProduction(order)`) + `business/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1985) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C227 — Business Calculations

| Field | Value |
|---|---|
| Component ID | FE-C227 |
| Component Name | Business Calculations |
| Group ID | FE-G081 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/business/calculations/` |
| Responsibility | تنفيذ المعادلات والحسابات التجارية داخل الموديول على مستوى الفرونت إند. |
| Responsibility Boundaries | مستقلة عن React وAPI Engine؛ خالية من الآثار الجانبية. |
| Internal Coverage | Pure domain calculation functions. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1986) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C228 — Business Functions

| Field | Value |
|---|---|
| Component ID | FE-C228 |
| Component Name | Business Functions |
| Group ID | FE-G081 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/business/functions/` |
| Responsibility | معالجة وتحويل وتجميع البيانات التجارية داخل الموديول. |
| Responsibility Boundaries | مستقلة عن React وAPI Engine؛ المجلدات الإضافية (types/entities/errors) تُضاف عند الحاجة في الموديولات الكبيرة فقط (§18.1 L2007). |
| Internal Coverage | Pure business helper functions. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L1987) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G082 — Module Data Gateway (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C229 | Data Gateway API | Module Template | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2024) |
| FE-C230 | Data Gateway State | Module Template | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2043) |
| FE-C231 | Cache | Module Template | Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2058) |
| FE-C232 | Mappers | Module Template | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2072) |

#### FE-C229 — Data Gateway API

| Field | Value |
|---|---|
| Component ID | FE-C229 |
| Component Name | Data Gateway API |
| Group ID | FE-G082 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/data-gateway/api/` |
| Responsibility | تعريف طلبات HTTP الخاصة بالموديول واستخدام `Frontend API Engine` لإرسالها. |
| Responsibility Boundaries | لا تدير Authentication Headers أو Retry أو Timeout أو Concurrency (§19.1 L2039)؛ تمنع إرسال الطلب إذا كانت الوظيفة غير متاحة (§19.5 L2090). |
| Internal Coverage | استدعاءات توضيحية عبر `apiEngine` + `data-gateway/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2024) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C230 — Data Gateway State

| Field | Value |
|---|---|
| Component ID | FE-C230 |
| Component Name | Data Gateway State |
| Group ID | FE-G082 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/data-gateway/state/` |
| Responsibility | توفير حالة بيانات الموديول المشتركة بين الواجهات (`data`, `loading`, `error`, `lastUpdated`). |
| Responsibility Boundaries | تشترك فيها الصفحات بدل تخزين نسخ مستقلة؛ تشترك مع `Cache` في مصدر واحد لبيانات السيرفر دون نسختين متنافستين (§19.3 L2068). |
| Internal Coverage | Shared module state (مثال §19.2: `{ data, loading, error, lastUpdated }`). |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2043) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C231 — Cache

| Field | Value |
|---|---|
| Component ID | FE-C231 |
| Component Name | Cache |
| Group ID | FE-G082 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/data-gateway/cache/` |
| Responsibility | تطبيق سياسات التخزين المؤقت الخمس: `Freshness`, `Invalidation`, `Refetch`, `Cleanup`, و`Scope` (فصل بيانات المستخدمين والشركات). |
| Responsibility Boundaries | مصدر واحد مع `State`؛ يمكن تنفيذها باستخدام `TanStack Query` المقترحة (§29.1). |
| Internal Coverage | السياسات الخمس في §19.3 (L2060–L2066) مع عزل المستخدمين والشركات. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2058) |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

#### FE-C232 — Mappers

| Field | Value |
|---|---|
| Component ID | FE-C232 |
| Component Name | Mappers |
| Group ID | FE-G082 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/data-gateway/mappers/` |
| Responsibility | تحويل البيانات بين شكل استجابة الـ API والشكل المناسب للاستخدام داخل الموديول. |
| Responsibility Boundaries | تحويل شكل البيانات فقط دون منطق UI أو اتصال شبكة. |
| Internal Coverage | مثال §19.4: `mapProductionOrder(data)`. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2072) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G083 — Module Integration Boundary (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C233 | Integration Imports | Module Template | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2121) |
| FE-C234 | Integration Exports | Module Template | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2136) |
| FE-C235 | Integration Contracts | Module Template | Partially Approved | High | Full Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2158) |

#### FE-C233 — Integration Imports

| Field | Value |
|---|---|
| Component ID | FE-C233 |
| Component Name | Integration Imports |
| Group ID | FE-G083 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/integration/imports/` |
| Responsibility | تحديد واستدعاء الوظائف الخارجية التي يحتاجها الموديول من موديولات أخرى عبر عقد Integration. |
| Responsibility Boundaries | يُمنع استيراد internals أو operations موديول آخر مباشرة (§23.2 L2450, §29.4 L2976). |
| Internal Coverage | مثال §20.2: `integration.invoke("inventory.reserveMaterials", data)`. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2121) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C234 — Integration Exports

| Field | Value |
|---|---|
| Component ID | FE-C234 |
| Component Name | Integration Exports |
| Group ID | FE-G083 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/integration/exports/` |
| Responsibility | تحديد الوظائف (`capabilities`) التي يقدمها الموديول لباقي النظام مع `version` و`handler`. |
| Responsibility Boundaries | تعريف الـ Capability يكون متاحًا وقت التسجيل وفحص الاعتماديات حتى لو حُمل `handler` عند الحاجة (§20.3 L2154). |
| Internal Coverage | مثال §20.3: `capabilities` map (`version`, `handler`). |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2136) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C235 — Integration Contracts

| Field | Value |
|---|---|
| Component ID | FE-C235 |
| Component Name | Integration Contracts |
| Group ID | FE-G083 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/integration/contracts/` |
| Responsibility | تحديد عقود التواصل بين الموديولات (`Input`, `Output`, `Error`, `Capability Contract`) مع `integration/index.js`. |
| Responsibility Boundaries | توافق اسم الوظيفة وحده غير كافٍ للاستبدال (§20.4 L2167)؛ آلية توافق الإصدارات والموديولات البديلة تحتاج تثبيتًا (§37.1 L3778). |
| Internal Coverage | العقود الأربعة في §20.4: `Input Contract`, `Output Contract`, `Error Contract`, `Capability Contract` + `integration/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2158) |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Full Technical Design |

### FE-G084 — Module Dependency Definitions (4)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C236 | Features Dependencies | Module Template | Partially Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2175) |
| FE-C237 | Workflows Dependencies | Module Template | Partially Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2176) |
| FE-C238 | UI Dependencies | Module Template | Partially Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2177) |
| FE-C239 | Data Dependencies | Module Template | Partially Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2178) |

#### FE-C236 — Features Dependencies

| Field | Value |
|---|---|
| Component ID | FE-C236 |
| Component Name | Features Dependencies |
| Group ID | FE-G084 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/integration/dependencies/features.dependencies.js` |
| Responsibility | تعريف اعتماديات الوظائف (`Features`) داخل الموديول من مصدر واحد. |
| Responsibility Boundaries | تتبع آلية التسجيل الديناميكي/المسبق المعلقة للحسم (§21.6, §37.1 L3777). |
| Internal Coverage | مثال §4.4: `{ dependsOn: [...] }` أو `{ dependsOn: [] }`. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2175) |
| Architecture Status | Partially Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C237 — Workflows Dependencies

| Field | Value |
|---|---|
| Component ID | FE-C237 |
| Component Name | Workflows Dependencies |
| Group ID | FE-G084 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/integration/dependencies/workflows.dependencies.js` |
| Responsibility | تعريف اعتماديات العمليات المركبة (`Workflows`) داخل الموديول. |
| Responsibility Boundaries | مصدر واحد للتعريف دون تكرار عشوائي (§20.5 L2180). |
| Internal Coverage | Workflow dependency definitions. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2176) |
| Architecture Status | Partially Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C238 — UI Dependencies

| Field | Value |
|---|---|
| Component ID | FE-C238 |
| Component Name | UI Dependencies |
| Group ID | FE-G084 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/integration/dependencies/ui.dependencies.js` |
| Responsibility | تجميع وتعريف اعتماديات عناصر الواجهة (Pages/Components/Fields/Columns/Actions/Navigation). |
| Responsibility Boundaries | طريقة تسجيل `dependsOn` المكتوبة داخل Components قبل تحميل الواجهات معلقة (§21.6 L2355, §37.1 L3777). |
| Internal Coverage | UI element dependency definitions. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2177) |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C239 — Data Dependencies

| Field | Value |
|---|---|
| Component ID | FE-C239 |
| Component Name | Data Dependencies |
| Group ID | FE-G084 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/integration/dependencies/data.dependencies.js` |
| Responsibility | تعريف الاعتماديات المطلوبة لتشغيل طلبات البيانات (`Queries`/`Mutations`). |
| Responsibility Boundaries | عند عدم الإتاحة يُمنع إرسال HTTP Request غير مطلوب (§19.5 L2090). |
| Internal Coverage | Data query/mutation dependency definitions. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2178) |
| Architecture Status | Partially Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G085 — Module Availability State (3)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C240 | Availability Store | Module Template | Partially Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2214) |
| FE-C241 | Availability Selectors | Module Template | Partially Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2215) |
| FE-C242 | Availability Hooks | Module Template | Partially Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2216) |

#### FE-C240 — Availability Store

| Field | Value |
|---|---|
| Component ID | FE-C240 |
| Component Name | Availability Store |
| Group ID | FE-G085 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/integration/state/availability.store.js` |
| Responsibility | استقبال وحفظ نتائج الفحص المركزي للإتاحة داخل الموديول. |
| Responsibility Boundaries | نتائج القراءة فقط (`Read-Only Results` §4.6 L371)؛ تحديثها وتصرف العمليات النشطة قيد الحسم (§37.1 L3779). |
| Internal Coverage | مثال §20.6: `{ moduleId, status, capabilities, features: { available, reasons } }`. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2214) |
| Architecture Status | Partially Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C241 — Availability Selectors

| Field | Value |
|---|---|
| Component ID | FE-C241 |
| Component Name | Availability Selectors |
| Group ID | FE-G085 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/integration/state/availability.selectors.js` |
| Responsibility | قراءة الجزء المطلوب من نتائج الإتاحة من `Availability Store` لصالح Operations وData Gateway. |
| Responsibility Boundaries | قراءة فقط؛ لا يعيد حساب الـ graph محليًا. |
| Internal Coverage | Feature/capability/element availability selectors. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2215) |
| Architecture Status | Partially Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C242 — Availability Hooks

| Field | Value |
|---|---|
| Component ID | FE-C242 |
| Component Name | Availability Hooks |
| Group ID | FE-G085 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/integration/state/availability.hooks.js` |
| Responsibility | توفير نتائج الإتاحة لمكونات React في `Presentation` و`Foundation`. |
| Responsibility Boundaries | تجنب إعادة حساب الاعتماديات في كل Render (§28.2 L2897). |
| Internal Coverage | React hooks لقراءة الإتاحة. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2216) |
| Architecture Status | Partially Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G086 — Module Definition & Public Interface (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C243 | Module Definition / module.js | Module Template | Approved | Medium | Standard Technical Design | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2387) |
| FE-C244 | Public Interface / index.js | Module Template | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2431) |

#### FE-C243 — Module Definition / module.js

| Field | Value |
|---|---|
| Component ID | FE-C243 |
| Component Name | Module Definition / module.js |
| Group ID | FE-G086 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/module.js` |
| Responsibility | تعريف الموديول الكامل للتسجيل داخل `Module Manager`. |
| Responsibility Boundaries | يحتوي التعريف والـ lifecycle hooks دون تنفيذ بزنس الصفحات. |
| Internal Coverage | الخصائص الـ 11 في §23.1: `id`, `name`, `version`, `platformVersion`, `routes`, `navigation`, `capabilities`, `dependencies`, `permissions`, `settings`, `lifecycle`؛ ويشمل القالب أيضًا مجلدات `tests/{unit,integration,components,dependencies,e2e}/` (§15.1 L1792–1797). |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2387) |
| Architecture Status | Approved |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |

#### FE-C244 — Public Interface / index.js

| Field | Value |
|---|---|
| Component ID | FE-C244 |
| Component Name | Public Interface / index.js |
| Group ID | FE-G086 |
| Component Type | Module Template |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/index.js` |
| Responsibility | بوابة الوصول العامة للموديول والأقسام التي تعيد تصدير الوظائف المسموح باستخدامها فقط. |
| Responsibility Boundaries | لا ينفذ العمليات ولا يحتوي بزنس لوجيك؛ التواصل بين الموديولات يتم عبر `Integration` وليس باستيراد العمليات الداخلية (§23.2 L2448–2450). |
| Internal Coverage | إعادة تصدير الواجهة العامة المسموح بها. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2431) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G087 — Module Configuration (5)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C245 | Settings | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2375) |
| FE-C246 | Defaults | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2376) |
| FE-C247 | Permissions | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2377) |
| FE-C248 | Constants | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2378) |
| FE-C249 | Localization | Configuration | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2379) |

#### FE-C245 — Settings

| Field | Value |
|---|---|
| Component ID | FE-C245 |
| Component Name | Settings |
| Group ID | FE-G087 |
| Component Type | Configuration |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/config/settings.js` |
| Responsibility | تعريف إعدادات الموديول القابلة للتغيير. |
| Responsibility Boundaries | خاصة بالموديول لا بإعدادات Core العامة (§22 L2381). |
| Internal Coverage | Module-specific settings schema/values. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2375) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C246 — Defaults

| Field | Value |
|---|---|
| Component ID | FE-C246 |
| Component Name | Defaults |
| Group ID | FE-G087 |
| Component Type | Configuration |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/config/defaults.js` |
| Responsibility | تعريف القيم الافتراضية للموديول. |
| Responsibility Boundaries | خاصة بالموديول. |
| Internal Coverage | Default module configuration values. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2376) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C247 — Permissions

| Field | Value |
|---|---|
| Component ID | FE-C247 |
| Component Name | Permissions |
| Group ID | FE-G087 |
| Component Type | Configuration |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/config/permissions.js` |
| Responsibility | تعريف مفاتيح الصلاحيات الخاصة بالموديول. |
| Responsibility Boundaries | تغذي فحص الواجهة فقط؛ التحقق الأمني الحقيقي يتم في الباك إند (§28.3). |
| Internal Coverage | Module permission keys. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2377) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C248 — Constants

| Field | Value |
|---|---|
| Component ID | FE-C248 |
| Component Name | Constants |
| Group ID | FE-G087 |
| Component Type | Configuration |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/config/constants.js` |
| Responsibility | تعريف الثوابت الخاصة بطبيعة الموديول التجاري. |
| Responsibility Boundaries | خاصة بالموديول لا بالثوابت العامة. |
| Internal Coverage | Domain constants. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2378) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

#### FE-C249 — Localization

| Field | Value |
|---|---|
| Component ID | FE-C249 |
| Component Name | Localization |
| Group ID | FE-G087 |
| Component Type | Configuration |
| Architecture Section | §15–§23 Universal Standard Module |
| Architecture Path | `src/modules/<module-name>/config/localization.js` |
| Responsibility | تعريف النصوص والترجمات الخاصة بالموديول (مع `config/index.js`). |
| Responsibility Boundaries | تتكامل مع `Core Localization Service` (`FE-C028`). |
| Internal Coverage | Module translation keys & `config/index.js`. |
| Source Reference | # Frontend Architecture — Master.txt — §15–§23 (Universal Standard Module), L1741–L2451 (ref L2379) |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G088 — Module Generation & Templates (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C250 | Module Generator / create-module.js | Design Unit | Approved | Low | Standard Technical Design | # Frontend Architecture — Master.txt — §2.1–2.2, §29.2 (Module Generator), L104, L131, L2928–L2945 |
| FE-C251 | Standard Module Template | Design Unit | Approved | Low | Basic Specification | # Frontend Architecture — Master.txt — §2.1–2.2, §29.2, L104, L132, L2934–L2936 |

#### FE-C250 — Module Generator / create-module.js

| Field | Value |
|---|---|
| Component ID | FE-C250 |
| Component Name | Module Generator / create-module.js |
| Group ID | FE-G088 |
| Component Type | Design Unit |
| Architecture Section | §29 Development & Build (§29.2 Module Generator) |
| Architecture Path | `scripts/create-module.js` |
| Responsibility | أداة سطر أوامر (`npm run create:module <name>`) لإنشاء الهيكل القياسي الكامل لأي موديول جديد تلقائيًا من القالب. |
| Responsibility Boundaries | تنشئ الهيكل والملفات التعريفية وقوالب الاعتماديات والاختبارات، والمطور يضيف المحتوى التجاري (§29.2 L2944). |
| Internal Coverage | CLI generator reads `templates/standard-module/` (`FE-C251`). |
| Source Reference | # Frontend Architecture — Master.txt — §2.1–2.2, §29.2 (Module Generator), L104, L131, L2928–L2945 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |

#### FE-C251 — Standard Module Template

| Field | Value |
|---|---|
| Component ID | FE-C251 |
| Component Name | Standard Module Template |
| Group ID | FE-G088 |
| Component Type | Design Unit |
| Architecture Section | §29 Development & Build (§29.2) |
| Architecture Path | `templates/standard-module/` |
| Responsibility | مجلد القوالب القياسية الذي يعتمد عليه `create-module.js` لتوليد الموديولات الجديدة وفق بنية الطبقات الخمس. |
| Responsibility Boundaries | قالب تطوير تنظيمي؛ لا يُدرج ضمن حزمة التشغيل الإنتاجية. |
| Internal Coverage | قالب ملفات ومجلدات `FE-C220`–`FE-C249` و`tests/` الخمسة. |
| Source Reference | # Frontend Architecture — Master.txt — §2.1–2.2, §29.2, L104, L132, L2934–L2936 |
| Architecture Status | Approved |
| Design Complexity | Low |
| Required Design Level | Basic Specification |

### FE-G089 — Build & Testing (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C252 | Build & Deployment Strategy | Design Unit | Partially Approved | High | Standard Technical Design | # Frontend Architecture — Master.txt — §2.1–2.2, §29.1, §29.3–29.5, §37.1, L101–L118, L2909–L2927, L2946–L2992, L3781, L3783 |
| FE-C253 | Testing Architecture | Testing Unit | Approved | High | Standard Technical Design | # Frontend Architecture — Master.txt — §2.1–2.2, §15.1, §30.1–30.2, §33, L102, L1792–L1797, L2993–L3045, L3505 |

#### FE-C252 — Build & Deployment Strategy

| Field | Value |
|---|---|
| Component ID | FE-C252 |
| Component Name | Build & Deployment Strategy |
| Group ID | FE-G089 |
| Component Type | Design Unit |
| Architecture Section | §02 Project Structure, §29 Development & Build (§29.1, §29.3–29.5), §37.1 |
| Architecture Path | ملفات الجذر: `package.json`, `vite.config.js`, `eslint.config.js`, `vitest.config.js`, `jsconfig.json`, `.prettierrc`, `index.html`, `.env.example`, `.env.development`, `.env.production`, `.gitignore`, `README.md`, `public/` |
| Responsibility | تحديد استراتيجية البناء والنشر (تطبيق Frontend واحد مع Code Splitting وLazy Loading دون Micro Frontends أو Module Federation في V1) ومعايير الاستيراد وقواعد الاعتماديات الـ 20 والتقنيات المقترحة. |
| Responsibility Boundaries | التقنيات المقترحة في §29.1 (JavaScript, React, JSX, Vite, React Router, TanStack Query, JSDoc, ESLint, Prettier, Vitest, RTL, Playwright) مذكورة كمقترحات وتنتظر الاعتماد النهائي وحسم JS vs TS (§37.1 L3781, L3783)؛ إضافة موديول جديد خارج الحزمة قد يتطلب إعادة بناء ونشر (§29.5 L2991). |
| Internal Coverage | قواعد الاستيراد القياسية (`@shared/components`, `@infrastructure/api-engine`, `../operations` §29.3)؛ مصفوفة Dependency Rules ذات الـ 20 قاعدة المفروضة بـ ESLint (§29.4 L2958–2982)؛ استبعاد Micro Frontends/Module Federation (§29.5). |
| Source Reference | # Frontend Architecture — Master.txt — §2.1–2.2, §29.1, §29.3–29.5, §37.1, L101–L118, L2909–L2927, L2946–L2992, L3781, L3783 |
| Architecture Status | Partially Approved |
| Design Complexity | High |
| Required Design Level | Standard Technical Design |

#### FE-C253 — Testing Architecture

| Field | Value |
|---|---|
| Component ID | FE-C253 |
| Component Name | Testing Architecture |
| Group ID | FE-G089 |
| Component Type | Testing Unit |
| Architecture Section | §30 Testing Architecture (§30.1–30.2) |
| Architecture Path | `tests/{unit,integration,components,dependencies,end-to-end,performance}/` و`src/modules/<module-name>/tests/{unit,integration,components,dependencies,e2e}/` و`src/infrastructure/api-engine/tests/` |
| Responsibility | تحديد بنية الاختبارات الستة العامة والخمسة على مستوى الموديول وتغطية الأنظمة الـ 15 وسيناريوهات الموديولات والاعتماديات الـ 12. |
| Responsibility Boundaries | تختبر التوافر والاعتماد الدائري واستبدال الموديولات ومنع تنفيذ Feature غير متاحة حتى لو تم تجاوز الواجهة (§30.2 L3043)؛ استخدام Vitest/RTL/Playwright مقترح (§29.1). |
| Internal Coverage | كتالوج §30.1 (15 نظامًا مختبرًا)؛ السيناريوهات الـ 12 الأساسية في §30.2 (وجود الاعتماديات، غياب اعتماد وظيفة، غياب اعتماد أساسي، إزالة/إضافة موديول، استبدال متوافق/غير متوافق، اعتماد دائري، فقدان صلاحية، تعطيل إعداد، محاولة تنفيذ Feature غير متاحة، تغير الإتاحة أثناء التشغيل). |
| Source Reference | # Frontend Architecture — Master.txt — §2.1–2.2, §15.1, §30.1–30.2, §33, L102, L1792–L1797, L2993–L3045, L3505 |
| Architecture Status | Approved |
| Design Complexity | High |
| Required Design Level | Standard Technical Design |

### FE-G090 — Deferred V2 (2)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C254 | Stale Response Manager (V2) | Deferred Item | Deferred to V2 | N/A — Reference Only | Reference Only | # Frontend Architecture — Master.txt — §25.11, §36, L2787, L2790, L3684 |
| FE-C255 | Request Policy Manager (V2) | Deferred Item | Deferred to V2 | N/A — Reference Only | Reference Only | # Frontend Architecture — Master.txt — §25.11, §36, L2788–L2790, L3685 |

#### FE-C254 — Stale Response Manager (V2)

| Field | Value |
|---|---|
| Component ID | FE-C254 |
| Component Name | Stale Response Manager (V2) |
| Group ID | FE-G090 |
| Component Type | Deferred Item |
| Architecture Section | §25.11 الوظائف المؤجلة إلى V2, §36 النطاق المؤجل |
| Architecture Path | `Unspecified in Architecture` (مؤجل إلى V2 خارج V1) |
| Responsibility | وظيفة مقترحة لإدارة الاستجابات المتقادمة (Stale Responses) في Frontend API Engine. |
| Responsibility Boundaries | مؤجلة صراحة إلى V2 ولا تُضاف كمحرك مستقل ضمن V1 (§25.11 L2787–2790, §36 L3684). |
| Internal Coverage | مؤجل إلى V2 — لا يُنفذ في V1. |
| Source Reference | # Frontend Architecture — Master.txt — §25.11, §36, L2787, L2790, L3684 |
| Architecture Status | Deferred to V2 |
| Design Complexity | N/A — Reference Only |
| Required Design Level | Reference Only |

#### FE-C255 — Request Policy Manager (V2)

| Field | Value |
|---|---|
| Component ID | FE-C255 |
| Component Name | Request Policy Manager (V2) |
| Group ID | FE-G090 |
| Component Type | Deferred Item |
| Architecture Section | §25.11 الوظائف المؤجلة إلى V2, §36 النطاق المؤجل |
| Architecture Path | `Unspecified in Architecture` (مؤجل إلى V2 خارج V1) |
| Responsibility | وظيفة مقترحة لإدارة سياسات الطلبات كمحرك مستقل في Frontend API Engine. |
| Responsibility Boundaries | مؤجلة صراحة إلى V2 ولا تُضاف كمحرك مستقل ضمن V1 (الإعدادات الأساسية للسياسات ضمن المكونات المعتمدة تبقى في V1 §25.11 L2788–2790, §36 L3685). |
| Internal Coverage | مؤجل إلى V2 — لا يُنفذ في V1. |
| Source Reference | # Frontend Architecture — Master.txt — §25.11, §36, L2788–L2790, L3685 |
| Architecture Status | Deferred to V2 |
| Design Complexity | N/A — Reference Only |
| Required Design Level | Reference Only |

### FE-G091 — Unresolved Admission Controller (1)

| Component ID | Component Name | Component Type | Architecture Status | Design Complexity | Required Design Level | Source Reference |
|---|---|---|---|---|---|---|
| FE-C256 | Independent Admission Controller (unresolved; not additional count) | Pending Decision | Unresolved | N/A — Pending Decision | Pending Decision | # Frontend Architecture — Master.txt — §25.5, §37.1, L2655, L3780 |

#### FE-C256 — Independent Admission Controller (unresolved; not additional count)

| Field | Value |
|---|---|
| Component ID | FE-C256 |
| Component Name | Independent Admission Controller (unresolved; not additional count) |
| Group ID | FE-G091 |
| Component Type | Pending Decision |
| Architecture Section | §25.5 (#27 note), §37.1 (API Engine Admission) |
| Architecture Path | `Unspecified in Architecture` (يتقاطع مع `request/pipeline/request-admission` `FE-C061`) |
| Responsibility | اقتراح بفصل `Admission Controller` كمكون وظيفي مستقل في Frontend API Engine بدل إبقائه ضمن تنسيق المسار الحالي. |
| Responsibility Boundaries | غير معتمد كمكون رقم 28؛ يبقى مقترحًا معلقًا للحسم حتى تثبيت العقد والمسؤوليات (§25.5 L2655, §37.1 L3780). |
| Internal Coverage | قرار معلق: فصل `Admission Controller` كمكون مستقل أم بقاؤه جزءًا من التنسيق الحالي (`FE-C061`). |
| Source Reference | # Frontend Architecture — Master.txt — §25.5, §37.1, L2655, L3780 |
| Architecture Status | Unresolved |
| Design Complexity | N/A — Pending Decision |
| Required Design Level | Pending Decision |

## 7. Cross-System Integration & Coverage Reference

### 7.1 Frontend ↔ Backend Integration Reference Matrix
| Integration Point | Frontend Components & Refs | Backend Counterpart & Refs | Documentation Status / Cross-Doc Gap |
|---|---|---|---|
| Authentication | `FE-C022`, `FE-C030` (FE §6, §25.3, §28) | `BE-C018`, `BE-C068`, `BE-C113` (BE §7.4, §14 #2, §21) | Covered on both sides; Backend Auth Provider & expanded auth context remain `Unresolved` (BE §14 #2). |
| Authorization | `FE-C023`, `FE-C019` (FE §6, §21, §28.3) | `BE-C019`, `BE-C069`, `BE-C114` (BE §7.4, §9, §14 #2, §21) | FE handles UX visibility only (`§21.6`, `§28.3`); BE enforces route & record/tenant authz. BE Provider `Unresolved`. |
| Token Management | `FE-C051` Token Manager, `FE-C094` Token Data (FE §25.5, §25.7) | `BE-C018`, `BE-C068` (BE §7.2, §9 — tokens not stored in Registry) | Gap: FE explicitly defines Token Manager (`FE-C051`); BE does not specify token issuance/format details (`Unspecified in Architecture`). |
| Token Refresh | `FE-C051` (`إدارة رموز المصادقة وتجديدها وفق العقد` FE §25.5 L2649) | `Unspecified in Architecture` | Cross-Doc Gap: Mentioned as a contract responsibility in FE §25.5; refresh endpoint/flow is `Unspecified in Architecture` in BE. |
| Request Contracts | `FE-C029`, `FE-C066`, `FE-C070`–`FE-C073` (FE §25.3, §25.6–25.7) | `BE-C015`, `BE-C016`, `BE-C065`, `BE-C070`, `BE-C072` (BE §7.3, §14 #1, §21) | Mutual coverage; shared wire request contract & schemas pending (FE §37.1, BE §14 #1). |
| Response Contracts | `FE-C040`, `FE-C042`, `FE-C077`–`FE-C082` (FE §25.4, §25.7) | `BE-C028`, `BE-C032`, `BE-C066` (BE §7.3, §14 #4, §20.6, §21) | Mutual coverage; final envelope/wire contract pending alignment (FE §37.1, BE §14 #1/#4). |
| Error Contracts | `FE-C027`, `FE-C041`, `FE-C081`, `FE-C209` (FE §6, §14.1, §25.4, §28.1) | `BE-C029`, `BE-C067` (BE §7.5, §8, §16.5, §21) | Mutual coverage; shared error taxonomy pending (FE §37.1, BE §8/§21). |
| Pagination | `FE-C155`, `FE-C183`, `FE-C204`, `FE-C206` (FE §11.02, §12.30, §14.1) | `BE-C030` (`metadata/pagination عامة` BE §7.5 L337) | Gap: FE defines Pagination Types & Contract (`FE-C204`, `FE-C206`); BE only mentions generic response pagination in `Response Processor` (`BE-C030`). |
| Sorting | `FE-C155`, `FE-C183`, `FE-C207` (FE §11.02, §12.30, §14.1) | `Unspecified in Architecture` | Cross-Doc Gap: FE defines `Sorting` contract (`FE-C207`) & UI sorting props; BE has no explicit sorting query contract. |
| Filtering | `FE-C155`, `FE-C164`, `FE-C183`, `FE-C208` (FE §11.02, §11.11, §14.1) | `Unspecified in Architecture` | Cross-Doc Gap: FE defines `Filtering` contract (`FE-C208`) & `Filter` component; BE has no explicit filtering query contract. |
| Capabilities API | `FE-C013`–`FE-C021`, `FE-C240`–`FE-C242` (FE §4, §20.6, §37.1) | `BE-C110` (`GET /system/capabilities` BE §9 L385, §14 #8) | Cross-Doc Gap: BE explicitly proposes `GET /system/capabilities`; FE references backend availability sync in §37.1 without naming endpoint (`Unspecified in Architecture` in FE). |
| Availability Snapshot | `FE-C019`, `FE-C020`, `FE-C240`–`FE-C242` (FE §4.5, §20.6) | `BE-C010`, `BE-C011`, `BE-C100`, `BE-C109`, `BE-C110` (BE §4.1, §5.5, §9) | Mutual concept; FE example shows `{ moduleId, status, capabilities, features }`, BE shows `{ revision, modules, capabilities }` & `available/missing/reasons`. Pending unified sync contract. |
| Availability Revision | `Unspecified in Architecture` (FE §20.6 omits `revision`) | `BE-C010`, `BE-C109`, `BE-C110` (BE §4.1 L144, §9 L385) | Cross-Doc Gap: BE includes `revision` for snapshot & refetch; FE document does not mention `revision`. |
| FEATURE_UNAVAILABLE | `Unspecified in Architecture` (FE §21/§30.2 handle unavailable locally) | `BE-C026`, `BE-C029`, `BE-C108` (BE §7.5 L336, §8 L378) | Cross-Doc Gap: BE explicitly defines `FEATURE_UNAVAILABLE`; FE does not reference this error code explicitly. |
| Realtime Transport | `FE-C108`–`FE-C113` (FE §27 Realtime Infrastructure) | `Unspecified in Architecture` (not in BE V1 architecture) | Cross-Doc Gap: FE defines Realtime Infrastructure (`§27`) without transport protocol; BE has no Realtime counterpart in V1. |

### 7.2 Merged UI Elements & Excluded V1 Complexity (§13.3 & §36)
| Item | Architectural Decision in Source | Mapped Target | Reference |
|---|---|---|---|
| DocumentViewer | جزء مدمج داخل مكون `File` (ليس مكونًا مستقلًا) | `FE-C165` (`File`) | §11.12 L1161, §13.3 L1636 |
| Planner | جزء مدمج داخل مكون `Scheduler` (ليس مكونًا مستقلًا) | `FE-C180` (`Scheduler`) | §12.27 L1437, §13.3 L1637 |
| Comparison | تركيب من `Table` و`Layout` (ليس مكونًا مستقلًا) | `FE-C155` + `FE-C160` | §13.3 L1638 |
| Command / Command Palette | جزء مدمج داخل مكون `Search` (ليس مكونًا مستقلًا) | `FE-C186` (`Search`) | §12.33 L1557, §13.3 L1639 |
| Micro Frontends / Module Federation / Independent Module Deployment | غير مطلوبة / مؤجلة في V1 | `FE-C252` (مستبعدة من V1) | §29.5 L2989, §36 L3675–3677 |
| Extension Manager / External Plugin Engine / Complex Event Bus / Full Low-Code Builder | خارج النطاق الحالي لـ V1 | غير مُدرج في V1 | §36 L3678–3681 |
| Full Excel Engine / Workflow Execution Engine | غير مطلوبين داخل Shared Components | حدود `FE-C182` و`FE-C185` | §36 L3682–3683 |

## 8. Pending Decisions Register

| Decision ID | Decision Title | Source Reference | Related Component IDs | Current Status | Original Unresolved Description |
|---|---|---|---|---|---|
| FE-PD-01 | Component Contracts Stabilization | # Frontend Architecture — Master.txt — §37.1 | `FE-C154`–`FE-C186`, `FE-C149` | Unresolved | تثبيت الخصائص وأنواعها والقيم الافتراضية لكل مكون من الـ 33 في المكتبة. |
| FE-PD-02 | Advanced Components L2/L3 Approval | # Frontend Architecture — Master.txt — §11 (L949), §12, §37.1 | `FE-C179`–`FE-C186` | Unresolved | اعتماد مجموعات Level 2 وخصائص Level 3 المقترحة للمكونات الثمانية المتقدمة (`Stepper`, `Scheduler`, `Gantt`, `Spreadsheet`, `DataView`, `Dashboard`, `Diagram`, `Search`). |
| FE-PD-03 | Dependency Registration Mechanism | # Frontend Architecture — Master.txt — §21.6 (L2355), §37.1 | `FE-C014`, `FE-C016`, `FE-C152`, `FE-C238` | Unresolved | تحديد طريقة تسجيل اعتماديات العناصر (`dependsOn`) المكتوبة داخل استخدام Components قبل تحميل الواجهات أو عبر آلية تسجيل ديناميكية واضحة. |
| FE-PD-04 | Capability Compatibility & Replacement Versioning | # Frontend Architecture — Master.txt — §4.6, §20.4, §37.1 | `FE-C015`, `FE-C234`, `FE-C235` | Unresolved | تثبيت آلية توافق الإصدارات والعقود والموديولات البديلة عند الاستبدال. |
| FE-PD-05 | Availability Updates & Active Operations Handling | # Frontend Architecture — Master.txt — §4.6, §30.2, §37.1 | `FE-C019`, `FE-C020`, `FE-C240`–`FE-C242` | Unresolved | تحديد عقود تحديث نتائج الإتاحة أثناء التشغيل وكيفية التعامل مع العمليات النشطة. |
| FE-PD-06 | API Engine Admission Controller Separation | # Frontend Architecture — Master.txt — §25.5 (L2655), §37.1 | `FE-C061`, `FE-C256` | Unresolved | حسم هل `Admission Controller` مكون وظيفي مستقل (#28) أم جزء من التنسيق الحالي (`Request Admission` ضمن الـ 27 المعتمدة). |
| FE-PD-07 | JavaScript vs TypeScript Unification | # Frontend Architecture — Master.txt — §29.1, §37.1 (L3781) | `FE-C029`–`FE-C101`, `FE-C252` | Unresolved | الفرونت العام مصمم بـ JavaScript وJSX (مع JSDoc)، بينما وثيقة المحرك السابقة تستخدم TypeScript؛ يلزم توحيد القرار أو اعتماد المحرك كجزء TypeScript مستقل. |
| FE-PD-08 | Frontend & Backend Shared Contracts & Capability Synchronization | # Frontend Architecture — Master.txt — §37.1 (L3782); BE §9, §14 #8 | `FE-C019`, `FE-C040`, `FE-C051`, `FE-C066`, `FE-C204`, `FE-C206`–`FE-C209`, `FE-C240` | Unresolved | تثبيت العقود المشتركة بين الطرفين (Request/Response/Error, Pagination/Sorting/Filtering, Token Refresh, ومزامنة إتاحة الموديولات والـ `revision` و`FEATURE_UNAVAILABLE`). |
| FE-PD-09 | Technology Selection Approval | # Frontend Architecture — Master.txt — §29.1 (L2926), §37.1 | `FE-C004`, `FE-C231`, `FE-C252`, `FE-C253` | Unresolved | الاعتماد الرسمي للمكتبات التنفيذية المقترحة (React, Vite, React Router, TanStack Query, JSDoc, ESLint, Prettier, Vitest, RTL, Playwright). |
| FE-PD-10 | Implementation Plan & Sprint Breakdown | # Frontend Architecture — Master.txt — §37.1, الخلاصة (L3816) | `FE-C001`–`FE-C253` | Unresolved | تحديد ترتيب التنفيذ والسبرنتات ومعايير اكتمال كل مكون بعد اعتماد الكتالوج (تُحدد بعد خريطة الاعتماديات). |
| FE-PD-11 | Realtime Transport Protocol & Backend Counterpart | # Frontend Architecture — Master.txt — §27; BE Report (absent) | `FE-C108`–`FE-C113` | Unresolved | بروتوكول الاتصال اللحظي، آلية إعادة الاتصال، شكل الرسائل، وغياب توثيق مقابل في الباك إند (`Unspecified in Architecture`). |

## 9. Deferred Items Register

### 9.1 Deferred V2 Engine Features (`FE-G090`)
| Item ID | Name | Group ID | Architecture Status | Deferred Scope / Condition in Source | Source Reference |
|---|---|---|---|---|---|
| FE-C254 | Stale Response Manager (V2) | FE-G090 | Deferred to V2 | وظيفة مقترحة لإدارة الاستجابات المتقادمة (Stale Responses) في Frontend API Engine. (مؤجلة صراحة إلى V2 ولا تُضاف كمحرك مستقل ضمن V1 (§25.11 L2787–2790, §36 L3684).) | # Frontend Architecture — Master.txt — §25.11, §36, L2787, L2790, L3684 |
| FE-C255 | Request Policy Manager (V2) | FE-G090 | Deferred to V2 | وظيفة مقترحة لإدارة سياسات الطلبات كمحرك مستقل في Frontend API Engine. (مؤجلة صراحة إلى V2 ولا تُضاف كمحرك مستقل ضمن V1 (الإعدادات الأساسية للسياسات ضمن المكونات المعتمدة تبقى في V1 §25.11 L2788–2790, §36 L3685).) | # Frontend Architecture — Master.txt — §25.11, §36, L2788–L2790, L3685 |

### 9.2 Pending Decision Separated from V1 Count (`FE-G091`)
- `FE-C256` (`Independent Admission Controller`): ليس مؤجلًا إلى V2 وإنما قرار معلق (`Unresolved` / `Pending Decision`) غير معتمد كمكون رقم 28 في V1 (`§25.5 L2655`, `§37.1 L3780`).

## 10. Traceability Results

### 10.1 Forward Traceability (Source Sections → Inventory IDs)
| Source Section | Source Subject | Mapped Inventory IDs | Match Status |
|---|---|---|---|
| §01–§02 | الأهداف والهيكل الرئيسي للمشروع | `FE-C001`–`FE-C003`, `FE-C250`–`FE-C253` | Fully Covered |
| §03–§06 & §31 | Core, Module Manager (9), Shell (5), Services (7), Lifecycle | `FE-C001`–`FE-C028` | Fully Covered (with §37.1 pending items marked) |
| §07–§08 | Shared Identifier (23 قسمًا + 5 Runtime) | `FE-C115`–`FE-C142` | Fully Covered |
| §09 | Shared Foundation (11 قسمًا + دوال resolve* + Merge Rules) | `FE-C143`–`FE-C153` | Fully Covered |
| §10–§13 | Shared UI Components (25 + 8 متقدمة + Composition + Merged) | `FE-C154`–`FE-C186` | Fully Covered (25 Approved, 8 Partially Approved L2/L3) |
| §14 | Shared General Resources (Hooks, Utils, Types, Contracts, Constants, Styles, Assets) | `FE-C187`–`FE-C219` | Fully Covered |
| §15–§23 | Universal Standard Module (5 طبقات + Config + Definition + Index) | `FE-C220`–`FE-C249` | Fully Covered |
| §24–§25 | Frontend API Engine (27 مكونًا + Composition/Pipelines + 4 Interfaces + 32 Data + V2 + Admission) | `FE-C029`–`FE-C101`, `FE-C114`, `FE-C254`–`FE-C256` | Fully Covered |
| §26–§27 | Storage & Realtime Infrastructure | `FE-C102`–`FE-C113` | Partially Covered (Realtime protocol & BE counterpart `Unspecified in Architecture`) |
| §28 | Cross-Cutting Concerns | مغطاة داخل `FE-C022`–`FE-C028`, `FE-C041`, `FE-C045`, `FE-C051`, `FE-C155`/`FE-C180`/`FE-C182` | Fully Covered |
| §29–§30 | Development, Build, Generator, Dependency Matrix, Testing | `FE-C250`–`FE-C253` | Fully Covered |
| §32–§37 | المخطط المجمع، المبادئ الـ 27، المستبعدات، والقرارات المعلقة الـ 10 | الأقسام 4، 7.2، 8، 9، 10 | Fully Covered |

### 10.2 Backward Traceability Summary (Inventory IDs → Source)
| Classification Category | Count | Details |
|---|---:|---|
| Fully Covered | 222 | عناصر معتمدة أو مؤجلة بوضوح ومطابقة بالكامل في الوثيقة الأصلية (`Approved`: 220، `Deferred to V2`: 2). |
| Partially Covered / Unresolved in Source | 34 | عناصر تحوي بنودًا مقترحة أو غير محسومة في المصدر (`Partially Approved`: 33، `Unresolved`: 1). |
| Missing from Inventory | 0 | لا توجد مكونات أو أنظمة معتمدة في المصدر مفقودة من الحصر. |
| Duplicate | 0 | `Gateway Lifecycle Manager` (`FE-C055`) محسوب مرة واحدة؛ صفر تكرارات في المعرفات أو المجموعات. |
| Unsupported by Architecture | 0 | صفر عناصر مخترعة أو مضافة من خارج الوثيقة المرجعية؛ الأشكال الـ 32 (`FE-C070`–`FE-C101`) موثقة بأسمائها فقط دون اختراع حقول. |
| Incorrectly Classified | 0 | تم تصحيح التصنيفات العربية الأولية إلى التصنيف القياسي ذي الـ 15 نوعًا. |

## 11. Validation Results

- **Source Document Non-Modification Check:** SHA-256 verified identical before and after inventory update (`# Frontend Architecture — Master.txt`).
- **Unique IDs Check:** 256/256 (`FE-C001`..`FE-C256`), 0 duplicates, 0 gaps.
- **Groups Integrity Check:** 91/91 (`FE-G001`..`FE-G091`), max group size = 6 (`FE-G029`, `FE-G041`, `FE-G042`, `FE-G043`), 0 duplicate items across groups, Index counts == Group header counts == Item block counts.
- **13-Field Schema Completeness:** 256/256 items contain all 13 required fields; fields absent in source explicitly marked `Unspecified in Architecture`.
- **Verbatim UI L2/L3 Parity Check:** All 33 UI components (`FE-C154`–`FE-C186`) verified dynamically against `# Frontend Architecture — Master.txt` (L951–L1560) with 100% L2/L3 property accuracy; 25 `Approved`, 8 advanced `Partially Approved`; `DocumentViewer`, `Planner`, `Comparison`, `Command` verified non-independent.
- **Engine & Boundary Validation:** 27 V1 API Engine components + 4 interfaces + 32 data shapes verified; `FE-C254`–`FE-C255` preserved as `Deferred to V2`; `FE-C256` preserved as `Unresolved` / `Pending Decision` (not 28th component).
- **Limitation Noted:** `Technical_Inventory_V1.md` (pre-grouping inventory) is not present in the workspace, so validation was conducted directly against `# Frontend Architecture — Master.txt` and the prior `Frontend_Technical_Inventory_Grouped_V1.md`.

## 12. Change Log

| Change ID | Affected IDs | Change Type | Reason & Justification | Source Reference |
|---|---|---|---|---|
| FE-CHG-01 | `FE-C001`–`FE-C256` | Schema Enrichment | استكمال الحقول الـ 13 لكل عنصر (المسار، المسؤولية، الحدود، التغطية الداخلية، المرجع بالأسطر، حالة الاعتماد، والتصنيف التنظيمي للتعقيد ومستوى التصميم). | `# Frontend Architecture — Master.txt` §1–§37 |
| FE-CHG-02 | `FE-C001`–`FE-C256` | Type Standardization | توحيد التصنيفات العربية الثمانية السابقة إلى التصنيف القياسي (Composition Unit, Design Unit, Functional Component, UI Component, Interface, Data Structure, Contract, Configuration, Utility, Hook, Module Template, Organizational File, Testing Unit, Deferred Item, Pending Decision) دون تغيير الأسماء أو المعرفات. | `# Frontend Architecture — Master.txt` §1–§37 |
| FE-CHG-03 | `FE-C154`–`FE-C186` | Verbatim L2/L3 Extraction & Status Split | استخراج خصائص L1/L2/L3 حرفيًا من المصدر لكل المكونات الـ 33، وضبط حالة الـ 25 الأساسية كـ `Approved` والـ 8 المتقدمة (`FE-C179`–`FE-C186`) كـ `Partially Approved` وفق تنصيص §11 و§37.1. | `# Frontend Architecture — Master.txt` §11–§13, §37.1 |
| FE-CHG-04 | `FE-C070`–`FE-C101` | Zero-Fabrication Guard | توثيق أسماء الـ 32 Data Shape كاملةً من §25.7 مع التصريح بأن حقولها الداخلية `Unspecified in Architecture` دون اختراع schemas. | `# Frontend Architecture — Master.txt` §25.7 |
| FE-CHG-05 | `FE-C108`–`FE-C113`, `FE-C206`–`FE-C209`, `FE-C014`–`FE-C020`, `FE-C235`–`FE-C242`, `FE-C252` | Status & Gap Alignment | عكس القرارات المعلقة في §37.1 وفجوات التكامل مع الباك إند (Realtime protocol, FE/BE contracts, dynamic registration, compatibility versioning) كـ `Partially Approved`. | `# Frontend Architecture — Master.txt` §21.6, §27, §29.1, §37.1 |
| FE-CHG-06 | `FE-C254`–`FE-C256` (`FE-G090`–`FE-G091`) | Deferred & Pending Separation | تثبيت `FE-C254`–`FE-C255` كـ `Deferred to V2` (`Reference Only`) و`FE-C256` كـ `Pending Decision` (`Unresolved`) دون اعتماده مكونًا #28. | `# Frontend Architecture — Master.txt` §25.5, §25.11, §36–§37 |
| FE-CHG-07 | `FE-G050`, `FE-G057`, `FE-G059`, `FE-G060` & All | Group Audit & Registers | إضافة تقييم المجموعات الأربع، مصفوفة التكامل مع الباك، جدول المدمجات والمستبعدات، سجل القرارات الـ 10+1، سجل المؤجلات، التتبع الثنائي، ونتائج التحقق. | `# Frontend Architecture — Master.txt` §11–§13, §25–§37 |
