# BE-C039 — Policy Resolver

## 01. Identification

| Field | Value |
|---|---|
| Component ID | BE-C039 |
| Architectural Functional ID | SH-27 |
| Component Name | Policy Resolver |
| Group ID | BE-G016 |
| Group Name | Configuration & Policy |
| System | Backend |
| Parent System | Backend API Engine |
| Current Stage | Stage 03 |
| Analysis Status | Analysis Draft Completed |

## 02. Classification

| Field | Value |
|---|---|
| Component Type | Functional Component |
| Architecture Status | Approved |
| Architecture Path | `src/infrastructure/api-engine/shared/policy/policy.resolver.ts` |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |
| Architecture Scope | V1 Active Architecture Scope |

## 03. Architecture References

- **Architecture Section:** §7.3, §7.6 Shared Services, §8, §14 #1 & #5, §16.1, §16.4, §16.5, §16.6, §20.2, §20.5, §21, §22.3 (`SH-27`)
- **Source Reference:** `Final_Backend_Architecture_Report_Updated.md` — §7.3 L306; §7.6 L348; §8 L362; §14 #1/#5 L503, L507; §16.1 L584; §16.4 L646; §16.5 L670; §16.6 L677, L681; §20.2 L880; §20.5 L958; §21 L1112–L1122, L1166–L1174; §22.3 (`SH-27`) L1350
- **Grouped Inventory Reference:** `../../00_Previous_Stages/02_Technical_Inventory/Backend_Technical_Inventory_Grouped_V1.md` (`BE-C039`)

## 04. Architectural Responsibility

**الغرض:** تحديد سياسة التنفيذ الفعلية للطلب وفق إعدادات المحرك والسياسات المرتبطة بالموديول والمسار، مع الالتزام بالحدود الصارمة للنظام (`hard limits`).

**المسؤوليات المحددة في المصدر:**
- استهلاك إعدادات المحرك اللازمة من `Configuration Manager` (`BE-C038`).
- استهلاك تعريف المسار المحدد (`RouteContract` `BE-C064` وما يحمله من `ExecutionPolicyContract` `BE-C070`).
- دمج مستويات السياسات الثلاثة المذكورة في §16.6 (L681): `Global Policy`، `Module Policy`، و`Route Policy`.
- الحفاظ على `hard limits` أثناء الدمج (عدم السماح بتجاوزها، §16.6 L681، §22.3 L1350).
- إنتاج `Effective Policy Snapshot` ثابتة للطلب وتثبيتها داخل `runtime.policy` (§16.4 L646، §20.5 L958).

> **نطاق المسؤولية:** تقتصر مسؤولية `BE-C039` على حساب وإنتاج سياسة الطلب؛ ولا تشمل تنفيذ الطلب أو تطبيق السياسة تشغيليًا.

## 05. Responsibility Boundaries

`Policy Resolver` لا يقوم بـ:
- Authentication (`BE-C018`) أو Authorization (`BE-C019`) أو Security Manager checks (`BE-C017`) أو Request Validation (`BE-C016`).
- Rate Limit Counting (`BE-C020`) أو Concurrency Permit Acquisition (`BE-C021`) أو Queue Scheduling (`BE-C022`) أو Request Admission Decisions (`BE-C023`).
- Timeout Timer Management (`BE-C044`) أو Cancellation (`BE-C045`) أو Idempotency Reservation (`BE-C047`).
- Response Processing (`BE-C030`) أو Response Delivery (`BE-C037`).
- Business Rules أو Adaptive Limit Evaluation (`BE-C042`).
- **الحد الأمني:** عدم تجاوز `hard limits` شرط معماري، لكنه لا يغني أبدًا عن فحوص الأمن والصلاحيات في `BE-C017`, `BE-C018`, `BE-C019`؛ ولا يملك `BE-C039` صلاحية تجاوز السياسات الأمنية أو تغيير قواعد البزنس.
- **مستويات السياسات والخوارزمية:** مصادر السياسات هي Global / Module / Route، لكن أولوية الدمج الدقيقة (`precedence`) ومعالجة التعارض والقيم الناقصة وغير الصالحة والفشل في الحل تبقى `Unspecified in Architecture` (لا تُعتمد قاعدة تفصيلية غير منصوص عليها).

## 06. Internal Coverage

العملية الوظيفية الموثقة في §20.5 (L958) و§22.3 (`SH-27` L1350):
- `resolve(route)` *(مثال توضيحي لعملية Resolution؛ لا يُعتمد كـ Function Signature نهائية)*.

**العقد المرتبط وخصائصه التوضيحية (§21 L1166–L1174 — غير نهائي):**
- `BE-C070` (`Execution Policy Contract`): `timeoutMs`, `priority`, `rateLimitEnabled`, `concurrencyEnabled`, `maxConcurrentRequests`, `idempotencyRequired`. *(قيم افتراضية أو حدود رقمية: `Unspecified in Architecture`)*.

**التسلسل التشغيلي داخل `Request Orchestrator` (`BE-C055`):**
1. `Request Router` (`BE-C025`) يحدد `runtime.route`.
2. `Request Orchestrator` (`BE-C055`) يستدعي `Policy Resolver` (`BE-C039`) لتحديد `runtime.policy`.
3. تُحفظ السياسة الناتجة في `BE-C058` (`runtime.policy`).
4. تستخدم المكونات التشغيلية السياسة المثبتة عبر `Runtime` وفق مسؤولياتها. *(هذا تسلسل تنفيذ ينسقه `BE-C055`، ولا يعني أن `Request Router` يستدعي `Policy Resolver` مباشرة)*.

## 07. Responsibility Ownership

*Derived View — Authoritative Source: `../../../04_Shared/Ownership/Ownership_Registry.csv` (`OWN-007`–`OWN-010`)*

| Ownership ID | Ownership Type | Owned Item | Owner ID | Evidence Status |
|---|---|---|---|---|
| `OWN-007` | Responsibility | Effective Request Policy Resolution | `BE-C039` | Explicit in Architecture |
| `OWN-008` | Responsibility | Policy Merging | `BE-C039` | Explicit in Architecture |
| `OWN-009` | Responsibility | Hard Limits Preservation During Resolution | `BE-C039` | Explicit in Architecture |
| `OWN-010` | Data / State | Resolved Policy Snapshot Production | `BE-C039` | Explicit in Architecture |

> لا يمتلك `BE-C039` تعريف `Execution Policy Contract` نفسه (المملوك لـ `BE-C070`).

## 08. Data Ownership

- يمتلك حساب وإنتاج `Effective Policy Snapshot` للطلب (`OWN-010`).
- **الفصل عن Runtime:** `BE-C039` ينتج قيمة السياسة ويكتب `runtime.policy`؛ بينما `Request Runtime` (`BE-C058`) يحتفظ بسياسة الطلب النشط، و`Runtime Store` (`BE-C059`) يحتفظ بمرجع `Runtime` في RAM. لا يُنشأ `Policy Store` مستقل، ولا يمتلك `BE-C039` كامل `RequestRuntime` أو `RuntimeStore`.

## 09. State Ownership

- السياسة الناتجة تمثل `snapshot` ثابتة للطلب الحالي (`§16.6 L681`, `§22.3 L1350`).
- آلية ضمان الثبات البرمجية (مثل عدم تعديل سياسة طلب جارٍ أو آلية النسخ/التجميد) تُصمم لاحقًا في المرحلة التقنية التفصيلية (`Unspecified in Architecture`).

## 10. Resource Ownership

N/A — لا توجد موارد خارجية مستقلة (Timers / Connections / Permits) مملوكة لـ `BE-C039` في الوثيقة المعمارية.

## 11. Required Dependencies

*Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`*

- **Confirmed Direct Dependencies (Registered):**
  - `DEP-001`: `BE-C039 → BE-C038` (`Configuration Manager` — Configuration Dependency: إعدادات وسياسات المحرك الأساسية وhard limits، §22.3 L1350).
  - `DEP-002`: `BE-C039 → BE-C064` (`Route Contract` — Contract Dependency: تعريف المسار `resolve(route)`، §20.5 L958، §22.3 L1350).
  - `DEP-003`: `BE-C039 → BE-C070` (`Execution Policy Contract` — Contract Dependency: بنية السياسة داخل `RouteContract.policy`، §7.3, §21 L1120, L1166–L1174).
- **Runtime Data/State Relationship (Not `RuntimeStore` Ownership):**
  - يكتب النتيجة في `BE-C058` (`Request Runtime` عبر `runtime.policy`، §16.4 L646) تحت تنسيق `BE-C055`.
- **Module Policy Source:** يذكر §16.6 (L681) `global/module/route policies` دون تحديد واجهة أو مكون مباشر مستقل لجلب `Module Policy` خارج `RouteContract` أو `Configuration` (`Derived — Pending Review`).

## 12. Optional Dependencies

TBD — Pending Stage 03 Analysis *(لا توجد اعتمادية اختيارية مثبتة في المصدر)*.

## 13. Conditional Dependencies

TBD — Pending Stage 03 Analysis *(لا توجد اعتمادية مشروطة مثبتة في المصدر)*.

## 14. Consumers

*Derived View — Authoritative Source: `../../../04_Shared/Dependencies/Dependency_Registry.csv`*

- **Confirmed Direct Functional Consumer (Registered):**
  - `BE-C055` (`Request Orchestrator` — `DEP-005`: يستدعي `policyResolver.resolve(runtime.route)` في §20.5 L958).
- **Composition / DI Wiring (ليست مستهلكًا وظيفيًا تشغيليًا):**
  - `BE-C053` (`Gateway Factory` — يحقن `policyResolver` في `RequestOrchestrator`, §20.2 L880).
- **Effective Policy Data Consumers (Runtime-Mediated via `BE-C058` `runtime.policy` — ليست استدعاءات مباشرة لـ `BE-C039`):**
  - `BE-C044` (`Timeout Manager`) ← `timeoutMs` / timeout policy.
  - `BE-C020` (`Rate Limiter`) ← `rateLimitEnabled` / rate policy.
  - `BE-C021` (`Concurrency Manager`) ← `concurrencyEnabled`, `maxConcurrentRequests`.
  - `BE-C023` (`Admission Controller`) ← admission / `priority` / policy limits.
  - `BE-C047` (`Idempotency Manager`) ← `idempotencyRequired`.
  - `BE-C030` (`Response Processor`) ← response processing policy (§22.2 OUT-18 L1336).

## 15. Required Contracts

- `BE-C064` (`Route Contract` — `DEP-002`).
- `BE-C070` (`Execution Policy Contract` — `DEP-003`).

## 16. Provided Contracts

لا يوجد عقد مستقل خاص بـ `Policy Resolver` ضمن العقود التسعة؛ يُنتج قيمًا مطابقة لـ `BE-C070` (`Execution Policy Contract`) كـ `Effective Policy Snapshot`.

## 17. Required Data

- `Validated Engine Configuration / Global Policy` (من `BE-C038`).
- `RouteContract` و`route.policy` (من `BE-C058` `runtime.route` وفق `BE-C064` و`BE-C070`).
- `Module Policy` (مصدر الاستخراج التفصيلي: `Derived — Pending Review`).

## 18. Provided Data

- `Effective Policy Snapshot` المكتوبة في `runtime.policy` (`BE-C058` — §16.4 L646، §20.5 L958).

## 19. Lifecycle Relationships

- لا توجد دورة حياة تشغيلية مستقلة محددة لـ `BE-C039`؛ يُنشأ مرة واحدة في `Gateway Factory` (`BE-C053`) ويعمل ضمن تنسيق `Request Orchestrator` (`BE-C055`) لكل طلب.

## 20. Configuration Relationships

- يستهلك الإعدادات المفحوصة من `BE-C038` (`DEP-001`) ولا يملك `Configuration Store` مستقلًا؛ كما لا يفترض تعديل سياسات الطلبات الجارية تلقائيًا عند تغير الإعدادات.

## 21. Cross-System Relationships

- لا توجد علاقة مباشرة مع Frontend `API Engine` (`FE-G016`); سياسات التنفيذ في الفرونت مستقلة عن حل سياسة الباك إند.

## 22. Design Order Reference

*Derived View — Authoritative Source: `../../../05_Order/Component_Order.csv` (`BE-C039`)*

- **Proposed Design Order:** `03` (`Provisional — Pending Review`, Revision `1`)
- **Ordering Constraints (`Reconciliation`):** يعتمد اكتمال التصميم على `BE-C038`, `BE-C064`, و`BE-C070`؛ وإذا تغير ترتيب مجموعات العقود لاحقًا يُعاد توفيق (`Reconcile`) هذا الرقم في `Order_Change_Log.csv`. رقم الترتيب وحده لا يعني `Ready for Implementation`.

## 23. Implementation Order Reference

*Derived View — Authoritative Source: `../../../05_Order/Component_Order.csv` (`BE-C039`)*

- **Proposed Implementation Order:** `03` (`Provisional — Pending Review`, Revision `1`)
- **Parent Group (`BE-G016`) Implementation Order:** `02` (`02–03` phase span)

## 24. Pending Decisions

*Authoritative Registry: `../../../04_Shared/Decisions/Pending_Decisions.csv`*

- **`BE-PD-01`:** الشكل النهائي للعقود (`RouteContract`, `ExecutionPolicyContract`) و`ExecutionContext` و`RequestRuntime`.
- **`BE-PD-05`:** الخوارزميات والقيم العددية النهائية للـ timeouts، priority، rate limits، concurrency، وadmission.
- **نقاط غير محسومة تخص `BE-C039`:** أولوية الدمج الدقيقة (`precedence`)، معالجة تعارض السياسات، القيم الافتراضية، الحدود الرقمية الصارمة (`numeric hard limits`)، معالجة فشل الحل، والتمثيل النهائي لـ `runtime.policy`.

## 25. Constraints

- الحفاظ على `hard limits` دون تجاوز أثناء الدمج.
- عدم تنفيذ أي من مسؤوليات الأمن أو الجدولة أو الحجز أو المهلات أو البزنس.
- عدم افتراض خوارزميات دمج أو قيم افتراضية غير منصوص عليها في المصدر.
- عدم كتابة تواقيع برمجية نهائية أو كود تنفيذي في Stage 03.

## 26. Conflicts and Gaps

- **Module Policy Source Gap:** يذكر §16.6 (L681) دمج `global/module/route policies` بينما يظهر مثال §20.5 (L958) توقيعًا توضيحيًا `resolve(runtime.route)` فقط؛ لم يُحدد بعد كيف تمرر `module policies` (`Derived — Pending Review`).
- **Policy Precedence & Hard Limits Values:** غير محددة في المصدر (`Unspecified in Architecture` — مرتبطة بـ `BE-PD-01` و`BE-PD-05`).

## 27. Validation Status

Draft Validated (BE-G016 Scope Only)

## 28. Approval Status

Pending Owner Approval
