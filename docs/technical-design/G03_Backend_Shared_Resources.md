# G03 — Backend Shared Resources — Technical Design

## 01. Document Information

| Field | Value |
|---|---|
| **Title** | Backend Shared Resources — Technical Design |
| **Project** | Rahaal System — Reusable ERP Architecture |
| **Repository** | `rahaal-system` (`https://github.com/ahmedosamaaboalia123-dot/rahaal-system`) |
| **Group ID** | `G03` |
| **Version** | `1.2` *(Revision 1.2: تصحيحات `R01`–`R04` — إزالة معامل `fallbackMessage` غير المقيد، استبدال `safeName` بتصنيف مغلق `NormalizedErrorName`، إكمال خوارزمية `normalizeUnknownError` بالرسائل الثابتة، وتحديد حالات الاختبار الحتمية)* |
| **Project Stage** | Technical Design (`Stage 02 — In Progress`) |
| **Status** | `Draft — Pending Owner Review` |
| **Primary Architecture** | [Final_Backend_Architecture_Report_Updated.md](../backend-structure-plan/Final_Backend_Architecture_Report_Updated.md) |
| **Engineering Standards** | [G01 — Technology & Engineering Standards](./G01_Technology_And_Engineering_Standards.md) *(Version `1.1` — `Draft — Pending Owner Approval`)* |
| **Development Conventions** | [G02 — Project Structure & Development Conventions](./G02_Project_Structure_And_Development_Conventions.md) *(Version `1.1` — `Draft — Pending Owner Approval`)* |
| **Supporting Historical Reference** | [Backend_Technical_Inventory_Grouped_V1_Renumbered.md](../backend-structure-plan/Backend_Technical_Inventory_Grouped_V1_Renumbered.md) (`BE-G043`: `BE-C105`, `BE-C106`, `BE-C107`) |
| **Target Source Directory** | `src/shared/` |
| **Primary Consumers** | `G04` – `G09` |
| **Implementation Status** | `Not Implemented` |

> **تنويه تنفيذي:** يحتوي هذا المستند على **مواصفات التصميم التقني الجاهزة للتنفيذ (`Implementation-Ready Technical Design`)** لمجموعة `G03` فقط، ولا يُعد كودًا إنتاجيًا مُنفّذًا؛ ولا يبدأ إنشاء الملفات الفعلية داخل `src/shared/` إلا بعد مراجعة وموافقة صاحب المشروع وتفويض مهمة التنفيذ.

---

## 02. Table of Contents

- [01. Document Information](#01-document-information)
- [02. Table of Contents](#02-table-of-contents)
- [03. Purpose, Scope and Engineering Objectives](#03-purpose-scope-and-engineering-objectives)
- [04. Architecture References and Decision Authority](#04-architecture-references-and-decision-authority)
- [05. Architectural Constraints](#05-architectural-constraints)
- [06. G03.01 — Shared Resources Architecture](#06-g0301--shared-resources-architecture)
- [07. Resource Discovery and Selection](#07-resource-discovery-and-selection)
- [08. G03.02 — Shared Types](#08-g0302--shared-types)
- [09. G03.03 — Shared Contracts](#09-g0303--shared-contracts)
- [10. G03.04 — Shared Utilities](#10-g0304--shared-utilities)
- [11. Final Target Directory Structure](#11-final-target-directory-structure)
- [12. File and Export Manifest](#12-file-and-export-manifest)
- [13. G03.05 — Integration & Dependency Rules](#13-g0305--integration--dependency-rules)
- [14. Security, Reliability and Technical Quality](#14-security-reliability-and-technical-quality)
- [15. G03.06 — Testing & Acceptance](#15-g0306--testing--acceptance)
- [16. Implementation Readiness](#16-implementation-readiness)
- [17. Engineering Decision Register](#17-engineering-decision-register)
- [18. Pending and Deferred Decisions](#18-pending-and-deferred-decisions)
- [19. Architecture Compatibility Review](#19-architecture-compatibility-review)
- [20. Final Design Compliance Checklist](#20-final-design-compliance-checklist)
- [21. Group Status and Next Step](#21-group-status-and-next-step)

---

## 03. Purpose, Scope and Engineering Objectives

### 3.1 Purpose

تقديم تصميم تقني كامل، دقيق، وقابل للتنفيذ مباشرةً لمنطقة **`src/shared/` (`Backend Shared Resources`)** بحيث يتمكن أي مهندس أو وكيل تطوير (`AI Coding Agent`) من كتابة الملفات والتواقيع والاختبارات دون إعادة تصميم النظام أو اختراع عقود عامة جديدة.

### 3.2 Scope & Objectives

- **المطلوب في `G03`:** تصميم كتالوج مصغّر ومبرّر من الأنواع (`types/`), العقود العامة (`contracts/`), والدوال المساعدة النقية (`utils/`), مع تحديد المسارات، التصدير العام، الخوارزميات الداخلية، سلوك الأخطاء، حالات الحافة، والاختبارات الخرسانية (`Concrete Test Cases`).
- **خارج نطاق `G03`:** إعادة تصميم `G04`–`G09` أو الفرونت إند (`G10`–`G23`), إنشاء ملفات تنفيذية أو اختبارات فعلية، تثبيت حزم، أو استحداث أنظمة تشغيلية (`Managers`/`Registries`/`Services`) داخل `src/shared/`.

---

## 04. Architecture References and Decision Authority

1. **هرمية القرار (`G01 §05`):** (1) قرارات صاحب المشروع المعتمدة، (2) خط الأساس المعماري الأصلي (`Final_Backend_Architecture_Report_Updated.md`)، (3) التصاميم التقنية المعتمدة لاحقًا، (4) المراجع التاريخية المساندة (`Backend_Technical_Inventory_Grouped_V1_Renumbered.md`)، (5) المقترحات التقنية الجديدة في `G03`.
2. **مراجع الأساس المعماري للـ `shared/`:**
   - `BE Report §2 #5 (L55)`: "`shared` عام ومستقر فقط؛ لا يكون مخزنًا لكود البزنس المشترك بالصدفة."
   - `BE Report §3 (L82–L85)`: شجرة `src/shared/{types,contracts,utils}/`.
   - `BE Report §3.1 (L101)`: مسؤولية `shared` توفير `types/contracts/utils` عامة حقًا، واستبعاد منطق الأعمال والاعتماديات العلوية.
   - `BE Report §3.2 (L107–L110)`: اتجاه الاستيراد `core/infrastructure/modules → shared` و`shared ↛ core/infrastructure/modules`.
   - `BE Report §5.3 (L204)`: بقاء `types` و`errors` الخاصة بالموديول محلية ما لم تثبت عموميتها فعليًا.
3. **حالة `G01` و`G02`:** ما زالت الوثيقتان في حالة `Draft — Pending Owner Approval`؛ لذا تُعامل تقنياتهما المقترحة (مثل `Vitest` و`npm` و`@/`) كـ `Conditional / Pending` دون ترقيتها صمتًا.

---

## 05. Architectural Constraints

- **`MUST`:** الحفاظ على البنية الثلاثية `src/shared/{types,contracts,utils}/` دون إضافة مجلدات `managers/`, `services/`, `registries/`, `engines/`, `repositories/`, `stores/`, `events/`, `middleware/`.
- **`MUST NOT`:** استيراد أي ملف من `src/core/`, `src/infrastructure/`, `src/modules/`, أو كائنات `Express`, أو مشغل `PostgreSQL (pg)`, أو منطق أعمال خاص بقطاع محدد (كالسياحة الدينية لرحال).
- **`MUST NOT`:** امتلاك حالة تشغيلية عامة (`Global Mutable State`)، أو دورة حياة تشغيلية (`initialize/start/stop`)، أو تكرار أي من العقود التسعة لـ `API Engine` أو عقود `Database Infrastructure`.
- **`MUST`:** أن يكون `src/shared/` خاليًا تمامًا من الاعتماديات الخارجية (`0 third-party npm packages`)، وأن يلتزم بـ TypeScript `strict: true` دون استخدام `any`.

---

## 06. G03.01 — Shared Resources Architecture

### 6.1 Architectural Position (Diagram 01)

```mermaid
flowchart TB
    CORE["src/core/ (G04, G07, G09)"]
    INFRA["src/infrastructure/ (G05, G08)"]
    MOD["src/modules/ (G06)"]
    SHR["src/shared/ (G03 — types, contracts, utils)"]

    CORE --> SHR
    INFRA --> SHR
    MOD --> SHR
```

### 6.2 Responsibilities & Ownership Boundaries

- **يمتلك `src/shared/`:** الأنواع العامة المستقرة، العقود التقنية المحايدة العابرة للطبقات، والدوال المساعدة المستقلة النقية.
- **لا يمتلك `src/shared/`:** دورة حياة الطلب، `RequestRuntime`، التوجيه، المصادقة/الصلاحيات، اتصالات أو معاملات قاعدة البيانات، بيانات الأعمال، حالة الإعدادات، تسجيل الموديولات أو حل اعتمادياتها أو حالة إتاحتها، الحسابات التجارية/المالية، أو دورة حياة التطبيق.
- **الفصل بين أدوار الملكية:** مالك تعريف العقد (`Definition Owner` في `shared/contracts/`) لا يمتلك تلقائيًا التنفيذ (`Implementation Owner`) ولا الحالة التشغيلية (`Runtime State Owner`).

### 6.3 Internal Organization & Dependency Rules (Diagram 02)

```mermaid
flowchart TB
    TYPES["src/shared/types/ (Pure Compile-Time Types)"]
    CONT["src/shared/contracts/ (Pure Type-Only Interfaces)"]
    UTILS["src/shared/utils/ (Stateless Pure Functions)"]

    CONT -->|type-only imports| TYPES
    UTILS -->|type-only imports| TYPES
```

- يُمنع وجود أي اعتماد من `types/` إلى `contracts/` أو `utils/`؛ ويُمنع وجود أي دورة استيراد داخلية.

### 6.4 Resource Admission Criteria (Diagram 03)

يُقبل المورد في `G03` فقط إذا تحققت معايير القبول العشرة (مسؤولية تقنية محددة، حيادية عن البزنس، استقلال عن الطبقات العليا، استقرار، عمومية، مستهلك/حد معماري محدد، عدم التكرار، فائدة هندسية فعلية، وضوح الملكية، وتناسب التعقيد).

```mermaid
flowchart TB
    CAND["Candidate Resource"] --> Q1{"General Technical or System/Domain-Specific?"}
    Q1 -- System/Domain-Specific --> SYS["System-Owned / Module-Owned"]
    Q1 -- General Technical --> Q2{"Zero Dependency on Core/Infra/Modules?"}
    Q2 -- No --> REJ["Reject / Keep in Upper Layer"]
    Q2 -- Yes --> Q3{"Proven Cross-Layer Need & Non-Trivial over Native JS/TS?"}
    Q3 -- No --> DEF["Reject as Unnecessary / Defer"]
    Q3 -- Yes --> ACC["ACCEPTED FOR G03 DESIGN"]
```

### 6.5 Runtime Characteristics

`src/shared/` هو **حزمة سلبية قابلة للاستيراد (`Passive Importable Collection`)** لا تتطلب تهيئة، ولا حالة تشغيلية، ولا إغلاقًا، ولا إعدادات، ولا موارد خارجية، ولا مؤقتات، ولا اتصالات شبكة/قاعدة بيانات، ولا اشتراكات أحداث.

---

## 07. Resource Discovery and Selection

### 7.1 Consumer Requirements Analysis (`G04` – `G09`)

- **`G04` (`Core Configuration`):** يحتاج تضييقًا آمنًا للبيانات غير الموثوقة (`isPlainRecord`, `isNonEmptyString`), فحص حدود رقمية (`clampNumber`), نتائج تحقق غير رامية (`OperationResult`), وتسجيلًا تشغيليًا محايدًا (`Logger`) دون استيراد `API Engine`.
- **`G05` (`Database Infrastructure`):** يحتاج `Logger` محايدًا، `Clock` للقياسات/المهل الاختبارية، `NormalizedErrorInfo` لتغليف الأخطاء الداخلية بأمان، و`JsonValue` لتمثيل قيم JSONB العامة.
- **`G06` (`Standard Backend Modules`):** يحتاج `OperationResult`, `PlainRecord`, `JsonValue`, `safePick` لإسقاط الحقول الآمن، و`Clock` المحقون لاختبار القواعد المعتمدة على الزمن.
- **`G07` (`Module Manager`):** يحتاج `deduplicateStrings` لتوحيد قوائم الاعتماديات والقدرات بترتيب ثابت، `OperationResult` لنتائج التحقق، و`Logger` محايدًا.
- **`G08` (`Backend API Engine`):** يحتاج `Clock` (`nowEpochMs` للاستقبال و`nowMonotonicMs` لـ `PerformanceMonitor` `BE Report §22.3 SH-29 L1352`), `isPlainRecord`, `safePick`, و`normalizeUnknownError` لتضييق قيم `catch (error: unknown)` قبل تمريرها لـ `ErrorHandler`.
- **`G09` (`Application Bootstrap`):** يحتاج `Logger`, `Clock`, و`normalizeUnknownError` لتنسيق الإقلاع والإغلاق الآمن.

### 7.2 Accepted Resource Catalog

| Resource ID | Resource Name | Category | Target File | Responsibility | Primary Consumers | Dependencies | Design Status | Source Basis |
|---|---|---|---|---|---|---|---|---|
| `G03-TYPE-01` | `PlainRecord`, `ReadonlyPlainRecord` | Type | `src/shared/types/record.types.ts` | تمثيل سجل كائن نصي المفاتيح عام وقابل للقراءة فقط | `G04`, `G05`, `G06`, `G07`, `G08`, `G03` | None | `Proposed — Required Now` | Cross-system need (`G01-CODE-05`) |
| `G03-TYPE-02` | `JsonPrimitive`, `JsonValue`, `JsonObject`, `JsonArray` | Type | `src/shared/types/json.types.ts` | تمثيل البيانات القابلة للتسلسل بـ JSON بشكل مقروء فقط | `G06`, `G08` *(Future)* | None | `Conditional — Future Consumers` | Cross-system need (`G01-COMM-05`) |
| `G03-TYPE-03` | `OperationResult<TValue, TError>` | Type | `src/shared/types/result.types.ts` | تمثيل اتحاد مميز لنتائج العمليات المتوقعة (نجاح/فشل) | `G04`, `G05`, `G06`, `G07` | None | `Proposed — Required Now` | Cross-system need (`G01-ERR-03`) |
| `G03-TYPE-04` | `NormalizedErrorName`, `NormalizedErrorInfo` | Type | `src/shared/types/error-info.types.ts` | تمثيل تشخيصي مغلق وآمن لخطأ ملتقط دون رسالة خام أو `cause` أو `stack` أو `name` مخصص | `G05`, `G07`, `G08`, `G09` | None | `Proposed — Required Now` | Cross-system need (`G01-ERR-02`) |
| `G03-CONT-01` | `Clock` | Contract | `src/shared/contracts/clock.contract.ts` | واجهة زمن محقونة تفصل زمن الساعة (`Epoch`) عن الزمن الرتيب (`Monotonic`) | `G05`, `G06`, `G08`, `G09` | None | `Proposed — Required Now` | `BE Report §22.3 (SH-29 L1352)` + Testability |
| `G03-CONT-02` | `Logger`, `LogLevel` | Contract | `src/shared/contracts/logger.contract.ts` | واجهة تسجيل تشغيلي مهيكلة ومحايدة بجميع المستويات الستة (`trace`..`fatal`) | `G04` (`LogLevel`), `G05`, `G07`, `G08`, `G09` | `G03-TYPE-01` (`type`) | `Proposed — Required Now` | `BE Report §3.2, §7.6 L350`; `G01-OBS` |
| `G03-UTIL-01` | `isPlainRecord` | Utility | `src/shared/utils/guard.utils.ts` | فحص حارس نوع آمن ومحصن ضد أخطاء الانعكاس لتمييز الكائن البسيط | `G04`, `G06`, `G08` | `G03-TYPE-01` (`type`) | `Proposed — Required Now` | Cross-system need (`G01-CODE-05`) |
| `G03-UTIL-02` | `isNonEmptyString` | Utility | `src/shared/utils/guard.utils.ts` | فحص حارس نوع للنص غير الفارغ بعد إزالة المسافات الطرفية | `G04`, `G05`, `G07`, `G08` | None | `Proposed — Required Now` | Cross-system need |
| `G03-UTIL-03` | `safePick` | Utility | `src/shared/utils/object.utils.ts` | إسقاط خصائص بيانات مملوكة قابلة للعد بأمان في كائن `null`-prototype | `G06`, `G08` *(Future)* | `G03-TYPE-01` (`type`) | `Conditional — Future Consumers` | `G01-SEC-05`, `G03 §10.3` (`F18`) |
| `G03-UTIL-04` | `normalizeUnknownError` | Utility | `src/shared/utils/error.utils.ts` | تصنيف آمن لأي قيمة `unknown` إلى `NormalizedErrorInfo` برسائل ثابتة مغلقة دون `fallbackMessage` | `G05`, `G07`, `G08`, `G09` | `G03-TYPE-04` (`type`) | `Proposed — Required Now` | `G01-ERR-02`, `G01-CODE-05` |
| `G03-UTIL-05` | `deduplicateStrings` | Utility | `src/shared/utils/collection.utils.ts` | إزالة تكرار النصوص مع حفظ الترتيب الأول ودون تعديل المصفوفة الأصلية | `G04`, `G07`, `G08` | None | `Proposed — Required Now` | `BE Report §4.1` (`dependsOn` lists) |
| `G03-UTIL-06` | `clampNumber` | Utility | `src/shared/utils/number.utils.ts` | حصر رقم منتهٍ ضمن مجال `[min, max]` مع حارس صارم ضد `NaN`/`Infinity` | `G08` *(Future)* | None | `Conditional — Future Consumers` | Cross-system operational bounds |

### 7.3 Rejected and Deferred Resources

| Candidate | Classification | Owner / Group | Rationale |
|---|---|---|---|
| 9 API Engine Contracts (`Gateway`, `Route`, `Request`, `Response`, `Error`, `Auth`, `Authz`, `Policy`, `Transport`) | `SYSTEM-OWNED` | `G08` | منصوص على ملكيتها في `src/infrastructure/api-engine/interfaces/` (`BE Report §7.3, §16.1`). |
| `AvailabilityReader`, `AvailabilitySnapshot`, `GET /system/capabilities` | `DEFERRED` (Coordination) | `G07` & `G08` (`G24`) | تتطلب تنسيقًا مشتركًا؛ غير محسومة في الأصل (`BE Report §14 #8, §19 L790`). |
| `QueryExecutor`, `TransactionExecutor`, `MigrationRunner` | `SYSTEM-OWNED` | `G05` | مملوكة لـ `Database Infrastructure` (`BE Report §6`). |
| `RateLimitStore`, `IdempotencyStore` | `SYSTEM-OWNED` | `G08` | عقود تخزين تشغيلية متخصصة لمحرك الـ API (`BE Report §21.4, §14 #6`). |
| `BaseError` / `AppError` / `GlobalErrorCode` | `REJECTED AS UNNECESSARY` | `G08` / `G06` | تخلق تسلسل أخطاء منافس لـ `ErrorContract` (`G08`) وأخطاء الموديولات (`G06`). |
| Pagination / Sorting / Filtering Network Schemas | `DEFERRED` | `G08`, `G13`, `G24` | عقود شبكية عابرة للطرفين تُثبّت لاحقًا (`G01-COMM-06`). |
| Universal `Lifecycle` (`initialize/start/stop`) & Custom `Cancellation` | `REJECTED AS UNNECESSARY` | Native `AbortSignal` / `G05`, `G07`, `G08`, `G09` | لكل نظام دورة حياته؛ و`AbortSignal` القياسي يغني عن بروتوكول إلغاء مخصص. |
| Universal `deepMerge` / `deepClone` / `Validator` / `IdGenerator` | `REJECTED AS UNNECESSARY` / `DEFERRED` | Owning systems (`G04`, `G08`, `Node.js`) | دمج الإعدادات مملوك لـ `G04`/`G08`؛ و`Zod` ما زال `PENDING`؛ و`randomUUID` مملوك لـ `RequestIdentifier` (`G08`). |
| Financial / Tax / Rounding / Business Calculations | `MODULE-OWNED` | `G06` (Owning Modules) | منطق أعمال خالص يُحظر وضعه في `shared/` (`BE Report §2 #5, §5.3`). |
| Trivial native wrappers (`isArray`, `toUpperCase`, `getObjectKeys`) | `REJECTED AS UNNECESSARY` | Native JS/TS | لا تضيف قيمة هندسية فوق اللغة القياسية. |

---

## 08. G03.02 — Shared Types

### 8.1 Type Design Principles

تلتزم جميع الأنواع بـ `TypeScript strict: true`، بلا `any`، وبتمييز صارم بين `Compile-Time Read-Only` (`readonly`) وبين عدم القابلية للتغيير وقت التشغيل (`Object.freeze`)، وبتمييز صارم بين فحص الأنواع الساكن وبين التحقق وقت التشغيل (`Runtime Validation`).

### 8.2 Exact TypeScript Definitions

#### `G03-TYPE-01` — `src/shared/types/record.types.ts`

```typescript
export type PlainRecord<TValue = unknown> = Record<string, TValue>;

export type ReadonlyPlainRecord<TValue = unknown> = Readonly<Record<string, TValue>>;
```

- **Semantics & Invariants:** تمثل كائنًا مفاتيحه نصية (`string`). القيمة الافتراضية `unknown` تفرض التضييق (`Narrowing`) قبل الاستهلاك. لا تضمن `ReadonlyPlainRecord` تجميد الكائن وقت التشغيل.

#### `G03-TYPE-02` — `src/shared/types/json.types.ts`

```typescript
export type JsonPrimitive = string | number | boolean | null;

export type JsonValue = JsonPrimitive | JsonObject | JsonArray;

export type JsonObject = {
  readonly [key: string]: JsonValue;
};

export type JsonArray = readonly JsonValue[];
```

- **Semantics & Invariants:** تستبعد القيم غير القابلة للتسلسل بـ JSON (`undefined`, `function`, `symbol`, `bigint`). مفيدة لتمثيل لقطات الإعدادات المقروءة فقط والبيانات الوصفية الآمنة. *(ملاحظة: `NaN` و`Infinity` من النوع `number` ساكنًا؛ لذا يتطلب رفضهما فحصًا وقت التشغيل عند حدود الثقة).*

#### `G03-TYPE-03` — `src/shared/types/result.types.ts`

```typescript
export type OperationResult<TValue, TError> =
  | { readonly ok: true; readonly value: TValue }
  | { readonly ok: false; readonly error: TError };
```

- **Semantics & Invariants:** اتحاد مميز (`Discriminated Union`) بمفتاح `ok`. عند `ok === true` يوجد `value` فقط؛ وعند `ok === false` يوجد `error` فقط. **يُمنع** استخدامه كبديل عن `ResponseContract` أو `ErrorContract` في طبقة HTTP (`G08`).

#### `G03-TYPE-04` — `src/shared/types/error-info.types.ts` (`F13`, `F14`, `R02`)

```typescript
export type NormalizedErrorName =
  | "TypeError"
  | "RangeError"
  | "SyntaxError"
  | "URIError"
  | "ReferenceError"
  | "Error"
  | "UnknownError";

export interface NormalizedErrorInfo {
  readonly name: NormalizedErrorName;
  readonly message: string;
}
```

- **Semantics & Invariants:** تمثيل تشخيصي محدود وآمن؛ `name` ينتمي حصرًا إلى المجموعة المغلقة `NormalizedErrorName`، و`message` تُنتَج حصرًا من الجدول الثابت في `normalizeUnknownError`. **لا يحتوي على `cause` ولا على `stack` ولا يقرأ `error.name` المخصص ولا ينسخ `error.message` الخام** لمنع تسريب الأسرار أو سلاسل الاتصال أو الرموز. (تنطبق ضمانة الأمان على القيم التي تنتجها `normalizeUnknownError`، لا على كائنات تُنشأ يدويًا بنصوص عشوائية خارجها).

### 8.3 Compile-Time Verification Cases

| Test ID | Type | Scenario | Expected Compile Result |
|---|---|---|---|
| `G03-TT-01` | `PlainRecord` | تعيين `{ a: 1 }` إلى `PlainRecord` وقراءة `rec.a` كـ `unknown` | Compile PASS; يتطلب narrowing قبل استدعاء دوال `number` |
| `G03-TT-02` | `ReadonlyPlainRecord` | محاولة تعديل خاصية `rec.a = 2` | Compile FAIL (`TS2542` / read-only) |
| `G03-TT-03` | `JsonValue` | تعيين `{ a: [1, "x", true, null] }` | Compile PASS |
| `G03-TT-04` | `JsonValue` | تعيين `{ fn: () => {} }` أو `undefined` أو `1n` | Compile FAIL |
| `G03-TT-05` | `OperationResult<number, string>` | التضييق عبر `if (r.ok)` للوصول إلى `r.value` وإلا `r.error` | Compile PASS; محاولة قراءة `r.error` داخل فرع `r.ok === true` تفشل |
| `G03-TT-06` | `NormalizedErrorInfo` | تعيين `{ name: "TypeError", message: "A TypeError occurred." }` | Compile PASS; تعديل `info.message = "x"` أو تعيين `name: "Custom"` يفشل (`readonly` + `NormalizedErrorName`) |
| `G03-TT-07` | `normalizeUnknownError` (`R01`, `R04`) | تمرير معامل ثانٍ `// @ts-expect-error` إلى `normalizeUnknownError(err, "custom")` | Compile FAIL (`TS2554`: Expected 1 argument, but got 2) |

---

## 09. G03.03 — Shared Contracts

### 9.1 Contract Ownership Matrix & Diagram 04

| Contract | Definition Owner | Implementation Owner | Consumers | Design Group | Status |
|---|---|---|---|---|---|
| `Clock` (`G03-CONT-01`) | `src/shared/contracts/` (`G03`) | `G09` (System Clock) / Tests (Fake Clock) | `G05`, `G06`, `G08`, `G09` | `G03` | `Proposed` |
| `Logger` (`G03-CONT-02`) | `src/shared/contracts/` (`G03`) | `G08` (`LoggingManager`) / `G09` Adapter | `G04`, `G05`, `G07`, `G08`, `G09` | `G03` | `Proposed` |
| `AvailabilityReader` | Coordinated (`G07` / `G08`) | `G07` (`Module Manager`) | `G08` (`RequestDispatcher`) | `G07`, `G08` | `Deferred` |
| 9 API Engine Contracts | `G08` (`api-engine/interfaces/`) | `G08` / Providers | `G06`, `G08`, `G09` | `G08` | `System-Owned` |
| DB Execution Contracts | `G05` (`infrastructure/database/`) | `G05` | `G06`, `G09` | `G05` | `System-Owned` |

```mermaid
flowchart LR
    CON["Consumers (G04, G05, G06, G07, G08, G09)"] -->|type-only import| DEF["Shared Contract Definition (src/shared/contracts/)"]
    PRV["Provider Implementation (e.g. G08 LoggingManager / G09 SystemClock)"] -.->|implements| DEF
    COMP["Composition Root (G09 Bootstrap / G08 Factory)"] -->|injects provider into| CON
```

### 9.2 Exact Interface Definitions

#### `G03-CONT-01` — `src/shared/contracts/clock.contract.ts`

```typescript
export interface Clock {
  /**
   * Returns current UTC wall-clock time in milliseconds since Unix epoch.
   * Non-monotonic; suitable for timestamps, NOT for elapsed durations.
   */
  nowEpochMs(): number;

  /**
   * Returns current monotonic time in milliseconds from an arbitrary origin.
   * Monotonically non-decreasing; suitable for elapsed durations and deadlines.
   */
  nowMonotonicMs(): number;
}
```

- **Obligations & Invariants:** كلا الدالتين متزامنتان (`Synchronous`)، ترجعان رقمًا منتهيًا (`Number.isFinite(result) === true`)، لا ترميان استثناءات (`Must not throw`)، ولا تعدّلان أي حالة خارجية. `nowMonotonicMs()` **يجب** ألا تتناقص بين استدعاءين متتاليين داخل نفس العملية (`t2 >= t1`).

#### `G03-CONT-02` — `src/shared/contracts/logger.contract.ts` (`F15`)

```typescript
import type { ReadonlyPlainRecord } from "../types/record.types";

export type LogLevel = "trace" | "debug" | "info" | "warn" | "error" | "fatal";

export interface Logger {
  trace(message: string, context?: ReadonlyPlainRecord): void;
  debug(message: string, context?: ReadonlyPlainRecord): void;
  info(message: string, context?: ReadonlyPlainRecord): void;
  warn(message: string, context?: ReadonlyPlainRecord): void;
  error(message: string, context?: ReadonlyPlainRecord): void;
  fatal(message: string, context?: ReadonlyPlainRecord): void;
}
```

- **Obligations & Invariants:**
  - **Provider Obligations:** تتطابق دوال الإصدار الستة (`trace`, `debug`, `info`, `warn`, `error`, `fatal`) مع جميع قيم `LogLevel`. يجب ألا ترمي أي دالة استثناءً يُفشل العملية التجارية أو عمليات تنظيف قاعدة البيانات (`BE Report §7.6 L350`)، ويجب ألا تعدّل كائن `context` الممرّر من المستدعي، ويجب أن تطبق تنقيح البيانات الحساسة (`Redaction`) في طبقة المزوّد (`G08`).
  - **Consumer Obligations:** تمرير رسالة موجزة غير حاوية على أسرار (`passwords`, `tokens`, `credentials`, `raw sensitive bodies`) في `message` أو `context`. **وفي مسارات التنظيف الحرجة (مثل `G05` `finally`/cleanup)، يجب عدم الاعتماد على وعد العقد وحده، بل تحصين استدعاء التسجيل بحيث لا يُخفي الخطأ الأساسي ولا يُوقف تحرير الموارد.**
  - **Verification:** باعتبارهما واجهتين نقيتين (`TypeScript interfaces`), يُتحقق منهما وقت الترجمة (`Compile-Time Conformance`)، بينما تُختبر الضمانات السلوكية (عدم الرمي، الرتابة الزمنية، التنقيح) ضمن اختبارات المزوّدات في `G08` و`G09`.

---

## 10. G03.04 — Shared Utilities

جميع الدوال التالية **نقية (`Pure`)، حتمية (`Deterministic`)، بلا آثار جانبية (`Zero Side Effects`)، لا تعدّل المدخلات (`Non-Mutating`)، وبلا أي اعتمادية خارجية (`Zero Third-Party Dependencies`)**.

### 10.1 `G03-UTIL-01` — `isPlainRecord` (`src/shared/utils/guard.utils.ts`) (`F12`)

```typescript
import type { PlainRecord } from "../types/record.types";

export function isPlainRecord(value: unknown): value is PlainRecord;
```

- **Responsibility:** التحقق الصارم مما إذا كانت القيمة `unknown` كائنًا عاديًا (`Plain Object`) أو كائنًا بنموذج أولي فارغ (`Object.create(null)`). لا تُعد تحققًا من مخطط (`Schema Validation`)، ولا تضمن أن الوصول المستقبلي لخصائص الكائن خالٍ من الآثار الجانبية.
- **Cross-Realm & Proxy Limitations (`F12`):** تُقارن الدالة النموذج الأولي بـ `Object.prototype` الخاص بالـ Realm الحالي أو `null`؛ لذا قد تُرفض الكائنات القادمة من `Realm` آخر (`vm` / `iframe`)، كما قد يُفعّل `Proxy` فخ `getPrototypeOf` أثناء الفحص.
- **Algorithm:**
  1. إذا كان `typeof value !== "object" || value === null || Array.isArray(value)` أرجع `false`.
  2. داخل كتلة `try { const proto = Object.getPrototypeOf(value); return proto === Object.prototype || proto === null; } catch { return false; }`.
- **Error / Side Effects / Complexity:** لا ترمي أبدًا حتى مع `Proxy` ملغى (`Revoked Proxy`) أو فخ `getPrototypeOf` رامٍ؛ `O(1)` زمنًا ومساحةً.
- **Concrete Test Cases:**

| Test ID | Input | Expected Output |
|---|---|---|
| `G03-UT-01` | `{}` و`{ a: 1 }` | `true` |
| `G03-UT-02` | `Object.create(null)` | `true` |
| `G03-UT-03` | `null`, `undefined`, `"x"`, `42`, `true`, `Symbol()` | `false` |
| `G03-UT-04` | `[]`, `[1, 2]`, `new Date()`, `new Map()`, `new Set()`, `/abc/`, `new Error("e")` | `false` |
| `G03-UT-05` | `new (class Foo {})()`, `() => {}` | `false` |
| `G03-UT-05B` | `new Proxy({}, { getPrototypeOf() { throw new Error("trap"); } })` | `false` (لا يرمي) |
| `G03-UT-05C` | `Proxy.revocable({}, {})` بعد استدعاء `revoke()` | `false` (لا يرمي) |

### 10.2 `G03-UTIL-02` — `isNonEmptyString` (`src/shared/utils/guard.utils.ts`)

```typescript
export function isNonEmptyString(value: unknown): value is string;
```

- **Responsibility:** التحقق من أن القيمة `unknown` نص (`string`) يحتوي على حرف واحد غير مسافة على الأقل. لا تُعدّل النص ولا تقتطع مسافاته.
- **Algorithm:** أرجع `typeof value === "string" && value.trim().length > 0`.
- **Error / Side Effects / Complexity:** لا ترمي أبدًا؛ `O(n)` لطول النص؛ لا آثار جانبية.
- **Concrete Test Cases:**

| Test ID | Input | Expected Output |
|---|---|---|
| `G03-UT-06` | `"hello"`, `" a "` | `true` |
| `G03-UT-07` | `""`, `"   "`, `"\t\n"` | `false` |
| `G03-UT-08` | `null`, `undefined`, `123`, `{}` | `false` |

### 10.3 `G03-UTIL-03` — `safePick` (`src/shared/utils/object.utils.ts`) (`F09`, `F10`, `F11`, `F16`)

```typescript
export function safePick<TObj extends object, TKey extends keyof TObj & string>(
  source: TObj,
  keys: readonly TKey[],
): Partial<Pick<TObj, TKey>>;
```

- **Responsibility:** إنشاء كائن `null`-prototype جديد يحتوي فقط على **خصائص البيانات المملوكة والقابلة للعد (`Own Enumerable Data Properties`)** والمسموح بها في `keys` (مفاتيح نصية فقط)، مع إرجاع **`Partial<Pick<TObj, TKey>>`** لأن أي مفتاح قد يُستبعد إذا كان مفقودًا أو موروثًا أو غير قابل للعد أو دالة `getter`/`setter` أو محظورًا.
- **Null-Prototype & Shallow Reference Semantics (`F10`, `F11`):**
  - يُنشأ الكائن الناتج عبر `Object.create(null)`؛ وبالتالي **لا يرث من `Object.prototype`** ولا يمتلك دوال موروثة مثل `hasOwnProperty` أو `toString`، وعلى المستهلكين التعامل مع الخصائص كاختيارية (`Partial`).
  - تنسخ الدالة مراجع القيم سطحيًا (`Shallow Copy`)؛ الكائنات المتداخلة تحتفظ بمراجعها الأصلية.
  - لا تستدعي الدالة أي `getter` عادي عمدًا لأنها تفحص واصف الخاصية (`Object.getOwnPropertyDescriptor`) وترفض أي خاصية لا تحقق `"value" in descriptor`.
- **Proxy Limitation & Failure Behavior:** قد يفعّل `Proxy` فخًا أثناء `Object.getOwnPropertyDescriptor`. إذا رمى الانعكاس استثناءً، لا تُرجع الدالة نتيجة جزئية مضللة بل ترمي `new TypeError("safePick failed to inspect source property descriptor.")` برسالة ثابتة آمنة دون الاحتفاظ بالاستثناء الخام.
- **Algorithm:**
  1. عرّف `FORBIDDEN_KEYS = new Set(["__proto__", "constructor", "prototype"])`.
  2. أنشئ `const result = Object.create(null) as Partial<Pick<TObj, TKey>>`.
  3. لكل `key` في `keys`:
     - إذا كان `FORBIDDEN_KEYS.has(key)` تخطَّه (`continue`).
     - اقرأ `let descriptor: PropertyDescriptor | undefined;` داخل `try { descriptor = Object.getOwnPropertyDescriptor(source, key); } catch { throw new TypeError("safePick failed to inspect source property descriptor."); }`.
     - إذا كان `!descriptor || !descriptor.enumerable || !("value" in descriptor)` تخطَّه (`continue` — يستبعد الغائب وغير القابل للعد و`getter`/`setter`).
     - استخدم `Object.defineProperty(result, key, { value: descriptor.value, enumerable: true, writable: true, configurable: true })`.
  4. أرجع `result`.
- **Concrete Test Cases (Zero `as any` — `F16`):**

| Test ID | Input / Typed Fixture | Expected Output | Side Effect |
|---|---|---|---|
| `G03-UT-09` | `safePick({ a: 1, b: 2, c: 3 }, ["a", "c"])` | `{ a: 1, c: 3 }` (`Object.getPrototypeOf(res) === null`) | `source` غير معدل |
| `G03-UT-10` | `const s: { a: number; missing?: number } = { a: 1 }; safePick(s, ["a", "missing"])` | `{ a: 1 }` (`"missing" in res === false`) | None |
| `G03-UT-11` | `const proto = { inherited: 9 }; const s = Object.assign(Object.create(proto) as { inherited: number; own: number }, { own: 1 }); safePick(s, ["own", "inherited"])` | `{ own: 1 }` (الموروث مستبعد) | None |
| `G03-UT-12` | `const raw: Record<string, unknown> = JSON.parse('{"__proto__":{"polluted":true},"a":1}'); safePick(raw, ["__proto__", "constructor", "prototype", "a"])` | `{ a: 1 }` و`Object.prototype` غير ملوث | `Object.prototype` سليم |
| `G03-UT-13` | `safePick({ a: 1 }, [])` | كائن فارغ بـ `null` prototype | None |
| `G03-UT-13B` | خاصية غير قابلة للعد (`enumerable: false`) | مستبعدة من الناتج | None |
| `G03-UT-13C` | خاصية `get secret() { called = true; return 1; }` وخاصية `set only(v) {}` | مستبعدتان و`called === false` | Getter لا يُستدعى |
| `G03-UT-13D` | `safePick({ a: 1, nested: obj }, ["a", "a", "nested"])` | مفتاح `a` واحد، و`res.nested === obj` (نفس المرجع) | `source` غير معدل |
| `G03-UT-13E` | `Proxy` يرمي داخل `getOwnPropertyDescriptor` | يرمي `TypeError("safePick failed to inspect source property descriptor.")` | لا نتيجة جزئية |

### 10.4 `G03-UTIL-04` — `normalizeUnknownError` (`src/shared/utils/error.utils.ts`) (`F13`, `F14`, `R01`–`R04`)

```typescript
import type { NormalizedErrorInfo } from "../types/error-info.types";

export function normalizeUnknownError(
  value: unknown,
): NormalizedErrorInfo;
```

- **Responsibility:** تصنيف أي قيمة ملتقطة في `catch (error: unknown)` إلى `NormalizedErrorInfo` مغلق وآمن **بدون أي معامل رسائل خارجي (`No fallbackMessage` — `R01`) ودون قراءة `name` مخصص أو `message` خام أو `cause` أو `stack` (`R02`, `R03`)**.
- **Security, Proxy & Cross-Realm Boundaries (`R01`–`R03`):**
  - لا تقرأ الدالة `message`, `stack`, `cause`, أو `name` المخصص، ولا تستدعي `toString()`، ولا تسرّد خصائص الكائنات، ولا تقبل نص fallback عشوائيًا.
  - قد يتفاعل `instanceof` مع `Proxy`؛ لذا لا تدّعي الدالة انعدامًا مطلقًا للآثار الجانبية مع كائنات JavaScript معادية، لكنها تضمن عدم استخراج خصائص عشوائية وعدم تسريب القيم الخام وإرجاع `{ name: "UnknownError", message: "An unknown value was thrown." }` لأي فشل فحص قابل للالتقاط.
  - الأخطاء القادمة من `Realm` آخر قد لا تجتاز `instanceof Error` المحلي، وتُصنَّف بتحفّظ في `V1` كـ `"UnknownError"`.
- **Normative Algorithm (`R03`):**

```typescript
export function normalizeUnknownError(value: unknown): NormalizedErrorInfo {
  try {
    if (value instanceof TypeError) return { name: "TypeError", message: "A TypeError occurred." };
    if (value instanceof RangeError) return { name: "RangeError", message: "A RangeError occurred." };
    if (value instanceof SyntaxError) return { name: "SyntaxError", message: "A SyntaxError occurred." };
    if (value instanceof URIError) return { name: "URIError", message: "A URIError occurred." };
    if (value instanceof ReferenceError) return { name: "ReferenceError", message: "A ReferenceError occurred." };
    if (value instanceof Error) return { name: "Error", message: "Unexpected operation failure." };
  } catch {
    return { name: "UnknownError", message: "An unknown value was thrown." };
  }
  return { name: "UnknownError", message: "An unknown value was thrown." };
}
```

- **Deterministic Concrete Test Cases (`R04`):**

| Test ID | Input | Expected `name` | Expected `message` | Additional Assertion |
|---|---|---|---|---|
| `G03-UT-14` | `new TypeError("secret_token=abc")` | `"TypeError"` | `"A TypeError occurred."` | لا تسريب لـ `"secret_token=abc"` |
| `G03-UT-14B` | `new RangeError("secret")` | `"RangeError"` | `"A RangeError occurred."` | رسالة ثابتة فقط |
| `G03-UT-14C` | `new SyntaxError("secret")` | `"SyntaxError"` | `"A SyntaxError occurred."` | رسالة ثابتة فقط |
| `G03-UT-14D` | `new URIError("secret")` | `"URIError"` | `"A URIError occurred."` | رسالة ثابتة فقط |
| `G03-UT-14E` | `new ReferenceError("secret")` | `"ReferenceError"` | `"A ReferenceError occurred."` | رسالة ثابتة فقط |
| `G03-UT-15` | `new Error("postgres://u:pw@h/db", { cause: "raw_secret" })` | `"Error"` | `"Unexpected operation failure."` | لا `cause` ولا رابط اتصال |
| `G03-UT-15B` | `const e = new Error("x"); e.name = "secret-token-value";` | `"Error"` | `"Unexpected operation failure."` | لا تسريب لـ `e.name` المخصص |
| `G03-UT-15C` | `Error` مع `Object.defineProperty(e, "name", { get() { called = true; throw new Error("boom"); } })` | `"Error"` | `"Unexpected operation failure."` | `called === false` (الـ getter لا يُستدعى) |
| `G03-UT-16` | `"bearer_secret_123"` أو `{ password: "p@ss", message: "raw" }` | `"UnknownError"` | `"An unknown value was thrown."` | لا تسريب لأي قيمة |
| `G03-UT-17` | مرجع دائري (`const a: Record<string, unknown> = {}; a.self = a;`) أو `Revoked Proxy` | `"UnknownError"` | `"An unknown value was thrown."` | لا رمي استثناء |
| `G03-UT-17B` | كائن يملك `toString() { called = true; throw new Error("boom"); }` | `"UnknownError"` | `"An unknown value was thrown."` | `called === false` (`toString` لا يُستدعى) |
| `G03-UT-18` | `null`, `undefined`, `404`, `Symbol("x")`, `""` | `"UnknownError"` | `"An unknown value was thrown."` | حتمي تمامًا |

### 10.5 `G03-UTIL-05` — `deduplicateStrings` (`src/shared/utils/collection.utils.ts`)

```typescript
export function deduplicateStrings(values: readonly string[]): readonly string[];
```

- **Responsibility:** إرجاع مصفوفة جديدة من النصوص الفريدة مع الحفاظ على ترتيب أول ظهور (`First-Seen Order`) ومطابقة صارمة (`===`). لا تقص المسافات ولا توحّد حالة الأحرف.
- **Algorithm:**
  1. إذا كان `values.length === 0` أرجع `[]`.
  2. أنشئ `const seen = new Set<string>()` ومصفوفة `const result: string[] = []`.
  3. لكل `item` في `values`: إذا لم يكن `seen.has(item)` أضفه إلى `seen` و`result`.
  4. أرجع `result`.
- **Error / Side Effects / Complexity:** لا ترمي لمدخلات مطابقة للنوع؛ لا تعدّل `values`؛ `O(n)` زمنًا ومساحةً.
- **Concrete Test Cases:**

| Test ID | Input | Expected Output |
|---|---|---|
| `G03-UT-19` | `["b", "a", "b", "c", "a"]` | `["b", "a", "c"]` |
| `G03-UT-20` | `[]` | `[]` (مرجع جديد) |
| `G03-UT-21` | `["A", "a", "a "]` | `["A", "a", "a "]` (حساس لحالة الأحرف والمسافات) |

### 10.6 `G03-UTIL-06` — `clampNumber` (`src/shared/utils/number.utils.ts`)

```typescript
export function clampNumber(value: number, min: number, max: number): number;
```

- **Responsibility:** حصر قيمة عددية منتهية ضمن المجال المغلق `[min, max]`. يُستخدم للحدود التقنية (أحجام الصفوف/المهل/الحدود) وليس للحسابات المالية أو التقريب التجاري.
- **Algorithm:**
  1. إذا كان `!Number.isFinite(value) || !Number.isFinite(min) || !Number.isFinite(max)` ارمِ `new RangeError("clampNumber requires finite numeric arguments")`.
  2. إذا كان `min > max` ارمِ `new RangeError("clampNumber requires min <= max")`.
  3. إذا كان `value < min` أرجع `min`.
  4. إذا كان `value > max` أرجع `max`.
  5. أرجع `value === 0 ? 0 : value` *(توحيد `-0` إلى `0`)*.
- **Error / Side Effects / Complexity:** ترمي `RangeError` صريحًا عند `NaN` أو `±Infinity` أو `min > max`؛ `O(1)`؛ بلا آثار جانبية.
- **Concrete Test Cases:**

| Test ID | Input | Expected Output / Error |
|---|---|---|
| `G03-UT-22` | `clampNumber(5, 1, 10)` | `5` |
| `G03-UT-23` | `clampNumber(-3, 0, 10)` / `clampNumber(25, 0, 10)` | `0` / `10` |
| `G03-UT-24` | `clampNumber(-0, -5, 5)` | `0` (`Object.is(res, 0) === true`) |
| `G03-UT-25` | `clampNumber(5, 10, 1)` | Throws `RangeError` |
| `G03-UT-26` | `clampNumber(NaN, 0, 10)` / `clampNumber(Infinity, 0, 10)` | Throws `RangeError` |

---

## 11. Final Target Directory Structure

```text
src/shared/
├── types/
│   ├── record.types.ts
│   ├── json.types.ts
│   ├── result.types.ts
│   ├── error-info.types.ts
│   └── index.ts
├── contracts/
│   ├── clock.contract.ts
│   ├── logger.contract.ts
│   └── index.ts
└── utils/
    ├── guard.utils.ts
    ├── object.utils.ts
    ├── error.utils.ts
    ├── collection.utils.ts
    ├── number.utils.ts
    └── index.ts
```

> **قرار نقاط الدخول (`Public Entry Points`):** يُعتمد **فهرس واحد لكل فئة** (`types/index.ts`, `contracts/index.ts`, `utils/index.ts`)، **ولا يُنشأ** `src/shared/index.ts` جذري لتجنب `barrel` مكرر غير ضروري وضمان استيراد انتقائي نظيف.

---

## 12. File and Export Manifest

| File ID | Target Path | Required Exports | Export Kind | Internal Dependencies | Required Tests |
|---|---|---|---|---|---|
| `G03-F01` | `src/shared/types/record.types.ts` | `PlainRecord`, `ReadonlyPlainRecord` | Type-only | None | `G03-TT-01`, `G03-TT-02` |
| `G03-F02` | `src/shared/types/json.types.ts` | `JsonPrimitive`, `JsonValue`, `JsonObject`, `JsonArray` | Type-only | None | `G03-TT-03`, `G03-TT-04` |
| `G03-F03` | `src/shared/types/result.types.ts` | `OperationResult` | Type-only | None | `G03-TT-05` |
| `G03-F04` | `src/shared/types/error-info.types.ts` | `NormalizedErrorName`, `NormalizedErrorInfo` | Type / Interface (`type`) | None | `G03-TT-06` |
| `G03-F05` | `src/shared/types/index.ts` | Re-export type-only من `F01`–`F04` | Type-only barrel | `F01`–`F04` | Type compile check |
| `G03-F06` | `src/shared/contracts/clock.contract.ts` | `Clock` | Interface (`type`) | None | Compile conformance |
| `G03-F07` | `src/shared/contracts/logger.contract.ts` | `LogLevel`, `Logger` | Type / Interface | `F01` (`type`) | Compile conformance |
| `G03-F08` | `src/shared/contracts/index.ts` | Re-export type-only من `F06`–`F07` | Type-only barrel | `F06`–`F07` | Type compile check |
| `G03-F09` | `src/shared/utils/guard.utils.ts` | `isPlainRecord`, `isNonEmptyString` | Runtime functions | `F01` (`type`) | `G03-UT-01`–`08` |
| `G03-F10` | `src/shared/utils/object.utils.ts` | `safePick` | Runtime function | `F01` (`type`) | `G03-UT-09`–`13` |
| `G03-F11` | `src/shared/utils/error.utils.ts` | `normalizeUnknownError` | Runtime function | `F04` (`type`) | `G03-TT-07`, `G03-UT-14`–`18` |
| `G03-F12` | `src/shared/utils/collection.utils.ts` | `deduplicateStrings` | Runtime function | None | `G03-UT-19`–`21` |
| `G03-F13` | `src/shared/utils/number.utils.ts` | `clampNumber` | Runtime function | None | `G03-UT-22`–`26` |
| `G03-F14` | `src/shared/utils/index.ts` | Re-export named functions من `F09`–`F13` | Runtime barrel | `F09`–`F13` | Import & side-effect check |

---

## 13. G03.05 — Integration & Dependency Rules

### 13.1 Actual Resource Dependencies (Diagram 05)

```mermaid
flowchart LR
    ERR_U["error.utils.ts (normalizeUnknownError)"] -.->|type-only| ERR_T["error-info.types.ts"]
    GUARD_U["guard.utils.ts (isPlainRecord, isNonEmptyString)"] -.->|type-only| REC_T["record.types.ts"]
    LOG_C["logger.contract.ts (Logger)"] -.->|type-only| REC_T
```

*(المخطط خالٍ تمامًا من الدورات ومن أي اعتماد تشغيلي داخلي: جميع الاعتماديات داخل `src/shared/` هي `type-only` تُمحى وقت الترجمة).*

### 13.2 Consumer Integration Matrix & Necessity Review (`F17`)

| Resource | Actual Consumers (`G04`/`G05`) | Future Consumers (`G06`–`G09`) | Necessity Status | Basis |
|---|---|---|---|---|
| `PlainRecord` / `ReadonlyPlainRecord` | `G04`, `G05` (via `Logger`) | `G06`, `G07`, `G08`, `G09` | **Required Now** | General record narrowing & `Logger` context |
| `JsonValue` family | None currently | `G06`, `G08` | **Conditional (Future)** | JSON-safe snapshots/metadata |
| `OperationResult` | `G04`, `G05` | `G06`, `G07` | **Required Now** | Expected non-throwing outcomes |
| `NormalizedErrorInfo` + `normalizeUnknownError` | `G05` | `G07`, `G08`, `G09` | **Required Now** | Secret-safe `unknown` catch classification |
| `Clock` | `G05` | `G06`, `G08`, `G09` | **Required Now** | Deterministic epoch & monotonic durations |
| `Logger` / `LogLevel` | `G04` (`LogLevel`), `G05` (`Logger`) | `G07`, `G08`, `G09` | **Required Now** | Engine-independent 6-level logging boundary |
| `isPlainRecord` / `isNonEmptyString` | `G04`, `G05` (`isNonEmptyString`) | `G06`, `G07`, `G08` | **Required Now** | Untrusted input guards |
| `safePick` | None currently | `G06`, `G08` | **Conditional (Future)** | Safe own-enumerable data projection |
| `deduplicateStrings` | `G04` | `G07`, `G08` | **Required Now** | Stable unique string lists |
| `clampNumber` | None currently | `G08` | **Conditional (Future)** | Safe finite numeric clamping |

```mermaid
flowchart TB
    G04["G04 Core Config"] & G05["G05 Database"] & G06["G06 Modules"] & G07["G07 Module Manager"] & G08["G08 API Engine"] & G09["G09 Bootstrap"]
    SH_T["shared/types/ (4 Types)"]
    SH_C["shared/contracts/ (Clock, Logger)"]
    SH_U["shared/utils/ (6 Utilities)"]

    G04 & G05 & G06 & G07 & G08 & G09 --> SH_T
    G04 & G05 & G07 & G08 & G09 --> SH_C
    G04 & G05 & G06 & G07 & G08 & G09 --> SH_U
```

### 13.3 Cross-Group Coordination, External Dependencies & Governance

- **Availability Boundary (`G07` & `G08`):** يحتاج `RequestDispatcher` (`G08`) إلى واجهة `AvailabilityReader` محقونة دون معرفة تفاصيل `ModuleManager` (`G07`)؛ يُحفظ هذا العقد للتنسيق بين `G07` و`G08` (مع إمكانية تقييم استضافة الواجهة المحايدة لاحقًا) دون تثبيت توقيعه أو `AvailabilitySnapshot` أو `GET /system/capabilities` في `G03`.
- **Frontend Independence:** لا يستورد `backend/src/shared/` أي ملف من الفرونت إند (`G10`)، ولا تُنشأ حزمة مشتركة بين المستودعين؛ توافق الشبكة يُدار في `G24`.
- **External Dependencies:** `0` حزم خارجية؛ جميع الموارد تعتمد على JavaScript/TypeScript القياسية فقط.
- **Promotion & Demotion:** يُرقّى المورد المحلي إلى `shared/` فقط بعد إزالة اعتمادياته الخاصة وتوثيق عموميته، ويُنقل خارج `shared/` فور ثبوت اختصاصه بنظام أو موديول معين.

---

## 14. Security, Reliability and Technical Quality

- **Prototype Pollution & Property Safety (`safePick`):** حظر صريح للمفاتيح `__proto__`, `constructor`, `prototype`، إنشاء ناتج بـ `Object.create(null)`، قراءة واصفات البيانات القابلة للعد فقط (`Object.getOwnPropertyDescriptor`) دون استدعاء `getters`، ورمي `TypeError` ثابت عند فشل انعكاس `Proxy`.
- **Sensitive Data (`Logger`, `normalizeUnknownError`):** عدم تضمين `stack` أو `cause` أو `error.message` الخام افتراضيًا في `NormalizedErrorInfo`، استخدام رسائل تشخيصية ثابتة آمنة، وعدم التسجيل الخفي داخل الدوال المساعدة.
- **Performance & Concurrency:** جميع الدوال عديمة الحالة (`Stateless`)، بلا كاش مخفي، بلا استدعاء عودي (`Recursion`)، وبزمن خطي `O(n)` أو ثابت `O(1)`.
- **Side-Effect-Free Imports:** استيراد أي ملف من `src/shared/` لا يفتح اتصالًا، ولا يشغّل مؤقتًا، ولا يقرأ بيئة التشغيل، ولا يعدّل أي حالة عامة.

---

## 15. G03.06 — Testing & Acceptance

- **Type-Level Tests (`G03-TT-01` – `G03-TT-06`):** 6 حالات فحص وقت الترجمة عبر `tsc --noEmit` (دون إضافة مكتبة اختبار أنواع إضافية).
- **Contract Verification:** فحص مطابقة التواقيع وقت الترجمة لـ `Clock` و`Logger`، بينما تُختبر الضمانات السلوكية (رتابة `nowMonotonicMs` وعدم رمي `Logger`) في اختبارات مزوّداتها (`G08`, `G09`).
- **Utility Unit Tests (`G03-UT-01` – `G03-UT-26`):** 26 حالة اختبار محددة بالمدخلات والمخرجات والأخطاء المتوقعة في §10 أعلاه.
- **Architecture Boundary Tests (`G03-AT-01` – `G03-AT-04`):**
  - `G03-AT-01`: التحقق الساكن من غياب أي استيراد من `src/shared/` نحو `core/`, `infrastructure/`, `modules/`, `express`, أو `pg`.
  - `G03-AT-02`: التحقق من خلو `src/shared/` من الدورات (`0 Circular Imports`).
  - `G03-AT-03`: مطابقة الصادرات العامة في `types/index.ts`, `contracts/index.ts`, و`utils/index.ts` لجدول §12.
  - `G03-AT-04`: التحقق من أن استيراد `src/shared/utils` لا يُحدث أي آثار جانبية (`Zero Side Effects`).
- **Proposed Test Placement (`G02`):** اختبارات الوحدة قرب المصدر أو ضمن `tests/unit/shared/`، واختبارات الحدود ضمن `tests/architecture/` (يُثبّت المسار النهائي عند التنفيذ باستخدام `Vitest` حال اعتماده في `G01`).

---

## 16. Implementation Readiness

### 16.1 Resource Readiness Matrix

| Resource | Target File | Prerequisites | Complexity | Test Cases | Readiness |
|---|---|---|---|---|---|
| `G03-TYPE-01`..`04` | `src/shared/types/*.ts` | TypeScript `strict: true` | Low | `G03-TT-01`–`06` | `Ready after owner approval` |
| `G03-CONT-01`..`02` | `src/shared/contracts/*.ts` | `G03-TYPE-01` | Low | Compile conformance | `Ready after owner approval` |
| `G03-UTIL-01`..`06` | `src/shared/utils/*.ts` | `G03-TYPE-01`, `G03-TYPE-04` | Low | `G03-UT-01`–`26` | `Ready after owner approval` |
| `AvailabilityReader` | Coordinated (`G07`/`G08`) | `G07` & `G08` design | Medium | TBD in `G07`/`G08` | `Deferred` |

### 16.2 Suggested Implementation Sequence (G03 Only)

1. إنشاء ملفات `src/shared/types/` (`record`, `json`, `result`, `error-info`) ثم `types/index.ts`.
2. إنشاء ملفات `src/shared/contracts/` (`clock`, `logger`) ثم `contracts/index.ts`.
3. إنشاء الدوال المستقلة في `src/shared/utils/` (`guard`, `object`, `collection`, `number`).
4. إنشاء `error.utils.ts` المعتمد على `guard.utils.ts` ثم `utils/index.ts`.
5. إضافة اختبارات `G03-TT-01`–`06`، `G03-UT-01`–`26`، و`G03-AT-01`–`04` وتشغيل `typecheck` و`lint` و`test`.

### 16.3 AI Coding Agent Handoff

- **Authoritative Spec:** `docs/technical-design/G03_Backend_Shared_Resources.md` (مع المرجعية لـ `Final_Backend_Architecture_Report_Updated.md`, `G01`, `G02`).
- **Authorized Scope:** إنشاء الـ 14 ملفًا المحددة في §11 و§12 داخل `src/shared/` فقط واختباراتها الموافقة.
- **Fixed Decisions (Do Not Alter):** أسماء الملفات والرموز المصدرة، التواقيع الدقيقة، حظر `any` و`__proto__`/`constructor`/`prototype`، عدم تضمين `stack` في `NormalizedErrorInfo`، ورمي `RangeError` في `clampNumber`.
- **Local Freedom:** أسماء المتغيرات الداخلية وصياغة الحلقات المكافئة دون تغيير السلوك الملحوظ.
- **Must Not Implement:** أي عقود من `G05`/`G07`/`G08`، أي `Manager`/`Registry`/`Factory`، أو أي حزم خارجية.

---

## 17. Engineering Decision Register

| Decision ID | Decision | Rationale | Alternatives Considered | Impact | Status |
|---|---|---|---|---|---|
| `G03-DEC-01` | اعتماد كتالوج مصغّر (4 Types, 2 Contracts, 6 Utils) بلا حزم خارجية | يغطي الاحتياجات العابرة لـ `G04`–`G09` دون تضخم أو اعتماديات خارجية | مكتبات عامة (`lodash`) أو إطار أدوات واسع | صيانة بسيطة وتصفير مخاطر الحزم في `shared/` | `Proposed` |
| `G03-DEC-02` | وضع `Clock` و`Logger` كواجهتين نقيتين في `shared/contracts/` | يمكّن `G04`/`G05`/`G07`/`G09` من الزمن والتسجيل دون استيراد `G08` | استيراد `LoggingManager` مباشرة (مخالف للحدود) | يحفظ اتجاه الاعتماديات ويسهّل الاختبار الحتمي | `Proposed` |
| `G03-DEC-03` | استخدام فهارس على مستوى الفئة (`types/index.ts`, `contracts/index.ts`, `utils/index.ts`) دون `shared/index.ts` جذري | يمنع التحميل الكلي غير الضروري والـ barrel المكرر | `shared/index.ts` واحد أو استيراد مباشر لكل ملف | استيراد واضح ومنضبط وفق `G02` | `Proposed` |
| `G03-DEC-04` | استبعاد `AvailabilityReader` و9 عقود `API Engine` وعقود `DB` و`BaseError` | حفظ الملكية المعمارية للأنظمة المالكة (`G05`, `G07`, `G08`) | وضع جميع العقود في `shared/contracts/` | يمنع الازدواجية وتضخم `shared/` | `Proposed` |

---

## 18. Pending and Deferred Decisions

- **Non-Blocking Owner Approvals for `G03`:** اعتماد كتالوج `G03` (12 موردًا في 14 ملفًا)، واعتماد أدوات الاختبار (`Vitest` في `G01`) واختصار `@/` (`G02`).
- **Deferred Upper-Layer Decisions (Not Blocking `G03`):**
  - `AvailabilityReader` / `AvailabilitySnapshot` / `GET /system/capabilities` ← `G07`, `G08`, `G24`.
  - العقود التسعة لـ `API Engine` و`ExecutionContext` و`GatewayStatus` ← `G08`.
  - عقود `Database Infrastructure` و`MigrationRunner` ← `G05`.
  - عقود `Pagination`/`Sorting`/`Filtering` الشبكية ← `G08`, `G13`, `G24`.

---

## 19. Architecture Compatibility Review

- **Aligned:** يحفظ `G03` الفئات الثلاث المعتمدة (`types/`, `contracts/`, `utils/`) في `BE Report §3 L82–L85`، واتجاه `core/infrastructure/modules → shared` فقط (`§3.2 L107–L110`)، ومبدأ `§2 #5 (L55)` بمنع تسرب منطق الأعمال، واستقلال `Database` (`G05`) و`Module Manager` (`G07`) و`API Engine` (`G08`) و`Modules` (`G06`) دون استحداث أي نظام تشغيلي جديد.
- **Conflicts Detected:** لا يوجد أي تعارض معماري مع الوثيقة المرجعية أو `G01` أو `G02`.

---

## 20. Final Design Compliance Checklist

- [x] الحفاظ على البنية الثلاثية `src/shared/{types,contracts,utils}/` دون طبقات أو مديرين مستحدثين.
- [x] تعريف تواقيع TypeScript دقيقة لكل نوع وعقد ودالة مقبولة دون `any` أو placeholders.
- [x] توثيق الخوارزميات وحالات الحافة وسلوك الأخطاء والآثار الجانبية والأمن لكل دالة مساعدة.
- [x] توفير 6 حالات اختبار ترجمة (`TT`), و26 حالة اختبار وحدة (`UT`), و4 متطلبات اختبار معماري (`AT`).
- [x] خلو التصميم من الاعتماديات الخارجية ومن تكرار عقود `G04`–`G09`.
- [ ] مراجعة واعتماد صاحب المشروع قبل البدء بالتنفيذ الفعلي.

---

## 21. Group Status and Next Step

- **Group Status:** `G03 — Backend Shared Resources — Technical Design Completed — Pending Owner Review`
- **Next Proposed Work Group:** `G04 — Backend Core Configuration` *(لا يبدأ العمل في `G04` تلقائيًا إلا بعد مراجعة واعتماد هذا التصميم وتوجيه صاحب المشروع)*.
