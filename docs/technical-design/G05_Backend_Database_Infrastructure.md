# G05 — Backend Database Infrastructure — Technical Design

## 01. Document Information

| Field | Value |
|---|---|
| **Document Title** | Backend Database Infrastructure — Technical Design |
| **Project** | Rahaal System — Reusable ERP Architecture |
| **Repository** | `rahaal-system` (`https://github.com/ahmedosamaaboalia123-dot/rahaal-system`) |
| **Group ID** | `G05` |
| **Version** | `1.2` *(Revision 1.2: تصحيحات `R11`–`R15` و`R17`–`R20` — استبدال `withCleanupFailure` بـ `attachDatabaseCleanupFailure` وعقد `DatabaseErrorDetails`، معالجة فشل `ROLLBACK` بعد خطأ أعمال عبر `TX_CLEANUP_FAILED`، مراقبة الرفض الكاملة `observeRejection`/`rejectObserved`، توحيد Diagram 05 وDiagram 06، محاسبة الموارد `ManagedClientLease` والـ `try/finally` المتداخل، فهرس الدوال المساعدة الداخلية، حدود ذرية الترحيلات، وتنظيف موارد `getStatus()`)* |
| **Stage** | Technical Design (`Stage 02 — In Progress`) |
| **Status** | `Draft — Pending Owner Review` |
| **Implementation Status** | `Not Implemented` |
| **Target Directory** | `src/infrastructure/database/` |
| **Database** | `PostgreSQL` *(Approved Architecture Baseline)* |
| **Proposed Driver** | `node-postgres (pg)` *(Proposed — Pending Owner Approval per `G01-TECH-05`)* |
| **Data Access Approach** | `Raw SQL` *(Parameterized Queries Only)* |
| **ORM** | `Not Allowed` |
| **Primary References** | [Final_Backend_Architecture_Report_Updated.md](../backend-structure-plan/Final_Backend_Architecture_Report_Updated.md), [G01](./G01_Technology_And_Engineering_Standards.md) *(Rev `1.1`)*, [G02](./G02_Project_Structure_And_Development_Conventions.md) *(Rev `1.1`)* |
| **Additional References** | [G03](./G03_Backend_Shared_Resources.md) *(Rev `1.2` — Draft)*, [G04](./G04_Backend_Core_Configuration.md) *(Rev `1.2` — Draft)*, [Backend_Technical_Inventory_Grouped_V1_Renumbered.md](../backend-structure-plan/Backend_Technical_Inventory_Grouped_V1_Renumbered.md) (`BE-C074`–`BE-C079`) |

> **تنويه تنفيذي:** يمثّل هذا المستند **التصميم التقني الجاهز للتنفيذ (`Implementation-Ready Technical Design`)** لطبقة البنية التحتية لقاعدة البيانات (`G05 — Backend Database Infrastructure`) فقط. لا ينشئ هذا المستند كودًا إنتاجيًا ولا جداول أعمال ولا ملفات Docker أو `package.json`، ولا يبدأ التنفيذ الفعلي داخل `src/infrastructure/database/` إلا بعد مراجعة وموافقة صاحب المشروع.

---

## 02. Table of Contents

- [01. Document Information](#01-document-information)
- [02. Table of Contents](#02-table-of-contents)
- [03. Purpose and Scope](#03-purpose-and-scope)
- [04. Architecture References and Decision Authority](#04-architecture-references-and-decision-authority)
- [05. G05.01 — Database Infrastructure Architecture](#05-g0501--database-infrastructure-architecture)
- [06. G05.02 — Database Configuration](#06-g0502--database-configuration)
- [07. G05.03 — Connection Pool Management](#07-g0503--connection-pool-management)
- [08. G05.04 — Query Execution](#08-g0504--query-execution)
- [09. G05.05 — Transaction Management](#09-g0505--transaction-management)
- [10. G05.06 — Concurrency and Data Integrity](#10-g0506--concurrency-and-data-integrity)
- [11. G05.07 — Migration System](#11-g0507--migration-system)
- [12. G05.08 — Lifecycle and Resource Management](#12-g0508--lifecycle-and-resource-management)
- [13. G05.09 — Database Health and Monitoring](#13-g0509--database-health-and-monitoring)
- [14. G05.10 — Security and Error Handling](#14-g0510--security-and-error-handling)
- [15. Component Detailed Specifications](#15-component-detailed-specifications)
- [16. Final Target File Structure](#16-final-target-file-structure)
- [17. File and Public Export Manifest](#17-file-and-public-export-manifest)
- [18. G05.11 — Integration and Public Contracts](#18-g0511--integration-and-public-contracts)
- [19. G05.12 — Testing and Acceptance](#19-g0512--testing-and-acceptance)
- [20. Implementation Readiness](#20-implementation-readiness)
- [21. AI Coding Agent Handoff](#21-ai-coding-agent-handoff)
- [22. Engineering Decision Register](#22-engineering-decision-register)
- [23. Pending and Deferred Decisions](#23-pending-and-deferred-decisions)
- [24. Architecture Compatibility Review](#24-architecture-compatibility-review)
- [25. Final Compliance Checklist](#25-final-compliance-checklist)
- [26. Group Status and Next Step](#26-group-status-and-next-step)

---

## 03. Purpose and Scope

### 3.1 Engineering Mission

تهدف مجموعة **`G05 — Backend Database Infrastructure`** إلى تصميم طبقة بنية تحتية تقنية لقاعدة بيانات **PostgreSQL** تعمل بـ **Raw SQL** وبدون أي **ORM** داخل معمارية `rahaal-system` (`Modular Monolith`). يغطي هذا التصميم اثني عشر محورًا متكاملًا (`G05.01` – `G05.12`): المعمارية، إعدادات قاعدة البيانات، إدارة تجمّع الاتصالات (`Connection Pool`)، تنفيذ الاستعلامات، إدارة المعاملات (`Transactions`)، التزامن وسلامة البيانات، نظام الترحيلات المركزي (`Migration Runner`)، دورة الحياة والموارد، الصحة والمراقبة، الأمان وتصنيف الأخطاء، العقود العامة والتكامل، والاختبار وجاهزية التنفيذ.

### 3.2 Fundamental Constraints & Explicit Exclusions

- **المعتمد والمُلزم:** `PostgreSQL`، `Raw SQL` مع `Parameterized Queries`، ملكية الموديولات للـ SQL والبيانات وحدود المعاملات، تجمّع اتصالات مركزي، وتمرير صريح لمنفّذ المعاملة (`TransactionExecutor`).
- **المحظور صراحةً:** `Prisma`, `TypeORM`, `Sequelize`, `Drizzle ORM`، أي `Generic CRUD Repository Framework`، أي `Query Builder` غير مبرّر، المعاملات الموزّعة (`2PC` / `XA`)، `Database Sharding`، `Read Replica Orchestration`، استخدام Redis لإدارة معاملات قاعدة البيانات، أو افتراض أي مخطط بيانات تجاري (`Customers`, `Accounting`, `Inventory`, `Hotels`, `Flights`, `Hajj`, `Umrah`).

---

## 04. Architecture References and Decision Authority

### 4.1 Authority Hierarchy & Verified Status

| Priority | Reference | Verified Status | Relevance to G05 |
|---|---|---|---|
| **1 (Binding)** | [Final_Backend_Architecture_Report_Updated.md](../backend-structure-plan/Final_Backend_Architecture_Report_Updated.md) | `Approved Architecture Baseline` | `§2 #7/#9`, `§3`, `§3.2`, `§4`, `§5.4`, `§5.5`, `§6 (L238–L251)`, `§10.4`, `§14 #3`, `§19` |
| **2 (Standards)** | [G01_Technology_And_Engineering_Standards.md](./G01_Technology_And_Engineering_Standards.md) | `Version 1.0 — Draft — Pending Owner Approval` | `G01-TECH-04` (`PostgreSQL`), `G01-TECH-05` (`pg` Pending), `G01-DATA-02/03` (`snake_case`, `NUMERIC`), `G01-SEC-05` |
| **3 (Conventions)** | [G02_Project_Structure_And_Development_Conventions.md](./G02_Project_Structure_And_Development_Conventions.md) | `Version 1.0 — Draft — Pending Owner Approval` | مسار `src/infrastructure/database/`، حدود الاستيراد، وتسمية الملفات |
| **4 (Shared Layer)** | [G03_Backend_Shared_Resources.md](./G03_Backend_Shared_Resources.md) | `Version 1.0 — Draft — Pending Owner Review` | `Clock`, `Logger`, `OperationResult`, `isNonEmptyString`, `normalizeUnknownError` *(Conditional)* |
| **5 (Core Config)** | [G04_Backend_Core_Configuration.md](./G04_Backend_Core_Configuration.md) | `Version 1.0 — Draft — Pending Owner Review` | حد العبور `DatabaseConfigInput` (`connectionUrl`, `sslEnabled`, `schema`) الممرّر عبر `G09` *(Conditional)* |
| **6 (Supporting)** | [Backend_Technical_Inventory_Grouped_V1_Renumbered.md](../backend-structure-plan/Backend_Technical_Inventory_Grouped_V1_Renumbered.md) | `Historical Reference Only` | `BE-C074`–`BE-C079` (`BE-G033`, `BE-G034`, `BE-G035`), `BE-PD-03`, `BE-PD-07` |

### 4.2 Pending Architecture Decisions Addressed by G05 (`BE-PD-03`)

تُقدّم `G05` تصميمًا تقنيًا ملموسًا للبنود المعلّقة في `BE Report §14 #3 / §19` (`BE-PD-03`):
1. **Final Database API:** عقود مفصولة (`QueryExecutor`, `TransactionExecutor`, `Database`, `DatabaseLifecycle`, `DatabaseHealthReader`, `MigrationRunner`).
2. **Pool Sizing Strategy:** آلية التكوين وقيم تطوير أولية متحفظة، مع إبقاء القيم الإنتاجية النهائية خاضعة للقياس (`Measurement-Driven`).
3. **Migration Runner (`BE-C079`):** مشغّل مركزي محمي بـ PostgreSQL Advisory Lock مع جدول سجل `erp_infrastructure.schema_migrations` وحفظ ملكية محتوى الترحيلات لدى الموديولات.
4. **Isolation & Locking Mechanism:** دعم اختيار مستوى العزل (`READ COMMITTED` افتراضيًا، و`REPEATABLE READ` و`SERIALIZABLE` عند الحاجة) بينما تملك الموديولات سياسة التزامن والقفل لكل عملية تجارية.

---

## 05. G05.01 — Database Infrastructure Architecture

### 5.1 Architectural Position

تقع البنية التحتية لقاعدة البيانات في **`src/infrastructure/database/`** ضمن طبقة `infrastructure`، وتعتمد ساكنًا على `src/shared/` (`G03`) فقط وعلى مشغّل قاعدة البيانات المقترح `pg`.

#### Diagram 01 — Database Architectural Position

```mermaid
flowchart TD
    Bootstrap["src/core/bootstrap.ts (G09 Composition Root)"] -->|imports & lifecycle control| DbInfra["src/infrastructure/database/ (G05)"]
    CoreCfg["src/core/config/ (G04)"] -.->|DatabaseConfigInput via Bootstrap| Bootstrap
    Modules["src/modules/<module-name>/ (G06)"] -->|imports contracts only: QueryExecutor, Database| DbInfra
    DbInfra -->|imports types & contracts| Shared["src/shared/ (G03)"]
    DbInfra -->|uses driver internally| PgDriver["node-postgres (pg) Pool & PoolClient"]
    PgDriver -->|TCP / TLS wire protocol| PostgreSQL[("PostgreSQL Server")]
```

### 5.2 Responsibilities & Exclusions

- **تملك `G05`:** التحقق التخصصي من إعدادات قاعدة البيانات، إنشاء وإدارة تجمّع الاتصالات (`BE-C074`)، تنفيذ الاستعلامات المُعامَلة (`BE-C075`)، تنفيذ المعاملات الذرية (`BE-C076`)، دورة حياة قاعدة البيانات (`BE-C077`)، فحص الصحة (`BE-C078`)، مشغّل الترحيلات المركزي (`BE-C079`)، وتصنيف أخطاء PostgreSQL.
- **يُحظر على `G05`:** احتواء أي SQL تجاري، أو مستودعات موديولات خاصة، أو قواعد أعمال، أو تفويض تجاري، أو استيراد `Express` أو `RequestRuntime`، أو استيراد أي ملف من `src/modules/` أو `src/core/config/`.

### 5.3 Ownership Boundaries

#### Diagram 02 — Database Ownership Boundaries

```mermaid
flowchart TD
    Op["Business Operation (Module) — Owns Business Transaction Boundary"] --> DG["Module Data Gateway — Owns Data Coordination"]
    DG --> Repo["Module Repository — Owns Raw SQL, Parameters & Row Mapping"]
    Repo --> DbExec["G05 QueryExecutor / TransactionExecutor — Owns Connection & Technical Execution"]
    DbExec --> PG[("PostgreSQL — Owns ACID Storage, Constraints & Locks")]
```

### 5.4 Selected Architecture

| Alternative | Evaluation | Decision |
|---|---|---|
| **A — Direct `pg` Driver Across Modules** | يكسر حدود المعمارية، يسرّب `PoolClient`، ويعرّض التطبيق لتسريب الاتصالات وتعدد التجمعات. | Rejected |
| **B — Minimal Query Executor Only** | لا يوفّر إدارة منظمة لدورة حياة المعاملات أو الترحيلات أو الإغلاق الآمن. | Rejected |
| **C — Minimal Database Service with Segregated Contracts & Callback Transactions** | يعزل `pg` تمامًا، يفصل صلاحيات الموديولات عن صلاحيات الإقلاع/الترحيل، ويضمن تحرير الاتصالات حتميًا داخل `transaction()`. | **Selected (Proposed)** |
| **D — Generic Multi-DB Abstraction** | تعقيد غير مبرّر؛ PostgreSQL مثبتة في المرجع المعماري المعتمد. | Rejected |

### 5.5 Component Catalog (`8` Cohesive Components)

| Component ID | Name | Responsibility | Target Path | Type | Dependencies | Public Exports | Internal State | Consumers | Lifecycle | Design Status |
|---|---|---|---|---|---|---|---|---|---|---|
| `G05-COMP-01` | Database Contracts | العقود والواجهات المفصولة والأنواع العامة | `src/infrastructure/database/database.contracts.ts` | Types & Interfaces | `G03` (`Clock`, `Logger`, `OperationResult`) | `QueryExecutor`, `TransactionExecutor`, `Database`, `DatabaseLifecycle`, `DatabaseHealthReader`, `MigrationRunner`, `DatabaseInstance`, + types | None | `G06`, `G07`, `G08`, `G09` | Compile-time | `Proposed` |
| `G05-COMP-02` | Database Configuration | التحقق من إعدادات الاتصال والـ Pool والمهلات والـ TLS | `src/infrastructure/database/database.config.ts` | Pure Functions & Types | `G05-COMP-01`, `G03` (`OperationResult`, `isNonEmptyString`) | `DatabaseConfig`, `DatabaseConfigValidationInput`, `DatabaseTlsConfig`, `validateDatabaseConfig` | Readonly dev defaults | `G09`, `G05-COMP-08` | Startup-only | `Proposed` |
| `G05-COMP-03` | Database Errors | تصنيف أخطاء PostgreSQL/SQLSTATE وحماية الأسرار | `src/infrastructure/database/database.errors.ts` | Error Class & Mapper | `G05-COMP-01`, `G03` (`normalizeUnknownError`) | `DatabaseError`, `DatabaseErrorCode`, `TransactionOutcome`, `isDatabaseError` | None | `G05` internal, `G06`, `G08`, `G09` | Stateless | `Proposed` |
| `G05-COMP-04` | Database Pool Manager | إنشاء `pg.Pool` وامتلاكه، الاستحواذ، التحرير الآمن مرة واحدة، ومقاييس الـ Pool | `src/infrastructure/database/database.pool.ts` | Internal Class | `pg`, `G05-COMP-01`, `G05-COMP-02`, `G05-COMP-03` | None (Internal Only) | `pg.Pool` instance, active lease counter | `G05-COMP-05/06/07/08` | Managed by `G05-COMP-08` | `Proposed (Conditional on pg)` |
| `G05-COMP-05` | Query Execution Engine | تنفيذ الاستعلامات المُعامَلة، فحص الإلغاء المسبق، تطبيع النتيجة | `src/infrastructure/database/database.query.ts` | Internal Functions | `G05-COMP-01`, `G05-COMP-03`, `G05-COMP-04` | None (Internal Only) | None | `G05-COMP-06`, `G05-COMP-08` | Stateless | `Proposed` |
| `G05-COMP-06` | Transaction Execution Engine | تنفيذ `transaction()` بحجز اتصال واحد، `BEGIN`/`COMMIT`/`ROLLBACK`، حراسة انتهاء الصلاحية والنتائج المجهولة | `src/infrastructure/database/database.transaction.ts` | Internal Function | `G05-COMP-01`, `G05-COMP-03`, `G05-COMP-04`, `G05-COMP-05` | None (Internal Only) | Per-transaction state object | `G05-COMP-08` | Per-transaction | `Proposed` |
| `G05-COMP-07` | Centralized Migration Runner | اكتشاف/التحقق من الترحيلات، SHA-256، قفل استشاري، جدول `erp_infrastructure.schema_migrations` | `src/infrastructure/database/database.migrations.ts` | Internal Factory | `node:crypto`, `G05-COMP-01`, `G05-COMP-03`, `G05-COMP-04` | None (exposed via `MigrationRunner` interface) | None (DB lock-backed) | `G09` / Deployment CLI | On-demand | `Proposed` |
| `G05-COMP-08` | Database Service & Lifecycle | المصنع الرئيسي `createDatabase()`، إدارة الحالة، فحص الصحة، الإغلاق التدريجي | `src/infrastructure/database/database.service.ts` | Factory Function | `G05-COMP-01`–`07`, `G03` (`Clock`, `Logger`) | `createDatabase` | Lifecycle state machine | `G09` | Application lifetime | `Proposed` |

---

## 06. G05.02 — Database Configuration

### 6.1 Configuration Ownership

- تلتزم `G05` بحدود الملكية المثبتة في `G04`: تستقبل `G04` المتغيرات الأولية (`DATABASE_URL`, `DATABASE_SSL`, `DATABASE_SCHEMA`) وتمرّر `DatabaseConfigInput` إلى `G09 Application Bootstrap`، ثم يمرّره `G09` مع خيارات التشغيل (`DatabaseRuntimeOptions`) إلى `G05` دون أن تستورد `G05` أي ملف من `src/core/config/`.

### 6.2 Connection Configuration Model & Input Contract

- **النموذج المختار (`G05-DEC-02`):** اعتماد **`connectionUrl` (`postgres://` أو `postgresql://`) كصيغة وحيدة ومعتمدة** في `V1`، متطابقة مع `G04` (`DATABASE_URL`)، مع إعدادات `ssl` و`schema` المنفصلة — وذلك لتجنّب تعارض مصدرَي الاتصال (سلسلة اتصال مقابل `host/port/user/password` منفصلة).

### 6.3 Exact Configuration Types (`src/infrastructure/database/database.config.ts`)

```typescript
import type { OperationResult } from "../../shared/types/index";
import type { DatabaseError } from "./database.errors";

export interface DatabaseTlsConfig {
  readonly enabled: boolean;
  /**
   * MUST remain true in staging/production unless explicitly approved by deployment security policy.
   */
  readonly rejectUnauthorized: boolean;
}

/**
 * Input structurally compatible with G04 DatabaseConfigInput without statically importing G04.
 */
export interface DatabaseConnectionBoundaryInput {
  readonly connectionUrl: string | undefined;
  readonly sslEnabled: boolean;
  readonly schema: string | undefined;
}

/**
 * Operational options passed by Application Bootstrap (G09) or environment-specific composition.
 */
export interface DatabaseRuntimeOptions {
  readonly environment: "development" | "testing" | "staging" | "production";
  readonly applicationName?: string;
  readonly poolMax?: number;
  readonly poolMin?: number;
  readonly connectionTimeoutMs?: number;
  readonly idleTimeoutMs?: number;
  readonly statementTimeoutMs?: number;
  readonly lockTimeoutMs?: number;
  readonly tlsRejectUnauthorized?: boolean;
}

export interface DatabaseConfigValidationInput {
  readonly connection: DatabaseConnectionBoundaryInput;
  readonly runtime: DatabaseRuntimeOptions;
}

/**
 * Validated, frozen configuration owned and consumed internally by G05.
 */
export interface DatabaseConfig {
  readonly connectionUrl: string;
  readonly ssl: DatabaseTlsConfig;
  readonly schema: string | undefined;
  readonly applicationName: string;
  readonly poolMax: number;
  readonly poolMin: number;
  readonly connectionTimeoutMs: number;
  readonly idleTimeoutMs: number;
  readonly statementTimeoutMs: number;
  readonly lockTimeoutMs: number;
}

export function validateDatabaseConfig(
  input: DatabaseConfigValidationInput
): OperationResult<DatabaseConfig, DatabaseError>;
```

### 6.4 Database Configuration Field Catalog & Validation Rules (`10` Fields)

| # | Field | Type | Required | Safe Dev Default | Validation Rules | Sensitive | Owner | Update Policy | Consumer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `connectionUrl` | `string` | **Yes** | None | Non-empty, scheme `postgres://` or `postgresql://`, non-empty host, valid port (`1..65535` if present), non-empty database name, no fragment, and **rejects conflicting/unknown query params** (`sslmode`, `sslcert`, `sslkey`, `sslrootcert`, `ssl`, `uselibpqcompat`, `application_name`, `options`, `statement_timeout`, `lock_timeout`) (`F38`) | **Secret** | `G05` (via `G04` boundary) | `Startup-Only` | `G05-COMP-04` |
| 2 | `ssl` | `DatabaseTlsConfig` | **Yes** | `{ enabled: false, rejectUnauthorized: true }` (`dev`/`test`), `{ enabled: true, rejectUnauthorized: true }` (`staging`/`prod`) | **In `production` AND `staging`: `ssl.enabled` MUST be `true` AND `ssl.rejectUnauthorized` MUST be `true`**; disabling either is rejected (`CONFIG_INVALID`) (`F37`). `DatabaseTlsConfig` is the sole TLS authority (`F38`). | Security-Relevant | `G05` | `Startup-Only` | `G05-COMP-04` |
| 3 | `schema` | `string \| undefined` | No | `undefined` | If set, matches `/^[a-z_][a-z0-9_]{0,62}$/` | Internal | `G05` | `Startup-Only` | `G05-COMP-04/07` |
| 4 | `applicationName` | `string` | No | `"erp-backend"` *(neutral reusable default `F27`)* | Trimmed `1..63` ASCII chars | Internal | `G05` | `Startup-Only` | `G05-COMP-04` |
| 5 | `poolMax` | `number` | No | `10` *(Dev Default)* | Safe integer `1..100` | Operational | `G05` | `Startup-Only` | `G05-COMP-04` |
| 6 | `poolMin` | `number` | No | `0` *(Dev Default)* | Safe integer `0..poolMax` | Operational | `G05` | `Startup-Only` | `G05-COMP-04` |
| 7 | `connectionTimeoutMs` | `number` | No | `5000` *(Dev Default)* | Safe integer `500..60000` | Operational | `G05` | `Startup-Only` | `G05-COMP-04` |
| 8 | `idleTimeoutMs` | `number` | No | `30000` *(Dev Default)* | Safe integer `1000..600000` | Operational | `G05` | `Startup-Only` | `G05-COMP-04` |
| 9 | `statementTimeoutMs` | `number` | No | `15000` *(Dev Default)* | Safe integer `100..300000` | Operational | `G05` | `Startup-Only` | `G05-COMP-04` |
| 10 | `lockTimeoutMs` | `number` | No | `5000` *(Dev Default)* | Safe integer `100..statementTimeoutMs` | Operational | `G05` | `Startup-Only` | `G05-COMP-04` |

### 6.4.1 G04 / G05 Configuration Boundary & Operational Input Ownership (`F49`)

تتطابق واجهة `DatabaseConnectionBoundaryInput` في `G05` بنيويًا ودلاليًا (`connectionUrl`, `sslEnabled`, `schema`) مع `DatabaseConfigInput` الصادرة عن `getDatabaseConfigInput(config)` في `G04` دون استيراد ساكن بينهما، بينما يتولّى `G09 Application Bootstrap` تمريرها وقت التركيب مع `DatabaseRuntimeOptions`:

| Runtime Option | Raw Source | Parsing Owner | Validation Owner | Default Owner | Delivery Mechanism |
|---|---|---|---|---|---|
| `environment` | `G04` (`ApplicationConfig.environment`) | `G04` | `G04` & `G05` | `G04` | Passed by `G09` |
| `applicationName` | `G04` (`ApplicationConfig.serviceName`) | `G04` | `G04` & `G05` | `G04` / `G05` (`"erp-backend"`) | Passed by `G09` |
| `poolMax`, `poolMin`, `connectionTimeoutMs`, `idleTimeoutMs`, `statementTimeoutMs`, `lockTimeoutMs` | Explicit startup options supplied to `G09` composition (env-specific deployment config in `staging`/`prod`) | `G09` / deployment composition | `G05` (`validateDatabaseConfig`) | `G05` (conservative dev defaults; explicit config required for measured production capacity) | Passed by `G09` |
| `tlsRejectUnauthorized` | Explicit `G09` composition option | `G09` | `G05` (MUST be `true` in `staging`/`prod`) | `G05` (`true`) | Passed by `G09` |

### 6.5 Operational Numeric Values & Timeout Distinction

- **تنويه صريح حول القيم الرقمية:** القيم الافتراضية (`poolMax=10`, `connectionTimeoutMs=5000`, `statementTimeoutMs=15000`, `lockTimeoutMs=5000`) هي **قيم تطوير أولية متحفظة (`Proposed Conservative Development Defaults`)** وليست أهداف سعة إنتاجية معتمدة؛ القيم الإنتاجية النهائية تُحدّد بالقياس (`Measurement`) وفق عدد النسخ، `max_connections` في PostgreSQL، والاتصالات الإدارية المحجوزة.
- **التمييز الدقيق بين المهلات (`Timeouts`):**
  1. `connectionTimeoutMs`: مهلة انتظار `pg.Pool` للاستحواذ على اتصال أو إتمام TCP/TLS handshake.
  2. `statementTimeoutMs`: مهلة PostgreSQL الفعلية على الخادم (`SET statement_timeout`) التي تُنهي الاستعلام فعلًا برمز `57014`.
  3. `lockTimeoutMs`: مهلة PostgreSQL لانتظار قفل (`SET lock_timeout`) قبل إلغاء الاستعلام برمز `55P03` (يجب أن تكون `<= statementTimeoutMs`).
  4. مهلة HTTP (`G08`) ومهلة الإغلاق (`G09`): مملوكتان لـ `G08` و`G09` ولا تُوقفان استعلام PostgreSQL تلقائيًا عند انتهائهما.

---

## 07. G05.03 — Connection Pool Management

### 7.1 Pool Ownership & Scope

- تملك **`G05-COMP-04` (`DatabasePoolManager`)** تجمّع اتصالات وحيدًا على مستوى التطبيق (`Single Application-Owned pg.Pool`) للإصدار الأول.
- يُحظر إنشاء تجمّعات مستقلة لكل طلب أو موديول أو مستودع أو معاملة. لا يُكشف كائن `pg.Pool` أو `pg.PoolClient` لأي مستهلك خارج `src/infrastructure/database/`.

#### Diagram 07 — Pool Ownership

```mermaid
flowchart TD
    Service["DatabaseService (G05-COMP-08)"] -->|owns lifecycle| PoolMgr["DatabasePoolManager (G05-COMP-04)"]
    PoolMgr -->|wraps privately| PgPool["Single pg.Pool Instance"]
    Standalone["Standalone Query (G05-COMP-05)"] -->|pool.query() internal lease| PgPool
    TxEngine["Transaction Engine (G05-COMP-06)"] -->|acquireClient() -> dedicated lease + once-release| PgPool
    Health["Health Check (G05-COMP-08)"] -->|bounded SELECT 1 via pool| PgPool
    Mig["Migration Runner (G05-COMP-07)"] -->|dedicated client + advisory lock + once-release| PgPool
```

### 7.2 Pool Initialization

1. التحقق من صحة `DatabaseConfig` عبر `validateDatabaseConfig()`.
2. إنشاء `new pg.Pool({ connectionString, ssl, max, min, connectionTimeoutMillis, idleTimeoutMillis, application_name, statement_timeout, lock_timeout })`.
3. تسجيل معالج أخطاء إلزامي للاتصالات الخاملة `pool.on("error", (err) => ...)` لمنع انهيار عملية Node.js (`Uncaught EventEmitter Error`) وتسجيل خطأ مُنقّح عبر `Logger` المحقون.
4. عند تحديد `config.schema`: ضبط `options: "-c search_path=<schema>,public"` في خيارات الاتصال على مستوى الجلسة بشكل مقيد بالمعرّف المُتحقق منه.
5. تنفيذ فحص اتصال أولي (`SELECT 1`) للتحقق الفعلي من الوصولية (لأن إنشاء `pg.Pool` وحده لا يفتح اتصال TCP فعليًا).
6. في حال فشل الفحص الأولي: استدعاء `await pool.end()` فورًا لتنظيف أي موارد جزئية والانتقال إلى حالة `failed`.

### 7.3 Connection Acquisition, Release & Failure Handling

- **الاستحواذ (`acquireClient`):** متاح داخليًا فقط لـ `G05-COMP-05` (الاستعلامات المستقلة `F32`), `G05-COMP-06` (المعاملات), و`G05-COMP-07` (الترحيلات)، ويُرجع غلاف `ManagedClientLease` يحتوي على دالة `release(destroyOnError?: boolean): void` محمية بعَلَم `released` يمنع التحرير المزدوج (`Idempotent Once-Release`).
- **قواعد التحرير وتكامل حالة الاتصال (`F41`):**
  - استعلام/معاملة ناجحة أو `ROLLBACK` مؤكد → `client.release()` (إعادة للـ Pool).
  - فشل `BEGIN`، فشل أو عدم تأكيد `ROLLBACK`، انقطاع/عطل بروتوكول، نتيجة `COMMIT` مجهولة، تعديل جلسة غير مصرّح به، أو فشل إطلاق Advisory Lock → `client.release(true)` (تدمير الاتصال الفيزيائي فورًا). لا يُنفّذ `DISCARD ALL` تلقائيًا بعد كل استعلام دون مبرر.
- **تشبّع التجمّع ودلالة الانتظار (`F39`):** يقيّد `connectionTimeoutMs` **مدة الانتظار** فقط ولا يفرض حدًا لعدد الطلبات المنتظرة في `pg.Pool` (`waitingCount` غير محدود بطبيعته في `pg`). تملك `G08` قبول الطلبات العام (`HTTP Admission`)، ويُوثّق أن المستهلكين غير الـ HTTP الذين يتجاوزون `G08` قد يضغطون على `waitingCount` ما لم يُقيّدوا في مصدرهم. كما يُفرّق تصنيف فشل الاستحواذ بين انتهاء مهلة الاستحواذ (`POOL_ACQUISITION_TIMEOUT`) وفشل الاتصال/المصادقة/TLS (`CONNECTION_FAILED`) دون الاعتماد الأعمى على نصوص رسائل غير موثّقة.
- **مقاييس التجمّع المعتمدة (المدعومة فعليًا في `pg.Pool` — `F48`):**
  - `totalCount: pool.totalCount`
  - `idleCount: pool.idleCount`
  - `waitingCount: pool.waitingCount`
  - `nonIdleCount: Math.max(0, pool.totalCount - pool.idleCount)` *(يمثّل الاتصالات المحجوزة/غير الخاملة وليس عدد جمل SQL النشطة حاليًا)*.

---

## 08. G05.04 — Query Execution

### 8.1 Query & Result Contracts

```typescript
export type QueryRow = Readonly<Record<string, unknown>>;

export interface QueryExecutionOptions {
  /**
   * Optional pre-execution cancellation signal.
   * NOTE: Aborting after SQL has been dispatched to PostgreSQL does NOT guarantee server-side rollback.
   */
  readonly signal?: AbortSignal;
  /** Safe low-cardinality diagnostic label (e.g. "module.repo.findById"). Never include secrets. */
  readonly operationName?: string;
}

export interface QueryResult<TRow extends QueryRow = QueryRow> {
  readonly rows: readonly TRow[];
  /**
   * Exact PostgreSQL driver rowCount (may be null for statements without row counts;
   * not guaranteed to equal rows.length for INSERT/UPDATE/DELETE without RETURNING).
   */
  readonly rowCount: number | null;
  readonly command: string;
}

export interface QueryExecutor {
  query<TRow extends QueryRow = QueryRow>(
    sql: string,
    parameters?: readonly unknown[],
    options?: QueryExecutionOptions
  ): Promise<QueryResult<TRow>>;
}
```

### 8.2 Execution Algorithm & Sequence

#### Diagram 03 — Standalone Query Sequence (`F32`)

```mermaid
sequenceDiagram
    participant Repo as Module Repository
    participant QExec as G05 QueryExecutor
    participant Pool as G05 PoolManager (pg.Pool)
    participant PG as PostgreSQL

    Repo->>QExec: query(sql, params, options)
    QExec->>QExec: Verify lifecycle === "ready" & !signal?.aborted & admit pending op
    QExec->>Pool: acquireClient()
    Pool-->>QExec: ManagedClientLease
    alt signal?.aborted after acquisition
        QExec->>Pool: lease.release(false) [No SQL sent]
        QExec-->>Repo: Reject QUERY_TIMEOUT_OR_CANCELED
    else Proceed
        QExec->>PG: client.query(sql, mutableParamsCopy)
        alt Single QueryResult returned
            PG-->>QExec: Rows + rowCount + command
            QExec->>Pool: lease.release(false)
            QExec-->>Repo: Normalized QueryResult<TRow>
        else Unexpected Array Result (F40) or PG/Connection Error
            PG-->>QExec: Multi-result array or PG Error
            QExec->>Pool: lease.release(isConnectionOrProtocolError)
            QExec-->>Repo: Reject with secret-safe DatabaseError
        end
    end
```

### 8.3 Parameterized SQL, Single-Statement Boundary (`F40`) & Data Types

- **الاستعلامات المُعامَلة وحد الأمر الواحد (`F40`):** تقتصر دالة `QueryExecutor.query()` العادية في `V1` على **أمر SQL واحد فقط** (بينما تبقى ملفات SQL متعددة الأوامر حصرًا في `MigrationRunner`). إذا أعاد المشغّل مصفوفة نتائج (`Array.isArray(rawResult)`), ترفضها `G05` فورًا بخطأ `QUERY_FAILED` ولا تعاملها كنتيجة مفردة صالحة. ولا تعتمد `G05` على مقسّم فواصل منقوطة ساذج (`;`) لأنها قد ترد داخل نصوص أو تعليقات أو `$$`؛ بل يُفرض هذا الحد عبر قواعد كتابة المستودعات الموثوقة والمراجعة واختبارات التكامل وفحص شكل النتيجة وقت التشغيل.
- **سلوك SQL المحظور في المستودعات العادية (`F40`):** يُمنع على المستودعات العادية تنفيذ `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `SET ROLE`, `SET search_path` الدائم، الأقفال الاستشارية على مستوى الجلسة، أو الجداول المؤقتة غير المضبوطة (وتُفرض عبر المراجعة وصلاحيات PostgreSQL واختبارات المعمارية، وليس عبر مطابقة نصية وهمية).
- **الاستحواذ الصريح للاستعلامات المستقلة (`F32`):** تستخدم الاستعلامات المستقلة `acquireClient()` بدل `pool.query()` المباشر لضمان احتساب العملية في `pendingOperationsRemaining`، وإعادة فحص `signal.aborted` بعد الاستحواذ وقبل إرسال SQL، وعدم تسريب أي اتصال إذا تم الإلغاء أثناء انتظار الـ Pool.
- **البيانات في وقت التشغيل (`Runtime Safety`):** نوع `TRow` في TypeScript هو تلميح ترجمة فقط لا يتحقق من الصفوف في وقت التشغيل؛ تتحمل `mappers/` داخل كل موديول مسؤولية التحويل والتحقق الدلالي للكيانات.
- **سلوك أنواع PostgreSQL (`G01-DATA-03`):**
  - `BIGINT` (`int8`) و`NUMERIC`/`DECIMAL`: تبقى `string` كما يعيدها `pg` افتراضيًا لمنع فقدان الدقة الحسابية في JavaScript `Number`.
  - `DATE` / `TIMESTAMP` / `TIMESTAMPTZ`: وفق افتراضيات `pg` مع التزام UTC (`G01`)؛ `JSON`/`JSONB`: يُحلّل تلقائيًا بواسطة `pg`؛ `NULL`: يعاد كـ `null`؛ `INSERT/UPDATE/DELETE` بدون `RETURNING` يعيد `rows: []` مع `rowCount` الفعلي.
  - لا تُضاف تعديلات عالمية على `pg.types.setTypeParser` في `V1`.
- **الاستعلامات المُحضّرة المُسمّاة (`Named Prepared Statements`):** غير مطلوبة ومؤجلة في `V1` لتجنّب تعارض أسماء الجلسات مع Connection Pooling.
- **تسجيل SQL (`SQL Logging`):** يُحظر تسجيل نص SQL الكامل أو قيم `parameters` افتراضيًا؛ يُسجّل فقط `operationName`, `durationMs`, و`DatabaseErrorCode` عند الفشل.

### 8.4 Timeout and Cancellation Semantics

- إذا كانت `options?.signal?.aborted === true` **قبل الإرسال**: ترفض `G05` الاستعلام فورًا بـ `DatabaseError("QUERY_TIMEOUT_OR_CANCELED")` دون لمس قاعدة البيانات.
- **بعد إرسال الاستعلام إلى PostgreSQL:** لا تحاكي `G05` الإلغاء عبر `Promise.race` مع تحرير الاتصال، لأن تحرير `PoolClient` بينما الاستعلام لا يزال يعمل على الخادم يُفسد بروتوكول الاتصال. الحد الإلزامي الموثوق لوقت التنفيذ على الخادم هو `statement_timeout` و`lock_timeout` في PostgreSQL.

---

## 09. G05.05 — Transaction Management

### 9.1 Transaction API & Alternatives

تم اختيار **Alternative B — Callback-Based Transaction Execution** (`G05-DEC-05`) لأنها تضمن حجز اتصال واحد، وبدء المعاملة، وتنفيذ `COMMIT` أو `ROLLBACK`، وإبطال المنفّذ، وتحرير الاتصال مرة واحدة فقط دون إمكانية نسيان التحرير من المستهلك.

```typescript
export type TransactionIsolationLevel =
  | "READ COMMITTED"
  | "REPEATABLE READ"
  | "SERIALIZABLE";

export interface TransactionOptions {
  readonly isolationLevel?: TransactionIsolationLevel;
  readonly readOnly?: boolean;
  readonly signal?: AbortSignal;
  readonly operationName?: string;
}

export interface TransactionExecutor extends QueryExecutor {
  /** Marker property to distinguish transaction-bound executors at the type level. */
  readonly isTransaction: true;
}

export interface Database extends QueryExecutor {
  transaction<TResult>(
    operation: (executor: TransactionExecutor) => Promise<TResult>,
    options?: TransactionOptions
  ): Promise<TResult>;
}
```

### 9.2 Normative Transaction Execution Algorithm (`F30`, `F31`, `F33`, `F34`, `R11`–`R13`, `R17`, `R18`)

تعتمد `G05` في `V1` **سياسة التنفيذ التسلسلي داخل المعاملة (`Sequential Transaction Execution`)**: يُسمح بعملية SQL واحدة نشطة كحد أقصى لكل `TransactionExecutor`؛ وأي استدعاء متزامن متداخل يُرفض عبر `rejectObserved(createTxMisuseError("TX_CONCURRENT_OPERATION"))` ويُبطل أهلية المعاملة للـ `COMMIT`. كما تُراقَب **جميع** الوعود المرفوضة المباشرة عبر `observeRejection()` / `rejectObserved()` لمنع `UnhandledPromiseRejection` دون تحويل الرفض إلى نجاح للمستدعي (`R13`).

```typescript
type InternalTransactionPhase =
  | "starting" | "active" | "settling" | "committing"
  | "rolling_back" | "committed" | "rolled_back"
  | "failed" | "outcome_unknown" | "closed";

interface ManagedLeaseReleaseResult {
  readonly released: boolean;
  readonly unresolved: boolean;
  readonly cleanupFailureCode?: DatabaseErrorCode;
}

interface ManagedClientLease {
  readonly client: PoolClient;
  /** Idempotent once-release wrapper: NEVER throws raw driver errors; records unresolved cleanup if driver release fails (R17). */
  release(destroyOnError?: boolean): ManagedLeaseReleaseResult;
}

function observeRejection<T>(promise: Promise<T>): Promise<T> {
  void promise.then(() => undefined, () => undefined);
  return promise;
}

function rejectObserved<T>(error: unknown): Promise<T> {
  return observeRejection(Promise.reject<T>(error));
}

async function executeControlledRollback(
  client: PoolClient,
  onDestroy: () => void
): Promise<{ readonly confirmed: boolean; readonly cleanupFailureCode?: DatabaseErrorCode }> {
  try {
    const rbRes = await client.query("ROLLBACK");
    if (rbRes.command === "ROLLBACK") {
      return { confirmed: true };
    }
    onDestroy();
    return { confirmed: false, cleanupFailureCode: "QUERY_FAILED" };
  } catch (rbErr) {
    onDestroy();
    const classified = classifyPgError(rbErr, { phase: "rollback" });
    return { confirmed: false, cleanupFailureCode: classified.code };
  }
}

async function executeTransaction<TResult>(
  poolMgr: DatabasePoolManager,
  operation: (executor: TransactionExecutor) => Promise<TResult>,
  options: TransactionOptions = {}
): Promise<TResult> {
  assertLifecycleReadyForNewTopLevelOp();
  validateTransactionOptions(options);
  if (options.signal?.aborted) {
    throw createCanceledError("Transaction aborted before connection acquisition.", "acquire");
  }

  poolMgr.incrementPendingOps();
  let lease: ManagedClientLease | undefined;
  let phase: InternalTransactionPhase = "starting";
  let admissionOpen = false;
  let outstandingOp: Promise<unknown> | null = null;
  let txInvalidated = false;
  let misuseCode: "TX_CONCURRENT_OPERATION" | "TX_UNSETTLED_OPERATION" | null = null;
  let destroyConnection = false;
  let committedValue: TResult | undefined;
  let committedConfirmed = false;
  let finalError: unknown = undefined;
  let hasFinalError = false;

  try {
    lease = await poolMgr.acquireClient();

    if (options.signal?.aborted) {
      phase = "closed";
      throw createCanceledError("Transaction aborted after connection acquisition before BEGIN.", "begin");
    }

    const beginSql = buildBeginStatement(options.isolationLevel ?? "READ COMMITTED", options.readOnly ?? false);
    try {
      await lease.client.query(beginSql);
      phase = "active";
      admissionOpen = true;
    } catch (beginErr) {
      phase = "failed";
      destroyConnection = true;
      throw classifyPgError(beginErr, { phase: "begin" });
    }

    const txExecutor: TransactionExecutor = Object.freeze({
      isTransaction: true as const,
      query<TRow extends QueryRow = QueryRow>(
        sql: string,
        parameters?: readonly unknown[],
        qOpts?: QueryExecutionOptions
      ): Promise<QueryResult<TRow>> {
        if (!admissionOpen || phase !== "active") {
          return rejectObserved(createExecutorExpiredError());
        }
        if (options.signal?.aborted || qOpts?.signal?.aborted) {
          txInvalidated = true; // R13: Prevent commit after swallowed query/tx cancellation
          return rejectObserved(createCanceledError("Transaction query aborted before dispatch.", "query"));
        }
        if (outstandingOp !== null) {
          misuseCode = "TX_CONCURRENT_OPERATION";
          txInvalidated = true;
          return rejectObserved(createTxMisuseError("TX_CONCURRENT_OPERATION"));
        }
        let rawPromise: Promise<QueryResult<TRow>>;
        try {
          rawPromise = executeClientQuery<TRow>(lease!.client, sql, parameters, qOpts);
        } catch (syncErr) {
          // R13: Synchronous query initiation failure invalidates tx without corrupting outstandingOp
          txInvalidated = true;
          return rejectObserved(classifyPgError(syncErr, { phase: "query" }));
        }
        const tracked = observeRejection(
          rawPromise.then(
            (res) => { outstandingOp = null; return res; },
            (err) => { outstandingOp = null; txInvalidated = true; throw err; }
          )
        );
        outstandingOp = tracked;
        return tracked;
      },
    });

    let callbackResult: TResult;
    let callbackFailed = false;
    let primaryError: unknown;

    try {
      callbackResult = await operation(txExecutor);
    } catch (opErr) {
      callbackFailed = true;
      primaryError = opErr;
    } finally {
      admissionOpen = false;
      phase = "settling";
      if (outstandingOp !== null) {
        if (misuseCode === null) misuseCode = "TX_UNSETTLED_OPERATION";
        txInvalidated = true;
        await outstandingOp.then(() => undefined, () => undefined);
      }
    }

    const mustRollback = callbackFailed || txInvalidated || misuseCode !== null || Boolean(options.signal?.aborted);
    if (mustRollback) {
      phase = "rolling_back";
      const rb = await executeControlledRollback(lease.client, () => { destroyConnection = true; });
      phase = rb.confirmed ? "rolled_back" : "failed";

      if (callbackFailed) {
        if (rb.confirmed) {
          // R12 Case A & B: Confirmed rollback preserves original business error or safe DatabaseError
          throw isDatabaseError(primaryError)
            ? attachDatabaseCleanupFailure(primaryError, undefined, "ROLLED_BACK")
            : primaryError;
        }
        // R12 Case C & D: Failed/unconfirmed rollback MUST NOT hide cleanup failure
        if (isDatabaseError(primaryError)) {
          throw attachDatabaseCleanupFailure(primaryError, rb.cleanupFailureCode ?? "TX_CLEANUP_FAILED", "NONE");
        }
        throw createTxCleanupFailedError("NONE", "rollback", rb.cleanupFailureCode ?? "QUERY_FAILED");
      }
      if (misuseCode !== null) {
        throw createTxMisuseError(misuseCode, rb.confirmed ? "ROLLED_BACK" : "NONE", rb.cleanupFailureCode);
      }
      if (txInvalidated) {
        throw createTxAbortedError(rb.confirmed ? "ROLLED_BACK" : "NONE", rb.cleanupFailureCode);
      }
      throw createCanceledError("Transaction aborted before COMMIT.", "commit", rb.confirmed ? "ROLLED_BACK" : "NONE", rb.cleanupFailureCode);
    }

    phase = "committing";
    try {
      const commitRes = await lease.client.query("COMMIT");
      if (commitRes.command === "COMMIT") {
        phase = "committed";
        committedConfirmed = true;
        committedValue = callbackResult!;
      } else if (commitRes.command === "ROLLBACK") {
        phase = "rolled_back";
        throw createTxAbortedError("ROLLED_BACK");
      } else {
        phase = "outcome_unknown";
        destroyConnection = true;
        throw createUnknownCommitOutcomeError("Unexpected PostgreSQL command returned for COMMIT.");
      }
    } catch (commitErr) {
      if (isDatabaseError(commitErr)) throw commitErr;
      const classified = classifyCommitError(commitErr);
      phase = classified.outcome === "UNKNOWN" ? "outcome_unknown" : "failed";
      destroyConnection = true;
      throw classified;
    }
  } catch (err) {
    finalError = err;
    hasFinalError = true;
  } finally {
    // R17: Nested try/finally guarantees pending-op decrement runs exactly once even on cleanup failure
    let releaseRes: ManagedLeaseReleaseResult = { released: true, unresolved: false };
    try {
      admissionOpen = false;
      if (phase === "active" || phase === "starting" || phase === "settling") {
        phase = "closed";
      }
      if (lease !== undefined) {
        releaseRes = lease.release(destroyConnection);
      }
    } finally {
      poolMgr.decrementPendingOps();
    }

    if (releaseRes.unresolved) {
      const code = releaseRes.cleanupFailureCode ?? "TX_CLEANUP_FAILED";
      if (committedConfirmed) {
        // R17: Confirmed COMMIT followed by client cleanup failure preserves outcome: "COMMITTED" & retryable: false
        throw createTxCleanupFailedError("COMMITTED", "commit", code);
      }
      if (hasFinalError) {
        throw isDatabaseError(finalError)
          ? attachDatabaseCleanupFailure(finalError, code, finalError.outcome)
          : createTxCleanupFailedError("NONE", "rollback", code);
      }
      throw createTxCleanupFailedError("NONE", "lifecycle", code);
    }
  }

  if (hasFinalError) {
    throw finalError;
  }
  return committedValue!;
}
```

### 9.2.2 Internal Transaction Helper Contract Inventory (`R18`)

| Exact Helper Name | Owner File | Signature | Failure / Side Effects |
|---|---|---|---|
| `assertLifecycleReadyForNewTopLevelOp` | `database.service.ts` | `(): void` | Throws `DatabaseError("LIFECYCLE_INVALID_STATE")` if `state !== "ready"`; read-only |
| `validateTransactionOptions` | `database.transaction.ts` | `(options: TransactionOptions): void` | Rejects unknown `isolationLevel` (`CONFIG_INVALID`) before acquiring client; pure |
| `buildBeginStatement` | `database.transaction.ts` | `(iso: TransactionIsolationLevel, readOnly: boolean): string` | Closed allowlist mapping only (no interpolation); pure |
| `observeRejection` / `rejectObserved` | `database.transaction.ts` | `<T>(p: Promise<T>): Promise<T>` / `<T>(e: unknown): Promise<T>` | Attaches noop rejection observer; preserves caller rejection (`R13`) |
| `executeClientQuery` | `database.query.ts` | `<TRow>(client: PoolClient, sql: string, params?: readonly unknown[], opts?: QueryExecutionOptions): Promise<QueryResult<TRow>>` | Rejects array results (`QUERY_FAILED`) & classifies PG errors |
| `executeControlledRollback` | `database.transaction.ts` | `(client: PoolClient, onDestroy: () => void): Promise<{ confirmed: boolean; cleanupFailureCode?: DatabaseErrorCode }>` | Verifies `res.command === "ROLLBACK"`; calls `onDestroy()` on unconfirmed/error |
| `classifyPgError` | `database.errors.ts` | `(raw: unknown, ctx: { phase: DatabaseFailurePhase }): DatabaseError` | Verified SQLSTATE mapping; never exposes raw PG error/cause |
| `classifyCommitError` | `database.errors.ts` | `(raw: unknown): DatabaseError` | Conservative: only verified PG server rejection yields `ROLLED_BACK`; transport/unknown yields `COMMIT_OUTCOME_UNKNOWN` (`outcome: "UNKNOWN"`, `retryable: false`) |
| `attachDatabaseCleanupFailure` | `database.errors.ts` | `(primary: DatabaseError, cleanupCode: DatabaseErrorCode | undefined, outcome: TransactionOutcome): DatabaseError` | Returns NEW immutable `DatabaseError`; disables `retryable` if `cleanupCode` set or `outcome !== "ROLLED_BACK"` (`R11`) |
| `createCanceledError` / `createExecutorExpiredError` / `createTxMisuseError` / `createTxAbortedError` / `createUnknownCommitOutcomeError` / `createTxCleanupFailedError` | `database.errors.ts` | Fixed-message `DatabaseError` factory helpers | Produce `new DatabaseError(DatabaseErrorDetails)` with fixed safe messages & explicit `outcome`/`phase`/`retryable` |
| `incrementPendingOps` / `decrementPendingOps` | `database.pool.ts` | `(): void` | Bounded non-negative counter; `unresolvedCleanupCount` prevents false shutdown `settled: true` (`R17`) |

> **توضيح حدود الكشف (`F30`):** تضمن هذه الخوارزمية تتبّع أي عملية SQL لا تزال معلّقة عند انتهاء الـ callback ورفض أي استخدام متأخر لـ `txExecutor`؛ أما عملية SQL غير منتظَرة اكتملت بنجاح قبل رجوع الـ callback فقد لا يمكن تمييزها عن العملية المنتظَرة.

### 9.2.1 Transaction Failure & Outcome Matrix (`§64`)

| Failure Phase | Callback Invoked? | COMMIT Sent? | Rollback Required? | Client Reusable? | Reported `TransactionOutcome` |
|---|---|---|---|---|---|
| Invalid options / lifecycle | No | No | No | N/A | `"NONE"` |
| Cancellation before acquire | No | No | No | N/A | `"NONE"` |
| Pool acquisition failure | No | No | No | N/A | `"NONE"` |
| Cancellation after acquire (`F31`) | No | No | No | Yes (`release(false)`) | `"NONE"` |
| `BEGIN` failure | No | No | No | No (`release(true)`) | `"NONE"` |
| SQL failure / Callback failure | Yes | No | Yes | Yes if `ROLLBACK` confirmed; else No | `"ROLLED_BACK"` if confirmed; else `"NONE"` |
| Concurrent op misuse (`TX_CONCURRENT_OPERATION`) | Yes | No | Yes (after settle) | Yes if `ROLLBACK` confirmed; else No | `"ROLLED_BACK"` if confirmed; else `"NONE"` |
| Unsettled op misuse (`TX_UNSETTLED_OPERATION`) | Yes | No | Yes (after settle) | Yes if `ROLLBACK` confirmed; else No | `"ROLLED_BACK"` if confirmed; else `"NONE"` |
| Cancellation before `COMMIT` | Yes | No | Yes | Yes if `ROLLBACK` confirmed; else No | `"ROLLED_BACK"` if confirmed; else `"NONE"` |
| `COMMIT` returns `"COMMIT"` | Yes | Yes | No | Yes (`release(false)`) | `"COMMITTED"` |
| `COMMIT` returns `"ROLLBACK"` (`F34`) | Yes | Yes | Already rolled back | Yes (`release(false)`) | `"ROLLED_BACK"` (`TX_ABORTED`) |
| Explicit PG `COMMIT` rejection (`40001`/constraint) | Yes | Yes | No | No (`release(true)`) | `"ROLLED_BACK"` |
| Transport drop / unexpected `COMMIT` cmd (`F34`) | Yes | Yes | Unknown | No (`release(true)`) | `"UNKNOWN"` (`COMMIT_OUTCOME_UNKNOWN`, `retryable: false`) |
| `ROLLBACK` failure / unconfirmed (`F33`) | Yes | No | Attempted & failed | No (`release(true)`) | `"NONE"` (primary error preserved + `cleanupFailureCode`) |

### 9.3 Successful, Failed & Unknown Commit Sequences

#### Diagram 04 — Successful Transaction Sequence

```mermaid
sequenceDiagram
    participant Op as Business Operation
    participant Tx as G05 Transaction Engine
    participant Pool as PoolManager
    participant PG as PostgreSQL (1 Client)

    Op->>Tx: database.transaction(async (tx) => ...)
    Tx->>Pool: acquireClient()
    Pool-->>Tx: ManagedClientLease (Client #1)
    Tx->>PG: BEGIN ISOLATION LEVEL READ COMMITTED
    PG-->>Tx: OK
    Tx->>Op: invoke callback(tx)
    Op->>Tx: repoA(tx) -> tx.query(SQL_1, params_1)
    Tx->>PG: SQL_1 on Client #1
    PG-->>Tx: Result 1
    Op->>Tx: repoB(tx) -> tx.query(SQL_2, params_2)
    Tx->>PG: SQL_2 on Client #1
    PG-->>Tx: Result 2
    Op-->>Tx: return businessResult
    Tx->>PG: COMMIT on Client #1
    PG-->>Tx: COMMIT OK
    Tx->>Tx: Invalidate tx executor
    Tx->>Pool: lease.release(false)
    Tx-->>Op: return businessResult
```

#### Diagram 05 — Failed Transaction Sequence (`R12`, `R15`)

```mermaid
sequenceDiagram
    participant Op as Business Operation
    participant Tx as G05 Transaction Engine
    participant Pool as PoolManager
    participant PG as PostgreSQL (1 Client)

    Op->>Tx: database.transaction(callback)
    Tx->>Pool: acquireClient()
    Tx->>PG: BEGIN
    Op->>Tx: tx.query(SQL_1)
    Tx->>PG: SQL_1
    PG-->>Tx: SQL Error (e.g. 23505 / 40P01)
    Tx-->>Op: Reject with DatabaseError (txInvalidated = true)
    Op-->>Tx: Callback rejects (DatabaseError or Business Error)
    Tx->>PG: ROLLBACK (executeControlledRollback)
    alt Rollback Confirmed (command === "ROLLBACK")
        PG-->>Tx: ROLLBACK OK
        Tx->>Pool: lease.release(false)
        Tx-->>Op: Propagate Primary Error (Business Error or DatabaseError outcome: ROLLED_BACK)
    else Rollback Fails / Unconfirmed
        PG-->>Tx: Rollback Error / Unexpected Command
        Tx->>Pool: lease.release(true) [Destroy Client]
        Tx-->>Op: DatabaseError with cleanupFailureCode (or TX_CLEANUP_FAILED after Business Error; outcome: NONE)
    end
```

#### Diagram 06 — Unknown Commit Outcome & Command Verification (`R14`)

```mermaid
flowchart TD
    Start["Dispatch COMMIT to PostgreSQL"] --> Result{"Driver promise resolved?"}
    Result -->|Yes| Cmd{"Returned commitRes.command"}
    Cmd -->|COMMIT| Committed["outcome = COMMITTED -> release(false) -> return result"]
    Cmd -->|ROLLBACK| RolledBack["outcome = ROLLED_BACK -> release(false) -> throw TX_ABORTED"]
    Cmd -->|Unexpected| UnknownRes["outcome = UNKNOWN -> release(true) [Destroy] -> throw COMMIT_OUTCOME_UNKNOWN (retryable: false)"]
    Result -->|No| Rej{"Verified explicit PostgreSQL rejection?"}
    Rej -->|Yes| ConfirmedRej["outcome = ROLLED_BACK -> release(true) -> throw classified DatabaseError"]
    Rej -->|No: Transport / Socket / Unknown| UnknownErr["outcome = UNKNOWN -> release(true) [Destroy] -> throw COMMIT_OUTCOME_UNKNOWN (retryable: false)"]
```

### 9.4 Nested Transactions, Cross-Module Transactions & Retry Policy

- **المعاملات المتداخلة وحدود فرضها (`Nested Transactions` — `F35`):** يُمنع معماريًا بدء معاملة فيزيائية جديدة داخل معاملة قائمة؛ يجب تمرير نفس `TransactionExecutor` إلى المستودعات والدوال المشاركة، و**`SAVEPOINT` مؤجّل صراحةً في `V1`**. وتُقرّ `G05` بوضوح بأن علامة `isTransaction` ونظام الأنواع لا يكتشفان تلقائيًا وقت التشغيل استدعاءً متداخلًا لـ `database.transaction()` على مرجع منفصل لـ `Database` (لا يُستخدم `AsyncLocalStorage` في `V1`)؛ وتقع مسؤولية فرض التمرير الصريح على اتفاقيات `G06` والمراجعة الهندسية.
- **المعاملات عبر الموديولات (`Cross-Module Transactions`):** يُسمح بتمرير `TransactionExecutor` عبر حدود التكامل المعتمدة (`integration/exports` في `G06`/`G07`) بحيث يظل كل موديول مالكًا للـ SQL الخاص به داخل نفس المعاملة الواحدة.
- **الآثار الجانبية الخارجية والإلغاء وإعادة المحاولة:** لا يُلغي `ROLLBACK` مكالمات HTTP الخارجية أو البريد أو المدفوعات. لا تُعيد `G05` محاولة أي معاملة تلقائيًا أبدًا (خصوصًا `COMMIT_OUTCOME_UNKNOWN`)؛ أي سياسة إعادة محاولة لرموز `40001` أو `40P01` يملكها الموديول/المستدعي صراحةً بشرط أمان إعادة التشغيل (`Replay Safety`).

---

## 10. G05.06 — Concurrency and Data Integrity

- **القيود الأساسية (`Database Constraints`):** تعتمد سلامة البيانات على قيود PostgreSQL (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`) التي تملكها الموديولات، ولا تكفي فحوصات `exists()` التطبيقية لمنع شروط السباق (`Race Conditions` مثل التكرار المتزامن أو فقدان التحديث `Lost Update`).
- **مستويات العزل (`Isolation Levels`):** الافتراضي هو **`READ COMMITTED`**. تدعم `G05` اختيار **`REPEATABLE READ`** و**`SERIALIZABLE`** لكل معاملة عبر `TransactionOptions.isolationLevel`، مع تصنيف فشل التسلسل (`40001` → `SERIALIZATION_FAILURE`) والجمود المتبادل (`40P01` → `DEADLOCK_DETECTED`).
- **استراتيجيات القفل (`Locking`):** تُنفّذ الموديولات القفل المناسب داخل استعلاماتها (`SELECT ... FOR UPDATE`، التحديث الشرطي `WHERE version = $1`، أو القيود الفريدة) دون بناء `Universal Lock Manager` في `G05`.
- **الزمن (`Database Time`):** تُفرّق المعمارية بين `Clock` التطبيقي (`G03`) وزمن خادم قاعدة البيانات (`CURRENT_TIMESTAMP` / `now()` ثابت داخل المعاملة مقابل `clock_timestamp()` اللحظي)، مع الالتزام بـ UTC (`G01`).
- **حدود عدم التكرار (`Idempotency Boundary`):** توفّر `G05` المعاملات الذرية اللازمة للتخزين الدائم، بينما تملك `G08` مخطط `Idempotency Manager` ودورة حياته الكاملة؛ ولا تدّعي `G05` ضمان `Exactly-Once` بدون آلية إثبات مكتملة.

---

## 11. G05.07 — Migration System

### 11.1 Ownership, Representation & Discovery

- **الملكية:** الموديولات تملك محتوى الترحيلات في `src/modules/<module-name>/data-gateway/internal/migrations/`، بينما تملك `G05` (`BE-C079`) مشغّل الترحيلات المركزي وجدول التاريخ والقفل التزامني.
- **التمثيل والاكتشاف (`G05-DEC-11`):** يُمرّر `Application Bootstrap` (`G09`) / `Module Manager` (`G07`) مصفوفة `readonly MigrationDefinition[]` صريحة إلى `migrationRunner.runPending(definitions)`؛ ولا تستورد `src/infrastructure/database/` أي ملف من `src/modules/`.

```typescript
export interface MigrationDefinition {
  /** Owning module slug (/^[a-z][a-z0-9_-]{0,63}$/, ':' prohibited) or "_infrastructure". */
  readonly moduleId: string;
  /** Stable sortable identifier within module (/^[0-9]{4,14}_[a-z0-9_]+$/, max 128 chars, ':' prohibited). */
  readonly migrationId: string;
  /** Raw UTF-8 SQL content. */
  readonly sql: string;
  /**
   * V1 Policy (F42): Only transactional migrations are supported.
   * Omitted means true; `true` is accepted; `false` is REJECTED during validation before any SQL executes.
   */
  readonly transactional?: boolean;
  /** Optional explicit prerequisite migration keys in "<moduleId>:<migrationId>" format (no duplicates/self-deps). */
  readonly dependsOn?: readonly string[];
}
```

### 11.2 Ordering, Canonical Fingerprint (`F43`) & Qualified History Schema (`F44`)

- **حصرية الترحيلات المعاملاتية في `V1` (`F42`):** لا يدعم `V1` الترحيلات غير المعاملاتية (`transactional: false` يُرفض في `validateDefinitions()` قبل تنفيذ أي جملة SQL). وتؤجّل العمليات غير المعاملاتية (مثل `CREATE INDEX CONCURRENTLY`) إلى إجراء تشغيلي مستقل لا يُدار عبر `MigrationRunner` في `V1`.
- **الترتيب الحتمي واتساق التاريخ:** يُرتّب المشغّل الترحيلات طوبولوجيًا وفق `dependsOn` مع كشف الدورات والتبعيات المفقودة/المكررة/الذاتية، ثم أبجديًا حتميًا بـ `(moduleId, migrationId)`. كما يرفض أي تاريخ متناقض (ترحيل مطبّق سابقًا يعتمد على متطلب غير مسجل كمطبّق). تبقى سجلات الترحيلات التاريخية للموديولات المعطّلة محفوظة ولا تُحذف تلقائيًا.
- **البصمة المعيارية الكاملة (`Migration Fingerprint v1` — `F43`):** تُحسب `SHA-256` (عبر `node:crypto`) على مصفوفة JSON ثابتة الترتيب:
  `JSON.stringify(["migration-fingerprint-v1", moduleId, migrationId, true, sql.replace(/\r\n/g, "\n"), [...sortedDependsOn]])`
  (دون قص أو إعادة تنسيق SQL، ومع توحيد `transactional` المحذوفة إلى `true` و`dependsOn` المحذوفة إلى `[]`). أي تغيّر في SQL أو التبعيات أو المعرّفات لترحيل مطبّق سابقًا يُوقف التشغيل بخطأ `MIGRATION_FAILED`.
- **جدول السجل المؤهّل في مخطط البنية التحتية (`erp_infrastructure.schema_migrations` — `F44`):** لا يعتمد على `search_path` القابل للتغيير؛ يُنشأ ضمن مخطط مملوك للبنية التحتية:

```sql
CREATE SCHEMA IF NOT EXISTS erp_infrastructure;

CREATE TABLE IF NOT EXISTS erp_infrastructure.schema_migrations (
  module_id        VARCHAR(64)  NOT NULL,
  migration_id     VARCHAR(128) NOT NULL,
  checksum_sha256  CHAR(64)     NOT NULL,
  transactional    BOOLEAN      NOT NULL DEFAULT TRUE CHECK (transactional = TRUE),
  applied_at       TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
  execution_ms     INTEGER      NOT NULL CHECK (execution_ms >= 0),
  PRIMARY KEY (module_id, migration_id)
);
```

### 11.3 Execution Algorithm, Advisory Lock Safety & Read-Only `getStatus()` (`F45`)

#### Diagram 08 — Migration Execution Flow (`F42`, `F44`)

```mermaid
flowchart TD
    Start["runPending(definitions)"] --> ValidateDefs["1. Validate IDs, transactional!==false, Duplicates, Deps & Compute Fingerprint v1"]
    ValidateDefs --> AcquireClient["2. Acquire Dedicated Client & pg_try_advisory_lock(LOCK_NS, LOCK_ID)"]
    AcquireClient --> LockOk{"Lock Acquired?"}
    LockOk -->|No| LockErr["Throw DatabaseError(MIGRATION_FAILED: concurrent runner active)"]
    LockOk -->|Yes| EnsureTable["3. Ensure erp_infrastructure.schema_migrations Exists"]
    EnsureTable --> LoadHist["4. Load Applied History, Verify Fingerprints & Dependency Consistency"]
    LoadHist --> CheckMatch{"Mismatch or Inconsistent History?"}
    CheckMatch -->|Yes| MismatchErr["Verify pg_advisory_unlock -> Release/Destroy -> Throw MIGRATION_FAILED"]
    CheckMatch -->|No| LoopPending["5. Execute Pending Migrations (Transactional Only in V1)"]
    LoopPending --> RunTx["BEGIN -> Execute SQL -> INSERT erp_infrastructure.schema_migrations -> Verify COMMIT"]
    RunTx --> NextOrFail{"Failed or Unknown Commit?"}
    NextOrFail -->|Yes| Abort["Stop Further Migrations (No Auto-Replay) -> Verify Unlock -> Release/Destroy -> Throw"]
    NextOrFail -->|No| Unlock["6. Verify pg_advisory_unlock === true (else Destroy Client) -> Return MigrationRunResult"]
```

- **حدود ضمان الذرية وقواعد SQL الترحيلات في `V1` (`R19`):** يضمن المشغّل ذرية تغييرات المخطط مع إدراج سجل `erp_infrastructure.schema_migrations` **فقط للترحيلات المعاملاتية المدعومة التي تحفظ حدود المعاملة المملوكة للمشغّل**. يُحظر في SQL الترحيلات العادية تضمين أوامر تحكم معاملات قابلة للتنفيذ (`BEGIN`, `START TRANSACTION`, `COMMIT`, `END`, `ROLLBACK`, `ABORT`, `PREPARE TRANSACTION`, `COMMIT/ROLLBACK PREPARED`, `SAVEPOINT`) أو تعديل `erp_infrastructure.schema_migrations` أو تعديلات جلسة دائمة؛ دون الادعاء بأن فحصًا نصيًا مثل `sql.includes("COMMIT")` أو تقسيمًا بـ `;` يمثّل محلّل SQL موثوقًا (بل يُفرض هذا الحد عبر كتابة الموديولات الموثوقة والمراجعة الهندسية واختبارات PostgreSQL الحقيقية والتحقق من نتيجة `commitRes.command === "COMMIT"`). كما تُرفض أي جملة DDL غير معاملاتية في PostgreSQL دون سقوط صامت إلى وضع غير معاملاتي.
- **أمان القفل الاستشاري (`§85`):** يجب التحقق صراحةً من أن `SELECT pg_advisory_unlock(1919442001, 50701)` أعاد `true`؛ إذا أعاد `false` أو رمى خطأً، يُدمّر الاتصال عبر `lease.release(true)` فورًا حتى لا يعود اتصال مقيّد بقفل إلى الـ Pool.
- **خوارزمية `getStatus(definitions)` للقراءة فقط مع تنظيف الموارد الكامل (`F45`, `R20`):**

```typescript
async function getMigrationStatus(
  poolMgr: DatabasePoolManager,
  definitions: readonly MigrationDefinition[]
): Promise<readonly MigrationStatusEntry[]> {
  assertLifecycleReadyForNewTopLevelOp();
  const validated = validateDefinitions(definitions); // rejects invalid IDs, transactional: false, cycles, duplicates
  if (!validated.ok) throw validated.error;

  poolMgr.incrementPendingOps();
  let lease: ManagedClientLease | undefined;
  let destroyConnection = false;
  let result: readonly MigrationStatusEntry[] | undefined;
  let primaryError: unknown = undefined;
  let hasPrimaryError = false;

  try {
    lease = await poolMgr.acquireClient();
    // Strictly Read-Only: NEVER creates schema or table
    let rows: readonly HistoryRow[];
    try {
      const res = await lease.client.query<HistoryRow>(
        "SELECT module_id, migration_id, checksum_sha256, applied_at FROM erp_infrastructure.schema_migrations;"
      );
      rows = res.rows;
    } catch (readErr) {
      const classified = classifyPgError(readErr, { phase: "migration" });
      if (classified.sqlState === "42P01" || classified.sqlState === "3F000") {
        // Confirmed missing table or schema -> all valid definitions are pending
        rows = [];
      } else {
        // Never swallow 42501 permission errors or connection failures
        if (classified.code === "CONNECTION_FAILED") destroyConnection = true;
        throw classified;
      }
    }
    // Verify fingerprints & applied-dependency consistency; build deterministic snapshot
    result = reconcileStatusSnapshot(definitions, rows);
  } catch (err) {
    primaryError = err;
    hasPrimaryError = true;
  } finally {
    // R17 & R20: Guaranteed cleanup on ALL branches (error, fingerprint mismatch, or success)
    let releaseRes: ManagedLeaseReleaseResult = { released: true, unresolved: false };
    try {
      if (lease !== undefined) {
        releaseRes = lease.release(destroyConnection);
      }
    } finally {
      poolMgr.decrementPendingOps();
    }
    if (releaseRes.unresolved) {
      const code = releaseRes.cleanupFailureCode ?? "TX_CLEANUP_FAILED";
      if (hasPrimaryError) {
        throw isDatabaseError(primaryError)
          ? attachDatabaseCleanupFailure(primaryError, code, primaryError.outcome)
          : createTxCleanupFailedError("NONE", "migration", code);
      }
      throw createTxCleanupFailedError("NONE", "migration", code);
    }
  }

  if (hasPrimaryError) throw primaryError;
  return result!;
}
```

- **مصفوفة أعطال الترحيل (`§87`, `R19`):** فشل التحقق/التكرار/الدورة/`transactional: false` → لا يُنفّذ أي SQL؛ تعارض القفل أو البصمة أو الصلاحية → يتوقف فورًا دون تنفيذ المعلّق؛ فشل SQL أو إدراج السجل داخل المعاملة → `ROLLBACK` ذري كامل؛ `COMMIT` يعيد `"ROLLBACK"` أو أمرًا غير متوقع أو `COMMIT_OUTCOME_UNKNOWN` → إيقاف فوري بلا إعادة تشغيل تلقائية وإحالة للمراجعة التشغيلية؛ فشل `pg_advisory_unlock` → تدمير الاتصال (`release(true)`).
- **سياسة التراجع والتوقيت:** ترحيلات أمامية فقط (`Forward-Only`) في `V1`؛ وتُنفّذ في الإنتاج كخطوة نشر صريحة منفصلة، وليس تلقائيًا عند كل إقلاع.

---

## 12. G05.08 — Lifecycle and Resource Management

### 12.1 Lifecycle States

#### Diagram 09 — Lifecycle

```mermaid
stateDiagram-v2
    [*] --> created: createDatabase(input) [No I/O]
    created --> initializing: initialize()
    initializing --> ready: Pool created & SELECT 1 succeeded
    initializing --> failed: Config/Connect failed [Cleanup pool]
    ready --> closing: close(options?)
    closing --> closed: Active leases drained & pool.end() completed
    failed --> [*]
    closed --> [*]
```

- **سلوك وقت الاستيراد (`Import-Time Behavior`):** استيراد `src/infrastructure/database/index.ts` لا يفتح أي اتصال، ولا ينشئ `Pool`، ولا يشغّل ترحيلات، ولا يبدأ مؤقتات.
- **التزامن في دورة الحياة (`F47`):**
  - **`initialize()` المتزامن:** يحتفظ المثيل بوعد تهيئة داخلي وحيد (`initPromise`). الاستدعاءات المتزامنة تنضم لنفس الوعد (يُنشأ `pg.Pool` مرة واحدة فقط). استدعاء `initialize()` في حالة `ready` متكرر الهوية (`Idempotent`). استدعاء `initialize()` بعد `failed` أو `closed` يُرفض بـ `LIFECYCLE_INVALID_STATE` (تتطلب إعادة التهيئة مثيلًا جديدًا).
  - **`close()` أثناء `initialize()`:** يسجّل نية الإغلاق، يمنع نشر حالة `ready`، ينتظر تسوية إنشاء الموارد، ينظّف أي `Pool` أُنشئ، وينتقل إلى `closed`.
  - **`close()` المتزامن والمهلة (`F46`, `F47`):** يحتفظ المثيل بوعد إغلاق داخلي وحيد (`closePromise`) بحيث لا يُستدعى `pool.end()` أكثر من مرة واحدة أبدًا. خيار `timeoutMs` هو مدة انتظار نسبية للمستدعي فقط؛ انتهاؤها يعيد `{ settled: false, activeLeasesRemaining, pendingOperationsRemaining }` ويبقي الحالة `"closing"` دون الادعاء بأن الموارد أُغلقت. استدعاء `close()` على حالة `"created"` ينتقل مباشرةً إلى `"closed"` بـ `{ settled: true, activeLeasesRemaining: 0, pendingOperationsRemaining: 0 }`.
  - **استمرار المعاملات النشطة أثناء `closing` (`§95`):** تُرفض العمليات العليا الجديدة (`query()`, `transaction()`, `migrations`) فور دخول `"closing"`، بينما يُسمح للمعاملات المقبولة مسبقًا بإكمال استعلاماتها الداخلية و`COMMIT`/`ROLLBACK` حتى التسوية الكاملة.

### 12.2 Graceful Shutdown & Resource Ownership Matrix (`F46`, `F47`)

#### Diagram 10 — Graceful Shutdown

```mermaid
sequenceDiagram
    participant Boot as G09 Application Bootstrap
    participant Engine as G08 API Engine
    participant DB as G05 DatabaseLifecycle
    participant Pool as pg.Pool

    Boot->>Engine: Stop HTTP admission & drain active requests
    Engine-->>Boot: Request settlement finished (or timeout reached)
    Boot->>DB: database.close({ timeoutMs? })
    DB->>DB: Transition ready -> closing (Reject new top-level ops; allow active tx continuation)
    DB->>Pool: Wait for pendingOperations & activeLeases -> pool.end() once
    alt Settled within timeoutMs
        Pool-->>DB: All connections closed
        DB->>DB: Transition closing -> closed
        DB-->>Boot: { settled: true, activeLeasesRemaining: 0, pendingOperationsRemaining: 0 }
    else Caller timeoutMs Expired
        DB-->>Boot: { settled: false, activeLeasesRemaining, pendingOperationsRemaining } (State stays closing)
    end
```

| Resource | Owner | Creation | Access | Release | Failure Behavior |
|---|---|---|---|---|---|
| `pg.Pool` | `G05-COMP-04` | `initialize()` | Private to `G05` | `pool.end()` in `close()` / init failure | Log sanitized error & transition to `failed`/`closed` |
| Acquired `PoolClient` | `G05-COMP-04` via `ManagedClientLease` | `acquireClient()` | `G05-COMP-06` & `G05-COMP-07` only | Idempotent `lease.release(destroy?)` in `finally` | `release(true)` destroys broken/tainted client |
| `TransactionExecutor` | `G05-COMP-06` | Inside `transaction()` | Passed to callback only | Permanently invalidated before `release()` | Reuse throws `TX_EXECUTOR_EXPIRED` |
| Migration Advisory Lock | `G05-COMP-07` | `pg_try_advisory_lock` | Dedicated migration client | `pg_advisory_unlock` in `finally` | Unlock failure triggers `lease.release(true)` |

---

## 13. G05.09 — Database Health and Monitoring

- **استراتيجية الفحص والزمن (`F48`):** فحص عند الطلب (`On-Demand`) عبر `checkHealth()` ينفّذ `SELECT 1` فقط عندما تكون الحالة `"ready"`، مع استخدام `Clock.nowEpochMs()` (`G03`) لحساب `checkedAtEpochMs` و`Clock.nowMonotonicMs()` (`G03`) لحساب `latencyMs` (لا يُحسب الزمن المنقضي من ساعة حائطية أبدًا). لا توجد مؤقتات خلفية في `V1`.
- **السلوك في جميع حالات دورة الحياة الستة (`F48`):**
  - `"created"` / `"initializing"` / `"closed"` / `"failed"`: لا يُنفّذ أي SQL، ويعاد `status: "unhealthy"`, `pool: null` (وليس أصفارًا مختلقة), `failureCode: "LIFECYCLE_INVALID_STATE"`.
  - `"closing"`: لا يُنفّذ SQL جديدًا، ويعاد `status: "unhealthy"` مع لقطة `pool` الفعلية إن كان لا يزال قائمًا و`failureCode: "LIFECYCLE_INVALID_STATE"`.
  - `"ready"`: ينفّذ `SELECT 1`؛ عند النجاح `status: "healthy"`، وعند فشل الاستحواذ المؤقت أو المهلة يصنّف بتحفّظ (`"degraded"` فقط إذا أُثبت ضغط الاستحواذ وإلا `"unhealthy"`).
- **العقد الآمن (`DatabaseHealthReport`):** يعرض `status`, `lifecycleState`, `checkedAtEpochMs`, `latencyMs`, `pool: PoolMetricsSnapshot | null`, و`failureCode?` فقط — ولا يعرض أبدًا `connectionUrl` أو تفاصيل خطأ خام.

```typescript
export interface PoolMetricsSnapshot {
  readonly totalCount: number;
  readonly idleCount: number;
  /** Checked-out / non-idle connections (totalCount - idleCount); NOT exact executing SQL count (F48). */
  readonly nonIdleCount: number;
  readonly waitingCount: number;
}

export interface DatabaseHealthReport {
  readonly status: "healthy" | "degraded" | "unhealthy";
  readonly lifecycleState: DatabaseLifecycleState;
  readonly checkedAtEpochMs: number;
  readonly latencyMs: number;
  /** null when no pg.Pool currently exists (created, initializing, closed, failed). */
  readonly pool: PoolMetricsSnapshot | null;
  readonly failureCode?: DatabaseErrorCode;
}
```

---

## 14. G05.10 — Security and Error Handling

### 14.1 Security Model, Permissions & Tenant Boundary

- **منع حقن SQL:** إجباري عبر `Parameterized SQL`؛ لا توجد دالة "تعقيم نص SQL" وهمية.
- **فصل الصلاحيات:** يُوصى في الإنتاج بفصل دور التشغيل التطبيقي (`DML`: `SELECT/INSERT/UPDATE/DELETE` فقط) عن دور الترحيلات (`DDL`)، وعدم استخدام `superuser` في التشغيل التطبيقي.
- **حدود ملكية الموديولات والعزل متعدد المستأجرين (`Tenant Isolation`):** تُقرّ `G05` بصدق أن واجهات TypeScript وحدها لا تمنع SQL غير مصرح به على مستوى PostgreSQL، وأن نموذج تعدد المستأجرين (`Tenant Model` / `RLS`) ما زال غير محسوم معماريًا (`BE Report`) ولذلك لم يُفترض أو يُنفّذ جزئيًا في `G05`.
- **أمان حالة الاتصال (`Connection State Safety`):** يُمنع على المستودعات تغيير `SET ROLE` أو `SET search_path` أو إنشاء جداول مؤقتة على مستوى الجلسة؛ أي تعديل مسموح يجب أن يكون محليًا للمعاملة (`SET LOCAL`).

### 14.2 Secret-Safe Error Contract (`F36`) & Verified PostgreSQL SQLSTATE Mapping

```typescript
export type DatabaseErrorCode =
  | "CONFIG_INVALID"
  | "LIFECYCLE_INVALID_STATE"
  | "CONNECTION_FAILED"
  | "POOL_ACQUISITION_TIMEOUT"
  | "QUERY_FAILED"
  | "CONSTRAINT_VIOLATION"
  | "DEADLOCK_DETECTED"
  | "SERIALIZATION_FAILURE"
  | "QUERY_TIMEOUT_OR_CANCELED"
  | "TX_EXECUTOR_EXPIRED"
  | "TX_ABORTED"
  | "TX_CONCURRENT_OPERATION"
  | "TX_UNSETTLED_OPERATION"
  | "TX_CLEANUP_FAILED"
  | "COMMIT_OUTCOME_UNKNOWN"
  | "MIGRATION_FAILED";

export type TransactionOutcome = "NONE" | "COMMITTED" | "ROLLED_BACK" | "UNKNOWN";

export type DatabaseFailurePhase =
  | "config"
  | "lifecycle"
  | "acquire"
  | "begin"
  | "query"
  | "commit"
  | "rollback"
  | "migration"
  | "health";

export interface DatabaseErrorDetails {
  readonly code: DatabaseErrorCode;
  readonly message: string;
  readonly sqlState?: string;
  readonly constraintName?: string;
  readonly retryable: boolean;
  readonly outcome: TransactionOutcome;
  readonly phase?: DatabaseFailurePhase;
  readonly cleanupFailureCode?: DatabaseErrorCode;
}

/**
 * Public DatabaseError contract (F36, R11, R12): NEVER exposes raw PG/driver errors, raw `cause`,
 * raw SQL, parameter values, credentials, or stack-embedded secrets as public properties.
 */
export class DatabaseError extends Error {
  constructor(details: DatabaseErrorDetails);

  readonly code: DatabaseErrorCode;
  readonly sqlState?: string;
  /** Internal module-visible constraint identifier only; MUST NOT be exposed directly in public HTTP responses. */
  readonly constraintName?: string;
  /** Technical hint only; does NOT authorize automatic retries. */
  readonly retryable: boolean;
  readonly outcome: TransactionOutcome;
  readonly phase?: DatabaseFailurePhase;
  /** Safe classification if secondary rollback/cleanup failed while preserving the primary error. */
  readonly cleanupFailureCode?: DatabaseErrorCode;
}
```

| Verified PostgreSQL SQLSTATE | PostgreSQL Meaning | Mapped `DatabaseErrorCode` | `retryable` Technical Hint |
|---|---|---|---|
| `23505` | `unique_violation` | `CONSTRAINT_VIOLATION` | `false` |
| `23503` | `foreign_key_violation` | `CONSTRAINT_VIOLATION` | `false` |
| `23502` | `not_null_violation` | `CONSTRAINT_VIOLATION` | `false` |
| `23514` | `check_violation` | `CONSTRAINT_VIOLATION` | `false` |
| `40001` | `serialization_failure` | `SERIALIZATION_FAILURE` | `true` *(Caller replay policy required)* |
| `40P01` | `deadlock_detected` | `DEADLOCK_DETECTED` | `true` *(Caller replay policy required)* |
| `57014` | `query_canceled` *(statement canceled — may be `statement_timeout` or explicit cancel, not always timeout)* | `QUERY_TIMEOUT_OR_CANCELED` | `false` |
| `55P03` | `lock_not_available` *(lock unavailable — may be `NOWAIT` or `lock_timeout`)* | `QUERY_TIMEOUT_OR_CANCELED` | `true` *(Caller replay policy required)* |
| `25P02` | `in_failed_sql_transaction` | `TX_ABORTED` | `false` |
| `08000` / `08003` / `08006` | Connection Exception Class | `CONNECTION_FAILED` *(or `COMMIT_OUTCOME_UNKNOWN` during `COMMIT`)* | `false` during `COMMIT` |

#### Diagram 11 — Error Propagation

```mermaid
flowchart LR
    PG["PostgreSQL / pg Driver"] -->|Raw PG Error + SQLSTATE| G05["G05 DatabaseError (Secret-Safe Classification)"]
    G05 -->|Typed Infrastructure Error| Repo["Module Repository (Preserves or Maps Constraint)"]
    Repo -->|Domain Error or Propagated Error| Op["Module Operation"]
    Op -->|Error Result| G08["G08 API Engine Error Handler (Maps to Safe HTTP Response)"]
```

---

## 15. Component Detailed Specifications

1. **`G05-COMP-01` (`database.contracts.ts`):** يعرّف العقود المفصولة: `QueryExecutor`, `TransactionExecutor`, `Database`, `DatabaseLifecycle`, `DatabaseHealthReader`, `MigrationRunner`, `DatabaseInstance` (التي تجمع الواجهات لـ `G09` فقط)، بالإضافة إلى `QueryRow`, `QueryResult`, `QueryExecutionOptions`, `TransactionOptions`, `TransactionIsolationLevel`, `DatabaseLifecycleState`, `DatabaseCloseOptions`, `DatabaseCloseResult`, `PoolMetricsSnapshot`, `DatabaseHealthReport`, `MigrationDefinition`, `MigrationStatusEntry`, `MigrationRunResult`, `DatabaseDependencies`.
2. **`G05-COMP-02` (`database.config.ts`):** دالة `validateDatabaseConfig()` تتحقق من `connectionUrl` وصلاحية `URL` وقيود `ssl` في الإنتاج ونطاقات `poolMax/Min` والمهلات، وتعيد `OperationResult<DatabaseConfig, DatabaseError>` مجمدًا دون تضمين `connectionUrl` في رسائل الخطأ.
3. **`G05-COMP-03` (`database.errors.ts`):** كلاس `DatabaseError` + `isDatabaseError()` + دالة داخلية `classifyPgError()` تطابق رموز SQLSTATE الموثّقة أعلاه وتنقّح أي كلمة مرور أو سلسلة اتصال.
4. **`G05-COMP-04` (`database.pool.ts`):** فئة داخلية `DatabasePoolManager` تغلّف `pg.Pool`، تسجّل `pool.on("error")`, تعيد `ManagedClientLease` بضمان تحرير وحيد (`once-release`), وتوفر `getMetricsSnapshot()` و`endPool()`.
5. **`G05-COMP-05` (`database.query.ts`):** دوال `executePoolQuery` و`executeClientQuery` التي تتحقق من الحالة و`AbortSignal` قبل التنفيذ، وتمرّر مصفوفة معاملات منسوخة (`parameters ? [...parameters] : undefined`)، وتعيد `QueryResult<TRow>` مجمد السطح.
6. **`G05-COMP-06` (`database.transaction.ts`):** دالة `executeTransaction` كما هو موثّق بالكامل في القسم `9.2` (حجز اتصال واحد، `BEGIN`, `hasSqlFailed`, `COMMIT`, `ROLLBACK`, `COMMIT_OUTCOME_UNKNOWN`, `TX_EXECUTOR_EXPIRED`, `release(destroy)`).
7. **`G05-COMP-07` (`database.migrations.ts`):** مصنع داخلي ينفّذ `MigrationRunner`: `validateDefinitions(defs)`, `getStatus(defs)` (للقراءة فقط `F45`), و`runPending(defs)` باستخدام `node:crypto` (`SHA-256` للبصمة الكاملة `F43`) والتحقق من `pg_advisory_unlock` وجدول `erp_infrastructure.schema_migrations` (`F44`) وحصرية الترحيلات المعاملاتية (`F42`).
8. **`G05-COMP-08` (`database.service.ts`):** مصنع `createDatabase(input: DatabaseConfigValidationInput, deps?: DatabaseDependencies): OperationResult<DatabaseInstance, DatabaseError>` يدير آلة حالات الحياة (`created → initializing → ready → closing → closed | failed`)، ويوفّر `checkHealth()`، ويسلّم للموديولات واجهة `Database` فقط دون كشف `initialize`/`close`/`migrations`.

---

## 16. Final Target File Structure

```text
src/
└── infrastructure/
    └── database/
        ├── database.contracts.ts     # G05-COMP-01: Public segregated interfaces & types
        ├── database.config.ts        # G05-COMP-02: DB config schema & validation
        ├── database.errors.ts        # G05-COMP-03: DatabaseError & SQLSTATE classifier
        ├── database.pool.ts          # G05-COMP-04: Internal pg.Pool manager & once-release lease
        ├── database.query.ts         # G05-COMP-05: Parameterized query execution (Internal)
        ├── database.transaction.ts   # G05-COMP-06: Callback transaction engine (Internal)
        ├── database.migrations.ts    # G05-COMP-07: Centralized Migration Runner (Internal)
        ├── database.service.ts       # G05-COMP-08: createDatabase factory, lifecycle & health
        └── index.ts                  # Controlled public entry boundary
```

#### Diagram 12 — Actual Component Dependencies

```mermaid
flowchart TD
    Index["index.ts"] --> Contracts["database.contracts.ts (G05-COMP-01)"]
    Index --> Config["database.config.ts (G05-COMP-02)"]
    Index --> Errors["database.errors.ts (G05-COMP-03)"]
    Index --> Service["database.service.ts (G05-COMP-08)"]

    Service --> Contracts
    Service --> Config
    Service --> Errors
    Service --> Pool["database.pool.ts (G05-COMP-04)"]
    Service --> Query["database.query.ts (G05-COMP-05)"]
    Service --> Tx["database.transaction.ts (G05-COMP-06)"]
    Service --> Mig["database.migrations.ts (G05-COMP-07)"]

    Tx --> Query
    Tx --> Pool
    Tx --> Errors
    Query --> Pool
    Query --> Errors
    Mig --> Pool
    Mig --> Errors
    Pool --> Pg["node-postgres (pg) [Pending Approval]"]
    Contracts --> G03["src/shared/ (G03: Clock, Logger, OperationResult)"]
```

---

## 17. File and Public Export Manifest

| File ID | Exact Path | Responsibility | Public Exports via `index.ts` | Internal/External Deps |
|---|---|---|---|---|
| `G05-F01` | `src/infrastructure/database/database.contracts.ts` | Public interfaces & types | All 7 interfaces + 14 public types | `G03` (`Clock`, `Logger`, `OperationResult`) |
| `G05-F02` | `src/infrastructure/database/database.config.ts` | Config schema & validator | `validateDatabaseConfig`, `DatabaseConfig`, `DatabaseTlsConfig`, `DatabaseConnectionBoundaryInput`, `DatabaseRuntimeOptions`, `DatabaseConfigValidationInput` | `G05-F01`, `G05-F03`, `G03` |
| `G05-F03` | `src/infrastructure/database/database.errors.ts` | Error class & SQLSTATE map | `DatabaseError`, `isDatabaseError`, `DatabaseErrorCode`, `TransactionOutcome` | `G03` (`normalizeUnknownError`) |
| `G05-F04` | `src/infrastructure/database/database.pool.ts` | `pg.Pool` owner & lease | None (Private) | `pg`, `G05-F01/02/03` |
| `G05-F05` | `src/infrastructure/database/database.query.ts` | Query executor | None (Private) | `G05-F01/03/04` |
| `G05-F06` | `src/infrastructure/database/database.transaction.ts` | Transaction engine | None (Private) | `G05-F01/03/04/05` |
| `G05-F07` | `src/infrastructure/database/database.migrations.ts` | Migration runner | None (Private; exposed via `DatabaseInstance.migrations`) | `node:crypto`, `G05-F01/03/04` |
| `G05-F08` | `src/infrastructure/database/database.service.ts` | Factory, lifecycle & health | `createDatabase` | `G05-F01`–`07`, `G03` |
| `G05-F09` | `src/infrastructure/database/index.ts` | Controlled barrel entry | Public API only (no `pg.Pool` or `PoolClient`) | `G05-F01/02/03/08` |

---

## 18. G05.11 — Integration and Public Contracts

### 18.1 Segregated Public Interfaces (`7` Interfaces)

```typescript
export type DatabaseLifecycleState =
  | "created"
  | "initializing"
  | "ready"
  | "closing"
  | "closed"
  | "failed";

export interface DatabaseCloseOptions {
  /** Relative caller wait duration in milliseconds (limits caller wait only; does not force-kill SQL) (F46). */
  readonly timeoutMs?: number;
}

export interface DatabaseCloseResult {
  readonly settled: boolean;
  readonly activeLeasesRemaining: number;
  /** Admitted operations still awaiting pool acquisition or completion (F47). */
  readonly pendingOperationsRemaining: number;
}

export interface DatabaseLifecycle {
  readonly state: DatabaseLifecycleState;
  initialize(): Promise<void>;
  close(options?: DatabaseCloseOptions): Promise<DatabaseCloseResult>;
}

export interface DatabaseHealthReader {
  checkHealth(): Promise<DatabaseHealthReport>;
}

export interface MigrationStatusEntry {
  readonly moduleId: string;
  readonly migrationId: string;
  readonly status: "applied" | "pending";
  readonly appliedAt?: Date;
}

export interface MigrationRunResult {
  readonly appliedCount: number;
  readonly skippedCount: number;
  readonly appliedKeys: readonly string[];
}

export interface MigrationRunner {
  validateDefinitions(definitions: readonly MigrationDefinition[]): OperationResult<void, DatabaseError>;
  getStatus(definitions: readonly MigrationDefinition[]): Promise<readonly MigrationStatusEntry[]>;
  runPending(definitions: readonly MigrationDefinition[]): Promise<MigrationRunResult>;
}

/**
 * Full handle owned ONLY by Application Bootstrap (G09).
 * Modules receive ONLY `instance.database` (QueryExecutor / Database).
 */
export interface DatabaseInstance {
  readonly database: Database;
  readonly lifecycle: DatabaseLifecycle;
  readonly health: DatabaseHealthReader;
  readonly migrations: MigrationRunner;
}
```

### 18.2 Illustrative Repository & Transaction Usage (Generic Non-Business Example)

```typescript
// Illustrative module-owned repository (receives QueryExecutor — works standalone or inside a transaction)
export interface ExampleRecordRow extends QueryRow {
  readonly id: string;
  readonly label: string;
}

export async function findExampleRecordById(
  executor: QueryExecutor,
  id: string
): Promise<ExampleRecordRow | null> {
  const result = await executor.query<ExampleRecordRow>(
    "SELECT id, label FROM example_records WHERE id = $1;",
    [id],
    { operationName: "example.repo.findById" }
  );
  return result.rows[0] ?? null;
}

// Illustrative business operation coordinating two repository writes atomically in one transaction
export async function executeAtomicTwoStepOperation(
  db: Database,
  recordId: string,
  newLabel: string
): Promise<void> {
  await db.transaction(
    async (tx) => {
      await tx.query(
        "UPDATE example_records SET label = $1 WHERE id = $2;",
        [newLabel, recordId],
        { operationName: "example.op.updateLabel" }
      );
      await tx.query(
        "INSERT INTO example_audit_entries (record_id, action) VALUES ($1, $2);",
        [recordId, "LABEL_UPDATED"],
        { operationName: "example.op.insertAudit" }
      );
    },
    { isolationLevel: "READ COMMITTED", operationName: "example.op.atomicUpdate" }
  );
}
```

### 18.3 Cross-Group Integration Summary

| Group | Integration Boundary | Ownership Rule |
|---|---|---|
| **G03** | `Clock`, `Logger`, `OperationResult`, `isNonEmptyString`, `normalizeUnknownError` | Conditional on `G03` approval. |
| **G04** | `G09` passes `getDatabaseConfigInput(config)` structurally as `DatabaseConnectionBoundaryInput`. | `G05` does NOT import `src/core/config/`. |
| **G06** | Modules consume `Database` / `QueryExecutor` / `TransactionExecutor` only. | Mandatory constraints: repositories receive `QueryExecutor`; operations own tx boundaries & propagate `TransactionExecutor` explicitly (no nested physical tx, no parallel tx queries, no detached tx work, no `BEGIN`/`COMMIT`/`ROLLBACK`/session mutations in repos); migrations must match `G05` (`transactional !== false`). |
| **G07** | `Module Manager` collects module `MigrationDefinition[]` and checks DB readiness via `G09`. | `G07` does NOT own the pool; module availability state remains separate from `erp_infrastructure.schema_migrations` history; authorized cross-module capabilities propagate `TransactionExecutor` explicitly. |
| **G08** | `API Engine` maps `DatabaseError` to safe HTTP responses and reads `DatabaseHealthReader`. | HTTP cancellation does NOT prove DB cancellation; response delivery does NOT prove tx outcome; execution permits stay tied to real settlement; `COMMIT_OUTCOME_UNKNOWN` is never treated as rollback or auto-retried; `DatabaseError` is not an HTTP contract. |
| **G09** | `Bootstrap` calls `createDatabase()`, `initialize()`, distributes `database`, and calls `close({ timeoutMs })` on shutdown. | `G09` delivers `G04` connection input + runtime options, coordinates concurrent init/shutdown & migration timing, respects `settled`/`pendingOperationsRemaining` without assuming timeout equals cleanup. |

---

## 19. G05.12 — Testing and Acceptance

> **تنويه مهم:** جميع الاختبارات أدناه هي **مواصفات اختبار جاهزة للتنفيذ المستقبلي (`Not Executed`)**؛ لم يُشغّل أي كود أو قاعدة بيانات PostgreSQL فعلية أثناء مرحلة التصميم `G05`. تتطلب اختبارات التكامل والتزامن والترحيلات بيئة **PostgreSQL اختبارية حقيقية معزولة** (مثل قاعدة اختبار محلية أو Docker Compose عند اعتماده) بدون أي بيانات إنتاجية.

### Concrete Test Catalog (`30` Concrete Test Specifications)

| Test ID | Component | Scenario | Input / Setup | Expected Result | Expected State / Cleanup | Test Level |
|---|---|---|---|---|---|---|
| `TC-DB-CFG-01` | `G05-COMP-02` | Valid config with dev defaults | Valid `postgres://` URL, `environment: "development"` | `ok: true`, frozen `DatabaseConfig` with dev defaults | Stateless | Unit |
| `TC-DB-CFG-02` | `G05-COMP-02` | Production rejects `rejectUnauthorized: false` | `environment: "production"`, `sslEnabled: true`, `tlsRejectUnauthorized: false` | `ok: false`, `DatabaseError("CONFIG_INVALID")` | No pool created | Unit |
| `TC-DB-CFG-03` | `G05-COMP-02` | Invalid URL redacts secret | `connectionUrl: "http://user:secret_pw@host/db"` | `ok: false`, error message MUST NOT contain `"secret_pw"` | Stateless | Unit |
| `TC-DB-CFG-04` | `G05-COMP-02` | `lockTimeoutMs > statementTimeoutMs` | `lockTimeoutMs: 20000`, `statementTimeoutMs: 5000` | `ok: false`, `DatabaseError("CONFIG_INVALID")` | Stateless | Unit |
| `TC-DB-POOL-01` | `G05-COMP-04` | Initialization verifies real connectivity | Unreachable PostgreSQL host | `initialize()` rejects `CONNECTION_FAILED` | Partial pool ended; state === `"failed"` | Integration |
| `TC-DB-POOL-02` | `G05-COMP-04` | Pool saturation & acquisition timeout | `poolMax: 1`, `connectionTimeoutMs: 500`, hold 1 tx, start 2nd | 2nd rejects `POOL_ACQUISITION_TIMEOUT` | 1st tx unaffected; metrics accurate | Integration |
| `TC-DB-POOL-03` | `G05-COMP-04` | Idempotent once-release prevents double release | Call `lease.release()` twice | Underlying `client.release()` called exactly once | Active lease count returns to `0` | Unit |
| `TC-DB-POOL-04` | `G05-COMP-04` | Idle client error does not crash process | Emit `error` event on idle `pg.Pool` | Handled by registered listener; logged safely | Process stays alive | Unit |
| `TC-DB-QRY-01` | `G05-COMP-05` | Parameterized `SELECT` & empty result | `SELECT $1::text AS v` and `WHERE 1 = 0` | Returns typed `rows`, `rowCount`, `command` | Connection returned to pool | Integration |
| `TC-DB-QRY-02` | `G05-COMP-05` | `BIGINT` & `NUMERIC` precision preserved | `SELECT 9007199254740993::bigint, 12345.6789::numeric` | Returned as exact strings without float rounding | Connection returned | Integration |
| `TC-DB-QRY-03` | `G05-COMP-05` | Pre-aborted `AbortSignal` | Already-aborted `signal` passed to `query()` | Rejects `QUERY_TIMEOUT_OR_CANCELED` immediately | Zero DB round-trips | Unit |
| `TC-DB-QRY-04` | `G05-COMP-05` | PostgreSQL `statement_timeout` enforced | `statementTimeoutMs: 200`, `SELECT pg_sleep(2)` | Rejects `QUERY_TIMEOUT_OR_CANCELED` (`sqlState: "57014"`) | Connection cleaned up safely | Integration |
| `TC-DB-TX-01` | `G05-COMP-06` | Successful multi-statement atomic commit | 2 `INSERT`s inside `db.transaction()` | Both rows visible after commit; result returned post-`COMMIT` | `release(false)` once; `tx` expired | Integration |
| `TC-DB-TX-02` | `G05-COMP-06` | Callback throws business error | 1 `INSERT` then `throw new Error("business")` | `ROLLBACK` executed; 0 rows persisted; original error propagated | `release(false)` once | Integration |
| `TC-DB-TX-03` | `G05-COMP-06` | Swallowed SQL error inside callback | `tx.query()` fails (`23505`), callback catches & returns `"ok"` | Infrastructure forces `ROLLBACK` and rejects `TX_ABORTED` | 0 rows persisted; `release(false)` | Integration |
| `TC-DB-TX-04` | `G05-COMP-06` | Reuse expired `TransactionExecutor` | Capture `tx`, call `tx.query()` after `transaction()` resolves | Rejects `TX_EXECUTOR_EXPIRED` | Pool untouched | Unit |
| `TC-DB-TX-05` | `G05-COMP-06` | Failure before `BEGIN` | Invalid `isolationLevel` or `BEGIN` error | Callback NEVER invoked; error propagated | Client destroyed (`release(true)`) if acquired | Unit |
| `TC-DB-TX-06` | `G05-COMP-06` | Rollback failure preserves primary classification (`F33`, `F36`, `R11`, `R12`) | (a) `DatabaseError` + failed `ROLLBACK`; (b) Business error + failed `ROLLBACK` | (a) New immutable `DatabaseError` via `attachDatabaseCleanupFailure` with `cleanupFailureCode`, `outcome: "NONE"`; (b) `DatabaseError("TX_CLEANUP_FAILED", outcome: "NONE", retryable: false)` | Client destroyed (`release(true)`); zero raw error exposure | Unit |
| `TC-DB-TX-13` | `G05-COMP-06` | Dropped early-rejected promises (`R13`) | Fire-and-forget `tx.query()` when expired, canceled, or concurrent | Internally observed via `rejectObserved` (no `UnhandledPromiseRejection`); caller awaiting still receives rejection; tx invalidated | Pending ops `0` | Unit |
| `TC-DB-TX-14` | `G05-COMP-06` | Confirmed `COMMIT` followed by client release failure (`R17`) | `COMMIT` returns `"COMMIT"`, then `lease.release()` reports `unresolved: true` | Throws `DatabaseError("TX_CLEANUP_FAILED", outcome: "COMMITTED", retryable: false)`; `decrementPendingOps()` runs once; shutdown cannot report `settled: true` while unresolved | Unresolved lease tracked | Unit |
| `TC-DB-MIG-09` | `G05-COMP-07` | Migration authoring policy vs quoted `"COMMIT"` (`R19`) | (a) SQL literal `INSERT ... VALUES ('COMMIT')` & comment `-- ROLLBACK`; (b) Unsupported nontransactional DDL inside tx | (a) Succeeds normally without false-positive rejection; (b) PostgreSQL rejects inside tx, rolls back cleanly, history NOT recorded | Lock released; client clean | Integration |
| `TC-DB-MIG-10` | `G05-COMP-07` | `getStatus()` cleanup on error & fingerprint mismatch (`R20`) | `getStatus()` fails with `42501` permission error or checksum mismatch, and when `lease.release()` fails | Client released via nested `try/finally` and `decrementPendingOps()` runs exactly once; cleanup failure attaches `cleanupFailureCode` without masking primary error | Pending ops `0`; zero leaked clients | Unit |
| `TC-DB-TX-07` | `G05-COMP-06` | Connection drop during `COMMIT` | Mock socket reset (`08006`) during `COMMIT` | Rejects `COMMIT_OUTCOME_UNKNOWN`, `outcome: "UNKNOWN"`, `retryable: false` | Client destroyed (`release(true)`) | Unit |
| `TC-DB-TX-08` | `G05-COMP-06` | Concurrent overlapping query inside tx (`F30`) | Start 2 overlapping `tx.query()` calls without awaiting 1st | 2nd rejects `TX_CONCURRENT_OPERATION`; 1st settles; tx rolled back, NOT committed | `release(false)` once | Integration |
| `TC-DB-TX-09` | `G05-COMP-06` | Callback returns while SQL still outstanding (`F30`) | Fire `tx.query()` without `await` and return `"done"` | Admission closes, query settles (no unhandled rejection), tx rolled back, rejects `TX_UNSETTLED_OPERATION` | 0 rows persisted; `release(false)` | Integration |
| `TC-DB-TX-10` | `G05-COMP-06` | Cancellation after acquisition before `BEGIN` (`F31`) | Abort `signal` right after `acquireClient()` resolves | Callback NOT invoked; `BEGIN` NOT sent; rejects `QUERY_TIMEOUT_OR_CANCELED` | Unused client released (`release(false)`) | Unit |
| `TC-DB-TX-11` | `G05-COMP-06` | `COMMIT` command returns `"ROLLBACK"` (`F34`) | Mock `client.query("COMMIT")` resolving with `{ command: "ROLLBACK" }` | Does NOT return success; rejects `TX_ABORTED` (`outcome: "ROLLED_BACK"`) | `release(false)` once | Unit |
| `TC-DB-TX-12` | `G05-COMP-06` | Unexpected `COMMIT` command result (`F34`) | Mock `client.query("COMMIT")` resolving with `{ command: "UNKNOWN_CMD" }` | Rejects `COMMIT_OUTCOME_UNKNOWN` (`outcome: "UNKNOWN"`, `retryable: false`) | Client destroyed (`release(true)`) | Unit |
| `TC-DB-CFG-05` | `G05-COMP-02` | Staging disables TLS (`F37`) | `environment: "staging"`, `sslEnabled: false` | `ok: false`, `DatabaseError("CONFIG_INVALID")` | No pool created | Unit |
| `TC-DB-CFG-06` | `G05-COMP-02` | Conflicting URL `sslmode` param (`F38`) | `connectionUrl: "postgresql://u:p@h:5432/db?sslmode=disable"` | `ok: false`, `DatabaseError("CONFIG_INVALID")` (secret redacted) | No pool created | Unit |
| `TC-DB-QRY-05` | `G05-COMP-05` | Standalone cancel after acquire (`F32`) & multi-result array (`F40`) | Abort after acquire; or mocked `client.query` returning `Array` | Canceled without sending SQL / rejects `QUERY_FAILED` on array result | Client released/destroyed; pending ops `0` | Unit |
| `TC-DB-MIG-05` | `G05-COMP-07` | Nontransactional migration rejected (`F42`) | `MigrationDefinition` with `transactional: false` | Rejected in `validateDefinitions()` / `runPending()` before any SQL runs | Zero SQL executed; no lock leaked | Unit |
| `TC-DB-MIG-06` | `G05-COMP-07` | Fingerprint covers deps & CRLF/LF (`F43`) | Change `dependsOn` with same SQL; compare `\r\n` vs `\n` | Changed `dependsOn` → mismatch (`MIGRATION_FAILED`); CRLF===LF → identical fingerprint | No re-application | Unit |
| `TC-DB-MIG-07` | `G05-COMP-07` | Qualified history & read-only `getStatus()` (`F44`, `F45`) | Missing `erp_infrastructure.schema_migrations` (`42P01`) vs `42501` permission error | `42P01` → all valid defs `"pending"` (no table created); `42501` → throws `DatabaseError` | Read-only; client released | Integration |
| `TC-DB-MIG-08` | `G05-COMP-07` | Advisory unlock returns `false` or throws (`§85`) | Mock `pg_advisory_unlock` returning `false` or rejecting | Client MUST be destroyed (`release(true)`), never returned locked to pool | No locked client in pool | Unit |
| `TC-DB-LFC-01` | `G05-COMP-08` | Concurrent `initialize()` & `close()` during `initialize()` (`F47`) | 2 parallel `initialize()` calls; or `close()` called mid-`initialize()` | Pool created once; `close()` during init prevents `ready` and cleans up partial pool | Final state `"ready"` or `"closed"` | Unit |
| `TC-DB-LFC-02` | `G05-COMP-08` | Concurrent `close()` with timeout & active tx continuation (`F46`, `F47`) | Active tx running; call `close({ timeoutMs: 50 })`, then let tx finish | 1st `close()` returns `{ settled: false, activeLeasesRemaining: 1, ... }` in `"closing"`; active tx finishes & commits; `pool.end()` called once; state becomes `"closed"` | Zero leaked connections | Integration |
| `TC-DB-HLT-02` | `G05-COMP-08` | Health before pool creation (`F48`) | Call `checkHealth()` in `"created"` and `"failed"` states | Returns `status: "unhealthy"`, `pool: null`, `failureCode: "LIFECYCLE_INVALID_STATE"` | Zero SQL executed | Unit |
| `TC-DB-CON-01` | `G05-COMP-06` | Concurrent duplicate `UNIQUE` insert | 2 parallel transactions inserting same unique key | 1 commits, 1 rejects `CONSTRAINT_VIOLATION` (`sqlState: "23505"`) | Exactly 1 row persisted | Integration |
| `TC-DB-CON-02` | `G05-COMP-06` | Deadlock classification (`40P01`) | 2 transactions locking rows A→B and B→A | Victim rejects `DEADLOCK_DETECTED` (`sqlState: "40P01"`, `retryable: true`) | Victim rolled back; survivor commits | Integration |
| `TC-DB-CON-03` | `G05-COMP-06` | Serializable conflict (`40001`) | 2 `SERIALIZABLE` write-skew transactions | One rejects `SERIALIZATION_FAILURE` (`sqlState: "40001"`, `retryable: true`) | Rolled back cleanly | Integration |
| `TC-DB-MIG-01` | `G05-COMP-07` | Ordered initial run & idempotent re-run | 2 ordered module migrations run twice | Run 1: `appliedCount: 2`; Run 2: `appliedCount: 0, skippedCount: 2` | History table has 2 rows; lock released | Integration |
| `TC-DB-MIG-02` | `G05-COMP-07` | Checksum mismatch aborts safely | Modify SQL of already-applied migration and re-run | Rejects `MIGRATION_FAILED` (checksum mismatch) | Pending migrations NOT applied; lock released | Integration |
| `TC-DB-MIG-03` | `G05-COMP-07` | Transactional migration failure rolls back atomically | Valid DDL + invalid SQL in one transactional migration | Rejects `MIGRATION_FAILED`; neither DDL nor history row committed | History table clean; lock released | Integration |
| `TC-DB-MIG-04` | `G05-COMP-07` | Concurrent runner blocked by advisory lock | Hold advisory lock on Client A, run `runPending` on Client B | Client B rejects `MIGRATION_FAILED` (concurrent lock) | No duplicate execution; Client B released | Integration |
| `TC-DB-HLT-01` | `G05-COMP-08` | Health check when ready vs closed | Call `checkHealth()` in `ready`, then after `close()` | `status: "healthy"` with `latencyMs`, then `status: "unhealthy"` (`LIFECYCLE_INVALID_STATE`) | No secrets in report | Integration |
| `TC-DB-SHD-01` | `G05-COMP-08` | Graceful shutdown & idempotent repeated `close()` | Call `close()` during idle, then call `close()` again | Both return `{ settled: true, activeLeasesRemaining: 0 }`; subsequent queries reject | State === `"closed"`; `pool.end()` once | Integration |
| `TC-DB-SEC-01` | `G05-COMP-05` | SQL injection payload bound as parameter | `id = "' OR '1'='1'; DROP TABLE x; --"` passed via `$1` | Treated strictly as literal string; no table dropped | Zero unintended side effects | Integration |
| `TC-DB-ARC-01` | All `G05` | Static architecture & import-time check | Inspect imports of `src/infrastructure/database/**` + import `index.ts` | Zero imports from `modules/`, `core/`, `express`, or ORMs; zero import-time connections | State remains `"created"` until `initialize()` | Architecture |

---

## 20. Implementation Readiness

| Component | Target File | Contracts & Algo Complete | Tests Specified | Blockers | Readiness Status |
|---|---|---|---|---|---|
| `G05-COMP-01` | `database.contracts.ts` | Yes | Yes | `G03` approval (`Clock`, `Logger`, `OperationResult`) | **Conditional on G03** |
| `G05-COMP-02` | `database.config.ts` | Yes | Yes | `G03` approval | **Conditional on G03** |
| `G05-COMP-03` | `database.errors.ts` | Yes | Yes | `G03` approval (`normalizeUnknownError`) | **Conditional on G03** |
| `G05-COMP-04` | `database.pool.ts` | Yes | Yes | Owner approval of `node-postgres (pg)` (`G01-TECH-05`) | **Conditional on `pg` Approval** |
| `G05-COMP-05` | `database.query.ts` | Yes | Yes | `G05-COMP-04` | **Ready After Dependencies** |
| `G05-COMP-06` | `database.transaction.ts` | Yes | Yes | `G05-COMP-04`, `G05-COMP-05` | **Ready After Dependencies** |
| `G05-COMP-07` | `database.migrations.ts` | Yes | Yes | `G05-COMP-04` | **Ready After Dependencies** |
| `G05-COMP-08` | `database.service.ts` | Yes | Yes | Above components + `G05` owner approval | **Ready After Approval** |

---

## 21. AI Coding Agent Handoff

| Handoff Item | Specification |
|---|---|
| **Authoritative Design Document** | `docs/technical-design/G05_Backend_Database_Infrastructure.md` |
| **References** | `Final_Backend_Architecture_Report_Updated.md` (§5.4, §6), `G01` (`G01-TECH-04/05`, `G01-DATA-02/03`, `G01-SEC-05`), `G02`, `G03`, `G04` |
| **Target Directory & Files (`9`)** | `src/infrastructure/database/{database.contracts.ts, database.config.ts, database.errors.ts, database.pool.ts, database.query.ts, database.transaction.ts, database.migrations.ts, database.service.ts, index.ts}` |
| **Suggested Implementation Sequence** | 1. `database.contracts.ts` → 2. `database.errors.ts` → 3. `database.config.ts` → 4. `database.pool.ts` → 5. `database.query.ts` → 6. `database.transaction.ts` → 7. `database.migrations.ts` → 8. `database.service.ts` → 9. `index.ts` → 10. Unit, PostgreSQL Integration, Concurrency, Migration & Architecture Tests (`30` tests) |
| **Fixed Design Decisions** | Segregated contracts, `connectionUrl`-only config + strict URL/TLS authority (`F37`/`F38`), `pg.Pool` private ownership, controlled standalone acquisition (`F32`), sequential callback `transaction()` (`F30`/`F31`/`F33`/`F34`), secret-safe `DatabaseError` (`F36`), `erp_infrastructure.schema_migrations` DDL + transactional-only `V1` + Fingerprint v1 + verified advisory unlock (`F42`–`F45`), concurrent lifecycle & `pool: null` health (`F46`–`F48`), zero import-time I/O. |
| **Local Implementation Freedom** | Private helper decomposition, internal variable naming, SQL string formatting, internal logging context keys (secret-safe). |
| **Prohibited Responsibilities** | No ORM, no query builder, no generic CRUD repo, no business SQL, no `src/modules/` or `src/core/` imports, no `Express`, no automatic transaction retries, no background health timers. |

---

## 22. Engineering Decision Register

| Decision ID | Selected Decision | Rationale | Alternatives | Impact | Status |
|---|---|---|---|---|---|
| `G05-DEC-01` | Propose `node-postgres (pg)` encapsulated behind `G05` | أكثر مشغّل PostgreSQL استقرارًا لـ Raw SQL ويدعم `Pool`, `PoolClient`, `SQLSTATE`, و`statement_timeout`. | `postgres.js`, direct driver leakage | يعزل الموديولات عن تفاصيل الـ Driver. | `Proposed (Pending Owner Approval)` |
| `G05-DEC-02` | `connectionUrl` as single connection format + `ssl`/`schema` | يمنع تعارض مصادر الاتصال ويتطابق مع `G04` (`DATABASE_URL`). | Dual URL + host/port/user/pass merge | إعدادات اتصال حتمية وبسيطة. | `Proposed` |
| `G05-DEC-03` | Single application-owned private `pg.Pool` | يمنع تضخم الاتصالات ويحمي موارد PostgreSQL. | Pool per module/request | استهلاك اتصالات مضبوط وقابل للقياس. | `Proposed` |
| `G05-DEC-04` | Normalized `QueryResult<TRow>` preserving `rowCount: number \| null` | يعزل المستهلك عن `pg.QueryResult` دون تحريف دلالة `rowCount`. | Expose raw `pg.QueryResult` | استقلال معماري نظيف. | `Proposed` |
| `G05-DEC-05` | Callback-based `database.transaction(op, opts)` | يضمن تحرير الاتصال مرة واحدة وإبطال المنفّذ تلقائيًا. | Manual `begin/commit/rollback` handle | يمنع تسريب الاتصالات في المسارات الاستثنائية. | `Proposed` |
| `G05-DEC-06` | `hasSqlFailed` guard + explicit `COMMIT_OUTCOME_UNKNOWN` | يمنع الإبلاغ الكاذب بنجاح معاملة مرفوضة (`25P02`) أو تراجع غير مؤكد عند سقوط الاتصال. | Blind `COMMIT` / assume rollback on error | سلامة عالية للبيانات المالية والتشغيلية. | `Proposed` |
| `G05-DEC-07` | Pass existing `TransactionExecutor` (no physical nested tx; Savepoints deferred) | أبسط وأوضح نموذج لمعاملات `V1`. | Speculative savepoint abstraction | يمنع وهم المعاملات المتداخلة على اتصالات منفصلة. | `Proposed` |
| `G05-DEC-08` | No automatic transaction retries in `G05` | إعادة المحاولة الآمنة تتطلب معرفة أمان إعادة التشغيل والآثار الجانبية لدى الموديول. | Implicit retry loop on `40001`/`40P01` | يمنع تكرار الآثار الجانبية أو إعادة `COMMIT_OUTCOME_UNKNOWN`. | `Proposed` |
| `G05-DEC-09` | Default `READ COMMITTED`, opt-in `REPEATABLE READ` / `SERIALIZABLE` | يتوازن بين الأداء والسلامة ويحفظ قرار العزل للموديول. | Global `SERIALIZABLE` everywhere | مرونة للعمليات المالية دون إبطاء القراءات العادية. | `Proposed` |
| `G05-DEC-10` | Server-side `statement_timeout` + `lock_timeout`; no fake `Promise.race` cancel | يحمي اتصال `PoolClient` من التلف ويضمن إنهاءً حقيقيًا على PostgreSQL. | `Promise.race` timeout releasing client | يمنع فساد بروتوكول الاتصال. | `Proposed` |
| `G05-DEC-11` | Centralized `MigrationRunner` receiving `MigrationDefinition[]` from `G09`/`G07` | يحافظ على اتجاه الاعتماديات (`infrastructure ↛ modules`) وملكية الموديولات للـ SQL. | Direct fs scanning of `src/modules/` inside `G05` | عزل معماري تام. | `Proposed` |
| `G05-DEC-12` | `erp_infrastructure.schema_migrations` + Fingerprint v1 (`SHA-256`) + Verified Advisory Lock + Transactional-Only Forward-Only (`F42`–`F45`) | يضمن استقلالية المخطط عن `search_path` وسلامة البصمة والتشغيل المتزامن والذرية الكاملة في `V1`. | Unqualified table / non-tx DDL / third-party framework | صفر اعتماديات إضافية وذرية مضمونة. | `Proposed` |
| `G05-DEC-13` | On-demand `checkHealth()` (`SELECT 1`); no background loops | يقلل التعقيد ويمنع المؤقتات المنسية عند الإغلاق. | Background polling timer | دورة حياة نظيفة وحتمية. | `Proposed` |
| `G05-DEC-14` | Segregated public interfaces (`Database` vs `DatabaseInstance`) | يمنع الموديولات من استدعاء `close()` أو `migrations.runPending()`. | Single monolithic interface | مبدأ أقل امتياز معماريًا. | `Proposed` |

---

## 23. Pending and Deferred Decisions

| Item | Owner / Group | Classification |
|---|---|---|
| Owner approval of `G05` design | Project Owner | `Implementation Blocker` |
| Owner approval of `node-postgres (pg)` (`G01-TECH-05`) | Project Owner (`G01`) | `Implementation Blocker` |
| Owner approval of `G03` (`Clock`, `Logger`, `OperationResult`) & `G04` (`DatabaseConfigInput`) | Project Owner (`G03`/`G04`) | `Conditional Dependency` |
| Business schemas, tables, indexes, operation isolation & locking policies | `G06` & Business Modules | `Nonblocking Future Integration` |
| Cross-module transaction binding & module manifest migration collection | `G06` & `G07` | `Nonblocking Future Integration` |
| HTTP cancellation/settlement coordination & durable `Idempotency` schema | `G08` | `Nonblocking Future Integration` |
| Complete startup/shutdown orchestration & migration execution timing in CLI/boot | `G09` | `Nonblocking Future Integration` |
| Production `poolMax`, `statementTimeoutMs`, `lockTimeoutMs`, DB roles, TLS certs, backups & tenant isolation (`RLS`) | Deployment & Approved Tenant Architecture | `Deployment-Specific Decision` |

---

## 24. Architecture Compatibility Review

| Architectural Rule (`Final_Backend_Architecture_Report_Updated.md`) | G05 Alignment | Status |
|---|---|---|
| PostgreSQL + Raw SQL + No ORM (`§2 #7`, `§6`) | مُطبّق بالكامل دون أي ORM أو Query Builder. | `Aligned` |
| `src/infrastructure/database/` location (`§3 L76`) | جميع الملفات الـ `9` داخل `src/infrastructure/database/`. | `Aligned` |
| Module-owned SQL, data, repos & migrations (`§5.4`, `§6`) | `G05` تقنية بالكامل؛ لا SQL تجاري ولا استيراد من `modules/`. | `Aligned` |
| Single connection per transaction & honest commit/disconnect semantics (`§6 L240–L251`) | محقّق عبر `ManagedClientLease` و`COMMIT_OUTCOME_UNKNOWN`. | `Aligned` |
| Dependency direction (`§3.2 L106–L110`) | `G05 → G03` فقط؛ `G09` يمرّر `DatabaseConfigInput` وقت التشغيل. | `Aligned` |
| Resolution of `BE-PD-03` pending items (`§14 #3`, `§19`) | عقود API، تجمّع الاتصالات، `Migration Runner` (`BE-C079`)، والعزل مصممة بالكامل. | `Aligned` |

---

## 25. Final Compliance Checklist

- [x] تغطية جميع المحاور الاثني عشر (`G05.01` – `G05.12`) والهيكل الكامل المكوّن من `26` قسمًا.
- [x] تضمين جميع المخططات الهندسية الاثني عشر (`Diagram 01` – `Diagram 12`) بصيغة Mermaid متطابقة مع المكونات والملفات.
- [x] الحفاظ على `PostgreSQL`, `Raw SQL`, وغياب الـ `ORM` وغياب أي افتراضات أعمال.
- [x] توثيق ملكية الإعدادات وفصلها عن `G04` وعقد `DatabaseConfig` الكامل (`10` حقول) بدون اختراع سعة إنتاجية.
- [x] توثيق ملكية الـ Pool، الاستحواذ، التحرير مرة واحدة (`once-release`)، التعامل مع الأعطال والتشبّع.
- [x] توثيق عقود `QueryExecutor`, `QueryResult`, `TransactionExecutor`, `Database` وخوارزمية المعاملة الكاملة بما فيها `hasSqlFailed`, فشل `ROLLBACK`, و`COMMIT_OUTCOME_UNKNOWN`.
- [x] توثيق مشغّل الترحيلات المركزي (`BE-C079`) بجدول `erp_infrastructure.schema_migrations`, `SHA-256`, و`Advisory Lock` مع حفظ ملكية الترحيلات للموديولات.
- [x] توثيق دورة الحياة، الإغلاق التدريجي، فحص الصحة عند الطلب، وتصنيف أخطاء SQLSTATE الموثّقة.
- [x] توثيق `30` حالة اختبار ملموسة (وحدة، تكامل PostgreSQL حقيقي، تزامن، ترحيلات، أمان، ومعمارية) دون ادعاء تنفيذها.
- [x] عدم إنشاء أي كود إنتاجي أو `package.json` أو ملفات Docker وعدم تعديل `G01`–`G04` أو المراجع المعمارية.

---

## 26. Group Status and Next Step

- **Final Group Status:** `G05 — Backend Database Infrastructure — Technical Design Completed — Pending Owner Review`
- **Implementation Status:** `Not Implemented` *(بانتظار مراجعة واعتماد صاحب المشروع واعتماد `node-postgres (pg)` و`G03`)*.
- **Next Proposed Group:** `G06 — Standard Backend Module Architecture` *(لم يبدأ تلقائيًا — يبدأ فقط عند توجيه صاحب المشروع)*.
