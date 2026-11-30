# G06 — Standard Backend Module Architecture — Technical Design

## 01. Document Information

| Field | Value |
|---|---|
| **Title** | Standard Backend Module Architecture — Technical Design |
| **Project** | Rahaal System — Reusable ERP Architecture |
| **Repository** | `ahmedosamaaboalia123-dot/rahaal-system` (`https://github.com/ahmedosamaaboalia123-dot/rahaal-system`) |
| **Group ID** | `G06` |
| **Version** | `1.0` |
| **Stage** | Technical Design (`Stage 02 — In Progress`) |
| **Status** | `Draft — Pending Owner Review` |
| **Implementation Status** | `Not Implemented` |
| **Target Directory** | `src/modules/<module-name>/` |
| **Architecture Reference** | [Final_Backend_Architecture_Report_Updated.md](../backend-structure-plan/Final_Backend_Architecture_Report_Updated.md) *(Approved Architecture Baseline)* |
| **Standards Reference** | [G01 — Technology & Engineering Standards](./G01_Technology_And_Engineering_Standards.md) *(Version `1.1` — `Draft — Pending Owner Approval`)* |
| **Conventions Reference** | [G02 — Project Structure & Development Conventions](./G02_Project_Structure_And_Development_Conventions.md) *(Version `1.1` — `Draft — Pending Owner Approval`)* |
| **Upstream Dependencies** | [G03](./G03_Backend_Shared_Resources.md) *(Rev `1.1`)*, [G04](./G04_Backend_Core_Configuration.md) *(Rev `1.1`)*, [G05](./G05_Backend_Database_Infrastructure.md) *(Rev `1.1`)* |
| **Downstream Groups** | `G07` (Module Manager), `G08` (Backend API Engine), `G09` (Application Bootstrap) |
| **Supporting Historical Reference** | [Backend_Technical_Inventory_Grouped_V1_Renumbered.md](../backend-structure-plan/Backend_Technical_Inventory_Grouped_V1_Renumbered.md) *(Supporting Reference Only)* |

> **تنويه تنفيذي:** يحتوي هذا المستند على **التصميم التقني القياسي الجاهز للتنفيذ (`Implementation-Ready Technical Design`)** لبنية الموديولات الخلفية (`G06`) فقط، بما في ذلك موديول مرجعي توضيحي (`customers`) للتوثيق فقط. لا يُنشئ هذا المستند أي ملفات كود إنتاجي أو جداول قاعدة بيانات ولا يبدأ تنفيذ `G07`–`G09`.

---

## 02. Table of Contents

- [01. Document Information](#01-document-information)
- [02. Table of Contents](#02-table-of-contents)
- [03. Purpose and Scope](#03-purpose-and-scope)
- [04. Architecture References and Decision Authority](#04-architecture-references-and-decision-authority)
- [05. G06.01 — Module Architecture and Responsibilities](#05-g0601--module-architecture-and-responsibilities)
- [06. G06.02 — Module Structure and File Organization](#06-g0602--module-structure-and-file-organization)
- [07. G06.03 — Module Definition and Manifest](#07-g0603--module-definition-and-manifest)
- [08. G06.04 — API Layer](#08-g0604--api-layer)
- [09. G06.05 — Operations Layer](#09-g0605--operations-layer)
- [10. G06.06 — Business Layer](#10-g0606--business-layer)
- [11. G06.07 — Data Gateway and Repositories](#11-g0607--data-gateway-and-repositories)
- [12. G06.08 — Transaction Management](#12-g0608--transaction-management)
- [13. G06.09 — Module Integration](#13-g0609--module-integration)
- [14. G06.10 — Dependencies and Availability](#14-g0610--dependencies-and-availability)
- [15. G06.11 — Module Configuration](#15-g0611--module-configuration)
- [16. G06.12 — Data Ownership and Security](#16-g0612--data-ownership-and-security)
- [17. G06.13 — Module Lifecycle and Registration](#17-g0613--module-lifecycle-and-registration)
- [18. G06.14 — Error Handling and Execution Flows](#18-g0614--error-handling-and-execution-flows)
- [19. G06.15 — Reference Module Design](#19-g0615--reference-module-design)
- [20. Standard Module Specification and File Manifest](#20-standard-module-specification-and-file-manifest)
- [21. G06.16 — Testing and Acceptance](#21-g0616--testing-and-acceptance)
- [22. Cross-Group Contract Compatibility](#22-cross-group-contract-compatibility)
- [23. Implementation Readiness](#23-implementation-readiness)
- [24. AI Coding Agent Handoff](#24-ai-coding-agent-handoff)
- [25. Engineering Decision Register](#25-engineering-decision-register)
- [26. Pending and Deferred Decisions](#26-pending-and-deferred-decisions)
- [27. Architecture Compatibility Review](#27-architecture-compatibility-review)
- [28. Final Compliance Checklist](#28-final-compliance-checklist)
- [29. Group Status and Next Step](#29-group-status-and-next-step)

---

## 03. Purpose and Scope

### 3.1 Engineering Mission

تؤسّس مجموعة **`G06 — Standard Backend Module Architecture`** النموذج الهندسي القياسي الوحيد لتصميم وتنفيذ جميع موديولات الأعمال الخلفية داخل معمارية `rahaal-system` (`Modular Monolith`). يتيح هذا التصميم للمطورين ولوكلاء الذكاء الاصطناعي بناء أي موديول تجاري جديد دون إعادة اختراع الطبقات أو حدود الاعتمادية أو تمرير المعاملات أو التكامل بين الموديولات أو حراس الإتاحة.

### 3.2 Engineering Philosophy & Explicit Exclusions

- **البساطة والوظائف الصريحة:** تُفضَّل الدوال الصريحة والكائنات البسيطة (`Plain TypeScript Objects` + `Pure Functions` + `Explicit Composition`)؛ ولا يُفرض على أي موديول استخدام `Classes`, `DI Frameworks`, `CQRS`, `Event Sourcing`, `Domain Events`, `Aggregates`, `Generic CRUD Repositories`, `ORMs`, أو `Message Brokers`.
- **حدود النطاق:** تملك `G06` تصميم **جانب الموديول فقط**. أما السجل المركزي وحلّ الاعتماديات وتوزيع الإتاحة فتملكها **`G07`**، وعقد المسار الكامل و`ExecutionContext` وتحويل أخطاء HTTP فتملكها **`G08`**، وتنسيق الإقلاع والإغلاق الكامل فتملكه **`G09`**. جميع العقود التي تنتظر `G07`/`G08` موسومة صراحةً كـ **`Provisional`**.

---

## 04. Architecture References and Decision Authority

### 4.1 Verified Upstream Baseline (`G01`–`G05` Revision `1.1`)

تم التحقق الفعلي من تطبيق تصحيحات المراجعة الهندسية (`F01`–`F50`) في المستودع (`commit 8499f3d`, فرع `main`):
- **`G01` (`Rev 1.1`):** فصل `Normative Strength` عن `Decision Status`، ومعيار التحقق العابر للعقود (`§6.3`)، ودرجات القبول الخمس (`§22.1`).
- **`G02` (`Rev 1.1`):** هيكل `src/modules/<module-name>/` وقواعد الاستيراد وضوابط تنفيذ وكلاء AI (`G02-AI-02`).
- **`G03` (`Rev 1.1`):** `OperationResult`, `Clock`, `Logger` (6 مستويات), `isNonEmptyString`, `deduplicateStrings`, `safePick` (`Partial<Pick<TObj, TKey>>` بـ `null`-prototype), `NormalizedErrorInfo` الآمن (بلا `cause` أو رسالة خام).
- **`G04` (`Rev 1.1`):** حصر الإعدادات العامة في `Core Configuration` ومنع استيراد `src/core/config/` من داخل الموديولات.
- **`G05` (`Rev 1.1`):** `QueryExecutor`, `TransactionExecutor`, `Database`, `QueryResult<TRow>`, `DatabaseError` الآمن (15 رمز خطأ بدون `cause`/`rollbackError` خام), التنفيذ التسلسلي داخل المعاملة (`TX_CONCURRENT_OPERATION`, `TX_UNSETTLED_OPERATION`), التحقق من `COMMIT`, حظر المعاملات المتداخلة الفيزيائية، `COMMIT_OUTCOME_UNKNOWN`, و`MigrationDefinition` المعاملاتي حصريًا في `V1`.

---

## 05. G06.01 — Module Architecture and Responsibilities

### 5.1 Architectural Position

يمثّل الموديول قدرةً تجارية مستقلة منطقيًا داخل `Modular Monolith` (`src/modules/<module-name>/`) تملك قواعدها وبياناتها وSQL الخاص بها، وتتواصل مع غيرها حصرًا عبر عقود `Integration` المعتمدة.

#### Diagram 01 — Module Architectural Position

```mermaid
flowchart TD
    Core["src/core/ (G09 Bootstrap & G07 Module Manager)"] -->|registers & binds| ModA["src/modules/<module-a>/ (G06)"]
    Core -->|registers & binds| ModB["src/modules/<module-b>/ (G06)"]
    ApiEng["src/infrastructure/api-engine/ (G08)"] -->|dispatches routes| ModA
    ModA -->|imports contracts: Database, QueryExecutor| DbInfra["src/infrastructure/database/ (G05)"]
    ModB -->|imports contracts: Database, QueryExecutor| DbInfra
    ModA -->|imports types & utils| Shared["src/shared/ (G03)"]
    ModA -.->|authorized capability binding via Integration| ModB
```

### 5.2 Five Principal Layers & Responsibility Matrix

| Layer | Responsibility | Strictly Prohibited Behavior |
|---|---|---|
| **1. `api/`** | إعلان المسارات، ربط `featureId`، تحويل `ExecutionContext` الموثوق إلى مدخلات العملية، إرجاع نتيجة منطقية فقط | `Express.Request/Response`، Raw SQL، إرسال استجابة HTTP، تنفيذ AuthN/RateLimit |
| **2. `operations/`** | تنسيق حالات الاستخدام (`features/`, `workflows/`)، فحص الإتاحة عند المدخل، التحقق من صلاحية المورد، تحديد حدود المعاملة، استدعاء `Business` و`Data Gateway` و`Integration` | كتابة Raw SQL، إعادة تنفيذ بنية `API Engine`، تخزين حالة عالمية قابلة للتعديل |
| **3. `business/`** | الكيانات (`entities/`), القواعد (`rules/`), الحسابات (`calculations/`), الدوال (`functions/`), الأنواع (`types/`), والأخطاء التجارية (`errors/`) | أي I/O، استيراد `Express`/`pg`/`G05`/Repositories أو موديول آخر |
| **4. `data-gateway/internal/`** | استعلامات Raw SQL المُعامَلة (`repositories/`)، تحويل الصفوف (`mappers/`)، دوال تنسيق البيانات (`functions/`)، ومحتوى الترحيلات (`migrations/`) | SQL عبر جداول موديول آخر، إنشاء `pg.Pool` مستقل، `BEGIN`/`COMMIT`/`ROLLBACK` يدوي، قرارات عمل مستقلة |
| **5. `integration/`** | استهلاك القدرات (`imports/`), تصدير القدرات (`exports/`), العقود (`contracts/`), إعلانات التبعيات (`dependencies/`), وحفظ لقطة الإتاحة للقراءة فقط (`state/`) | استيراد داخلي لموديول آخر، `Service Locator` مفتوح، تعديل لقطة الإتاحة من العمليات |
| **Supporting (`config/`, `module.ts`, `index.ts`, `tests/`)** | إعدادات الموديول المحلية، التركيب المحلي (`module.ts`)، الحد العام (`index.ts`)، والاختبارات | تكرار `G04` العالمي، استدعاء `database.close()`، تشغيل ترحيلات وقت الاستيراد |

### 5.3 Internal Dependency Boundaries & Module-Local Composition Root

لمنع الاعتماد الدائري بين `operations/` (التي تستدعي `integration/imports/`) و`integration/exports/` (التي تغلّف `operations/`):
- تستورد `operations/` فقط **واجهات/عقود** القدرات المستوردة وحراس الإتاحة (`availability.selectors.ts`)، وتتلقى دوال `imports` و`repositories` بالحقن الصريح (`Explicit Function Composition`).
- يعمل **`module.ts`** كـ **جذر تركيب محلي للموديول (`Module-Local Composition Root`)** بدون أي DI Framework: يستلم الاعتماديات المحقونة (`database`, `config`, `logger`, `clock`, `boundImports`, `availabilityStore`)، يبني دوال `operations` و`api` و`exports`، ويعيد كائن `ModuleRuntimeInstance`.

#### Diagram 02 — Standard Module Structure

```mermaid
flowchart TD
    Root["src/modules/<module-name>/"]
    Root --> API["api/ (Routes & Entry Handlers)"]
    Root --> OPS["operations/ (features/ & workflows/)"]
    Root --> BUS["business/ (entities, rules, calculations, functions, types, errors)"]
    Root --> DG["data-gateway/internal/ (functions, repositories, mappers, migrations)"]
    Root --> INT["integration/ (imports, exports, contracts, dependencies, state, index.ts)"]
    Root --> SUP["Supporting: config/, tests/, module.ts, index.ts"]
```

#### Diagram 03 — Internal Dependency Boundaries

```mermaid
flowchart TD
    ModTS["module.ts (Local Composition Root)"] -->|wires| API["api/"]
    ModTS -->|wires| OPS["operations/"]
    ModTS -->|wires| DG["data-gateway/internal/"]
    ModTS -->|wires| EXP["integration/exports/"]
    ModTS -->|wires| CFG["config/"]

    API -->|invokes injected| OPS
    EXP -->|invokes injected| OPS
    OPS -->|imports pure rules & types| BUS["business/"]
    OPS -->|invokes injected| DG
    OPS -->|reads| AVAIL["integration/state/availability.selectors.ts"]
    OPS -->|invokes bound| IMP["integration/imports/ (Contracts Only)"]
    DG -->|imports types| BUS
    DG -->|imports contracts| G05["G05 (QueryExecutor / TransactionExecutor)"]
```

---

## 06. G06.02 — Module Structure and File Organization

يُحفظ الهيكل القياسي المعتمد في `BE Report §5 (L150–L182)` بالكامل **مع حظر إعادة `data-gateway/external/`** (الذي استبدلته `integration/`).

### 6.1 Mandatory vs. Conditional Module Elements

| Element | Classification | Condition |
|---|---|---|
| `module.ts`, `index.ts` | **Mandatory** | إلزامي لكل موديول مسجّل |
| `integration/dependencies/module.dependencies.ts`, `integration/state/availability.{store,selectors}.ts` | **Mandatory** | إلزامي لكل موديول يخضع لحوكمة الإتاحة |
| `api/` | **Conditional** | مطلوب فقط إذا كشف الموديول نقاط نهاية HTTP |
| `operations/features/` | **Conditional** | مطلوب عند وجود حالات استخدام |
| `operations/workflows/` | **Conditional** | مطلوب فقط عند تنسيق خطوات متعددة معقدة (لا wrapper إجباري) |
| `business/{entities,rules,calculations,functions,types,errors}/` | **Conditional** | تُنشأ المجلدات الفرعية التي لها مسؤولية فعلية فقط (لا مجلدات فارغة) |
| `data-gateway/internal/{repositories,mappers,migrations,functions}/` | **Conditional** | مطلوب فقط إذا امتلك الموديول بيانات دائمة في PostgreSQL |
| `integration/{imports,exports,contracts}/` | **Conditional** | مطلوب فقط عند استهلاك أو تصدير قدرات عبر الموديولات |
| `config/` | **Conditional** | مطلوب عند وجود إعدادات خاصة بالموديول |

### 6.2 Public Entry Point (`src/modules/<module-name>/index.ts`)

يُصدّر `index.ts` فقط:
1. التعريف الساكن للموديول (`<module>StaticDefinition`) ومصنع التركيب (`create<Module>Module`).
2. عقود القدرات المصدّرة العامة فقط (`export type { ... } from "./integration/contracts/..."`).

**يُمنع تصدير:** `repositories/`, `mappers/`, `migrations/`, `business/rules/`, `operations/` الداخلية، أو `availability.store.ts` القابل للتحديث.

---

## 07. G06.03 — Module Definition and Manifest

### 7.1 Identity, Versioning & Two-Stage Composition

- **هوية الموديول (`moduleId`):** معرّف ثابت مطابق لـ `/^[a-z][a-z0-9-]{1,62}$/` (لا يتغير بتغيّر الاسم المعروض، ولا يُولّد عشوائيًا عند الإقلاع، وممنوع فيه `:` لتوافق مفاتيح الترحيل والقدرات).
- **التمييز بين الإصدارات:** `moduleVersion` (إصدار التنفيذ)، `contractVersion` (إصدار عقد القدرة المصدّرة، مثل `1`)، `migrationId` (هوية ترحيل `G05`)، وإصدار شبكة الـ API (`G08`/`G24`) — وهي مفاهيم مستقلة لا يُخلط بينها.
- **التركيب على مرحلتين (`Two-Stage Composition`):**
  - **المرحلة 1 (Static Declaration):** يُقرأ `ModuleStaticDefinition` دون أي I/O أو فتح اتصالات ليجمع `G07` الهويات والتبعيات والعقود والترحيلات.
  - **المرحلة 2 (Runtime Composition):** يستدعي `G09`/`G07` المصنع `createModuleInstance(deps)` بعد ربط الـ `imports` المصرح بها، ثم `initialize()` إن وُجد، ثم ينشر `G07` لقطة الإتاحة.

### 7.2 Exact Module-Side Manifest Contracts

```typescript
import type { Clock, Logger, OperationResult } from "../../shared/index";
import type { Database, MigrationDefinition } from "../../infrastructure/database/index";

/** Stable identifier grammar: /^[a-z][a-z0-9-]{1,62}$/ */
export type ModuleId = string;
/** Canonical feature identifier: "<moduleId>.<camelCaseFeature>" */
export type FeatureId = string;
/** Canonical capability identifier: "<moduleId>.<camelCaseCapability>" */
export type CapabilityId = string;

export interface CapabilityRequirementDeclaration {
  readonly capabilityId: CapabilityId;
  readonly contractVersion: number;
  readonly required: boolean;
}

export interface CapabilityExportDeclaration {
  readonly capabilityId: CapabilityId;
  readonly contractVersion: number;
  readonly transactionParticipation: "prohibited" | "optional" | "required";
  readonly requiredPermissions: readonly string[];
}

export interface ModuleDependencyDeclarations {
  readonly module: readonly CapabilityRequirementDeclaration[];
  readonly features: Readonly<Record<FeatureId, readonly CapabilityId[]>>;
  readonly workflows?: Readonly<Record<string, readonly CapabilityId[]>>;
  readonly api?: Readonly<Record<string, readonly CapabilityId[]>>;
}

/**
 * G06-Owned Static Declaration read BEFORE initialization (Zero Side Effects).
 * Canonical centralized registration record belongs to G07 (Provisional Reconciliation Boundary).
 */
export interface ModuleStaticDefinition {
  readonly id: ModuleId;
  readonly version: string;
  readonly exports: readonly CapabilityExportDeclaration[];
  readonly imports: readonly CapabilityRequirementDeclaration[];
  readonly dependencies: ModuleDependencyDeclarations;
  readonly migrations: readonly MigrationDefinition[];
  readonly requiresConfig: boolean;
}

/** Provisional G07 Boundary: Canonical snapshot shape owned and reconciled by G07. */
export interface ProvisionalAvailabilitySnapshot {
  readonly revision: number;
  readonly moduleAvailable: boolean;
  readonly features: Readonly<Record<FeatureId, { readonly available: boolean; readonly reasons: readonly string[] }>>;
  readonly capabilities: Readonly<Record<CapabilityId, { readonly available: boolean; readonly reasons: readonly string[] }>>;
}

/** Provisional G08 Boundary: Canonical RouteContract owned and reconciled by G08. */
export interface ProvisionalModuleRouteDefinition {
  readonly routeId: string;
  readonly moduleId: ModuleId;
  readonly featureId: FeatureId;
  readonly method: "GET" | "POST" | "PUT" | "PATCH" | "DELETE";
  readonly path: string;
  readonly authRequired: boolean;
  readonly requiredPermissions: readonly string[];
  readonly handler: (ctx: ProvisionalExecutionContext) => Promise<unknown>;
}

export interface ModuleLifecycleHooks {
  initialize?(): Promise<void>;
  shutdown?(): Promise<void>;
}

export interface ModuleRuntimeInstance {
  readonly id: ModuleId;
  readonly routes: readonly ProvisionalModuleRouteDefinition[];
  readonly exportedCapabilities: Readonly<Record<CapabilityId, unknown>>;
  readonly availabilityUpdater: (snapshot: ProvisionalAvailabilitySnapshot) => void;
  readonly lifecycle?: ModuleLifecycleHooks;
}
```

---

## 08. G06.04 — API Layer

### 8.1 Responsibilities, Route Metadata & `ExecutionContext` Boundary

- يعلن كل مسار `routeId`, `moduleId`, `featureId`, `method`, `path`, `authRequired`, `requiredPermissions`, وبيانات التحقق، ولا يكرّر قائمة `dependsOn` (بل تُستمد من `featureId` في `features.dependencies.ts`).
- **تبقى المسارات مسجّلة حتى عند عدم إتاحة الميزة (`BE Report §5.1`):** ليتمكن `G08` من التفريق بين مسار غير موجود (`404`) ومسار معروف لميزة غير متاحة (`503`).
- **حد `ExecutionContext` (Provisional — Canonical Owner: `G08`):**

```typescript
export interface TrustedActor {
  readonly actorId: string;
  readonly permissions: readonly string[];
  /** Reserved for future approved tenant architecture; MUST NOT be populated from untrusted client body. */
  readonly tenantScope?: string;
}

export interface ProvisionalExecutionContext {
  readonly requestId: string;
  readonly actor: TrustedActor | null;
  readonly params: Readonly<Record<string, unknown>>;
  readonly query: Readonly<Record<string, unknown>>;
  readonly body: unknown;
  readonly signal?: AbortSignal;
}
```

- **التحقق والصلاحيات:** يتحقق `G08` من هيكل الطلب وصلاحية المسار الأولية، ثم يحوّل `api/` الـ `ProvisionalExecutionContext` إلى `ModuleOperationContext` و`FeatureInput` صريح (بلا `Express.Request/Response` ولا ترويسات HTTP عشوائية)، وتُنفّذ `operations/` صلاحية المورد وقواعد الأعمال.

#### Diagram 04 — API Feature Execution

```mermaid
sequenceDiagram
    participant Engine as G08 API Engine
    participant API as Module API Handler
    participant Op as Module Operation (Feature)
    participant Avail as Availability Selector
    participant Bus as Business Rules
    participant DG as Data Gateway (G05)

    Engine->>Engine: AuthN, Route Perm, Request Validation, Pre-Dispatch Availability
    Engine->>API: handler(ProvisionalExecutionContext)
    API->>Op: feature(input, opContext)
    Op->>Avail: assertFeatureAvailable(featureId) [Fail-Closed]
    Op->>Op: Resource-level Authorization
    Op->>Bus: Evaluate pure business rules
    Op->>DG: Execute repository / transaction
    DG-->>Op: Domain representation
    Op-->>API: Logical Result
    API-->>Engine: Logical Result (G08 serializes HTTP)
```

---

## 09. G06.05 — Operations Layer

### 9.1 Features vs. Workflows Decision Matrix

| Concept | When to Use | Prohibited Use |
|---|---|---|
| **Feature (`operations/features/`)** | حالة استخدام تجارية واضحة لها `FeatureId` وحارس إتاحة وتنسيق بيانات | تحويل دالة مساعدة صغيرة إلى Feature مسجّلة |
| **Workflow (`operations/workflows/`)** | تنسيق متعدد الخطوات ذو تعقيد حقيقي يربط عدة خطوات/قدرات | تغليف كل Feature بـ Workflow بلا مبرر أو بناء Workflow Engine عام |
| **Private Helper** | منطق تنسيق داخلي متكرر داخل نفس الطبقة | استخدامه كمدخل يتجاوز حارس الإتاحة أو الصلاحية |

### 9.2 Operation Entry Context, Availability Guard & Execution Sequence

```typescript
export interface ModuleOperationContext {
  readonly correlationId: string;
  readonly actor: TrustedActor;
  readonly signal?: AbortSignal;
  /** Present ONLY when participating in an already-authorized caller transaction. */
  readonly transactionExecutor?: import("../../infrastructure/database/index").TransactionExecutor;
}
```

**التسلسل القياسي داخل كل Feature:**
1. **حارس الإتاحة (`assertFeatureAvailable(featureId)`):** يعمل قبل أي أثر جانبي (`Fail-Closed` إذا كانت الإتاحة غير معروفة أو `false`).
2. **التحقق من مدخلات العملية وصلاحية المورد (`Resource-Level Authorization`):** حماية الاستدعاءات الداخلية التي لا تمر عبر HTTP.
3. **تنفيذ قواعد الأعمال البحتة (`Business Layer`)** وتنسيق **`Data Gateway` / `Integration`**.
4. **فتح المعاملة عند الحاجة فقط** (أو المشاركة الصريحة في `ctx.transactionExecutor` الممرّر)، وعدم إرجاع نجاح دائم قبل تأكيد `COMMIT` (`G05`).
5. **عدم تحويل إلغاء الطلب تلقائيًا إلى `Rollback` مؤكد**؛ احترام دلالات `G05` و`COMMIT_OUTCOME_UNKNOWN`.

---

## 10. G06.06 — Business Layer

- **استقلالية تامة عن I/O:** يُمنع استيراد `Express`, `pg`, `src/infrastructure/database/`, `repositories/`, أو أي موديول آخر.
- **الكيانات (`entities/`):** كائنات TypeScript نقية غير قابلة للتعديل (`readonly` interfaces) وليست ORM Models ولا تتطلب `Classes`.
- **القواعد (`rules/`):** دوال نقية حتمية (`Pure Functions`) قابلة للاختبار بدون PostgreSQL أو HTTP.
- **الحسابات (`calculations/`):** بلا I/O؛ تلتزم بدقة القيم المالية (`NUMERIC`/`string` أو تمثيل وحدات صغرى محدد في الموديول المالك وفق `G01-DATA-03`) دون فرض نموذج مالي عالمي واحد.
- **الأخطاء التجارية (`errors/`):** كلاس خفيف مملوك للموديول `ModuleBusinessError` يحمل `code` ثابت، `category` (`"VALIDATION" | "CONFLICT" | "NOT_FOUND" | "FORBIDDEN" | "RULE_VIOLATION"`), `message` آمن، و`details?` غير سرّية — دون تضمين `stack` أو أخطاء SQL خام.
- **الأحداث التجارية (`Domain Events`):** غير مفروضة في `G06`؛ لا يُنشأ `Event Bus` أو `Outbox` في `V1`.

---

## 11. G06.07 — Data Gateway and Repositories

### 11.1 Data Gateway Flow & G05 Contract Consumption

#### Diagram 05 — Data Gateway Execution

```mermaid
flowchart LR
    Op["Module Operation"] --> DGFn["Data Gateway Internal Function (Only if Adding Value)"]
    DGFn --> Repo["Module Repository (Owns Parameterized Raw SQL)"]
    Repo --> Map["Module Mapper (Row -> Domain Type)"]
    Repo --> G05["G05 QueryExecutor / TransactionExecutor"]
    G05 --> PG[("PostgreSQL (Module-Owned Tables Only)")]
```

- **قواعد المستودعات (`Repositories`):**
  1. تستقبل `QueryExecutor` (أو `TransactionExecutor`) صراحةً من `G05` ولا تنشئ `pg.Pool` أبدًا ولا تعيد تعريف `QueryExecutor`.
  2. تستخدم **Raw SQL مُعامَل (`$1`, `$2`...)** وأمر SQL واحد لكل استدعاء (`G05 F40`)، وتختار الأعمدة المطلوبة فقط (`Explicit Projection` — يُمنع `SELECT *` كافتراضي).
  3. يُحظر تنفيذ `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `SET ROLE`, أو `SET search_path` داخل المستودعات العادية (`G05 F40`).
  4. عدم العثور على صف يُرجع `null` (أو `[]` للقوائم) وتقرّر `Operation` المعنى التجاري (`Not Found` أم لا).
  5. تحوّل `mappers/` الصفوف (`QueryRow`) إلى أنواع الموديول مع الحفاظ على دقة `BIGINT`/`NUMERIC` كنصوص كما يعيدها `G05`.
  6. تقع ملفات الترحيل في `data-gateway/internal/migrations/` وتُصدَّر كـ `readonly MigrationDefinition[]` مطابقة تمامًا لعقد `G05` (`transactional` محذوف أو `true` فقط؛ `transactional: false` مرفوض في `V1`).

---

## 12. G06.08 — Transaction Management

### 12.1 Explicit Propagation, Sequential Execution & Cross-Module Atomicity

#### Diagram 06 — Transaction Execution

```mermaid
sequenceDiagram
    participant Op as Transaction-Owning Operation
    participant DB as G05 Database
    participant RepoA as Repository A
    participant RepoB as Repository B

    Op->>DB: database.transaction(async (tx) => ...)
    Op->>RepoA: step1(tx, dataA) [Awaited Sequentially]
    RepoA-->>Op: resultA
    Op->>RepoB: step2(tx, dataB) [Awaited Sequentially — No Promise.all]
    RepoB-->>Op: resultB
    DB->>DB: Verify COMMIT command === "COMMIT"
    DB-->>Op: Committed Result (or ROLLBACK / COMMIT_OUTCOME_UNKNOWN)
```

- **قواعد المعاملات الإلزامية (متوافقة مع `G05 Rev 1.1`):**
  1. **التنفيذ التسلسلي (`G05 F30`):** يُحظر استخدام `Promise.all()` على استعلامات مشتركة في نفس `tx` (يرفضها `G05` بـ `TX_CONCURRENT_OPERATION`)، ويجب `await` كل استعلام قبل رجوع الـ callback (لتفادي `TX_UNSETTLED_OPERATION`).
  2. **لا معاملات متداخلة فيزيائيًا (`G05 F35`):** العملية الفرعية المشاركة تستقبل `tx` وتعمل عليه مباشرةً ولا تستدعي `database.transaction()` مرة أخرى.
  3. **المشاركة عبر الموديولات (`Cross-Module Transaction`):** مسموحة فقط عندما يصرّح عقد القدرة بـ `transactionParticipation: "optional" | "required"`، وتمرّر نفس `tx` إلى المزوّد الذي ينفّذ SQL على جداوله هو فقط.
  4. **النتائج المجهولة والآثار الخارجية:** عند `DatabaseError.code === "COMMIT_OUTCOME_UNKNOWN"` (`outcome === "UNKNOWN"`), يُمنع إعادة المحاولة التلقائية أو الادعاء بحدوث `Rollback`. كما أن معاملة PostgreSQL لا تتراجع عن مكالمات HTTP الخارجية أو البريد أو المدفوعات.

### 12.2 Transaction Decision Matrix

| Scenario | Transaction Owner | Executor Used | Expected Behavior |
|---|---|---|---|
| Read-only feature | None | `QueryExecutor` (`database`) | استعلام مباشر بدون `BEGIN`/`COMMIT` |
| Single independent write | None (single atomic SQL) | `QueryExecutor` (`database`) | أمر SQL واحد ذري بطبيعته |
| Multi-step atomic write | Top-level Operation | `database.transaction(tx)` | تنفيذ تسلسلي؛ `COMMIT` بعد نجاح كل الخطوات |
| Existing transaction participation | Caller Operation | Passed `TransactionExecutor` | لا `BEGIN` جديد؛ يشارك في معاملة المستدعي |
| Cross-module transactional capability | Caller Operation | Passed `tx` via Integration binding | المزوّد ينفّذ على جداوله داخل نفس `tx` |
| Business rule rejection / SQL failure | Owning Operation | `tx` | `ROLLBACK` مؤكد وتمرير الخطأ دون إخفائه |
| Unknown commit outcome | G05 → Operation → G08 | `tx` destroyed | لا نجاح دائم، لا إعادة تشغيل آلية، تمرير `COMMIT_OUTCOME_UNKNOWN` |

---

## 13. G06.09 — Module Integration

### 13.1 Authorized Capability Flow & Cross-Module Transaction

#### Diagram 07 — Cross-Module Integration

```mermaid
sequenceDiagram
    participant C_Op as Consumer Operation (e.g. Accounting)
    participant C_Imp as Consumer integration/imports/
    participant Guard as Availability Guard
    participant Bind as G07 Authorized Binding
    participant P_Exp as Provider integration/exports/ (Customers)
    participant P_Op as Provider Operation & Data Gateway

    C_Op->>C_Imp: call customers.getSummary(input, ctx)
    C_Imp->>Guard: assertCapabilityAvailable("customers.getSummary")
    C_Imp->>Bind: invoke bound capability
    Bind->>P_Exp: forward(input, trustedCtx)
    P_Exp->>P_Op: check provider availability + authorization + execute
    P_Op-->>C_Op: Limited Projection Result (or Safe Error)
```

#### Diagram 08 — Cross-Module Transaction

```mermaid
sequenceDiagram
    participant AccOp as Accounting Operation (Tx Owner)
    participant DB as G05 Database
    participant AccRepo as Accounting Repository
    participant CustCap as Bound Customers Capability (tx: required)
    participant CustRepo as Customers Repository

    AccOp->>DB: database.transaction(async (tx) => ...)
    AccOp->>AccRepo: insertEntry(tx, entry) [Awaited]
    AccOp->>CustCap: recordActivity(input, { ...ctx, transactionExecutor: tx }) [Awaited]
    CustCap->>CustRepo: insertCustomerActivity(tx, activity) [Provider-Owned SQL]
    CustRepo-->>CustCap: OK
    CustCap-->>AccOp: OK
    DB->>DB: Single Atomic COMMIT
```

- **ملكية العقد (`Contract Ownership`):** يملك المزوّد (`Provider`) العقد القانوني لقدرته في `integration/contracts/` ويُصدّر نوعه عبر `index.ts`؛ لا يعيد المستهلك اختراع نسخة متعارضة، ولا تُنقل عقود الأعمال تلقائيًا إلى `src/shared/`.
- **الصلاحيات عبر التكامل:** الاستدعاء الداخلي (`In-Process`) لا يتجاوز الصلاحيات؛ يمرّر السياق الموثوق `ModuleOperationContext` (`actor`, `correlationId`, و`transactionExecutor?` عند التصريح) ويتحقق المزوّد من إتاحته وصلاحيته.

---

## 14. G06.10 — Dependencies and Availability

### 14.1 Dependency Declarations & Local Read-Only Availability Store

#### Diagram 09 — Dependency Declarations

```mermaid
flowchart LR
    ModDep["module.dependencies.ts (Essential Module Deps)"] --> G07["G07 Module Manager (Central Graph & Resolution)"]
    FeatDep["features.dependencies.ts (Per-Feature Deps — Single Source of Truth)"] --> G07
    WfDep["workflows.dependencies.ts (Workflow Deps)"] --> G07
    ApiDep["api.dependencies.ts (References featureId — No Duplication)"] --> FeatDep
```

#### Diagram 10 — Availability Distribution

```mermaid
flowchart LR
    G07["G07 Centralized Availability Distributor"] -->|pushes immutable snapshot with revision| Store["integration/state/availability.store.ts"]
    Store -->|read-only access| Sel["integration/state/availability.selectors.ts"]
    Sel -->|checked before side effects| Ops["Module Operations & Integration Imports"]
```

- **قواعد الإتاحة (`G06` Side):**
  1. `dependsOn: []` يعني عدم وجود اعتمادية قدرة خارجية إضافية، ولا يُلغي المصادقة أو الصلاحيات أو جاهزية الموديول أو قاعدة البيانات.
  2. الحالة الابتدائية قبل نشر أول لقطة من `G07` هي **`null` (`Unknown`)**؛ ويجب أن تفشل جميع العمليات المحمية بأمان (**`Fail-Closed`**) عند غياب اللقطة أو وجود معرّف مجهول.
  3. **منع التحديثات القديمة (`Stale Revision Guard`):** يرفض `availability.store.ts` أي لقطة رقم مراجعتها `snapshot.revision <= current.revision`.
  4. **ملكية التعديل:** دالة التحديث `availabilityUpdater` تُسلَّم لـ `G07` فقط عبر `ModuleRuntimeInstance` ولا تُكشف للعمليات أو لـ `index.ts`.

---

## 15. G06.11 — Module Configuration

- يملك كل موديول إعداداته المحلية في `src/modules/<module-name>/config/` (مثل `module.config.ts`) دون تكرار محمّل `G04` العالمي ودون استيراد `src/core/config/` مباشرةً.
- يمرّر `G09` شريحة الإعدادات المصرّح بها فقط إلى `create<Module>Module(deps)` (بدون تمرير أسرار التطبيق مثل `DATABASE_URL`).
- تعيد دالة التحقق المحلية `validateModuleConfig(raw)` نوع `OperationResult<ModuleConfig, ModuleConfigError>` (`G03`)؛ وإذا فشل التحقق يُبلغ الموديول `G07` دون إعلان جاهزيته.

---

## 16. G06.12 — Data Ownership and Security

- **ملكية البيانات ومنع SQL عبر الموديولات:** كل جدول يملكه موديول واحد فقط؛ يُحظر `SELECT`/`UPDATE`/`JOIN` المباشر على جداول موديول آخر، مع الإقرار الصادق بأن واجهات TypeScript لا تفرض هذا القيد على مستوى محرك PostgreSQL وحدها بل تتكامل مع مراجعة الكود واختبارات المعمارية وصلاحيات الأدوار.
- **الهوية الموثوقة ومنع Mass Assignment:** يُشتق `actor` حصرًا من `ProvisionalExecutionContext` الموثوق (لا من `body`)، وتُنسخ الحقول المسموحة صراحةً عبر تعيين حقول محدد (`Explicit Field Mapping` / `Allowlist`) دون تمرير كائن الطلب خامًا إلى الاستعلام.
- **عزل المستأجرين (`Tenant Model`):** ما زال غير محسوم معماريًا؛ لا تُخترع أعمدة `tenant_id` إلزامية ولا يُدّعى تحقيق عزل مستأجرين في `G06`؛ يُحفظ فقط الحقل الاختياري `actor.tenantScope?` كنقطة تكامل مستقبلية.

---

## 17. G06.13 — Module Lifecycle and Registration

#### Diagram 11 — Module Lifecycle Boundary

```mermaid
stateDiagram-v2
    [*] --> StaticLoaded: Import index.ts (Zero I/O / Zero Side Effects)
    StaticLoaded --> Registered: G07 reads ModuleStaticDefinition
    Registered --> Bound: G07 resolves & binds authorized imports
    Bound --> Initialized: G09/G07 invokes createModuleInstance() & lifecycle.initialize()
    Initialized --> Available: G07 publishes AvailabilitySnapshot (revision >= 1)
    Available --> ShuttingDown: G09 invokes lifecycle.shutdown() (Module-owned resources only)
    ShuttingDown --> [*]
```

- استيراد `index.ts` أو `module.ts` **خالٍ تمامًا من الآثار الجانبية** (لا اتصالات، لا ترحيلات، لا مؤقتات).
- يُحظر على الموديول إغلاق تجمّع قاعدة البيانات (`G05`) أو `API Engine` (`G08`) أو `Module Manager` (`G07`).

---

## 18. G06.14 — Error Handling and Execution Flows

#### Diagram 12 — Error Propagation

```mermaid
flowchart LR
    BusErr["Business Layer (ModuleBusinessError)"] --> Op["Module Operation"]
    DbErr["G05 DatabaseError (Secret-Safe)"] --> Op
    IntErr["Integration / Availability Error"] --> Op
    Op -->|Domain or Safe Infrastructure Error| API["Module API Handler / Integration Export"]
    API -->|HTTP Path| G08["G08 API Engine Error Handler"]
    API -->|In-Process Path| Caller["Consumer Module Operation"]
```

- **تمثيل خطأ الموديول (`ModuleBusinessError`):** يحمل `moduleId`, `code`, `category` (`VALIDATION | CONFLICT | NOT_FOUND | FORBIDDEN | RULE_VIOLATION | UNAVAILABLE`), `message` آمن، و`metadata?` غير سرّية — بلا `stack` أو `cause` خام.
- **ترجمة أخطاء `G05`:** تُترجم قيود PostgreSQL (`CONSTRAINT_VIOLATION`) فقط عند معرفة القيد المملوك للموديول (مثل قيد بريد فريد → `CONFLICT`)؛ وتُمرّر أخطاء `COMMIT_OUTCOME_UNKNOWN` و`CONNECTION_FAILED` كما هي دون إخفاء أو إعادة محاولة تلقائية.
- **التسجيل (`Logger` من `G03`):** يُستخدم `Logger` المحقون دون إنشاء مدير تسجيل محلي ودون تسجيل أسرار، وبحماية تمنع فشل السجل من تعطيل مسار التنظيف.
- **التدفقات الـ 12 القياسية المغطاة:** (1) قراءة ناجحة عبر API، (2) كتابة ذرية ناجحة، (3) رفض قاعدة أعمال، (4) سجل مفقود (`null` → `NOT_FOUND`)، (5) مخالفة قيد قاعدة بيانات (`23505` → `CONFLICT`)، (6) تراجع معاملة (`ROLLBACK`)، (7) نتيجة `COMMIT` مجهولة (`COMMIT_OUTCOME_UNKNOWN`)، (8) ميزة غير متاحة قبل التنفيذ (`Fail-Closed`)، (9) استدعاء قدرة داخلية غير مصرّح به (`FORBIDDEN`)، (10) استدعاء قدرة قراءة عبر الموديولات، (11) مشاركة معاملة عبر الموديولات، (12) تغيّر الإتاحة أثناء تنفيذ نشط (تُمنع الجديدة وتُسوّى النشطة وفق `G07`/`G08`).

---

## 19. G06.15 — Reference Module Design

> **تنويه:** الموديول المرجعي `customers` (والمستهلك التوضيحي المختصر `accounting`) هما **أمثلة هندسية للتوثيق فقط** لإثبات تطبيق `G06`، وليسا متطلبات أعمال نهائية لمنتج رحّال ولا يُنشآن كملفات فعلية في المستودع.

### 19.1 Reference Scope & File Tree (`18` Focused Files — Zero Empty Folders)

- **الميزات (`3`):** `customers.createCustomer` (معاملة ذرية من خطوتين متسلسلتين: إدراج عميل + إدراج سجل تدقيق أولي)، `customers.getCustomerById` (قراءة فقط)، `customers.updateCustomerContact` (تحديث مشروط بقاعدة أعمال ومنع Mass Assignment).
- **القدرات المصدّرة (`2`):** `customers.getSummary` (`v1`, قراءة محدودة)، `customers.recordActivityInTransaction` (`v1`, `transactionParticipation: "required"`).
- **مجلدات اختيارية محذوفة عمدًا لعدم الحاجة:** `operations/workflows/`، `business/calculations/`، `integration/imports/`.

```text
src/modules/customers/
├── api/
│   └── customers.routes.ts
├── operations/
│   └── features/
│       ├── create-customer.feature.ts
│       ├── get-customer-by-id.feature.ts
│       └── update-customer-contact.feature.ts
├── business/
│   ├── entities/customer.entity.ts
│   ├── rules/customer.rules.ts
│   ├── types/customer.types.ts
│   └── errors/customer.errors.ts
├── data-gateway/
│   └── internal/
│       ├── repositories/customer.repository.ts
│       ├── mappers/customer.mapper.ts
│       └── migrations/0001_create_customers.migration.ts
├── integration/
│   ├── contracts/customer-capabilities.contract.ts
│   ├── exports/customers.exports.ts
│   ├── dependencies/
│   │   ├── module.dependencies.ts
│   │   ├── features.dependencies.ts
│   │   └── api.dependencies.ts
│   └── state/
│       ├── availability.store.ts
│       └── availability.selectors.ts
├── config/
│   └── customers.config.ts
├── module.ts
└── index.ts
```

#### Diagram 13 — Reference Module

```mermaid
flowchart TD
    Idx["index.ts (StaticDef + Factory + Contract Types)"] --> Mod["module.ts (Local Composition)"]
    Mod --> Routes["api/customers.routes.ts"]
    Mod --> Feats["operations/features/{create,get,update}"]
    Mod --> Exps["integration/exports/customers.exports.ts"]
    Feats --> Rules["business/{entities,rules,errors}"]
    Feats --> Avail["integration/state/availability.selectors.ts"]
    Feats --> Repo["data-gateway/internal/repositories/customer.repository.ts"]
    Repo --> Map["data-gateway/internal/mappers/customer.mapper.ts"]
    Repo --> G05["G05 QueryExecutor / TransactionExecutor"]
```

### 19.2 Reference Contracts, Repository, Transaction, Migration & Consumer Examples

```typescript
// integration/contracts/customer-capabilities.contract.ts
export interface CustomerSummaryProjection {
  readonly customerId: string;
  readonly displayName: string;
  readonly status: "ACTIVE" | "SUSPENDED";
}

export interface GetCustomerSummaryInput {
  readonly customerId: string;
}

export interface RecordCustomerActivityInput {
  readonly customerId: string;
  readonly activityCode: string;
}

// data-gateway/internal/repositories/customer.repository.ts (Uses exact G05 QueryExecutor)
import type { QueryExecutor, QueryRow } from "../../../../infrastructure/database/index";

export interface CustomerRow extends QueryRow {
  readonly id: string;
  readonly display_name: string;
  readonly email: string;
  readonly status: string;
  readonly created_at: Date;
}

export async function findCustomerRowById(
  executor: QueryExecutor,
  customerId: string
): Promise<CustomerRow | null> {
  const res = await executor.query<CustomerRow>(
    "SELECT id, display_name, email, status, created_at FROM customers_records WHERE id = $1;",
    [customerId],
    { operationName: "customers.repo.findById" }
  );
  return res.rows[0] ?? null;
}

// operations/features/create-customer.feature.ts (Atomic sequential transaction on G05 Database)
export async function createCustomerFeature(
  deps: { database: Database; assertAvailable: (id: FeatureId) => void },
  input: { readonly displayName: string; readonly email: string },
  ctx: ModuleOperationContext
): Promise<{ readonly customerId: string }> {
  deps.assertAvailable("customers.createCustomer");
  assertCanCreateCustomer(ctx.actor); // Resource/operation auth check
  const validated = validateNewCustomerInput(input); // Pure Business Rule

  return deps.database.transaction(
    async (tx) => {
      // Strictly sequential awaits (G05 F30 — no Promise.all inside tx)
      const inserted = await insertCustomerRow(tx, validated);
      await insertCustomerAuditRow(tx, { customerId: inserted.id, actorId: ctx.actor.actorId, event: "CREATED" });
      return { customerId: inserted.id };
    },
    { isolationLevel: "READ COMMITTED", signal: ctx.signal, operationName: "customers.op.createCustomer" }
  );
}

// data-gateway/internal/migrations/0001_create_customers.migration.ts (Exact G05 MigrationDefinition — Transactional V1)
export const customersMigration0001: MigrationDefinition = Object.freeze({
  moduleId: "customers",
  migrationId: "0001_create_customers",
  transactional: true,
  sql: `CREATE TABLE customers_records (
  id UUID PRIMARY KEY,
  display_name VARCHAR(120) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  status VARCHAR(32) NOT NULL CHECK (status IN ('ACTIVE', 'SUSPENDED')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);`,
});
```

#### Illustrative Consumer (`accounting` Consuming `customers.getSummary` & `customers.recordActivityInTransaction`)

```typescript
// Illustrative accounting feature: dependsOn: ["customers.getSummary", "customers.recordActivityInTransaction"]
// Independent accounting.readInvoices has dependsOn: [] and stays available even when customers is unavailable.
export async function createInvoiceIllustrative(
  deps: {
    database: Database;
    assertAvailable: (id: FeatureId) => void;
    getCustomerSummary: (input: GetCustomerSummaryInput, ctx: ModuleOperationContext) => Promise<CustomerSummaryProjection | null>;
    recordCustomerActivity: (input: RecordCustomerActivityInput, ctx: ModuleOperationContext) => Promise<void>;
  },
  input: { readonly customerId: string; readonly amountMinorUnits: string },
  ctx: ModuleOperationContext
): Promise<void> {
  deps.assertAvailable("accounting.createInvoice");
  const summary = await deps.getCustomerSummary({ customerId: input.customerId }, ctx);
  if (!summary || summary.status !== "ACTIVE") {
    throw new ModuleBusinessError("accounting", "CUSTOMER_NOT_ELIGIBLE", "RULE_VIOLATION", "Customer is not eligible.");
  }
  await deps.database.transaction(async (tx) => {
    await insertInvoiceRow(tx, input);
    await deps.recordCustomerActivity(
      { customerId: input.customerId, activityCode: "INVOICE_CREATED" },
      { ...ctx, transactionExecutor: tx }
    );
  });
}
```

---

## 20. Standard Module Specification and File Manifest

### 20.1 Reference Module File Manifest (`20` Logical Entries / `18` Source Files + `2` Test Directories)

| File ID | Exact Path | Responsibility | Public Exports (via `index.ts`?) | Dependencies |
|---|---|---|---|---|
| `G06-REF-01` | `api/customers.routes.ts` | Route declarations & entry handlers (`featureId` linked) | No (bound via `module.ts`) | `operations/features/*` |
| `G06-REF-02` | `operations/features/create-customer.feature.ts` | Atomic customer creation + audit event | No | `business/*`, `repositories`, `G05 Database` |
| `G06-REF-03` | `operations/features/get-customer-by-id.feature.ts` | Read-only customer retrieval | No | `repositories`, `mappers`, `availability` |
| `G06-REF-04` | `operations/features/update-customer-contact.feature.ts` | Conditional contact update with allowlist | No | `business/*`, `repositories`, `availability` |
| `G06-REF-05` | `business/entities/customer.entity.ts` | Pure readonly `CustomerEntity` type | No | `business/types` |
| `G06-REF-06` | `business/rules/customer.rules.ts` | Pure validation & state-transition rules | No | `business/{entities,errors}` |
| `G06-REF-07` | `business/types/customer.types.ts` | Module-local domain types | No | None |
| `G06-REF-08` | `business/errors/customer.errors.ts` | `ModuleBusinessError` factory/codes | No | None |
| `G06-REF-09` | `data-gateway/internal/repositories/customer.repository.ts` | Parameterized Raw SQL on module tables | No | `G05 QueryExecutor/TransactionExecutor` |
| `G06-REF-10` | `data-gateway/internal/mappers/customer.mapper.ts` | Row-to-entity mapping | No | `repositories`, `business/entities` |
| `G06-REF-11` | `data-gateway/internal/migrations/0001_create_customers.migration.ts` | Transactional `G05 MigrationDefinition` | No (in `StaticDefinition`) | `G05 MigrationDefinition` |
| `G06-REF-12` | `integration/contracts/customer-capabilities.contract.ts` | Canonical exported capability contracts | **Yes (`export type`)** | None |
| `G06-REF-13` | `integration/exports/customers.exports.ts` | Exported capability bindings (`getSummary`, `recordActivity`) | No (in `RuntimeInstance`) | `operations`, `repositories`, `availability` |
| `G06-REF-14` | `integration/dependencies/{module,features,api}.dependencies.ts` | Single-source dependency declarations | No (in `StaticDefinition`) | None |
| `G06-REF-15` | `integration/state/availability.{store,selectors}.ts` | Read-only local snapshot store + stale-rev guard | No (`updater` to `G07` only) | None |
| `G06-REF-16` | `config/customers.config.ts` | Module-local config schema & validator | No | `G03 OperationResult` |
| `G06-REF-17` | `module.ts` | Static definition & local composition root | **Yes** | All internal layers |
| `G06-REF-18` | `index.ts` | Controlled public module boundary | **Public Entry** | `module.ts`, `contracts/*` |

---

## 21. G06.16 — Testing and Acceptance

> **تنويه مهم:** جميع الاختبارات أدناه هي **مواصفات اختبار جاهزة للتنفيذ المستقبلي (`Not Executed`)**؛ لم يُشغّل أي كود أو قاعدة PostgreSQL حية أثناء مرحلة التصميم `G06`.

### Concrete Test Catalog (`28` Concrete Test Specifications)

| Test ID | Layer | Resource | Setup / Input | Expected Result | Expected State | Test Level |
|---|---|---|---|---|---|---|
| `TC-MOD-BUS-01` | Business | `customer.rules.ts` | Valid displayName & email | Returns normalized valid input | Pure / No I/O | Unit |
| `TC-MOD-BUS-02` | Business | `customer.rules.ts` | Empty displayName or invalid email | Throws `ModuleBusinessError("VALIDATION")` | Pure / No I/O | Unit |
| `TC-MOD-BUS-03` | Business | `customer.rules.ts` | Update contact on `"SUSPENDED"` customer | Throws `ModuleBusinessError("RULE_VIOLATION")` | Pure / No I/O | Unit |
| `TC-MOD-OP-01` | Operations | `createCustomerFeature` | Feature available, authorized actor, valid input | Calls `database.transaction()`, inserts customer + audit sequentially, returns `{ customerId }` | Both rows committed | Unit / PG Integration |
| `TC-MOD-OP-02` | Operations | `createCustomerFeature` | Availability snapshot is `null` (initial unknown) | Rejects `ModuleBusinessError("UNAVAILABLE")` before any DB call | Zero DB queries | Unit |
| `TC-MOD-OP-03` | Operations | `createCustomerFeature` | Actor lacks required permission | Rejects `ModuleBusinessError("FORBIDDEN")` before DB write | Zero DB writes | Unit |
| `TC-MOD-OP-04` | Operations | `getCustomerByIdFeature` | Non-existent `customerId` | Repository returns `null`; Operation returns `null` / `NOT_FOUND` per contract | Read-only | Unit |
| `TC-MOD-OP-05` | Operations | `updateCustomerContact` | Input contains disallowed field (`status: "ACTIVE"`) | Ignored/rejected by explicit allowlist mapping (no mass assignment) | `status` unchanged | Unit |
| `TC-MOD-REP-01` | Data Gateway | `customer.repository.ts` | Parameterized `SELECT` by `id` | Uses `$1` binding & explicit columns (no `SELECT *`), returns `CustomerRow` | Connection returned | PG Integration |
| `TC-MOD-REP-02` | Data Gateway | `customer.repository.ts` | Duplicate `email` insert | Rejects `G05 DatabaseError("CONSTRAINT_VIOLATION", sqlState: "23505")` | 1 row only | PG Integration |
| `TC-MOD-REP-03` | Data Gateway | `customer.mapper.ts` | `CustomerRow` with `created_at: Date` | Maps cleanly to readonly `CustomerEntity` without SQL | Pure | Unit |
| `TC-MOD-TX-01` | Transactions | `createCustomerFeature` | Audit insert fails after customer insert | `G05` rolls back transaction; 0 customer rows persisted | Confirmed rollback | PG Integration |
| `TC-MOD-TX-02` | Transactions | `createCustomerFeature` | Mocked `G05` throws `COMMIT_OUTCOME_UNKNOWN` | Propagated without false success or auto-retry | Client destroyed | Unit |
| `TC-MOD-TX-03` | Transactions | Cross-module `recordActivity` | Accounting passes `tx` to Customers capability | Both Accounting + Customers rows commit or roll back atomically on same client | Single `COMMIT`/`ROLLBACK` | PG Integration |
| `TC-MOD-TX-04` | Transactions | Cross-module `recordActivity` | Called WITHOUT `ctx.transactionExecutor` (`required`) | Rejects `ModuleBusinessError("VALIDATION")` before any SQL | Zero DB writes | Unit |
| `TC-MOD-TX-05` | Transactions | Sequential tx enforcement | Attempt overlapping queries inside `tx` | Rejected by `G05` (`TX_CONCURRENT_OPERATION`) and rolled back | Zero partial commit | PG Integration |
| `TC-MOD-INT-01` | Integration | `customers.getSummary` | Authorized consumer calls bound export | Returns limited `CustomerSummaryProjection` (no `email` or raw row) | Read-only | Unit |
| `TC-MOD-INT-02` | Integration | `customers.getSummary` | Consumer passes spoofed `actorId` in input body | Ignored; authorization uses `ctx.actor` only | No auth bypass | Unit |
| `TC-MOD-INT-03` | Integration | `accounting.createInvoice` | `customers.getSummary` unavailable in snapshot | `accounting.createInvoice` fails closed; `accounting.readInvoices` (`dependsOn: []`) remains available | Independent feature unaffected | Unit |
| `TC-MOD-AVL-01` | Availability | `availability.store.ts` | Push `revision: 5`, then stale `revision: 3` | Stale update rejected; snapshot stays at `revision: 5` | Immutable store | Unit |
| `TC-MOD-AVL-02` | Availability | `availability.selectors.ts` | Query unknown `featureId` | Returns `{ available: false, reasons: ["UNKNOWN_FEATURE"] }` (Fail-Closed) | Read-only | Unit |
| `TC-MOD-API-01` | API | `customers.routes.ts` | Route definitions inspected | Every route links valid `featureId`, zero `Express` imports, returns logical result | Pure | Unit |
| `TC-MOD-CFG-01` | Config | `customers.config.ts` | Missing required module config vs valid subset | Returns `OperationResult` error vs frozen module config; no `DATABASE_URL` access | Stateless | Unit |
| `TC-MOD-LFC-01` | Lifecycle | `index.ts` import | Import `src/modules/customers/index.ts` | Zero DB connections, zero migrations, zero timers | Static only | Unit |
| `TC-MOD-SEC-01` | Security | `customer.repository.ts` | SQLi string in `email` parameter `$1` | Treated as literal string parameter | Table intact | PG Integration |
| `TC-MOD-SEC-02` | Security | `createCustomerFeature` | `DatabaseError` thrown internally | No raw SQL/credentials/stack exposed in `ModuleBusinessError` | Secret-safe | Unit |
| `TC-MOD-ARC-01` | Architecture | Static imports of `src/modules/**` | Inspect all module imports | Zero `Express` in API/Ops/Business; zero I/O in Business; zero Raw SQL in Ops; zero cross-module private imports; zero `pg` imports; zero circular imports | Clean DAG | Architecture |
| `TC-MOD-ARC-02` | Architecture | Public exports of `index.ts` | Inspect exported symbols | Exports ONLY static definition, factory, and capability contract types | Encapsulated | Architecture |

---

## 22. Cross-Group Contract Compatibility

| Contract | Canonical Owner | Consumer | Exact Name | Source Path | Compatibility Status | Required Action |
|---|---|---|---|---|---|---|
| `OperationResult` | `G03` | `G06` Config | `OperationResult` | `src/shared/types/index.ts` | `Verified (Rev 1.1)` | Pending `G03` approval |
| `Clock` / `Logger` | `G03` | `G06` Ops/Module | `Clock`, `Logger` (6-level) | `src/shared/contracts/index.ts` | `Verified (Rev 1.1)` | Pending `G03` approval |
| `QueryExecutor`, `TransactionExecutor`, `Database` | `G05` | `G06` Repos/Ops | Exact `G05` names | `src/infrastructure/database/index.ts` | `Verified (Rev 1.1)` | Pending `G05` & `pg` approval |
| `MigrationDefinition` | `G05` | `G06` Migrations | `MigrationDefinition` (`transactional !== false`) | `src/infrastructure/database/index.ts` | `Verified (Rev 1.1)` | Pending `G05` approval |
| `DatabaseError` | `G05` | `G06` Ops | `DatabaseError`, `isDatabaseError` | `src/infrastructure/database/index.ts` | `Verified (Rev 1.1)` | Pending `G05` approval |
| `ModuleRegistrationRecord` / `AvailabilitySnapshot` | **`G07`** | `G06` Module | `ProvisionalAvailabilitySnapshot` | Deferred to `G07` | **`Provisional Future Boundary`** | Reconcile in `G07` |
| `RouteContract` / `ExecutionContext` | **`G08`** | `G06` API | `ProvisionalModuleRouteDefinition`, `ProvisionalExecutionContext` | Deferred to `G08` | **`Provisional Future Boundary`** | Reconcile in `G08` |
| Bootstrap Composition | **`G09`** | `G06` `module.ts` | `ModuleRuntimeInstance` | Deferred to `G09` | **`Provisional Future Boundary`** | Reconcile in `G09` |

---

## 23. Implementation Readiness

| Standard Module Resource | Contract Complete | Algorithm Complete | Dependencies | Tests | Readiness Status |
|---|---|---|---|---|---|
| Business Layer (`entities`, `rules`, `errors`) | Yes | Yes | None (`G03` optional) | `TC-MOD-BUS-01..03` | **Ready after approval** |
| Data Gateway (`repositories`, `mappers`, `migrations`) | Yes | Yes | `G05` (`Rev 1.1`) | `TC-MOD-REP-01..03`, `TC-MOD-TX-01..05` | **Conditional (on `G05` & `pg`)** |
| Operations Layer (`features`) | Yes | Yes | `G03`, `G05`, `G07` snapshot | `TC-MOD-OP-01..05` | **Conditional (on `G07` snapshot reconciliation)** |
| Integration (`contracts`, `exports`, `dependencies`, `state`) | Module-side Yes | Module-side Yes | `G07` binding & snapshot | `TC-MOD-INT-01..03`, `TC-MOD-AVL-01..02` | **Blocked by `G07` canonical contracts** |
| API Layer (`routes`, `handlers`) | Module-side Yes | Module-side Yes | `G08` `RouteContract` & `ExecutionContext` | `TC-MOD-API-01` | **Blocked by `G08` canonical contracts** |
| Module Composition (`module.ts`, `index.ts`, `config/`) | Module-side Yes | Yes | `G07`, `G08`, `G09` | `TC-MOD-CFG-01`, `TC-MOD-LFC-01` | **Conditional (on `G07`–`G09`)** |

---

## 24. AI Coding Agent Handoff

عند بناء أي موديول تجاري مستقبلي، يلتزم وكيل الذكاء الاصطناعي بالتسلسل والضوابط التالية:
1. قراءة `G01` (`Rev 1.1`), `G02` (`Rev 1.1`), `G03`–`G05` (`Rev 1.1`), `G06`, وعقود `G07`/`G08` المعتمدة، ثم متطلبات العمل الفعلية للموديول.
2. إنشاء المجلدات الفعلية اللازمة فقط (لا مجلدات فارغة، ولا `workflows/` أو `calculations/` دون حاجة حقيقية).
3. البدء بـ `business/` (نقية بلا I/O) → `config/` → `migrations/` (معاملاتية فقط في `V1`) → `repositories/` + `mappers/` (بـ `G05 QueryExecutor` وSQL مُعامَل وأمر واحد) → `operations/` (بحارس إتاحة `Fail-Closed` وتنفيذ تسلسلي داخل `tx`) → `integration/` → `api/` → `module.ts` + `index.ts` → الاختبارات.
4. **المحظورات الثابتة:** لا ORM، لا `Express` داخل الموديول، لا `pg.Pool` داخل الموديول، لا `Promise.all` داخل `tx`، لا معاملات متداخلة فيزيائيًا، لا استيراد خاص من موديول آخر، لا `SELECT *` افتراضيًا، ولا إعادة تصميم البنية القياسية.

---

## 25. Engineering Decision Register

| Decision ID | Decision | Rationale | Alternatives | Impact | Status |
|---|---|---|---|---|---|
| `G06-DEC-01` | Explicit function composition in `module.ts` (no DI framework) | يمنع الدورات بين `operations` و`integration/exports` بأقل تعقيد. | DI Container (`tsyringe`/`Inversify`) | تركيب واضح وقابل للاختبار. | `Proposed` |
| `G06-DEC-02` | Plain readonly TS objects + pure functions for Business Layer | يمنع تحوّل الكيانات إلى ORM Models ويسهّل الاختبار بلا I/O. | Mandatory OOP Entity/Aggregate classes | بساطة عالية وأداء نظيف. | `Proposed` |
| `G06-DEC-03` | Optional folders omitted when unused | يمنع التضخم البنيوي والمجلدات الفارغة. | Mandatory full folder tree for every module | موديولات نظيفة ومتناسبة مع الحجم. | `Proposed` |
| `G06-DEC-04` | Two-stage composition (`ModuleStaticDefinition` + `createModuleInstance`) | يمكّن `G07` من فحص التبعيات والعقود قبل التهيئة دون آثار جانبية. | Single eager constructor | صفر I/O وقت الاستيراد. | `Proposed` |
| `G06-DEC-05` | Fail-closed local `availability.store.ts` with stale-revision guard | يحمي الاستدعاءات الداخلية قبل نشر أول لقطة ويمنع التراجع لإصدار أقدم. | Optimistic default-available | أمان تشغيلي عالٍ. | `Proposed` |
| `G06-DEC-06` | Provider owns capability contracts (`integration/contracts/` exported as `export type`) | يمنع ازدواجية العقود وتكديس عقود الأعمال داخل `src/shared/`. | Moving all business contracts to `shared/` | حدود ملكية واضحة. | `Proposed` |
| `G06-DEC-07` | Explicit `transactionParticipation` policy per exported capability | يضبط المشاركة المعاملاتية عبر الموديولات بوضوح دون تسريب SQL. | Implicit `AsyncLocalStorage` propagation | سلامة معاملات صريحة ومتوافقة مع `G05`. | `Proposed` |
| `G06-DEC-08` | `ModuleBusinessError` owned per module (mapped to HTTP only in `G08`) | يفصل منطق الأعمال عن النقل ويدعم الاستدعاءات الداخلية. | Returning HTTP status codes from Operations | استقلالية تامة عن Express/HTTP. | `Proposed` |

---

## 26. Pending and Deferred Decisions

| Decision | Responsible Group | Blocker Classification |
|---|---|---|
| Owner review & approval of `G06` (and `G01`–`G05` Rev `1.1`) | Project Owner | `Implementation Blocker` |
| Central registry, binding resolution, dependency graph, canonical `AvailabilitySnapshot` | `G07` | `Provisional Contract Reconciliation` |
| Final active-operation disable/settlement policy | `G07` / `G08` | `Future Cross-Group Decision` |
| Canonical `RouteContract`, `ExecutionContext`, network `ErrorContract`, execution policies | `G08` | `Provisional Contract Reconciliation` |
| Application startup/shutdown orchestration & migration execution timing | `G09` | `Future Cross-Group Decision` |
| Approved Tenant Isolation model (`tenantScope` / RLS) | Approved Tenant Architecture | `Deferred Architecture Decision` |
| Actual business module schemas, rules, permissions & external side-effect patterns | Owning Business Modules | `Future Business Design` |

---

## 27. Architecture Compatibility Review

| Architectural Rule (`Final_Backend_Architecture_Report_Updated.md`) | G06 Alignment | Status |
|---|---|---|
| Standard 5-layer module tree (`§5 L150–L182`) | محفوظة حرفيًا بدون `data-gateway/external/`. | `Aligned` |
| API independent of Express & routes kept on unavailability (`§5.1`) | محقّق عبر `ProvisionalModuleRouteDefinition` و`ProvisionalExecutionContext`. | `Aligned` |
| Operations coordinate, check availability before side effects, no SQL (`§5.2`) | محقّق بتسلسل العملية القياسي وحارس `Fail-Closed`. | `Aligned` |
| Business Layer pure & I/O-free (`§5.3`) | محقّق بالكامل دون ORM أو استيراد I/O. | `Aligned` |
| Data Gateway owns module SQL, parameterized, projections, migrations (`§5.4`, `§6`) | متطابق 100% مع عقود `G05 Rev 1.1`. | `Aligned` |
| Integration replaces external gateway, authorized bindings, tx propagation (`§5.5`) | محقّق مع فصل واضح عن حلّ الاعتماديات المركزي (`G07`). | `Aligned` |

---

## 28. Final Compliance Checklist

- [x] تغطية جميع الأقسام الستة عشر (`G06.01` – `G06.16`) والهيكل الكامل المكوّن من `29` قسمًا.
- [x] تضمين جميع المخططات الهندسية الثلاثة عشر (`Diagram 01` – `Diagram 13`) بصيغة Mermaid متطابقة مع العقود.
- [x] التحقق الفعلي من توافق `G01`–`G05` (`Revision 1.1`) واستخدام عقود `G03` و`G05` المصحّحة بدقة.
- [x] حفظ الفصل الصارم عن `G07`, `G08`, `G09` ووسم جميع العقود المستقبلية كـ `Provisional`.
- [x] تضمين موديول مرجعي توضيحي كامل (`customers` + مستهلك `accounting` مختصر) بدون إنشاء أي كود فعلي.
- [x] تضمين `28` مواصفة اختبار ملموسة دون ادعاء تنفيذها، وعدم تعديل أي ملف سابق أو تنفيذ Commit/Push تلقائي.

---

## 29. Group Status and Next Step

- **Final Group Status:** `G06 — Standard Backend Module Architecture — Technical Design Completed — Pending Owner Review`
- **Implementation Status:** `Not Implemented` *(بانتظار مراجعة واعتماد صاحب المشروع واستكمال عقود `G07` و`G08` للحدود المؤقتة)*.
- **Next Group:** `G07 — Backend Module Manager` *(لم يبدأ تلقائيًا — يبدأ فقط عند توجيه صاحب المشروع)*.
