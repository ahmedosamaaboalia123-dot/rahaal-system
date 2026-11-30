# G04 — Backend Core Configuration — Technical Design

## 01. Document Information

| Field | Value |
|---|---|
| **Title** | Backend Core Configuration — Technical Design |
| **Project** | Rahaal System — Reusable ERP Architecture |
| **Repository** | `rahaal-system` (`https://github.com/ahmedosamaaboalia123-dot/rahaal-system`) |
| **Group ID** | `G04` |
| **Version** | `1.2` *(Revision 1.2: تصحيحات `R05`–`R10` — إضافة مرحلة تحضير المدخلات الآمنة `prepareConfigurationInput` عبر واصفات الخصائص، إكمال مدخلات `validateCrossFieldRules`، ضمان ملكية مصفوفة الموديولات عند التجميد، إزالة علامات `!` عبر `assembleValidatedConfig`، وتحصين حدود `OperationResult`)* |
| **Project Stage** | Technical Design (`Stage 02 — In Progress`) |
| **Status** | `Draft — Pending Owner Review` |
| **Primary Architecture** | [Final_Backend_Architecture_Report_Updated.md](../backend-structure-plan/Final_Backend_Architecture_Report_Updated.md) |
| **Engineering Standards** | [G01 — Technology & Engineering Standards](./G01_Technology_And_Engineering_Standards.md) *(Version `1.1` — `Draft — Pending Owner Approval`)* |
| **Development Conventions** | [G02 — Project Structure & Development Conventions](./G02_Project_Structure_And_Development_Conventions.md) *(Version `1.1` — `Draft — Pending Owner Approval`)* |
| **Shared Resources Design** | [G03 — Backend Shared Resources](./G03_Backend_Shared_Resources.md) *(Version `1.2` — `Draft — Pending Owner Review`, `Not Implemented`)* |
| **Supporting Historical Reference** | [Backend_Technical_Inventory_Grouped_V1_Renumbered.md](../backend-structure-plan/Backend_Technical_Inventory_Grouped_V1_Renumbered.md) (`BE-C003`, `BE-C038`) |
| **Target Source Directory** | `src/core/config/` |
| **Primary Consumer** | `G09` — Application Bootstrap (`src/core/bootstrap.ts`) |
| **Downstream Scope Consumers** | `G05` (Database Infrastructure), `G07` (Module Manager), `G08` (Backend API Engine) |
| **Implementation Status** | `Not Implemented` |

> **تنويه تنفيذي:** يحتوي هذا المستند على **التصميم التقني الجاهز للتنفيذ (`Implementation-Ready Technical Design`)** لنظام الإعدادات المركزية للخلفية (`G04 — Backend Core Configuration`) فقط. لا يُنشئ هذا المستند كودًا إنتاجيًا ولا ملفات بيئة فعلية (`.env` أو `.env.example`)، ولا يبدأ التنفيذ الفعلي داخل `src/core/config/` إلا بعد مراجعة وموافقة صاحب المشروع.

---

## 02. Table of Contents

- [01. Document Information](#01-document-information)
- [02. Table of Contents](#02-table-of-contents)
- [03. Purpose and Scope](#03-purpose-and-scope)
- [04. Architecture References and Decision Authority](#04-architecture-references-and-decision-authority)
- [05. G04.01 — Configuration Architecture](#05-g0401--configuration-architecture)
- [06. G04.02 — Configuration Categories and Ownership](#06-g0402--configuration-categories-and-ownership)
- [07. G04.03 — Configuration Sources](#07-g0403--configuration-sources)
- [08. G04.04 — Configuration Types and Contracts](#08-g0404--configuration-types-and-contracts)
- [09. G04.05 — Loading, Resolution and Validation](#09-g0405--loading-resolution-and-validation)
- [10. G04.06 — Access, State and Lifecycle](#10-g0406--access-state-and-lifecycle)
- [11. G04.07 — Security and Error Handling](#11-g0407--security-and-error-handling)
- [12. Component Catalog and Detailed Design](#12-component-catalog-and-detailed-design)
- [13. Final Target File Structure](#13-final-target-file-structure)
- [14. File Manifest and Public Exports](#14-file-manifest-and-public-exports)
- [15. G04.08 — Integration with Backend Systems](#15-g0408--integration-with-backend-systems)
- [16. G04.09 — Testing and Acceptance](#16-g0409--testing-and-acceptance)
- [17. Implementation Readiness](#17-implementation-readiness)
- [18. AI Coding Agent Handoff](#18-ai-coding-agent-handoff)
- [19. Engineering Decision Register](#19-engineering-decision-register)
- [20. Pending and Deferred Decisions](#20-pending-and-deferred-decisions)
- [21. Architecture Compatibility Review](#21-architecture-compatibility-review)
- [22. Final Compliance Checklist](#22-final-compliance-checklist)
- [23. Group Status and Next Step](#23-group-status-and-next-step)

---

## 03. Purpose and Scope

### 3.1 Engineering Mission

تهدف مجموعة **`G04 — Backend Core Configuration`** إلى تقديم تصميم تقني مكتمل، بسيط، حتمي، وآمن لنظام الإعدادات المركزية لتطبيق الخلفية في معمارية `rahaal-system` القابلة لإعادة الاستخدام. يمكّن هذا التصميم وكيل البرمجة المستقبلي (`AI Coding Agent`) من تنفيذ `src/core/config/` مباشرةً دون إعادة تصميم العقود العامة أو اختراع قواعد التحليل والتحقق أو تجاوز حدود الملكية المعمارية.

### 3.2 In-Scope Responsibilities (`G04.01` – `G04.09`)

1. **`G04.01` Configuration Architecture & Responsibilities:** تحديد الموقع المعماري لـ `src/core/config/`، تقييم بدائل التصميم، واختيار معمارية تحميل وظيفية بسيطة دون حالة عالمية قابلة للتعديل.
2. **`G04.02` Configuration Categories & Ownership:** تصنيف إعدادات النظام بوضوح وتثبيت مصفوفة الملكية بين `Core Configuration` وكل من `Database Infrastructure (G05)`، `Modules (G06)`، `Module Manager (G07)`، و`API Engine Configuration Manager (G08)`.
3. **`G04.03` Configuration Sources:** تحديد مصادر الإعدادات المعتمدة في الإصدار الأول (`V1`)، آلية التعامل القابل للاختبار مع متغيرات البيئة، وفهرس متغيرات البيئة وقواعد الأولوية الحتمية.
4. **`G04.04` Configuration Types & Contracts:** تعريف الأنواع الدقيقة لـ TypeScript (`Raw`, `Overrides`, `Validated`, `Error`, `DiagnosticSummary`) والتوقيعات العامة للدوال وحدود التصدير.
5. **`G04.05` Loading, Resolution & Validation:** تعريف خوارزمية التحميل الحتمية، قواعد التحليل الصارم (`Strict Parsing`)، القيم الافتراضية الآمنة، التحقق البنيوي والدلالي والمتقاطع، والنشر الذري (`Atomic Publication`).
6. **`G04.06` Access, State & Lifecycle:** تحديد ملكية الحالة بعد التحميل (عند `G09 Bootstrap`)، التجميد غير القابل للتعديل (`Immutability`)، وسياسة التحديث في وقت التشغيل (`Startup-Only in V1`).
7. **`G04.07` Security & Error Handling:** حماية الأسرار (`Secrets`)، منع التسريب في الأخطاء والسجلات، التشخيص الآمن المنقّح (`Redacted Diagnostics`)، والفشل الآمن دون إنهاء قسري للعملية من داخل وحدة الإعدادات.
8. **`G04.08` Integration with Backend Systems:** رسم حدود التكامل بين `G04` وكل من `G03`, `G05`, `G06`, `G07`, `G08`, `G09` دون اختراع عقود داخلية للمجموعات اللاحقة.
9. **`G04.09` Testing & Acceptance:** تقديم فهرس اختبارات ملموس بمدخلات ومخرجات متوقعة، ومصفوفة جاهزية التنفيذ، ودليل التسليم لوكيل البرمجة.

### 3.3 Explicit Out-of-Scope Boundaries

- لا يُصمّم `G04` مخطط تجمّع اتصالات قاعدة البيانات (`PostgreSQL Pool`) أو إعدادات المهلات والعزل (ملكية `G05`).
- لا يُكرّر `G04` دور **`API Engine Configuration Manager` (`BE-C038`)** ولا يحدد حدود المعدلات أو سياسات المسارات (ملكية `G08`).
- لا يُدير `G04` إعدادات الموديولات التجارية الداخلية (`src/modules/<name>/config/`، ملكية `G06`) ولا يحدد التوافر الفعلي للموديولات (ملكية `G07`).
- لا يتحكم `G04` في دورة حياة تشغيل أو إيقاف التطبيق ولا يستدعي `process.exit()` (ملكية `G09`).
- لا يتعامل `G04` مع إعدادات الأعمال (`Business Settings`) أو تفضيلات المستخدمين (`User Preferences`) المخزنة في قاعدة البيانات.
- لا يقدّم `G04` في الإصدار الأول خدمة إعدادات موزّعة (`Consul`/`etcd`) ولا إعادة تحميل حيّ (`Hot Reload`) ولا واجهة إدارة إعدادات.

---

## 04. Architecture References and Decision Authority

### 4.1 Authority Hierarchy

| Priority | Reference Document | Role | Current Status |
|---|---|---|---|
| **1 (Binding)** | [Final_Backend_Architecture_Report_Updated.md](../backend-structure-plan/Final_Backend_Architecture_Report_Updated.md) | المرجع المعماري الأعلى للخلفية (`§3`, `§3.1`, `§3.2`, `§4`, `§5`, `§7.6`, `§10.4`, `§11`, `§16.1`, `§20.2`, `§22.3`) | `Approved Architecture Baseline` |
| **2 (Standards)** | [G01_Technology_And_Engineering_Standards.md](./G01_Technology_And_Engineering_Standards.md) | المعايير التقنية واللغة والأمان والجودة | `Version 1.0 — Draft — Pending Owner Approval` |
| **3 (Conventions)** | [G02_Project_Structure_And_Development_Conventions.md](./G02_Project_Structure_And_Development_Conventions.md) | هيكل المشروع، حدود الاستيراد، وتسمية الملفات | `Version 1.0 — Draft — Pending Owner Approval` |
| **4 (Shared Layer)** | [G03_Backend_Shared_Resources.md](./G03_Backend_Shared_Resources.md) | الموارد المشتركة (`OperationResult`, `LogLevel`, `isNonEmptyString`, `isPlainRecord`, `deduplicateStrings`) | `Version 1.0 — Draft — Pending Owner Review` (`Not Implemented`) |
| **5 (Supporting)** | [Backend_Technical_Inventory_Grouped_V1_Renumbered.md](../backend-structure-plan/Backend_Technical_Inventory_Grouped_V1_Renumbered.md) | مرجع تاريخي داعم فقط للتمييز بين `BE-C003` (`L208–L225`) و`BE-C038` (`L949–L966`) | `Historical Reference Only` |

### 4.2 Verified Architectural Anchors

- **`BE Report §3 (L70–L73, L89–L90)`:** المسار المعتمد هو `src/core/config/` ضمن طبقة `core`، مع ملفات البيئة الجذرية `.env` و`.env.example` في جذر تطبيق الخلفية.
- **`BE Report §3.1 (L98)`:** طبقة `core` تملك الإعدادات والتركيب ودورة الحياة العامة و`Module Manager`، ولا تحتوي على حالات استخدام تجارية (`use cases`) أو استعلامات `SQL`.
- **`BE Report §3.2 (L106–L110)`:** قواعد الاعتماد المعتمدة: `main.ts → core`، `core → infrastructure + modules + shared`، `infrastructure → shared + internal contracts`، `modules → shared + declared infrastructure contracts`، و`shared` لا تعتمد على أي طبقة أعلى.
- **`BE Report §4 (L119–L133)`:** يبدأ `core/bootstrap.ts` بتحميل الإعدادات والتحقق منها أولًا، ثم تهيئة قاعدة البيانات، ثم إنشاء `API Engine`، ثم تحميل وتسجيل الموديولات، ثم تهيئة البوابة وتسجيل المسارات وتشغيل `HTTP Adapter`.
- **`BE Report §11 (L447–L457)`:** توجد 5 ملفات نشر (`Deployment Profiles`): `Local Development`, `Single Instance Production`, `Multi-Instance Production`, `Standalone Service`, `Distributed Worker` تُختار عبر الإعدادات خارج الكود.
- **`BE Report §7.6 / §10.4 / §16.1 / §20.2 / §22.3 (SH-26)`:** `BE-C038` (`Configuration Manager` داخل `src/infrastructure/api-engine/shared/configuration/configuration.manager.ts`) مكوّن مستقل يملك لقطة إعدادات `API Engine`، ويستلم مصدر إعداده عبر `GatewayFactory` من `Bootstrap`، ولا يُدمج داخل `src/core/config/`.

### 4.3 Conflict & Pending-Proposal Policy

- عند أي تعارض بين المرجع التاريخي والوثيقة المعمارية المعتمدة، تسود `Final_Backend_Architecture_Report_Updated.md`.
- لا يُروّج هذا المستند أي اقتراح معلق في `G01` أو `G02` (مثل `Zod`, `npm`, `Vitest`, `dotenv`, أو `@/` alias) على أنه معتمد نهائيًا.
- جميع الاعتماديات على رموز `G03` مُصنّفة صراحةً كـ **اعتمادية تكامل مشروطة (`Conditional on G03 Owner Approval`)** مع مسارات نسبية مطابقة لـ `G02`.

---

## 05. G04.01 — Configuration Architecture

### 5.1 Architectural Position

تقع مجموعة `G04` في **`src/core/config/`** داخل طبقة `core` وتعمل كوحدة تحميل وتحقق متزامنة تُستدعى من **`Application Bootstrap` (`src/core/bootstrap.ts`, `G09`)** في أول خطوة من خطوات إقلاع التطبيق.

#### Diagram 01 — Architectural Position

```mermaid
flowchart TD
    Main["main.ts (Entry Point)"] -->|imports| Bootstrap["src/core/bootstrap.ts (G09 Composition Root)"]
    Bootstrap -->|imports & calls| CoreConfig["src/core/config/ (G04 Core Configuration)"]
    CoreConfig -->|imports types & utils| Shared["src/shared/ (G03 Shared Resources)"]

    Bootstrap -.->|runtime config slice: DatabaseConfigInput| DB["src/infrastructure/database/ (G05)"]
    Bootstrap -.->|runtime config slice: ApiEngineConfigInput| ApiEngine["src/infrastructure/api-engine/ (G08 Config Manager BE-C038)"]
    Bootstrap -.->|runtime config slice: ModulesConfig| ModMgr["src/core/module-manager/ (G07)"]
    ModMgr -.->|lifecycle wiring| Modules["src/modules/<module-name>/ (G06 Local Config)"]

    DB -->|imports| Shared
    ApiEngine -->|imports| Shared
    Modules -->|imports| Shared
```

> **ملاحظة معمارية:** الأسهم المتصلة (`-->`) تمثّل اعتماديات الاستيراد الساكن (`Static Imports`)، بينما الأسهم المتقطعة (`-.->`) تمثّل التمرير الصريح في وقت التشغيل (`Runtime Composition`) عبر `Application Bootstrap`. لا تستورد `infrastructure/` ولا `modules/` من `src/core/config/` مطلقًا.

### 5.2 Responsibilities

#### مسؤوليات `G04` المعتمدة (`BE-C003`)

1. قراءة المدخلات الخام للإعدادات من المصادر المصرّح بها (`overrides` ثم `env`).
2. تطبيق قواعد الأولوية الحتمية (`Deterministic Precedence`) دون غموض.
3. تحليل القيم النصية الخام إلى أنواع TypeScript دقيقة وفق قواعد صارمة (`Strict Parsing`).
4. تطبيق القيم الافتراضية الآمنة (`Safe Defaults`) فقط على الحقول غير السرية المفقودة.
5. التحقق البنيوي والدلالي والمتقاطع (`Structural`, `Semantic`, `Cross-Field Validation`) وتجميع جميع الأخطاء في تقرير واحد آمن.
6. حماية الحقول الحساسة (`Secrets`) ومنع ظهورها في رسائل الخطأ أو ملخصات التشخيص.
7. إنتاج كائن `ApplicationConfig` مجمّد غير قابل للتعديل (`Deeply Frozen Snapshot`) وتوفير دوال استخراج النطاق (`Scope Selectors`) لـ `Bootstrap`.

#### التمييز الصريح بين أدوار الإعدادات في المعمارية

| Configuration Role | Location | Owner Group | Responsibility |
|---|---|---|---|
| **Backend Core Configuration** (`BE-C003`) | `src/core/config/` | **`G04`** | تحميل وتحقق إعدادات التطبيق العامة ومدخلات الربط الأساسية وتمريرها لـ `Bootstrap`. |
| **Database Configuration** | `src/infrastructure/database/` | **`G05`** | مخطط اتصال PostgreSQL الكامل، إعدادات `Pool`، المهلات، والتحقق الخاص بقاعدة البيانات. |
| **Module Configuration** (`BE-C102`) | `src/modules/<name>/config/` | **`G06`** | إعدادات الموديول التجاري المحلية وعقودها الخاصة. |
| **Module Availability State** | `src/core/module-manager/` | **`G07`** | ترجمة نية التفعيل (`enabled`) مع الجاهزية والاعتماديات إلى حالة توافر فعلية. |
| **API Engine Configuration Manager** (`BE-C038`) | `src/infrastructure/api-engine/shared/configuration/` | **`G08`** | تحميل وتوفير لقطات إعدادات محرك الـ API وسياسات التنفيذ والحدود التشغيلية. |
| **Application Bootstrap** (`BE-C001`) | `src/core/bootstrap.ts` | **`G09`** | استدعاء `G04` عند الإقلاع، امتلاك مرجع `ApplicationConfig`، وتوزيع النطاقات، ومعالجة فشل الإقلاع. |

### 5.3 Selected Design Approach

تم تقييم أربعة بدائل معمارية لـ `G04`:

| Alternative | Summary | Pros | Cons | Decision |
|---|---|---|---|---|
| **A — Simple Functional Configuration Loader** | دوال نقية/متزامنة تعيد `OperationResult<ApplicationConfig, ConfigurationError>` مجمدًا؛ `Bootstrap` يملك المرجع. | أبسط بنية، قابلية اختبار فائقة بدون حالة عالمية، صفر اعتماديات خارجية، عزل كامل عن `process.env`. | يتطلب تمرير الإعدادات صراحةً من `Bootstrap` (وهو سلوك مرغوب معماريًا). | **Selected (Proposed)** |
| **B — Configuration Object with Controlled Access** | فئة `ConfigHolder` تغلّف الكائن وتقدّم getters مقيدة. | تغليف لطيف للنطاقات. | يضيف طبقة OOP غير ضرورية؛ يمكن تحقيق نفس التقييد بدوال `Scope Selectors` نقية. | Rejected |
| **C — Stateful Configuration Manager** | مدير ذو حالة داخلية (`Singleton` أو `Cache` + تحديث). | وصول عالمي سريع. | ينتهك قابلية الاختبار، يخلق اقترانًا خفيًا، ويكرّر دور `BE-C038` (`G08`) بلا مبرر. | Rejected |
| **D — Hybrid Approach** | محمّل وظيفي + غلاف مدير حالة اختياري. | مرونة مستقبلية. | تعقيد سابق لأوانه (`Premature Complexity`) لمتطلب غير موجود في `V1`. | Rejected |

**القرار المختار (`G04-DEC-01`):** اعتماد **Alternative A — Simple Functional Configuration Loader**. لا توجد حالة عالمية (`Global Mutable Singleton`) داخل `src/core/config/`، ولا يوجد كلاس مدير حالة؛ يتم تحميل الإعدادات مرة واحدة عند الإقلاع عبر `loadApplicationConfig()`، ويحتفظ `Application Bootstrap` (`G09`) بالكائن المجمد ويمرّر لكل نظام شريحته المسموحة فقط عبر دوال الاستخراج الصريحة.

### 5.4 Dependency Boundaries

- **الاستيرادات المسموح بها لـ `src/core/config/`:**
  - `src/shared/types/index.ts` (`OperationResult`, `ReadonlyPlainRecord`) — *مشروط باعتماد `G03`*.
  - `src/shared/contracts/index.ts` (`LogLevel`) — *مشروط باعتماد `G03`*.
  - `src/shared/utils/index.ts` (`isNonEmptyString`, `isPlainRecord`, `deduplicateStrings`) — *مشروط باعتماد `G03`*.
  - واجهات TypeScript/JavaScript القياسية فقط (لا توجد مكتبات طرف ثالث في `V1`).
- **الاستيرادات المحظورة على `src/core/config/`:**
  - يمنع استيراد أي ملف من `src/infrastructure/` (بما فيها `database/` و`api-engine/`).
  - يمنع استيراد أي ملف من `src/modules/` أو `src/core/module-manager/` أو `src/core/bootstrap.ts`.
  - يمنع استيراد أي حزمة خارجية غير معتمدة (`dotenv`, `zod`, `convict`, `config`).
- **قواعد استيراد المستهلكين:**
  - يُسمح لـ `src/core/bootstrap.ts` (`G09`) والاختبارات فقط بالاستيراد من `src/core/config/index.ts`.
  - يُمنع على `src/infrastructure/**` و`src/modules/**` الاستيراد المباشر من `src/core/config/**` (تحافظ على اتجاه الاعتماديات المعتمد في `BE Report §3.2`).

---

## 06. G04.02 — Configuration Categories and Ownership

### 6.1 Application Configuration

تمثّل الإعدادات الجوهرية للتطبيق التي تملكها `G04` بالكامل:
- **هوية التطبيق والخدمة:** `applicationName`, `serviceName`.
- **ربط خادم HTTP:** `http.host`, `http.port`, `http.trustProxy`.
- **مستوى التسجيل العام:** `logging.level`.
- **نية تفعيل الموديولات:** `modules.enabled` (نية إعلانية فقط؛ التوافر الفعلي ملكية `G07`).

### 6.2 Environment Configuration

تحدّد بيئة التشغيل وملف النشر الذي يحكم سلوك التحقق والتشغيل:
- `environment`: إحدى القيم `development | testing | staging | production`.
- `deploymentProfile`: إحدى القيم الخمس المعتمدة في `BE Report §11`: `local-development | single-instance-production | multi-instance-production | standalone-service | distributed-worker`.

### 6.3 System-Owned Configuration (Boundaries Only)

- **Database Configuration Boundary (`G05`):** تنقل `G04` مدخلات الربط الدنيا (`databaseInput.connectionUrl`, `databaseInput.sslEnabled`, `databaseInput.schema`) دون تحديد `pool.min/max` أو `idleTimeoutMs` أو `statementTimeoutMs` أو مستوى العزل. تملك `G05` المخطط النهائي والتحقق التخصصي لقاعدة البيانات.
- **API Engine Configuration Boundary (`G08`):** تنقل `G04` مُحدِّد ملف إعدادات المحرك (`apiEngineInput.configProfile`) فقط كحد عبور غير متطفل. تملك `G08` (`BE-C038`) كامل مخطط المحرك وسياسات المسارات والحدود التشغيلية.
- **Module Configuration Boundary (`G06`):** تملك كل وحدة تجارية مجلد `src/modules/<module-name>/config/` ولا تدير `G04` حقولها الداخلية.
- **Runtime Configuration, Business Settings & User Preferences:** خارج نطاق `G04` بالكامل؛ الإعدادات التشغيلية الحية تخص `G08` (في مراحل مستقبلية وفق `BE Report §10.4`)، بينما إعدادات الأعمال وتفضيلات المستخدمين تخص طبقة البيانات والموديولات التجارية (`G06`).

#### Diagram 02 — Configuration Ownership

```mermaid
flowchart LR
    subgraph G04["G04 — Core Configuration (src/core/config/)"]
        EnvCfg["Environment & DeploymentProfile"]
        AppCfg["App Identity, HTTP Binding, LogLevel"]
        ModIntent["modules.enabled (Configured Intention Only)"]
        DbPass["databaseInput (Minimal Transport Boundary)"]
        ApiPass["apiEngineInput (Profile Selector Boundary)"]
    end

    subgraph G05["G05 — Database Infrastructure"]
        DbFull["Full DB Schema, Pool Sizing, Timeouts, TLS Policy"]
    end

    subgraph G07["G07 — Module Manager"]
        ModAvail["Effective Module Availability & Lifecycle"]
    end

    subgraph G08["G08 — API Engine Config Manager (BE-C038)"]
        ApiFull["Engine Snapshots, Route Policies, Operational Limits"]
    end

    subgraph G06["G06 — Business Modules"]
        ModLocal["modules/<name>/config/ + Business Settings & User Prefs"]
    end

    DbPass -.->|handed via Bootstrap| DbFull
    ModIntent -.->|handed via Bootstrap| ModAvail
    ApiPass -.->|handed via Bootstrap| ApiFull
```

### 6.4 Ownership Matrix

| Config Field | Definition Owner | Source | Parsing Owner | Validation Owner | Primary Consumer | Runtime Update | Security Class |
|---|---|---|---|---|---|---|---|
| `environment` | `G04` | `overrides` / `APP_ENV` (`NODE_ENV` fallback) / Default | `G04` | `G04` | `G09`, `G05`, `G08` | `Startup-Only` | `Public / Operational` |
| `deploymentProfile` | `G04` | `overrides` / `APP_DEPLOYMENT_PROFILE` / Default (non-prod) | `G04` | `G04` (usage validated by `G09`) | `G09` | `Startup-Only` | `Internal / Operational` |
| `applicationName` | `G04` | `overrides` / `APP_NAME` / Default | `G04` | `G04` | `G09` | `Startup-Only` | `Public / Metadata` |
| `serviceName` | `G04` | `overrides` / `APP_SERVICE_NAME` / Default | `G04` | `G04` | `G09` | `Startup-Only` | `Internal / Metadata` |
| `http.host` | `G04` | `overrides` / `HTTP_HOST` / Default | `G04` | `G04` | `G09` (HTTP Adapter) | `Startup-Only` | `Internal / Network` |
| `http.port` | `G04` | `overrides` / `HTTP_PORT` / Default (non-prod) | `G04` | `G04` | `G09` (HTTP Adapter) | `Startup-Only` | `Internal / Network` |
| `http.trustProxy` | `G04` | `overrides` / `HTTP_TRUST_PROXY` / Default | `G04` | `G04` | `G09` (HTTP Adapter) | `Startup-Only` | `Security-Relevant` |
| `logging.level` | `G04` | `overrides` / `LOG_LEVEL` / Default | `G04` | `G04` | `G09`, `G08` (Logger) | `Startup-Only` | `Internal / Operational` |
| `modules.enabled` | `G04` (input) / `G07` (effective state) | `overrides` / `APP_ENABLED_MODULES` / Default (`[]`) | `G04` | `G04` (format) / `G07` (existence) | `G07` via `G09` | `Startup-Only` | `Internal / Operational` |
| `databaseInput.connectionUrl` | `G04` (boundary) / `G05` (full contract) | `overrides` / `DATABASE_URL` (no default) | `G04` | `G04` (presence & scheme) / `G05` (full) | `G05` via `G09` | `Startup-Only` | **`Secret / Sensitive`** |
| `databaseInput.sslEnabled` | `G04` (boundary) / `G05` (full TLS) | `overrides` / `DATABASE_SSL` / Default | `G04` | `G04` (boolean) / `G05` (TLS policy) | `G05` via `G09` | `Startup-Only` | `Security-Relevant` |
| `databaseInput.schema` | `G04` (boundary) / `G05` (defaulting) | `overrides` / `DATABASE_SCHEMA` (optional) | `G04` | `G04` (identifier) / `G05` (existence) | `G05` via `G09` | `Startup-Only` | `Internal / Infrastructure` |
| `apiEngineInput.configProfile` | `G04` (boundary) / `G08` (engine schema) | `overrides` / `API_ENGINE_PROFILE` / Default | `G04` | `G04` (slug) / `G08` (profile semantics) | `G08` via `G09` | `Startup-Only` | `Internal / Operational` |

---

## 07. G04.03 — Configuration Sources

### 7.1 Selected Sources (`V1`)

يعتمد `G04` في الإصدار الأول على **ثلاثة مصادر فقط** وبترتيب حتمي ثابت:

1. **Trusted Initialization Overrides (`input.overrides`):** كائن اختياري مُهيكل ومكتوب بنوع TypeScript صريح، يُمرَّر برمجيًا من `Application Bootstrap` أو من بيئة الاختبارات (`Unit/Integration Tests`).
2. **Environment Variable Map (`input.env`):** خريطة نصية `Record<string, string | undefined>` تمثّل متغيرات البيئة. عند عدم تمرير `input.env` تُقرأ `process.env` في نقطة الدخول `loadApplicationConfig()` فقط، ولا يُقرأ `process.env` داخل أي دالة داخلية أخرى لضمان قابلية الاختبار الكاملة دون تلويث بيئة العملية.
3. **Safe Non-Secret Defaults (`configuration.defaults.ts`):** قيم افتراضية صريحة ومجمّدة للحقول غير السرية فقط، وتُطبّق حصرًا عند غياب القيمة (`undefined`) في كل من `overrides` و`env`.

### 7.2 Environment Management & `.env` File Policy

- **عدم تضمين `dotenv` داخل `src/core/config/`:** لا تعتمد `G04` على حزمة `dotenv` (غير معتمدة في `G01`). تحميل ملف `.env` في بيئة التطوير المحلية هو مسؤولية مشغّل العملية (`Process Launcher` مثل `node --env-file=.env` أو `Docker Compose` أو بيئة النشر) قبل استدعاء التطبيق.
- **تنظيم ملفات البيئة (عند مرحلة التنفيذ فقط — لا تُنشأ الآن):**
  - `.env`: ملف محلي فقط في جذر الخلفية، **مُدرج في `.gitignore`** وممنوع رفعه إلى Git نهائيًا.
  - `.env.example`: قالب توثيقي آمن يُرفع إلى Git ويحتوي على أسماء المتغيرات وقيم توضيحية غير حقيقية فقط.
- **قواعد تسمية متغيرات البيئة (`UPPER_SNAKE_CASE`):**
  - بادئة `APP_*` لإعدادات التطبيق العامة والبيئة وملف النشر.
  - بادئة `HTTP_*` لإعدادات ربط خادم HTTP.
  - بادئة `LOG_*` لمستوى التسجيل.
  - بادئة `DATABASE_*` لمدخلات عبور قاعدة البيانات.
  - بادئة `API_ENGINE_*` لمُحدّد ملف إعدادات محرك الـ API.

### 7.3 Environment Variable Catalog

| # | Env Variable | Target Field | Raw Format | Required In `dev`/`test` | Required In `staging`/`prod` | Safe Default | Sensitive |
|---|---|---|---|---|---|---|---|
| 1 | `APP_ENV` | `environment` | Enum (`development\|testing\|staging\|production`) | No | No *(defaults to `development` if neither `APP_ENV` nor `NODE_ENV` is set)* | `"development"` | No |
| 2 | `NODE_ENV` | `environment` *(fallback only if `APP_ENV` is `undefined`; also checked for production conflict `F20`)* | Exact values: `development`, `test`→`testing`, `testing`, `staging`, `production` (`F19`) | No | No | Fallback only | No |
| 3 | `APP_DEPLOYMENT_PROFILE` | `deploymentProfile` | 5 architectural profiles; **`V1` supports only `local-development` & `single-instance-production`** (`F22`) | No | **Yes** | `"local-development"` *(dev/test only)* | No |
| 4 | `APP_NAME` | `applicationName` | Trimmed string (`1..64`) | No | No | `"erp-application"` *(neutral reusable default `F27`)* | No |
| 5 | `APP_SERVICE_NAME` | `serviceName` | Trimmed string (`1..64`) | No | No | `"erp-backend"` *(neutral reusable default `F27`)* | No |
| 6 | `HTTP_HOST` | `http.host` | Trimmed non-empty string (`1..255`) | No | No | `"127.0.0.1"` | No |
| 7 | `HTTP_PORT` | `http.port` | Strict integer (`1..65535`) | No | **Yes** | `3000` *(dev/test only)* | No |
| 8 | `HTTP_TRUST_PROXY` | `http.trustProxy` | Strict `"false"` in `V1` (`"true"` rejected until `G08/G09` Trusted Proxy Policy `F21`) | No | No | `false` | No |
| 9 | `LOG_LEVEL` | `logging.level` | `LogLevel` (`trace\|debug\|info\|warn\|error\|fatal`) | No | No | `"debug"` (`dev`), `"warn"` (`test`), `"info"` (`staging`/`prod`) | No |
| 10 | `APP_ENABLED_MODULES` | `modules.enabled` | Comma-separated lowercase slugs | No | No | `[]` | No |
| 11 | `DATABASE_URL` | `databaseInput.connectionUrl` | Presence + scheme (`postgres://` or `postgresql://`) transport only; full URL/TLS validation owned by `G05` (`F23`) | No | **Yes** | `undefined` *(Never defaulted)* | **Yes** |
| 12 | `DATABASE_SSL` | `databaseInput.sslEnabled` | Strict `"true"` or `"false"` (**MUST be `true` in `staging`/`production`** `F37`) | No | No | `false` (`dev`/`test`), `true` (`staging`/`prod`) | No |
| 13 | `DATABASE_SCHEMA` | `databaseInput.schema` | Optional SQL identifier (`/^[a-z_][a-z0-9_]{0,62}$/`) | No | No | `undefined` | No |
| 14 | `API_ENGINE_PROFILE` | `apiEngineInput.configProfile` | Lowercase slug (`/^[a-z][a-z0-9-]{0,63}$/`) | No | No | `"default"` | No |

> **قواعد `NODE_ENV` وتعارض بيئة الإنتاج (`F19`, `F20`):**
> - عند غياب `APP_ENV` و`overrides.environment`، يقبل بديل `NODE_ENV` القيم الصريحة الدقيقة التالية فقط: `development → development`، `test → testing`، `testing → testing`، `staging → staging`، `production → production` (دون تحويل حالة أحرف غير مقيد).
> - **حماية تعارض الإنتاج (`F20`):** إذا كان `NODE_ENV === "production"`، **يُرفض** أي حلّ نهائي لـ `environment` إلى `"development"` أو `"testing"` (حتى عبر `overrides`) بخطأ `CROSS_FIELD_CONFLICT`، ويُسمح فقط بـ `"production"` أو `"staging"` (مع قيود أمان الإنتاج الكاملة). وبالمثل إذا كانت البيئة المحلولة `"production"` أو `"staging"` بينما `NODE_ENV` تساوي `"development"` أو `"test"` أو `"testing"`، يُرفض التكوين بخطأ `CROSS_FIELD_CONFLICT`. أما غياب `NODE_ENV` فلا يُبطل بيئة مُعيّنة صراحةً عبر `APP_ENV` أو `overrides`.

### 7.4 Source Precedence

#### Diagram 03 — Configuration Sources and Precedence

```mermaid
flowchart TD
    O["Priority 1: input.overrides (Explicit Trusted Overrides)"] --> CheckO{"Field !== undefined?"}
    CheckO -->|Yes| UseO["Use Override Value (Validated Strictly — No Silent Fallback)"]
    CheckO -->|No| E["Priority 2: input.env ?? process.env (Raw Environment Map)"]
    E --> CheckE{"Env Key !== undefined?"}
    CheckE -->|Yes| UseE["Parse Raw String Strictly (Empty String Fails, No Silent Fallback)"]
    CheckE -->|No| D["Priority 3: Safe Non-Secret Defaults"]
    D --> CheckD{"Has Safe Default for Current Environment?"}
    CheckD -->|Yes| UseD["Apply Safe Default"]
    CheckD -->|No| CheckReq{"Field Required in Current Environment?"}
    CheckReq -->|Yes| Err["Record MISSING_REQUIRED Issue"]
    CheckReq -->|No| UseUndef["Keep undefined (Explicit Optional)"]
```

#### Precedence Decision Table

| `overrides` Value | `env` Value | Safe Default Available | Resulting Resolution Behavior |
|---|---|---|---|
| Valid value | Any (valid/invalid/missing) | Any | يُعتمد `overrides` مباشرةً بعد التحقق منه. |
| Invalid value (e.g. `port: -1`) | Valid value | Yes | **يفشل التحقق فورًا** ولا يسقط إلى `env` أو الافتراضي (منع الإخفاء الصامت للأخطاء). |
| `undefined` | Valid string (e.g. `"8080"`) | Any | يُحلّل ويُعتمد `env`. |
| `undefined` | Empty `""` or whitespace `"   "` | Yes/No | **يفشل التحقق** (`EMPTY_VALUE` / `INVALID_VALUE`)؛ القيمة الفارغة ليست غيابًا. |
| `undefined` | Invalid string (e.g. `"abc"`) | Yes/No | **يفشل التحقق** (`INVALID_TYPE` / `INVALID_VALUE`) ولا يسقط إلى الافتراضي. |
| `undefined` | `undefined` | Yes | تُطبّق القيمة الافتراضية الآمنة للبيئة الحالية. |
| `undefined` | `undefined` | No (Required) | **يفشل التحقق** (`MISSING_REQUIRED`). |
| `undefined` | `undefined` | No (Optional) | يُترك `undefined`. |

---

## 08. G04.04 — Configuration Types and Contracts

### 8.1 Exact Type Definitions (`src/core/config/configuration.types.ts`)

تُفصل الأنواع صراحةً بين **المدخلات الخام (`RawEnvironmentMap`)**، و**تجاوزات التهيئة (`ApplicationConfigOverrides`)**، و**الإعدادات المُتحقق منها والمجمّدة (`ApplicationConfig`)**، و**أخطاء الإعدادات الآمنة (`ConfigurationError`)**.

```typescript
import type { LogLevel } from "../../shared/contracts/index";
import type { OperationResult } from "../../shared/types/index";

/**
 * Supported application execution environments.
 */
export type ApplicationEnvironment =
  | "development"
  | "testing"
  | "staging"
  | "production";

/**
 * Approved deployment profiles from Backend Architecture Report §11.
 */
export type DeploymentProfile =
  | "local-development"
  | "single-instance-production"
  | "multi-instance-production"
  | "standalone-service"
  | "distributed-worker";

/**
 * Raw key-value map representing process environment variables.
 * Enables pure, deterministic testing without mutating process.env.
 */
export type RawEnvironmentMap = Readonly<Record<string, string | undefined>>;

/**
 * Source origin tracked for diagnostic metadata (never exposes secret values).
 */
export type ConfigurationSourceKind = "override" | "env" | "default";

export interface HttpConfig {
  readonly host: string;
  readonly port: number;
  readonly trustProxy: boolean;
}

export interface LoggingConfig {
  readonly level: LogLevel;
}

export interface ModulesConfig {
  /**
   * Configured activation intention only.
   * Effective module availability is determined by Module Manager (G07).
   */
  readonly enabled: readonly string[];
}

export interface DatabaseConfigInput {
  /**
   * Sensitive connection URI transport boundary.
   * Full connection/pool validation and schema ownership belong to G05.
   */
  readonly connectionUrl: string | undefined;
  readonly sslEnabled: boolean;
  readonly schema: string | undefined;
}

export interface ApiEngineConfigInput {
  /**
   * Opaque profile selector passed to API Engine Configuration Manager (G08 / BE-C038).
   */
  readonly configProfile: string;
}

/**
 * Validated, deeply frozen application configuration snapshot owned by Bootstrap (G09).
 */
export interface ApplicationConfig {
  readonly environment: ApplicationEnvironment;
  readonly deploymentProfile: DeploymentProfile;
  readonly applicationName: string;
  readonly serviceName: string;
  readonly http: HttpConfig;
  readonly logging: LoggingConfig;
  readonly modules: ModulesConfig;
  readonly databaseInput: DatabaseConfigInput;
  readonly apiEngineInput: ApiEngineConfigInput;
}

/**
 * Explicit typed overrides accepted by loadApplicationConfig (highest precedence).
 */
export interface ApplicationConfigOverrides {
  readonly environment?: ApplicationEnvironment;
  readonly deploymentProfile?: DeploymentProfile;
  readonly applicationName?: string;
  readonly serviceName?: string;
  readonly http?: {
    readonly host?: string;
    readonly port?: number;
    readonly trustProxy?: boolean;
  };
  readonly logging?: {
    readonly level?: LogLevel;
  };
  readonly modules?: {
    readonly enabled?: readonly string[];
  };
  readonly databaseInput?: {
    readonly connectionUrl?: string;
    readonly sslEnabled?: boolean;
    readonly schema?: string;
  };
  readonly apiEngineInput?: {
    readonly configProfile?: string;
  };
}

/**
 * Input options for loadApplicationConfig.
 */
export interface ConfigurationLoadInput {
  readonly env?: RawEnvironmentMap;
  readonly overrides?: ApplicationConfigOverrides;
}

export type ConfigurationErrorCode =
  | "MISSING_REQUIRED"
  | "EMPTY_VALUE"
  | "INVALID_TYPE"
  | "INVALID_FORMAT"
  | "OUT_OF_RANGE"
  | "INVALID_ENUM"
  | "UNSUPPORTED_IN_V1"
  | "UNKNOWN_OVERRIDE_KEY"
  | "CROSS_FIELD_CONFLICT"
  | "UNSAFE_OVERRIDE"
  | "INTERNAL_INVARIANT_VIOLATION";

export interface ConfigurationValidationIssue {
  /** Logical configuration field path (e.g. "http.port", "databaseInput.connectionUrl"). */
  readonly field: string;
  /** Associated environment variable name when applicable (e.g. "HTTP_PORT"). */
  readonly envVar?: string;
  readonly code: ConfigurationErrorCode;
  /** Secret-safe human-readable diagnostic message. MUST NOT contain raw secret values. */
  readonly message: string;
  readonly source: ConfigurationSourceKind;
}

export interface ConfigurationError {
  readonly name: "ConfigurationError";
  readonly message: string;
  readonly issues: readonly ConfigurationValidationIssue[];
}

/**
 * Secret-redacted diagnostic summary safe for structured startup logging.
 */
export interface ConfigurationDiagnosticSummary {
  readonly environment: ApplicationEnvironment;
  readonly deploymentProfile: DeploymentProfile;
  readonly applicationName: string;
  readonly serviceName: string;
  readonly http: HttpConfig;
  readonly logging: LoggingConfig;
  readonly enabledModulesCount: number;
  readonly enabledModules: readonly string[];
  readonly databaseConnectionConfigured: boolean;
  readonly databaseConnectionUrl: "[REDACTED]" | "[UNSET]";
  readonly databaseSslEnabled: boolean;
  readonly databaseSchema: string | undefined;
  readonly apiEngineProfile: string;
}

/**
 * Contract representing a synchronous configuration loader function (useful for Bootstrap DI/testing).
 */
export interface ApplicationConfigLoader {
  (input?: ConfigurationLoadInput): OperationResult<ApplicationConfig, ConfigurationError>;
}
```

### 8.2 Application Configuration Schema Summary

| Section | Field | Type | Required / Optional | Constraints |
|---|---|---|---|---|
| Root | `environment` | `ApplicationEnvironment` | Required (default `"development"`) | One of 4 approved environments |
| Root | `deploymentProfile` | `DeploymentProfile` | Required (`dev`/`test` default `"local-development"`) | One of 5 approved profiles; cannot be `"local-development"` in `"production"` |
| Root | `applicationName` | `string` | Required (default `"erp-application"`) | Trimmed non-empty string, length `1..64` |
| Root | `serviceName` | `string` | Required (default `"erp-backend"`) | Trimmed non-empty string, length `1..64` |
| `http` | `host` | `string` | Required (default `"127.0.0.1"`) | Trimmed non-empty string, length `1..255`, no whitespace inside |
| `http` | `port` | `number` | Required (`dev`/`test` default `3000`) | Strict integer, `1 <= port <= 65535` |
| `http` | `trustProxy` | `boolean` | Required (default `false`) | Strict boolean (`"true"` / `"false"`) |
| `logging` | `level` | `LogLevel` | Required (env-aware default) | One of `"trace" \| "debug" \| "info" \| "warn" \| "error" \| "fatal"` |
| `modules` | `enabled` | `readonly string[]` | Required (default `[]`) | Deduplicated array of slugs matching `/^[a-z][a-z0-9-]{0,63}$/` |
| `databaseInput` | `connectionUrl` | `string \| undefined` | Required in `staging`/`production`; Optional in `dev`/`test` | Non-empty untrimmed URI starting with `postgres://` or `postgresql://`; **Secret** |
| `databaseInput` | `sslEnabled` | `boolean` | Required (default `false` non-prod, `true` prod/staging) | Strict boolean |
| `databaseInput` | `schema` | `string \| undefined` | Optional (default `undefined`) | If set, matches `/^[a-z_][a-z0-9_]{0,62}$/` |
| `apiEngineInput` | `configProfile` | `string` | Required (default `"default"`) | Lowercase slug `/^[a-z][a-z0-9-]{0,63}$/` |

### 8.3 Public Functions and Interfaces

تُصدّر `src/core/config/index.ts` **6 دوال عامة فقط** بالإضافة إلى الأنواع والعقد `ApplicationConfigLoader`:

```typescript
export function loadApplicationConfig(
  input?: ConfigurationLoadInput
): OperationResult<ApplicationConfig, ConfigurationError>;

export function getDatabaseConfigInput(
  config: ApplicationConfig
): DatabaseConfigInput;

export function getApiEngineConfigInput(
  config: ApplicationConfig
): ApiEngineConfigInput;

export function getModuleActivationConfig(
  config: ApplicationConfig
): ModulesConfig;

export function formatConfigurationErrorForLog(
  error: ConfigurationError
): string;

export function createSafeConfigDiagnosticSummary(
  config: ApplicationConfig
): ConfigurationDiagnosticSummary;
```

### 8.4 Consumer Obligations

1. يجب على `Application Bootstrap` (`G09`) استدعاء `loadApplicationConfig()` قبل تهيئة أي مكوّن آخر وفحص `result.ok` صراحةً.
2. لا يُسمح لأي مستهلك بتعديل الكائن المُرجع أو أي من خصائصه المتداخلة (وهو مجمّد بالفعل بـ `Object.freeze`).
3. يجب على `Bootstrap` استخدام `createSafeConfigDiagnosticSummary(config)` عند تسجيل إعدادات الإقلاع، ويُحظر تسجيل `config` أو `config.databaseInput` خامًا.
4. يجب تمرير الشرائح المقيدة فقط عبر `getDatabaseConfigInput`, `getApiEngineConfigInput`, و`getModuleActivationConfig` بدل تمرير كائن `ApplicationConfig` الكامل للأنظمة الفرعية.

---

## 09. G04.05 — Loading, Resolution and Validation

### 9.1 Loading Algorithm

#### Diagram 04 — Configuration Processing Flow (`R05`–`R10`)

```mermaid
flowchart TD
    Start["Input: rawInput (ConfigurationLoadInput?)"] --> Prep["Step 1: prepareConfigurationInput(rawInput) — Descriptor-Based Own-Property Inspection (R05/R06)"]
    Prep --> PrepOk{"Preparation ok?"}
    PrepOk -->|No| PrepFail["Return { ok: false, error } (No Getter/Proxy Leak — R10)"]
    PrepOk -->|Yes| EnvFirst["Step 2: Resolve environment & nodeEnvironment Marker"]
    EnvFirst --> LoadDefaults["Step 3: Resolve Safe Env-Aware Defaults"]
    LoadDefaults --> ParseAll["Step 4: Resolve & Parse All Fields from Prepared Containers (Accumulate Issues)"]
    ParseAll --> CrossVal["Step 5: validateCrossFieldRules(CrossFieldValidationInput) (R07)"]
    CrossVal --> HasIssues{"issues.length > 0?"}
    HasIssues -->|Yes| Fail["Return { ok: false, error: ConfigurationError }"]
    HasIssues -->|No| Complete["Step 6: assembleValidatedConfig(parsed) — Type-Safe Completeness & Owned Copy (R08/R09)"]
    Complete --> CompOk{"Complete?"}
    CompOk -->|No| InvFail["Return { ok: false, error: INTERNAL_INVARIANT_VIOLATION }"]
    CompOk -->|Yes| Freeze["Step 7: deepFreezeApplicationConfig(ownedConfig) -> Return { ok: true, value }"]
```

#### الخوارزمية المعيارية الحتمية (`R05`–`R10`)

```typescript
type NodeEnvironmentMarker = ApplicationEnvironment | "missing" | "invalid";
type DatabaseUrlValidationState = "missing" | "invalid" | "valid";

interface PreparedEnvironmentInput {
  readonly APP_ENV?: unknown;
  readonly NODE_ENV?: unknown;
  readonly APP_DEPLOYMENT_PROFILE?: unknown;
  readonly APP_NAME?: unknown;
  readonly APP_SERVICE_NAME?: unknown;
  readonly HTTP_HOST?: unknown;
  readonly HTTP_PORT?: unknown;
  readonly HTTP_TRUST_PROXY?: unknown;
  readonly LOG_LEVEL?: unknown;
  readonly APP_ENABLED_MODULES?: unknown;
  readonly DATABASE_URL?: unknown;
  readonly DATABASE_SSL?: unknown;
  readonly DATABASE_SCHEMA?: unknown;
  readonly API_ENGINE_PROFILE?: unknown;
}

interface PreparedApplicationOverrides {
  readonly environment?: unknown;
  readonly deploymentProfile?: unknown;
  readonly applicationName?: unknown;
  readonly serviceName?: unknown;
  readonly http?: { readonly host?: unknown; readonly port?: unknown; readonly trustProxy?: unknown };
  readonly logging?: { readonly level?: unknown };
  readonly modules?: { readonly enabled?: readonly unknown[] };
  readonly databaseInput?: { readonly connectionUrl?: unknown; readonly sslEnabled?: unknown; readonly schema?: unknown };
  readonly apiEngineInput?: { readonly configProfile?: unknown };
}

interface PreparedConfigurationInput {
  readonly env: PreparedEnvironmentInput;
  readonly overrides: PreparedApplicationOverrides;
}

interface CrossFieldValidationInput {
  readonly environment: ApplicationEnvironment | undefined;
  readonly nodeEnvironment: NodeEnvironmentMarker;
  readonly deploymentProfile: DeploymentProfile | undefined;
  readonly httpTrustProxy: boolean | undefined;
  readonly databaseSslEnabled: boolean | undefined;
  readonly databaseUrlState: DatabaseUrlValidationState;
  readonly issues: ConfigurationValidationIssue[];
}

interface ParsedApplicationConfig {
  readonly environment: ApplicationEnvironment | undefined;
  readonly deploymentProfile: DeploymentProfile | undefined;
  readonly applicationName: string | undefined;
  readonly serviceName: string | undefined;
  readonly httpHost: string | undefined;
  readonly httpPort: number | undefined;
  readonly httpTrustProxy: boolean | undefined;
  readonly logLevel: LogLevel | undefined;
  readonly enabledModules: readonly string[] | undefined;
  readonly dbConnectionUrl: string | undefined;
  readonly dbSslEnabled: boolean | undefined;
  readonly dbSchema: string | undefined;
  readonly apiEngineProfile: string | undefined;
}

function loadApplicationConfig(
  rawInput: ConfigurationLoadInput = {}
): OperationResult<ApplicationConfig, ConfigurationError> {
  try {
    // Phase 0 (R05/R06): Safe descriptor-based input container preparation (no raw property reads)
    const preparedResult = prepareConfigurationInput(rawInput);
    if (!preparedResult.ok) {
      return preparedResult;
    }
    const { env: preparedEnv, overrides: preparedOverrides } = preparedResult.value;
    const issues: ConfigurationValidationIssue[] = [];

    // Phase 1 (R07): Resolve NODE_ENV marker & application environment
    const nodeEnvironment = resolveNodeEnvironmentMarker(preparedEnv.NODE_ENV, issues);
    const resolvedEnvironment = resolveEnvironmentField(preparedOverrides, preparedEnv, nodeEnvironment, issues);
    const effectiveEnv: ApplicationEnvironment = resolvedEnvironment ?? "development";
    const defaults = getSafeDefaultsForEnvironment(effectiveEnv);

    // Phase 2: Resolve & parse all fields from safely prepared containers
    const deploymentProfile = resolveDeploymentProfile(preparedOverrides, preparedEnv, effectiveEnv, defaults, issues);
    const applicationName = resolveBoundedString("applicationName", "APP_NAME", preparedOverrides.applicationName, preparedEnv.APP_NAME, defaults.applicationName, 64, issues);
    const serviceName = resolveBoundedString("serviceName", "APP_SERVICE_NAME", preparedOverrides.serviceName, preparedEnv.APP_SERVICE_NAME, defaults.serviceName, 64, issues);
    const httpHost = resolveHostString(preparedOverrides.http?.host, preparedEnv.HTTP_HOST, defaults.httpHost, issues);
    const httpPort = resolveHttpPort(preparedOverrides.http?.port, preparedEnv.HTTP_PORT, effectiveEnv, defaults.httpPort, issues);
    const httpTrustProxy = resolveStrictBoolean("http.trustProxy", "HTTP_TRUST_PROXY", preparedOverrides.http?.trustProxy, preparedEnv.HTTP_TRUST_PROXY, defaults.httpTrustProxy, issues);
    const logLevel = resolveLogLevel(preparedOverrides.logging?.level, preparedEnv.LOG_LEVEL, defaults.logLevel, issues);
    const enabledModules = resolveEnabledModules(preparedOverrides.modules?.enabled, preparedEnv.APP_ENABLED_MODULES, issues);
    const dbUrlOutcome = resolveDatabaseUrlWithState(preparedOverrides.databaseInput?.connectionUrl, preparedEnv.DATABASE_URL, effectiveEnv, issues);
    const dbSslEnabled = resolveStrictBoolean("databaseInput.sslEnabled", "DATABASE_SSL", preparedOverrides.databaseInput?.sslEnabled, preparedEnv.DATABASE_SSL, defaults.databaseSslEnabled, issues);
    const dbSchema = resolveOptionalSqlIdentifier(preparedOverrides.databaseInput?.schema, preparedEnv.DATABASE_SCHEMA, issues);
    const apiEngineProfile = resolveSlugField("apiEngineInput.configProfile", "API_ENGINE_PROFILE", preparedOverrides.apiEngineInput?.configProfile, preparedEnv.API_ENGINE_PROFILE, defaults.apiEngineProfile, issues);

    // Phase 3 (R07): Cross-field validation with complete required inputs (mutates `issues` in deterministic order)
    validateCrossFieldRules({
      environment: resolvedEnvironment,
      nodeEnvironment,
      deploymentProfile,
      httpTrustProxy,
      databaseSslEnabled: dbSslEnabled,
      databaseUrlState: dbUrlOutcome.state,
      issues,
    });

    // Phase 4: Atomic publication — reject accumulated validation issues
    if (issues.length > 0) {
      return { ok: false, error: createConfigurationError(issues) };
    }

    // Phase 5 (R08/R09): Type-safe completeness verification & newly owned assembly (ZERO non-null `!` assertions)
    const assembled = assembleValidatedConfig({
      environment: resolvedEnvironment,
      deploymentProfile,
      applicationName,
      serviceName,
      httpHost,
      httpPort,
      httpTrustProxy,
      logLevel,
      enabledModules,
      dbConnectionUrl: dbUrlOutcome.value,
      dbSslEnabled,
      dbSchema,
      apiEngineProfile,
    });
    if (!assembled.ok) {
      return assembled;
    }

    // Phase 6 (R08): Freeze exclusively loader-owned output structures
    return { ok: true, value: deepFreezeApplicationConfig(assembled.value) };
  } catch {
    // R10: Controlled public OperationResult boundary — never leak raw exceptions
    return {
      ok: false,
      error: createConfigurationError([{
        field: "configuration",
        code: "INTERNAL_INVARIANT_VIOLATION",
        message: "Unexpected configuration processing failure.",
        source: "override",
      }]),
    };
  }
}
```

- **عقد `prepareConfigurationInput(rawInput: unknown)` (`R05`, `R06`):** يتحقق من أن `rawInput` كائن سجل صالح عبر `isPlainRecord` (`G03`)، ويفحص مفاتيح `rawInput` و`overrides` عبر `Reflect.ownKeys` و`Object.getOwnPropertyDescriptor` داخل `try/catch`: يرفض مفاتيح `Symbol` والمفاتيح المجهولة (`UNKNOWN_OVERRIDE_KEY`) والمفاتيح المحظورة (`__proto__`/`constructor`/`prototype` → `UNSAFE_OVERRIDE`) والخصائص غير القابلة للعد و`getters`/`setters` (`UNSAFE_OVERRIDE`)، ويفحص مصفوفة `overrides.modules.enabled` بفحص `Array.isArray` مع واصف كل فهرس (رفض المصفوفات المتفرقة `Sparse` والـ getters) ونسخها في مصفوفة جديدة. أما `env` (سواء `process.env` أو كائن محقون) فيُقرأ فقط للمفاتيح الـ 14 المعروفة عبر `Object.getOwnPropertyDescriptor` دون رفض متغيرات نظام التشغيل الأخرى.
- **عقد `assembleValidatedConfig(parsed: ParsedApplicationConfig)` (`R08`, `R09`):** يتحقق صراحةً (`if (parsed.environment === undefined || ... )`) من وجود جميع الحقول الإلزامية دون استخدام `!`؛ إن فشل أي ثابت داخلي يُرجع `INTERNAL_INVARIANT_VIOLATION`، وإلا يبني كائنات متداخلة جديدة ومصفوفة جديدة `[...parsed.enabledModules]` مملوكة حصريًا للـ Loader.
- **عقد `deepFreezeApplicationConfig(config: ApplicationConfig): ApplicationConfig` (`R08`):** شرطها المسبق أن الكائن وكائناته ومصفوفاته مملوكة حصريًا للـ Loader؛ تجمّد `config.modules.enabled` ثم الكائنات الفرعية الخمسة (`http`, `logging`, `modules`, `databaseInput`, `apiEngineInput`) ثم الجذر `config` دون لمس أي كائن يملكه المستدعي.

### 9.2 Source Resolution & Merge Semantics

- **الحسم على مستوى الحقل (`Field-Level Resolution`):** تُحسم الأولوية لكل حقل على حدة (`override` → `env` → `default`) دون دمج عميق عشوائي (`No Implicit Deep Merge`).
- **التحقق الصارم من `input.overrides` (`F25`):** تُفحص مفاتيح `overrides` (العليا والمتداخلة) مقابل قائمة المفاتيح المسموحة فقط باستخدام `Object.getOwnPropertyDescriptor` (دون استدعاء `getters`)؛ يُرفض أي مفتاح مجهول (`UNKNOWN_OVERRIDE_KEY`) أو مفتاح خطر (`__proto__`/`constructor`/`prototype` → `UNSAFE_OVERRIDE`) أو قيمة `null` (`INVALID_TYPE`)، بينما يُعد `undefined` فقط غيابًا.
- **مفاتيح البيئة غير المعروفة (`Unknown Env Vars`):** تُتجاهل بأمان في `input.env` لأن `process.env` في أنظمة التشغيل يحتوي طبيعيًا على متغيرات خارجية (`PATH`, `HOME`, `SYSTEMROOT`...).
- **ملكية المدخلات وعدم تعديلها (`F29`):** لا تعدّل `loadApplicationConfig()` ولا تجمّد أي كائن أو مصفوفة يمرّرها المستدعي (`input`, `input.env`, `input.overrides`, `overrides.modules.enabled`)؛ بل تنشئ كائنات ومصفوفات مملوكة جديدة (مع نسخ `[...enabledModules]`) وتجمّد المخرج المملوك لها فقط.

### 9.3 Parsing Rules

| Type | Exact Parsing Rules | Rejected Inputs |
|---|---|---|
| **Non-Secret String** | يُقص الفراغ الطرفي (`trim()`). يجب أن يكون الطول ضمن النطاق المحدد (`1..maxLen`). | `""`, `"   "`, طول أكبر من الحد. |
| **Secret String (`DATABASE_URL`)** | **لا يُقص الفراغ (`No Trimming`)** لأن المسافات قد تكون جزءًا من سر أو دلالة خطأ. يُرفض الفارغ أو المحتوي فقط على فراغات، ويُتحقق من البادئة `postgres://` أو `postgresql://` فقط. | `""`, `"   "`, `"http://..."`, `"mysql://..."`. |
| **Strict Boolean** | يقبل فقط `"true"` أو `"false"` بعد قص الفراغ وتحويل الحروف للصغيرة (`trim().toLowerCase()`). في `overrides` يقبل `boolean` فقط. | `"1"`, `"0"`, `"yes"`, `"no"`, `"on"`, `"off"`, `""`. |
| **Port Integer** | يقبل في `env` فقط السلاسل المطابقة لـ `/^\d+$/` بعد `trim()`، ثم `Number(trimmed)` والتحقق من `Number.isSafeInteger(n)` و`1 <= n <= 65535`. في `overrides` يقبل `typeof v === "number" && Number.isSafeInteger(v)`. | `"3000.5"`, `"3000px"`, `"0"`, `"-1"`, `"70000"`, `"NaN"`, `""`, `"1e3"`. |
| **Enumeration** | يقبل بعد `trim()` القيم المدرجة بالضبط في القائمة المعتمدة (حساس لحالة الأحرف أو lowercase وفق الجدول). | أي قيمة خارج المجموعة أو `""`. |
| **Slug List (`APP_ENABLED_MODULES`)** | إذا كان النص خامًا وفارغًا تمامًا (`""`) أو فراغات فقط → يعيد `[]` (قائمة فارغة صالحة فقط لهذا الحقل القائم على القائمة). وإلا يُفصل بـ `,`، يُقص كل عنصر، يُرفض أي عنصر فارغ مثل `"sales,,inventory"` أو غير مطابق لـ `/^[a-z][a-z0-9-]{0,63}$/`، ثم تُزال التكرارات مع حفظ الترتيب باستخدام `deduplicateStrings()` من `G03`. | `"sales,,hr"`, `"Invalid_Name"`, `"123mod"`. |

### 9.4 Default Handling

| Environment | `deploymentProfile` | `http.port` | `logging.level` | `databaseInput.sslEnabled` | `databaseInput.connectionUrl` |
|---|---|---|---|---|---|
| `development` | `"local-development"` | `3000` | `"debug"` | `false` | `undefined` (optional) |
| `testing` | `"local-development"` | `3000` | `"warn"` | `false` | `undefined` (optional) |
| `staging` | **Required (No Default)** | **Required (No Default)** | `"info"` | `true` | **Required (No Default)** |
| `production` | **Required (No Default)** | **Required (No Default)** | `"info"` | `true` | **Required (No Default)** |

- **قواعد القيم الافتراضية:** لا يُطبّق أي افتراضي على حقل سرّي مطلقًا. لا يُطبّق الافتراضي إلا عندما تكون القيمة `undefined` في كل من `overrides` و`env`.

### 9.5 Validation Rules

- **اختيار نهج التحقق (`G04-DEC-04`):** اعتماد **التحقق الصريح الأصلي (`Native Explicit Validation`)** بدون `Zod` لأن `Zod` ما زالت معلقة الموافقة في `G01`، ولأن عدد حقول `G04` محدود (13 حقلًا) ما يجعل التحقق الأصلي أكثر شفافية وأقل اعتمادية وأدق في منع تسريب الأسرار.
- **التحقق البنيوي والدلالي (`Structural & Semantic`):** كل حقل يتحقق من النوع، التنسيق، النطاق، والعضوية في التعداد.
- **التحقق المتقاطع وقواعد الأمان (`Cross-Field & V1 Safety Rules` — `F20`, `F21`, `F22`, `F28`, `F37`):**
  1. **اتساق التجميع (`F28`):** تُحفظ ترتيبية التحقق الحتمية، لا يُضاف أكثر من خطأ واحد لنفس المتطلب الفاشل، ولا تُشغّل قواعد التحقق المتقاطع المعتمدة على حقل فشل تحليله سابقًا.
  2. **تعارض `NODE_ENV` وبيئة الإنتاج (`F20`):** إذا كان `NODE_ENV === "production"` يُرفض `environment` إذا كان `"development"` أو `"testing"` (`CROSS_FIELD_CONFLICT`)؛ وإذا كان `environment` يساوي `"production"` أو `"staging"` بينما `NODE_ENV` يساوي `"development"` أو `"test"` أو `"testing"` يُرفض أيضًا (`CROSS_FIELD_CONFLICT`).
  3. **أهلية ملفات النشر في `V1` (`F22`):** تُقبل القيم الخمس معماريًا، لكن `V1` يدعم التشغيل الفعلي لـ `"local-development"` و`"single-instance-production"` فقط؛ اختيار أي من الملفات الثلاثة المستقبلية (`multi-instance-production`, `standalone-service`, `distributed-worker`) يرفضه بـ `UNSUPPORTED_IN_V1` دون استبدال صامت. كما يُرفض `"local-development"` في `"production"` و`"staging"` (`CROSS_FIELD_CONFLICT`).
  4. **حماية الوكيل الموثوق (`F21`):** في `V1` يُقبل `http.trustProxy === false` فقط؛ تمرير `HTTP_TRUST_PROXY=true` أو `overrides.http.trustProxy === true` يُرفض بـ `UNSUPPORTED_IN_V1` حتى تُصمّم سياسة `G08/G09 — Explicit Trusted Proxy Policy`.
  5. **إلزامية TLS والرابط في الإنتاج والتجهيز (`F37`):** في `"production"` و`"staging"`، غياب `DATABASE_URL` → `MISSING_REQUIRED`، وتعطيل `DATABASE_SSL=false` → `CROSS_FIELD_CONFLICT` (متطابقًا مع `G05`).
  6. **حدود مسؤولية `DATABASE_URL` (`F23`):** تتحقق `G04` فقط من الوجود والبادئة (`postgres://`/`postgresql://`)، بينما يملك `G05` التحقق النهائي من بنية الرابط ومعاملاته وسياسة TLS.

### 9.6 Failure Behavior & Atomic Publication

- **تجميع كامل للأخطاء (`Aggregate All Issues`):** لا تتوقف `loadApplicationConfig()` عند أول خطأ بل تجمع جميع مشكلات الإعدادات في `ConfigurationError.issues` لمساعدة المهندس على إصلاح كل المشكلات في دورة إقلاع واحدة.
- **النشر الذري (`Atomic Publication`):** إذا كان `issues.length > 0` تُعيد الدالة `{ ok: false, error }` فقط، ولا يُعاد ولا يُنشر أي كائن `ApplicationConfig` جزئي.
- **عدم الرمي (`No Uncaught Throw`):** أخطاء مدخلات الإعدادات تُعاد عبر `OperationResult` ولا تُرمى كاستثناءات غير مقيدة.

---

## 10. G04.06 — Access, State and Lifecycle

### 10.1 Configuration Access

- **لا يوجد وصول عالمي (`No Global getConfig()`):** يُمنع تصدير دالة عالمية تقرأ حالة مخزّنة داخليًا لأن ذلك يُخفي الاعتماديات ويكسر العزل بين الاختبارات.
- **التمرير الصريح المقيد بالنطاق (`Explicit Scoped Passing`):** يستدعي `Application Bootstrap` (`G09`) دالة `loadApplicationConfig()`، ثم يمرّر لكل نظام فرعي الشريحة الخاصة به فقط باستخدام:
  - `getDatabaseConfigInput(config)` → `G05`
  - `getModuleActivationConfig(config)` → `G07`
  - `getApiEngineConfigInput(config)` → `G08`

### 10.2 State Ownership

- `src/core/config/` **عديمة الحالة (`Stateless`)** تمامًا؛ لا تخزّن أي مرجع في ذاكرة الوحدة (`Module-Level Cache`).
- **`Application Bootstrap` (`G09`)** هو المالك الوحيد لمرجع `ApplicationConfig` طوال عمر العملية بعد نجاح التحميل.

### 10.3 Immutability

- تقوم دالة داخلية (`deepFreezeApplicationConfig`) بتجميد `ApplicationConfig` وجميع كائناته الفرعية (`http`, `logging`, `modules`, `modules.enabled`, `databaseInput`, `apiEngineInput`) باستخدام `Object.freeze()` قبل إرجاعه.
- أي محاولة تعديل في وقت التشغيل في الوضع الصارم (`strict mode`) ترمي `TypeError` فورًا.

### 10.4 Initialization & Startup Failure Behavior

#### Diagram 05 — Configuration Lifecycle

```mermaid
stateDiagram-v2
    [*] --> RawInput: Bootstrap invokes loadApplicationConfig()
    RawInput --> ParsingAndValidation: Resolve precedence, parse & validate
    ParsingAndValidation --> Failed: issues.length > 0
    ParsingAndValidation --> ValidatedFrozen: issues.length === 0 (Deep Freeze)
    Failed --> BootstrapHandlesError: Return { ok: false, error } (No process.exit in G04)
    BootstrapHandlesError --> [*]: Bootstrap logs redacted error & aborts startup
    ValidatedFrozen --> OwnedByBootstrap: Return { ok: true, value: ApplicationConfig }
    OwnedByBootstrap --> ScopedDistribution: Deliver slices to G05 / G07 / G08
    ScopedDistribution --> RunningStatic: Immutable for process lifetime (V1)
    RunningStatic --> [*]: Graceful shutdown owned by G09
```

- **فشل الإقلاع (`Startup Failure`):** لا تستدعي `G04` دالة `process.exit()` ولا تكتب مباشرةً على `console.error`. تعيد `G04` كائن `ConfigurationError` آمنًا إلى `G09 Bootstrap`، وهو وحده من يقرّر تسجيل الخطأ عبر `formatConfigurationErrorForLog(error)` وإنهاء عملية الإقلاع برمز خروج مناسب.

### 10.5 Runtime Update Policy

- **قرار الإصدار الأول (`G04-DEC-09`):** **`Startup-Only / Static`**. لا يدعم `G04` إعادة تحميل حي (`Hot Reload`) ولا مراقبة ملفات (`File Watching`) ولا عمليات خلفية (`Background Polling`).
- **التطور المستقبلي:** إذا تطلّبت المراحل المستقبلية إعدادات تشغيلية ديناميكية ذات إصدارات (`Versioned Config Provider` / `Rollout`)، فإن موقعها المعماري المعتمد هو داخل `API Engine Configuration Manager` (`BE-C038`, `BE Report §10.4`) وليس عبر تحويل `Core Configuration` إلى خدمة موزّعة.

---

## 11. G04.07 — Security and Error Handling

### 11.1 Configuration Security Model

1. **التصنيف الأمني الصريح:** الحقل `databaseInput.connectionUrl` (`DATABASE_URL`) مُصنّف **`Secret / Sensitive`** وقد يحتوي على اسم مستخدم وكلمة مرور قاعدة البيانات.
2. **حظر تسريب الأسرار (`Zero Secret Leakage`):**
   - لا تتضمن `ConfigurationValidationIssue.message` أبدًا القيمة الخام لـ `DATABASE_URL` أو أي جزء منها.
   - لا تتضمن `ConfigurationDiagnosticSummary` القيمة الخام أبدًا؛ بل تُظهر حرفيًا `"[REDACTED]"` عند التعيين أو `"[UNSET]"` عند الغياب.
   - لا تُصدَّر إعدادات `G04` إلى الواجهة الأمامية (`Frontend`) تحت أي ظرف.
3. **البيانات غير الموثوقة (`Untrusted Inputs`):** تُعامل جميع قيم `input.env` كمدخلات غير موثوقة تخضع للتحقق الصارم من الطول والتنسيق والنطاق قبل قبولها، ولا يُمرّر أي نص خام إلى `eval` أو `new Function` أو أوامر shell.
4. **لا توجد بيانات اعتماد حقيقية:** لا يُسمح بوضع كلمات مرور أو روابط إنتاجية حقيقية في الكود أو القيم الافتراضية أو الأمثلة أو الاختبارات.

### 11.2 Safe Error Contract & Formatting

- يلتزم `ConfigurationError` بالهيكل الثابت `{ name: "ConfigurationError", message, issues }`.
- تقوم `formatConfigurationErrorForLog(error)` بتنسيق الأخطاء في نص متعدّد الأسطر يعرض فقط: `[code] field (envVar) [source]: safeMessage` دون طباعة أي قيم خام.

---

## 12. Component Catalog and Detailed Design

تم اختيار **6 مكونات متماسكة فقط** داخل `src/core/config/` (دون أي مديرين افتراضيين أو طبقات زائدة):

| Component ID | Component Name | Target File | Exposure |
|---|---|---|---|
| `G04-COMP-01` | Configuration Types & Contracts | `src/core/config/configuration.types.ts` | Public (via `index.ts`) |
| `G04-COMP-02` | Configuration Defaults | `src/core/config/configuration.defaults.ts` | Internal Only |
| `G04-COMP-03` | Configuration Parsers | `src/core/config/configuration.parsers.ts` | Internal Only |
| `G04-COMP-04` | Configuration Errors & Diagnostics | `src/core/config/configuration.errors.ts` | Partial Public (`formatConfigurationErrorForLog`, `createSafeConfigDiagnosticSummary`) |
| `G04-COMP-05` | Configuration Validator | `src/core/config/configuration.validator.ts` | Internal Only |
| `G04-COMP-06` | Configuration Loader & Scope Selectors | `src/core/config/configuration.loader.ts` | Public (via `index.ts`) |

### 12.1 `G04-COMP-01` — Configuration Types & Contracts (`configuration.types.ts`)
- **A. Responsibility:** تعريف جميع أنواع TypeScript وعقود الإعدادات الخام والمُتحقق منها والأخطاء وملخص التشخيص.
- **B. Public Interface:** جميع الأنواع والواجهات الموثّقة في القسم `8.1` (`16` نوعًا عامًا + عقد `ApplicationConfigLoader`).
- **C. Internal Functions:** لا يوجد (ملف أنواع وعقود خالص).
- **D. Input / E. Output:** تعريفات ساكنة في وقت الترجمة (`Compile-Time Only`).
- **F. Internal Algorithm:** غير منطبق.
- **G. Dependencies:** `LogLevel` (`G03`), `OperationResult` (`G03`).
- **H. State:** عديم الحالة (`None`).
- **I. Error Behavior:** غير منطبق.
- **J. Security:** يوثّق حقل `databaseInput.connectionUrl` كحقل حساس ويقيّد `ConfigurationDiagnosticSummary.databaseConnectionUrl` حرفيًا بـ `"[REDACTED]" | "[UNSET]"`.
- **K. Testing:** التحقق من توافق الأنواع مع `strict: true` و`exactOptionalPropertyTypes` إن فُعّلت.
- **L. Acceptance:** صفر `any`، جميع الخصائص `readonly`.

### 12.2 `G04-COMP-02` — Configuration Defaults (`configuration.defaults.ts`)
- **A. Responsibility:** توفير القيم الافتراضية الآمنة غير السرية تبعًا للبيئة (`ApplicationEnvironment`).
- **B. Public Interface:** داخلي فقط (`Internal Only`).
- **C. Internal Functions:** `getSafeDefaultsForEnvironment(environment: ApplicationEnvironment): SafeEnvironmentDefaults`.
- **D. Input:** `ApplicationEnvironment`.
- **E. Output:** كائن `SafeEnvironmentDefaults` مجمّد يحتوي على الافتراضيات غير السرية فقط (مع `httpPort: undefined` و`deploymentProfile: undefined` في `staging`/`production`).
- **F. Internal Algorithm:** جدول مطابقة حتمي (`switch` أو خريطة ثابتة `Record<ApplicationEnvironment, SafeEnvironmentDefaults>`).
- **G. Dependencies:** `G04-COMP-01`.
- **H. State:** ثوابت مجمّدة فقط (`Readonly Constants`).
- **I. Error Behavior:** لا يرمي استثناءات.
- **J. Security:** لا يحتوي مطلقًا على أي سر أو رابط اتصال قاعدة بيانات.
- **K. Testing:** اختبارات `TC-DEF-01` و`TC-DEF-02`.
- **L. Acceptance:** `staging`/`production` لا تملك افتراضيات لـ `deploymentProfile`, `httpPort`, أو `databaseUrl`.

### 12.3 `G04-COMP-03` — Configuration Parsers (`configuration.parsers.ts`) (`F24`)
- **A. Responsibility:** تحليل النصوص الخام من `env` والتحقق البدائي من أنواع `overrides` بصرامة وحتمية دون تسريب أسرار.
- **B. Public Interface:** داخلي فقط (`Internal Only`).
- **C. Exact Internal Function Signatures (`F24`):**
```typescript
type ParseOutcome<T> = { readonly ok: true; readonly value: T } | { readonly ok: false; readonly issue: ConfigurationValidationIssue };
interface ParseFieldMeta { readonly field: string; readonly envVar?: string; readonly source: ConfigurationSourceKind; }

function parseNodeEnvFallback(raw: string, meta: ParseFieldMeta): ParseOutcome<ApplicationEnvironment>;
function parseNonEmptyString(raw: unknown, maxLen: number, meta: ParseFieldMeta): ParseOutcome<string>;
function parseHostString(raw: unknown, meta: ParseFieldMeta): ParseOutcome<string>;
function parseSecretPostgresUrl(raw: unknown, meta: ParseFieldMeta): ParseOutcome<string>;
function parseStrictBoolean(raw: unknown, meta: ParseFieldMeta): ParseOutcome<boolean>;
function parsePortInteger(raw: unknown, meta: ParseFieldMeta): ParseOutcome<number>;
function parseEnumValue<T extends string>(raw: unknown, allowed: readonly T[], meta: ParseFieldMeta): ParseOutcome<T>;
function parseSlug(raw: unknown, meta: ParseFieldMeta): ParseOutcome<string>;
function parseSlugList(raw: unknown, meta: ParseFieldMeta): ParseOutcome<readonly string[]>;
function parseSqlIdentifier(raw: unknown, meta: ParseFieldMeta): ParseOutcome<string>;
function validateOverrideStructure(overrides: unknown, issues: ConfigurationValidationIssue[]): void;
```
- **D. Input / E. Output:** مدخلات خام مع `ParseFieldMeta` تعيد `ParseOutcome<T>` حتمي دون رمي استثناءات.
- **F. Internal Algorithm:** تطبيق قواعد القسم `9.3` بدقة (قص الفراغ لغير الأسرار، عدم قص الأسرار، `NODE_ENV=test → "testing"`، فحص regex صارم للأرقام والمعرّفات، رفض المفاتيح المجهولة و`null` في `overrides` عبر `Object.getOwnPropertyDescriptor`، وإزالة تكرار القوائم عبر `deduplicateStrings`).
- **G. Dependencies:** `G04-COMP-01`, `isNonEmptyString`, `deduplicateStrings` (`G03`).
- **H. State / I. Error Behavior / J. Security:** دوال نقية عديمة الحالة؛ `parseSecretPostgresUrl` لا تُدرج القيمة المرفوضة أبدًا داخل `issue.message`.
- **K. Testing:** اختبارات `TC-PRS-01` إلى `TC-PRS-09` و`TC-OVR-01`.
- **L. Acceptance:** قبول `"true"`/`"false"` فقط، رفض `"1"`/`"0"`/`"yes"`، رفض الكسور و`0` و`65536` في المنفذ، ورفض مفاتيح `overrides` المجهولة.

### 12.4 `G04-COMP-04` — Configuration Errors & Diagnostics (`configuration.errors.ts`)
- **A. Responsibility:** بناء كائن `ConfigurationError` المجمّد، تنسيقه للتسجيل الآمن، وإنشاء ملخص التشخيص المنقّح.
- **B. Public Interface:** `formatConfigurationErrorForLog(error)`, `createSafeConfigDiagnosticSummary(config)`.
- **C. Internal Functions:** `createConfigurationError(issues: readonly ConfigurationValidationIssue[]): ConfigurationError`.
- **D. Input:** مصفوفة `ConfigurationValidationIssue[]` أو `ConfigurationError` أو `ApplicationConfig`.
- **E. Output:** `ConfigurationError` مجمّد / `string` آمن للتسجيل / `ConfigurationDiagnosticSummary` مجمّد ومنقّح.
- **F. Internal Algorithm:** نسخ وتجميد مصفوفة `issues`؛ استبدال `databaseInput.connectionUrl` بـ `"[REDACTED]"` إذا كان معرّفًا وإلا `"[UNSET]"`.
- **G. Dependencies:** `G04-COMP-01`.
- **H. State:** عديم الحالة.
- **I. Error Behavior:** لا يرمي استثناءات.
- **J. Security:** ضمان 100% عدم ظهور `connectionUrl` في المخرجات.
- **K. Testing:** اختبارات `TC-SEC-01` و`TC-SEC-02`.
- **L. Acceptance:** أي سر ممرّر في الإعدادات لا يظهر أبدًا في مخرجات التنسيق أو التشخيص.

### 12.5 `G04-COMP-05` — Configuration Validator (`configuration.validator.ts`)
- **A. Responsibility:** تنفيذ قواعد التحقق المتقاطع وقواعد الأمان الإنتاجية التي تعتمد على أكثر من حقل.
- **B. Public Interface:** داخلي فقط (`Internal Only`).
- **C. Internal Functions:** `validateCrossFieldRules(ctx: CrossFieldValidationContext): void`.
- **D. Input:** القيم المُحلّلة الأولية ومصفوفة `issues` القابلة للتجميع داخل دورة التحميل.
- **E. Output:** إضافة أي مخالفات `CROSS_FIELD_CONFLICT` أو `MISSING_REQUIRED` إلى `issues`.
- **F. Internal Algorithm:** فحص منع `local-development` في `production`، وفحص إلزامية `DATABASE_URL` في `staging`/`production`.
- **G. Dependencies:** `G04-COMP-01`.
- **H. State:** عديم الحالة.
- **I. Error Behavior:** يضيف عناصر إلى `issues` فقط ولا يرمي.
- **J. Security:** يمنع إقلاع الإنتاج بإعدادات تطوير محلية أو بدون رابط قاعدة بيانات.
- **K. Testing:** اختبارات `TC-VAL-01` إلى `TC-VAL-04`.
- **L. Acceptance:** جميع المخالفات المتقاطعة تُسجَّل دون إيقاف تجميع باقي الأخطاء.

### 12.6 `G04-COMP-06` — Configuration Loader & Scope Selectors (`configuration.loader.ts`)
- **A. Responsibility:** تنسيق خوارزمية التحميل الكاملة، حسم الأولوية، استدعاء المحللات والمدقق، تجميد الناتج، وتوفير دوال استخراج النطاق.
- **B. Public Interface:** `loadApplicationConfig`, `getDatabaseConfigInput`, `getApiEngineConfigInput`, `getModuleActivationConfig`.
- **C. Internal Functions:** `deepFreezeApplicationConfig`, `resolveEnvironmentField`, ودوال حسم الحقول الداخلية.
- **D. Input:** `ConfigurationLoadInput?` (للتحميل) أو `ApplicationConfig` (لمستخرجات النطاق).
- **E. Output:** `OperationResult<ApplicationConfig, ConfigurationError>` أو شريحة النطاق المجمدة.
- **F. Internal Algorithm:** كما هو موثّق بالكامل في القسم `9.1`.
- **G. Dependencies:** `G04-COMP-01`, `G04-COMP-02`, `G04-COMP-03`, `G04-COMP-04`, `G04-COMP-05`, `OperationResult` (`G03`), `isPlainRecord` (`G03`).
- **H. State:** عديم الحالة (`Stateless`).
- **I. Error Behavior:** يعيد `{ ok: false, error }` عند أي خطأ، لا يرمي ولا يستدعي `process.exit()`.
- **J. Security:** يجمّد الكائنات المتداخلة ويحمي الأسرار ويعزل `process.env` عند تمرير `input.env`.
- **K. Testing:** اختبارات `TC-SRC-01` إلى `TC-SRC-05` و`TC-IMM-01` و`TC-ARC-01`.
- **L. Acceptance:** حتمية كاملة، نشر ذري، تجميد عميق، وتمرير نطاقات مقيدة.

---

## 13. Final Target File Structure

```text
src/
└── core/
    └── config/
        ├── configuration.types.ts       # G04-COMP-01: Types, schemas & contracts
        ├── configuration.defaults.ts    # G04-COMP-02: Env-aware safe non-secret defaults (Internal)
        ├── configuration.parsers.ts     # G04-COMP-03: Strict native value parsers (Internal)
        ├── configuration.errors.ts      # G04-COMP-04: Safe error builder, formatter & redacted summary
        ├── configuration.validator.ts   # G04-COMP-05: Cross-field & production security rules (Internal)
        ├── configuration.loader.ts      # G04-COMP-06: Deterministic loader, deep freeze & scope selectors
        └── index.ts                     # Controlled public entry boundary
```

#### Diagram 07 — Actual Component Dependencies

```mermaid
flowchart TD
    Index["index.ts (Public Boundary)"] --> Types["configuration.types.ts (G04-COMP-01)"]
    Index --> Errors["configuration.errors.ts (G04-COMP-04)"]
    Index --> Loader["configuration.loader.ts (G04-COMP-06)"]

    Loader --> Types
    Loader --> Defaults["configuration.defaults.ts (G04-COMP-02)"]
    Loader --> Parsers["configuration.parsers.ts (G04-COMP-03)"]
    Loader --> Errors
    Loader --> Validator["configuration.validator.ts (G04-COMP-05)"]

    Defaults --> Types
    Parsers --> Types
    Errors --> Types
    Validator --> Types

    Types --> G03["src/shared/ (G03: OperationResult, LogLevel)"]
    Parsers --> G03Utils["src/shared/ (G03: isNonEmptyString, deduplicateStrings)"]
    Loader --> G03Utils2["src/shared/ (G03: isPlainRecord)"]
```

> **تحقق خلو الدورات:** الرسم البياني خالٍ تمامًا من أي اعتماد دائري (`DAG — Directed Acyclic Graph`).

---

## 14. File Manifest and Public Exports

### 14.1 File Manifest

| # | File Path | Component ID | Role | Publicly Exported via `index.ts` |
|---|---|---|---|---|
| 1 | `src/core/config/configuration.types.ts` | `G04-COMP-01` | Exact TypeScript types & contracts | Yes (`export type`) |
| 2 | `src/core/config/configuration.defaults.ts` | `G04-COMP-02` | Safe non-secret defaults | No (Internal) |
| 3 | `src/core/config/configuration.parsers.ts` | `G04-COMP-03` | Strict native parsers | No (Internal) |
| 4 | `src/core/config/configuration.errors.ts` | `G04-COMP-04` | Error creation, log formatting & redaction | Partial (2 public functions) |
| 5 | `src/core/config/configuration.validator.ts` | `G04-COMP-05` | Cross-field & production validation | No (Internal) |
| 6 | `src/core/config/configuration.loader.ts` | `G04-COMP-06` | Loader, deep freeze & scope selectors | Yes (4 public functions) |
| 7 | `src/core/config/index.ts` | Entry Boundary | Controlled barrel file | Public Entry Point |

### 14.2 Public Entry Boundary (`src/core/config/index.ts`)

```typescript
export type {
  ApplicationEnvironment,
  DeploymentProfile,
  RawEnvironmentMap,
  ConfigurationSourceKind,
  HttpConfig,
  LoggingConfig,
  ModulesConfig,
  DatabaseConfigInput,
  ApiEngineConfigInput,
  ApplicationConfig,
  ApplicationConfigOverrides,
  ConfigurationLoadInput,
  ConfigurationErrorCode,
  ConfigurationValidationIssue,
  ConfigurationError,
  ConfigurationDiagnosticSummary,
  ApplicationConfigLoader,
} from "./configuration.types";

export {
  loadApplicationConfig,
  getDatabaseConfigInput,
  getApiEngineConfigInput,
  getModuleActivationConfig,
} from "./configuration.loader";

export {
  formatConfigurationErrorForLog,
  createSafeConfigDiagnosticSummary,
} from "./configuration.errors";
```

---

## 15. G04.08 — Integration with Backend Systems

#### Diagram 06 — System Integration

```mermaid
flowchart LR
    G03["G03 Shared Resources (Conditional)"] -->|OperationResult, LogLevel, Utils| G04["G04 Core Configuration"]
    G04 -->|loadApplicationConfig()| G09["G09 Application Bootstrap (Owner of Snapshot)"]

    G09 -->|getDatabaseConfigInput() [Confirmed Boundary]| G05["G05 Database Infrastructure (Full DB Schema Deferred)"]
    G09 -->|getModuleActivationConfig() [Confirmed Boundary]| G07["G07 Module Manager (Availability Logic Deferred)"]
    G09 -->|getApiEngineConfigInput() [Confirmed Boundary]| G08["G08 API Engine / BE-C038 (Engine Schema Deferred)"]
    G09 -->|http & logging slices| HTTP["HTTP Adapter & Logger (G08/G09)"]
    G07 -.->|isolated local config| G06["G06 Business Modules (Local Config Owned by Module)"]
```

### Consumer Integration Matrix

| System / Group | Integration Mechanism | Data Delivered | Confirmed vs. Deferred Boundary |
|---|---|---|---|
| **G09 — Application Bootstrap** | Direct import from `src/core/config/index.ts` | Full frozen `ApplicationConfig` + `ConfigurationError` + safe summary | **Confirmed in G04**; startup/shutdown/exit policy owned by `G09`. |
| **G05 — Database Infrastructure** | Passed at runtime by `G09` via `getDatabaseConfigInput(config)` | `DatabaseConfigInput` (`connectionUrl`, `sslEnabled`, `schema`) | **Transport boundary confirmed**; pool sizing, timeouts, TLS certs, and DB-specific validation deferred to `G05`. |
| **G07 — Module Manager** | Passed at runtime by `G09` via `getModuleActivationConfig(config)` | `ModulesConfig` (`enabled: readonly string[]`) | **Intention input confirmed**; module discovery, dependency resolution, and effective availability owned by `G07`. |
| **G08 — Backend API Engine (`BE-C038`)** | Passed at runtime by `G09` via `getApiEngineConfigInput(config)` | `ApiEngineConfigInput` (`configProfile`) + `environment` / `logging.level` | **Profile boundary confirmed**; full engine snapshot schema, policy resolver, and limits owned by `G08`. |
| **G06 — Standard Business Modules** | **No direct integration with G04** | None from `G04` directly | Each module owns `src/modules/<name>/config/` independently (`G06`). |
| **G03 — Shared Resources** | Static import by `G04` from `src/shared/` | `OperationResult`, `LogLevel`, `isNonEmptyString`, `isPlainRecord`, `deduplicateStrings` | **Conditional on G03 Owner Approval**. |

- **منع الاعتماد الدائري (`Avoiding Circular Dependencies`):** لا تستورد `G05`, `G06`, `G07`, `G08` أي ملف من `src/core/config/`؛ تتدفق البيانات من `G04` → `G09` → الأنظمة الفرعية في اتجاه واحد فقط.

---

## 16. G04.09 — Testing and Acceptance

> **تنويه مهم:** جميع الاختبارات التالية هي **مواصفات اختبار جاهزة للتنفيذ المستقبلي (`Not Executed`)** لأن هذا المستند يغطي مرحلة التصميم التقني فقط دون إنشاء كود إنتاجي أو تشغيل أداة اختبار. تبقى أداة الاختبار (`Vitest` مقترحة في `G01`) معلقة الموافقة ولا تُقيّد هذه المواصفات بأداة محددة.

### 16.1–16.5 Immediately Implementable Unit & Architecture Test Catalog (24 Tests)

| Test ID | Category | Concrete Input | Expected Output / Assertion |
|---|---|---|---|
| `TC-SRC-01` | Source Resolution | `env: { HTTP_PORT: "4000" }`, `overrides: { http: { port: 5000 } }` | `ok: true`, `value.http.port === 5000` (override wins over env). |
| `TC-SRC-02` | Source Resolution | `env: { HTTP_PORT: "4000" }`, `overrides: {}` | `ok: true`, `value.http.port === 4000` (env wins over default). |
| `TC-SRC-03` | Source Resolution | `env: {}`, `overrides: {}` | `ok: true`, defaults applied (`environment: "development"`, `http.port: 3000`, `http.host: "127.0.0.1"`). |
| `TC-SRC-04` | Source Resolution (`F20`) | `env: { APP_ENV: "testing", NODE_ENV: "production" }` | `ok: false`, `CROSS_FIELD_CONFLICT` (production `NODE_ENV` cannot silently downgrade to `testing`). |
| `TC-SRC-05` | Source Resolution (`F19`) | `env: { NODE_ENV: "test" }` (no `APP_ENV`) | `ok: true`, `value.environment === "testing"` (`NODE_ENV=test` maps to `"testing"`). |
| `TC-SRC-06` | Env Safety (`F20`) | `env: { APP_ENV: "staging", NODE_ENV: "production", APP_DEPLOYMENT_PROFILE: "single-instance-production", HTTP_PORT: "8080", DATABASE_URL: "postgresql://u:p@h:5432/db" }` | `ok: true`, `environment === "staging"`, `databaseInput.sslEnabled === true`. |
| `TC-SRC-07` | Env Safety (`F20`) | `env: { APP_ENV: "production", NODE_ENV: "development" }` أو `overrides: { environment: "development" }` مع `env: { NODE_ENV: "production" }` | `ok: false`, `CROSS_FIELD_CONFLICT`. |
| `TC-PRS-01` | Parsing (Boolean & `F21`) | `env: { HTTP_TRUST_PROXY: "false", DATABASE_SSL: "FALSE" }` | `ok: true`, `http.trustProxy === false`, `databaseInput.sslEnabled === false`. |
| `TC-PRS-01B` | Trusted Proxy (`F21`) | `env: { HTTP_TRUST_PROXY: "true" }` أو `overrides: { http: { trustProxy: true } }` | `ok: false`, issue on `http.trustProxy` with code `UNSUPPORTED_IN_V1`. |
| `TC-PRS-02` | Parsing (Boolean) | `env: { HTTP_TRUST_PROXY: "1" }` or `"yes"` or `""` | `ok: false`, issue on `http.trustProxy` with code `INVALID_TYPE` / `EMPTY_VALUE`. |
| `TC-PRS-03` | Parsing (Numeric) | `env: { HTTP_PORT: " 8080 " }` | `ok: true`, `value.http.port === 8080`. |
| `TC-PRS-04` | Parsing (Numeric) | `env: { HTTP_PORT: "0" }` or `"65536"` | `ok: false`, issue on `http.port` with code `OUT_OF_RANGE`. |
| `TC-PRS-05` | Parsing (Numeric) | `env: { HTTP_PORT: "3000.5" }` or `"3000px"` or `""` | `ok: false`, issue on `http.port` with code `INVALID_TYPE` / `EMPTY_VALUE`. |
| `TC-PRS-06` | Parsing (String) | `env: { APP_NAME: "  Rahaal ERP  " }` | `ok: true`, `value.applicationName === "Rahaal ERP"` (trimmed). |
| `TC-PRS-07` | Parsing (String) | `env: { APP_NAME: "   " }` | `ok: false`, issue on `applicationName` with code `EMPTY_VALUE`. |
| `TC-PRS-08` | Parsing (Modules) | `env: { APP_ENABLED_MODULES: "sales, inventory, sales" }` | `ok: true`, `modules.enabled` deep-equals `["sales", "inventory"]` (deduplicated, order preserved). |
| `TC-PRS-09` | Parsing (Modules) | `env: { APP_ENABLED_MODULES: "sales,,inventory" }` | `ok: false`, issue on `modules.enabled` with code `INVALID_FORMAT`. |
| `TC-DEF-01` | Defaults | `env: { APP_ENV: "testing" }` | `ok: true`, `logging.level === "warn"`, `deploymentProfile === "local-development"`. |
| `TC-DEF-02` | Defaults | `env: { APP_ENV: "production" }` (no port, no profile, no DB URL) | `ok: false`, issues contain `MISSING_REQUIRED` for `deploymentProfile`, `http.port`, and `databaseInput.connectionUrl` simultaneously. |
| `TC-VAL-01` | Validation (Cross-Field) | `env: { APP_ENV: "production", APP_DEPLOYMENT_PROFILE: "local-development", HTTP_PORT: "8080", DATABASE_URL: "postgresql://u:p@h:5432/db" }` | `ok: false`, issue with code `CROSS_FIELD_CONFLICT` on `deploymentProfile`. |
| `TC-VAL-02` | Validation (URI Scheme) | `env: { DATABASE_URL: "mysql://user:pass@localhost:3306/db" }` | `ok: false`, issue on `databaseInput.connectionUrl` with code `INVALID_FORMAT`. |
| `TC-VAL-03` | Validation (No Fallback) | `env: { HTTP_PORT: "8080" }`, `overrides: { http: { port: -5 } }` | `ok: false`, fails on invalid override without falling back to `env`. |
| `TC-VAL-04` | Validation (SQL Ident) | `env: { DATABASE_SCHEMA: "public; DROP TABLE x;" }` | `ok: false`, issue on `databaseInput.schema` with code `INVALID_FORMAT`. |
| `TC-SEC-01` | Error & Secret Safety | `env: { DATABASE_URL: "http://super-secret-token@host/db" }` | `ok: false`; `JSON.stringify(result.error)` and `formatConfigurationErrorForLog(result.error)` MUST NOT contain `"super-secret-token"`. |
| `TC-SEC-02` | Error & Secret Safety | Valid config with `DATABASE_URL: "postgresql://u:top-secret-pw@h:5432/db"` | `createSafeConfigDiagnosticSummary(value)` has `databaseConnectionUrl === "[REDACTED]"` and stringified summary MUST NOT contain `"top-secret-pw"`. |
| `TC-IMM-01` | State & Immutability (`F29`) | Valid `loadApplicationConfig({ env, overrides })` with caller-owned objects/arrays | Output is frozen (`Object.isFrozen(value)` & nested); **caller-owned `env`, `overrides`, and `overrides.modules.enabled` remain unfrozen & unmutated**, and mutating caller array afterwards does NOT alter `value.modules.enabled`. |
| `TC-VAL-05` | Deployment Profile (`F22`) | `env: { APP_DEPLOYMENT_PROFILE: "multi-instance-production" }` (or `standalone-service` / `distributed-worker`) | `ok: false`, `UNSUPPORTED_IN_V1` on `deploymentProfile` (no silent fallback). |
| `TC-VAL-06` | Production/Staging TLS (`F37`) | `env: { APP_ENV: "staging", APP_DEPLOYMENT_PROFILE: "single-instance-production", HTTP_PORT: "8080", DATABASE_URL: "postgresql://u:p@h:5432/db", DATABASE_SSL: "false" }` | `ok: false`, `CROSS_FIELD_CONFLICT` on `databaseInput.sslEnabled`. |
| `TC-OVR-01` | Override Safety (`F25`, `R05`, `R06`) | `overrides` containing unknown top-level or nested key, `null`, `Symbol` key, non-enumerable key, or `__proto__` | `ok: false`, `UNKNOWN_OVERRIDE_KEY` / `INVALID_TYPE` / `UNSAFE_OVERRIDE` (no silent ignore). |
| `TC-PREP-01` | Input Preparation (`R06`, `R10`) | Getter on `input.overrides` or recognized override field; OR `Revoked Proxy` / throwing reflection trap | `ok: false`, `UNSAFE_OVERRIDE` (getter NEVER invoked; no raw exception leaked). |
| `TC-PREP-02` | Cross-Field Deduplication (`R07`, `F28`) | `env: { APP_ENV: "production", DATABASE_URL: "http://bad" }` (`databaseUrlState: "invalid"`) | `ok: false`, ONLY `INVALID_FORMAT` on `databaseInput.connectionUrl` (NO duplicate `MISSING_REQUIRED`). |
| `TC-COMP-01` | Completeness Boundary (`R09`, `R10`) | Internal resolver invariant returns `undefined` for required field with empty `issues` | `ok: false`, `INTERNAL_INVARIANT_VIOLATION` (no partial `ApplicationConfig` published). |
| `TC-ARC-01` | Architecture Boundary | Static import inspection of `src/core/config/**` | Zero imports from `src/infrastructure/**`, `src/modules/**`, `src/core/bootstrap.ts`, `src/core/module-manager/**`, or third-party packages; zero calls to `process.exit()`. |

### 16.6 Future Integration Tests (Blocked Until Downstream Groups Exist)

| Test ID | Target Group | Description | Prerequisite |
|---|---|---|---|
| `TC-INT-G09-01` | `G09` Bootstrap | Bootstrap invokes `loadApplicationConfig()`, logs `createSafeConfigDiagnosticSummary()` on success, and aborts cleanly via `formatConfigurationErrorForLog()` on failure. | `G09` Design & Implementation |
| `TC-INT-G05-01` | `G05` Database | `getDatabaseConfigInput(config)` integrates cleanly with `G05` PostgreSQL configuration builder. | `G05` Design & Implementation |
| `TC-INT-G07-01` | `G07` Module Manager | `getModuleActivationConfig(config)` supplies activation intention to `G07` without coupling `G04` to module discovery. | `G07` Design & Implementation |
| `TC-INT-G08-01` | `G08` API Engine | `getApiEngineConfigInput(config)` supplies `configProfile` to `G08` `ConfigurationManager` (`BE-C038`) via `GatewayFactory`. | `G08` Design & Implementation |

---

## 17. Implementation Readiness

### 17.1 Implementation Readiness Matrix

| Component | Target File | Contracts Complete | Algorithm Concrete | Tests Specified | Readiness Status | Blockers |
|---|---|---|---|---|---|---|
| `G04-COMP-01` | `configuration.types.ts` | Yes | N/A | Yes | **Ready (Conditional on G03)** | `G03` approval (`OperationResult`, `LogLevel`) |
| `G04-COMP-02` | `configuration.defaults.ts` | Yes | Yes | Yes | **Ready** | None |
| `G04-COMP-03` | `configuration.parsers.ts` | Yes | Yes | Yes | **Ready (Conditional on G03)** | `G03` approval (`isNonEmptyString`, `deduplicateStrings`) |
| `G04-COMP-04` | `configuration.errors.ts` | Yes | Yes | Yes | **Ready** | None |
| `G04-COMP-05` | `configuration.validator.ts` | Yes | Yes | Yes | **Ready** | None |
| `G04-COMP-06` | `configuration.loader.ts` | Yes | Yes | Yes | **Ready (Conditional on G03)** | `G03` approval (`OperationResult`, `isPlainRecord`) |
| Entry Boundary | `index.ts` | Yes | N/A | Yes | **Ready** | Above components |

### 17.2 Concrete Configuration Examples (Illustrative Only — No Real Credentials)

#### Example 1 — Valid Development Input (`input.env`)
```text
APP_ENV=development
APP_NAME=Rahaal ERP
HTTP_PORT=3000
LOG_LEVEL=debug
APP_ENABLED_MODULES=sales,inventory
```

#### Example 2 — Valid Testing Input (`input.env` + `input.overrides`)
```typescript
const result = loadApplicationConfig({
  env: {
    APP_ENV: "testing",
    DATABASE_URL: "postgresql://test_user:placeholder_not_real@127.0.0.1:5432/rahaal_test",
  },
  overrides: {
    http: { port: 4100 },
  },
});
```

#### Example 3 — Conflicting Sources (Override Wins Over Env)
```typescript
// env has HTTP_PORT="3000", overrides has http.port=8085 -> resolved http.port === 8085
const result = loadApplicationConfig({
  env: { APP_ENV: "development", HTTP_PORT: "3000" },
  overrides: { http: { port: 8085 } },
});
```

#### Example 4 — Resulting Validated & Frozen `ApplicationConfig` (from Example 1) (`F26`, `F27`)
```typescript
const validatedConfig: ApplicationConfig = {
  environment: "development",
  deploymentProfile: "local-development",
  applicationName: "Rahaal ERP",
  serviceName: "erp-backend",
  http: { host: "127.0.0.1", port: 3000, trustProxy: false },
  logging: { level: "debug" },
  modules: { enabled: ["sales", "inventory"] },
  databaseInput: { connectionUrl: undefined, sslEnabled: false, schema: undefined },
  apiEngineInput: { configProfile: "default" },
};
```

#### Example 5 — Invalid Input & Missing Required Value in Production (`input.env`)
```text
APP_ENV=production
APP_DEPLOYMENT_PROFILE=local-development
HTTP_PORT=not-a-number
HTTP_TRUST_PROXY=yes
```

#### Example 6 — Resulting Secret-Safe `ConfigurationError` (from Example 5)
```json
{
  "name": "ConfigurationError",
  "message": "Application configuration validation failed with 4 issue(s).",
  "issues": [
    {
      "field": "http.port",
      "envVar": "HTTP_PORT",
      "code": "INVALID_TYPE",
      "message": "HTTP_PORT must be a strict integer between 1 and 65535.",
      "source": "env"
    },
    {
      "field": "http.trustProxy",
      "envVar": "HTTP_TRUST_PROXY",
      "code": "INVALID_TYPE",
      "message": "HTTP_TRUST_PROXY must be strictly 'true' or 'false'.",
      "source": "env"
    },
    {
      "field": "databaseInput.connectionUrl",
      "envVar": "DATABASE_URL",
      "code": "MISSING_REQUIRED",
      "message": "DATABASE_URL is required in production environment.",
      "source": "env"
    },
    {
      "field": "deploymentProfile",
      "envVar": "APP_DEPLOYMENT_PROFILE",
      "code": "CROSS_FIELD_CONFLICT",
      "message": "deploymentProfile 'local-development' is not permitted in production.",
      "source": "env"
    }
  ]
}
```

---

## 18. AI Coding Agent Handoff

| Handoff Item | Specification |
|---|---|
| **Authoritative Design Document** | `docs/technical-design/G04_Backend_Core_Configuration.md` |
| **Architecture & Standards** | `Final_Backend_Architecture_Report_Updated.md` (§3, §4, §11), `G01` (strict TS, no `any`, safe error handling), `G02` (file naming, relative imports, barrel boundary) |
| **Actual G03 Dependencies** | `OperationResult` (`src/shared/types/index.ts`), `LogLevel` (`src/shared/contracts/index.ts`), `isNonEmptyString`, `isPlainRecord`, `deduplicateStrings` (`src/shared/utils/index.ts`) |
| **Target Source Directory** | `src/core/config/` |
| **Exact Files to Implement (7)** | `configuration.types.ts`, `configuration.defaults.ts`, `configuration.parsers.ts`, `configuration.errors.ts`, `configuration.validator.ts`, `configuration.loader.ts`, `index.ts` |
| **Suggested Implementation Sequence** | 1. `configuration.types.ts` → 2. `configuration.defaults.ts` → 3. `configuration.errors.ts` → 4. `configuration.parsers.ts` → 5. `configuration.validator.ts` → 6. `configuration.loader.ts` → 7. `index.ts` → 8. Unit & architecture tests (`TC-SRC-01`..`TC-ARC-01`) |
| **Fixed Design Requirements** | Exact public signatures, 3-tier precedence, strict boolean/integer parsing, no silent fallback on invalid input, zero secret values in errors/diagnostics, deep freeze, stateless loader, no `process.exit()`. |
| **Local Implementation Freedom** | Local variable names, small private helper decomposition inside each file, control-flow structure (`if`/`switch`), internal formatting matching project formatter. |
| **Prohibited Responsibilities** | Do NOT add `dotenv`/`zod`; do NOT create global singletons; do NOT implement DB pools (`G05`), API Engine Config Manager (`G08`), Module Manager (`G07`), Bootstrap (`G09`), or hot reload. |

---

## 19. Engineering Decision Register

| Decision ID | Selected Decision | Rationale | Relevant Alternative | Impact | Status |
|---|---|---|---|---|---|
| `G04-DEC-01` | Simple Functional Configuration Loader (Stateless) | أعلى قابلية للاختبار، صفر حالة عالمية، ويحترم دور `Bootstrap` كمالك للحالة. | Stateful Configuration Manager (`Singleton`) | `G09` يحتفظ بالمرجع ويمرّر الشرائح. | `Proposed` |
| `G04-DEC-02` | 3-Tier Deterministic Precedence (`overrides` → `env` → `defaults`) | سلوك واضح لا لبس فيه وسهل الاختبار بدون تعديل `process.env`. | Implicit Deep Merge / Multi-file hierarchy | يضمن عدم السقوط الصامت عند خطأ الإدخال. | `Proposed` |
| `G04-DEC-03` | Zero Third-Party Runtime Dependencies (`No dotenv / No Zod`) | يعزل `G04` عن القرارات المعلقة في `G01` ويبقي الطبقة خفيفة وآمنة. | Use `dotenv` + `Zod` | تنفيذ مستقل فوري دون انتظار اعتماد حزم. | `Proposed` |
| `G04-DEC-04` | Native Explicit Validation with Full Issue Aggregation | رسائل أخطاء دقيقة محمية من تسريب الأسرار وتجميع كافة المشكلات دفعة واحدة. | Fail-Fast or Schema Library | تجربة تشخيص إقلاع أوضح وأكثر أمانًا. | `Proposed` |
| `G04-DEC-05` | Strict Parsing (`"true"`/`"false"` only; `/^\d+$/` for ports; no secret trimming) | يمنع التأويل الضمني الخطر لقيم البيئة. | Permissive truthy/falsy coercion | قد يرفض قيمًا غير قياسية مثل `"1"` عمدًا. | `Proposed` |
| `G04-DEC-06` | `OperationResult<ApplicationConfig, ConfigurationError>` Return | يتسق مع `G03` ويجعل التعامل مع فشل الإقلاع صريحًا لدى `G09`. | Throwing custom Error subclass | يمنع الاستثناءات المفاجئة و`process.exit()` داخل `G04`. | `Proposed` |
| `G04-DEC-07` | Deeply Frozen Snapshot (`Object.freeze`) | يمنع أي تعديل عرضي للإعدادات بعد الإقلاع. | Shallow freeze / TypeScript `readonly` only | حماية فعلية في وقت التشغيل (`Runtime`). | `Proposed` |
| `G04-DEC-08` | Explicit Scoped Accessors (`getDatabaseConfigInput`, etc.) | يطبّق مبدأ أقل امتياز ويمنع تسريب كامل الإعدادات للأنظمة الفرعية. | Passing full `ApplicationConfig` everywhere | حدود تكامل نظيفة مع `G05`, `G07`, `G08`. | `Proposed` |
| `G04-DEC-09` | Startup-Only / Static Policy in `V1` | يطابق `BE Report §10.4` ويتجنب تعقيد `Hot Reload` المبكر. | Live File Watcher / Dynamic Reload | لا توجد عمليات خلفية في `G04`. | `Proposed` |
| `G04-DEC-10` | Controlled Barrel Entry (`src/core/config/index.ts`) | يخفي المحللات والافتراضيات الداخلية ويحمي العقود العامة. | Direct deep file imports | يسهل إعادة الهيكلة الداخلية مستقبلًا. | `Proposed` |

---

## 20. Pending and Deferred Decisions

### 20.1 Pending Technology Decisions (Preserved from `G01` / `G02`)

| Item | Current Status | Impact on `G04` | Blocker Classification |
|---|---|---|---|
| `Zod` | `Pending Owner Approval` (`G01`) | لا يؤثر على `G04` (تستخدم تحققًا صريحًا أصليًا). | `Nonblocking` |
| `npm` & Node.js exact LTS version | `Pending Owner Approval` (`G01`) | يلزم فقط عند بدء التنفيذ الفعلي (`Stage 03`). | `Nonblocking Owner Approval` |
| Testing framework (`Vitest` proposed) | `Pending Owner Approval` (`G01`) | اختبارات `G04` مكتوبة بصيغة مستقلة عن الأداة. | `Nonblocking Owner Approval` |
| Path alias `@/` | `Proposed` (`G02`) | تستخدم `G04` مسارات نسبية صريحة حتى يُعتمد. | `Nonblocking` |
| `G03` Shared Resources (`OperationResult`, `LogLevel`, utils) | `Draft — Pending Owner Review` | تستوردها `G04` مباشرةً. | **`Conditional Integration Dependency`** |
| `G04` Design Owner Approval | `Draft — Pending Owner Review` | مطلوب قبل إنشاء ملفات `src/core/config/`. | **`G04 Implementation Blocker`** |

### 20.2 Deferred Cross-Group Decisions

| Decision | Responsible Group | Blocker Classification |
|---|---|---|
| Database configuration schema, pool values, timeouts, DB-specific TLS validation | `G05` | `Future System-Owned Decision` |
| Module configuration contracts (`src/modules/<name>/config/`) | `G06` | `Future System-Owned Decision` |
| Module discovery, activation & effective availability behavior | `G07` | `Future System-Owned Decision` |
| API Engine configuration schema, runtime snapshots, policy defaults, operational limits (`BE-C038`) | `G08` | `Future System-Owned Decision` |
| Application startup sequence, graceful shutdown, and `process.exit()` codes | `G09` | `Future System-Owned Decision` |
| Explicit Trusted Proxy Policy (proxy topology, hop count, CIDR, client IP / `X-Forwarded-*` trust) (`F21`) | `G08` / `G09` | `Future System-Owned Decision` |
| Final production environment values & secret vault / deployment orchestration | `Implementation / Deployment` | `Deferred Deployment Decision` |

---

## 21. Architecture Compatibility Review

| Architectural Rule (`Final_Backend_Architecture_Report_Updated.md`) | G04 Alignment | Status |
|---|---|---|
| `src/core/config/` location (`§3 L72`) | جميع ملفات التنفيذ المستهدفة داخل `src/core/config/`. | `Aligned` |
| No business rules or SQL in `core` (`§3.1 L98`) | صفر منطق تجاري وصفر SQL. | `Aligned` |
| Dependency direction (`§3.2 L106–L110`) | `G04` تستورد من `shared` فقط؛ `Bootstrap` يمرّر الشرائح للأنظمة الأخرى. | `Aligned` |
| Bootstrap-first configuration validation (`§4 L119`) | `loadApplicationConfig()` مصممة كالخطوة الأولى المتزامنة لـ `Bootstrap`. | `Aligned` |
| 5 Deployment Profiles outside code (`§11 L447–L457`) | مدعومة حرفيًا في `DeploymentProfile` عبر `APP_DEPLOYMENT_PROFILE`. | `Aligned` |
| Separation from `BE-C038` API Engine Config Manager (`§7.6, §16.1, §20.2, §22.3`) | فصل كامل؛ `G04` تمرّر `apiEngineInput.configProfile` فقط. | `Aligned` |
| Local validated snapshot in V1 (`§10.4 L436`) | لقطة مجمّدة ثابتة عند الإقلاع؛ لا توزيع مبكر. | `Aligned` |

---

## 22. Final Compliance Checklist

- [x] تغطية جميع الأقسام الفرعية التسعة (`G04.01` – `G04.09`) والهيكل المكوّن من `23` قسمًا.
- [x] تضمين جميع المخططات الهندسية السبعة (`Diagrams 01–07`) بصيغة Mermaid متطابقة مع المكونات والملفات.
- [x] الحفاظ على المرجع المعماري المعتمد والتمييز التام عن `BE-C038`, `G05`, `G06`, `G07`, `G09`.
- [x] تعريف ملكية غير مبهمة لكل حقل إعداد (`13` حقلًا / `14` متغير بيئة بما فيها `NODE_ENV` الاحتياطي).
- [x] تعريف أنواع TypeScript الدقيقة والتوقيعات العامة الكاملة (`6` دوال عامة، `16` نوعًا عامًا، `1` عقد).
- [x] توثيق خوارزمية التحميل الحتمية، قواعد التحليل الصارمة، الافتراضيات الآمنة، والتحقق المتقاطع.
- [x] ضمان حماية الأسرار وعدم تسريبها في الأخطاء أو التشخيص وعدم استخدام بيانات اعتماد حقيقية.
- [x] توثيق أمثلة إعدادات آمنة كاملة (`6` أمثلة) وفهرس اختبارات ملموس (`24` اختبارًا فوريًا + `4` اختبارات تكامل مستقبلية).
- [x] عدم إنشاء أي كود إنتاجي أو ملفات `.env` أو `package.json` وعدم تعديل `G01` أو `G02` أو `G03` أو المراجع المعمارية.

---

## 23. Group Status and Next Step

- **Current Status:** `G04 — Backend Core Configuration — Technical Design Completed — Pending Owner Review`
- **Implementation Status:** `Not Implemented` *(بانتظار مراجعة وموافقة صاحب المشروع وتفويض مرحلة التنفيذ)*.
- **Next Proposed Group:** `G05 — Database Infrastructure` *(لم يبدأ تلقائيًا — يبدأ فقط بعد توجيه صاحب المشروع)*.
