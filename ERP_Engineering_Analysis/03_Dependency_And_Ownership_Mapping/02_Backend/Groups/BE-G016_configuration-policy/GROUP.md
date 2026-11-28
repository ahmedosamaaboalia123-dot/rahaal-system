# BE-G016 — Configuration & Policy

## 01. Group Information

| Field | Value |
|---|---|
| Group ID | BE-G016 |
| Group Name | Configuration & Policy |
| System | Backend |
| Parent System | Backend API Engine |
| Architecture Area | API Engine Shared Services |
| Architecture Paths | `src/infrastructure/api-engine/shared/configuration/configuration.manager.ts`؛ `src/infrastructure/api-engine/shared/policy/policy.resolver.ts` |
| Architecture Section | §7.6 Shared Services, §10.4, §16.1, §16.4, §16.6, §20.2, §20.5, §22.3 (`SH-26`, `SH-27`) |
| Total Inventory Items | 2 (`BE-C038`, `BE-C039`) |
| Group Inventory Status | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر (`BE-C038`: `Approved`، `BE-C039`: `Approved`) |
| Design Complexity (Organizational) | Medium (`BE-C038`: Medium, `BE-C039`: Medium) |
| Required Design Level (Organizational) | Standard Technical Design (`BE-C038` & `BE-C039`) |
| Current Stage | Stage 03 |
| Analysis Scope | Dependency & Ownership Mapping |
| Analysis Status | Analysis Draft Completed |

## 02. Source References

- Authoritative Grouped Inventory: `../../00_Previous_Stages/02_Technical_Inventory/Backend_Technical_Inventory_Grouped_V1.md` (`BE-G016`, `BE-C038`, `BE-C039`)
- Authoritative Backend Architecture: `../../00_Previous_Stages/01_Architecture_Baseline/Final_Backend_Architecture_Report_Updated.md`:
  - §7.3 (العقود الأساسية التسعة: `Route Contract`, `Execution Policy Contract`), L297–L309
  - §7.6 (Shared Services: ليست pipeline؛ تُحقن فقط في المكوّن الذي يحتاجها), L346–L351
  - §8 (مسار طلب HTTP النهائي: `Router + Policy snapshot`), L362
  - §10.4 (تصنيف state — `configuration`: validated snapshot الآن / versioned provider وخطة rollout مستقبليًا), L436
  - §13 (خارطة التنفيذ العملية — #7 Execution Control), L486–L498
  - §14 #1 & #5 (القرارات المعلقة: الشكل النهائي للعقود و`ExecutionContext`؛ حدود/قيم timeouts/rate/concurrency), L503, L507
  - §16.1 (شجرة الملفات الكاملة للـ API Engine), L583–L584
  - §16.4 (Runtime وملكية حقوله: `policy` يكتبها `Policy Resolver`), L646
  - §16.5 (العقود التسعة واستعمالها), L664, L670
  - §16.6 (تفصيل التشغيل المتخصص — Inbound & Shared), L677, L681
  - §20.2 (Gateway Factory وDependency Injection: `new ConfigurationManager(configSource)` و`policyResolver` و`LifecycleManager(configuration, ...)`), L870, L880, L892
  - §20.5 (Request Orchestrator: `runtime.policy = this.policyResolver.resolve(runtime.route)`), L958
  - §21 (التعريفات التوضيحية للعقود التسعة: `RouteContract` L1112–L1122، `ExecutionPolicyContract` L1166–L1174)
  - §22.3 (مصفوفة Shared: `SH-26` L1349، `SH-27` L1350، `SH-39` L1362)
  - §23.2 (State Ownership Matrix: `config`), L1414

## 03. Group Purpose

مجموعة `Configuration & Policy` مسؤولة عن توفير إعدادات محرك `API Engine` بعد التحقق من صحتها، وتحديد سياسة التنفيذ الفعلية (`Effective Policy Snapshot`) المناسبة لكل طلب وارد.

يجب الفصل المعماري الواضح بين المستويات الخمسة التالية:
1. إعدادات التطبيق العامة (`Core Configuration` — `BE-C003`).
2. إعدادات محرك API Engine (`Configuration Manager` — `BE-C038`).
3. تعريفات السياسات (`Route Contract` `BE-C064` و`Execution Policy Contract` `BE-C070`).
4. السياسة الفعلية الناتجة لكل طلب (`Policy Resolver` — `BE-C039`).
5. المكونات التشغيلية التي تطبق تلك السياسة (`BE-C020`, `BE-C021`, `BE-C023`, `BE-C030`, `BE-C044`, `BE-C047`).

تمتلك مجموعة `BE-G016` المسؤوليتين الثانية والرابعة فقط في الحدود الموضحة لكل مكون، ولا تمتلك جميع مسؤوليات تعريف السياسات أو تنفيذها التشغيلي داخل المحرك.

## 04. Group Responsibility

1. تحميل وفحص وتوفير إعدادات محرك API Engine عبر `validated configuration snapshots` (`BE-C038`).
2. دمج مستويات السياسات (`Global`, `Module`, `Route`) وحل السياسة الفعلية لكل طلب مع منع تجاوز `hard limits` وإنتاج `Effective Policy Snapshot` داخل `runtime.policy` (`BE-C039`).
3. الحفاظ على الفصل الصارم عن `src/core/config/` (`BE-C003`) و`src/shared/` (`BE-G043`) وModule-specific configuration (`BE-C102`).

## 05. Group Boundaries

مجموعة `BE-G016` لا تمتلك:
- Core Configuration (`BE-C003` في `src/core/config/`) أو Module Configuration (`BE-C102` في `src/modules/<name>/config/`).
- HTTP Transport (`Express Adapter`, `Request/Response Mappers`) أو Route Registration أو Request Routing.
- Authentication أو Authorization أو Request Validation أو Security Checks.
- Request Admission أو Queue Management أو Concurrency Permits أو Rate Limit Counters أو Timeout Timers أو Cancellation أو Idempotency Storage.
- Business Logic أو Business Data.
- Adaptive Limit Evaluation (`BE-C042`).
- Runtime Store Lifecycle (`BE-C059`) أو Lifecycle Operations (`initialize/start/stop` المملوكة لـ `BE-C051`).

> **تنبيه حدودي:** مصطلح `Hard Limits Enforcement During Resolution` يعني منع تجاوز الحدود الصارمة للنظام أثناء حساب/دمج السياسة في `BE-C039`، ولا يعني التنفيذ التشغيلي لتلك الحدود (مثل العدّ أو الحجز أو التوقيت).

## 06. Component Inventory

| Component ID | Architectural Functional ID | Component Name | Component Type | Architecture Path | Responsibility | Architecture Status | Design Complexity | Required Design Level | Component File |
|---|---|---|---|---|---|---|---|---|---|
| `BE-C038` | `SH-26` | Configuration Manager | Functional Component | `src/infrastructure/api-engine/shared/configuration/configuration.manager.ts` | تحميل وفحص وتوفير إعدادات المحرك (`validated snapshots`) | Approved | Medium | Standard Technical Design | [./BE-C038_configuration-manager.md](./BE-C038_configuration-manager.md) |
| `BE-C039` | `SH-27` | Policy Resolver | Functional Component | `src/infrastructure/api-engine/shared/policy/policy.resolver.ts` | تحديد سياسة التنفيذ الفعلية للطلب (`runtime.policy`) دون تجاوز `hard limits` | Approved | Medium | Standard Technical Design | [./BE-C039_policy-resolver.md](./BE-C039_policy-resolver.md) |

## 07. Internal Relationships

العلاقة الداخلية المثبتة في المجموعة (`Explicit in Architecture`, §22.3 `SH-27` L1350):

`BE-C039 (Policy Resolver) → BE-C038 (Configuration Manager)` (`DEP-001`)

- اتجاه الاعتمادية من المستهلك (`BE-C039`) إلى المزوّد (`BE-C038`) لتوفير إعدادات وسياسات المحرك الأساسية (`Global` / `hard limits`).
- هذه العلاقة لا تفرض استيرادًا برمجيًا مباشرًا بالضرورة؛ يمكن توفير البيانات عبر Dependency Injection أو واجهة أو snapshot وفق التصميم التقني في Stage 06.

## 08. External Dependencies

*Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`*

- **Confirmed Direct Dependencies (Registered in `Dependency_Registry.csv`):**
  - `DEP-002`: `BE-C039 → BE-C064` (`Route Contract` — Contract Dependency: مدخل تعريف المسار والسياسة `resolve(route)`، §20.5 L958, §22.3 L1350).
  - `DEP-003`: `BE-C039 → BE-C070` (`Execution Policy Contract` — Contract Dependency: بنية السياسة المرتبطة بالمسار والمحلولة، §7.3, §21 L1166–L1174).
- **Relationships Requiring Further Analysis / Unresolved Binding:**
  - `BE-C003` (`Core Configuration`): مصدر الإعدادات المحقون لـ `ConfigurationManager(configSource)` (`§20.2 L870`)؛ الربط النهائي بين التطبيق والمحرك: `Configuration source binding — TBD` (`Derived — Pending Review`).
  - `BE-C102` (`Module Config`): يذكر §16.6 (L681) دمج `global/module/route policies` دون تحديد آلية استرجاع `module policy` مستقلًا عن `RouteContract` أو `config` (`Derived — Pending Review`).
  - `BE-C058` (`Request Runtime`): علاقة State/Data عبر كتابة `runtime.policy` (§16.4 L646, §20.5 L958) أثناء تنسيق `Request Orchestrator` (`BE-C055`)؛ لا يعني ذلك إدارة `RuntimeStore` (`BE-C059`).

## 09. External Consumers

*Authoritative Consumers Derived From: `../../../04_Shared/Dependencies/Dependency_Registry.csv`*

يجب الفصل الصارم بين الفئات الأربع التالية:
1. **Direct Functional Consumers of `BE-C038` (Registered):**
   - `BE-C039` (`Policy Resolver` — `DEP-001`).
   - `BE-C051` (`Lifecycle Manager` — `DEP-004`, §20.2 L892 & §22.3 L1362).
2. **Direct Functional Consumer of `BE-C039` (Registered):**
   - `BE-C055` (`Request Orchestrator` — `DEP-005`, يستدعي `policyResolver.resolve(runtime.route)` في §20.5 L958).
3. **Composition / DI Wiring (NOT a runtime functional consumer):**
   - `BE-C053` (`Gateway Factory` — ينشئ ويربط `ConfigurationManager` و`PolicyResolver` بالحقن الصريح في §20.2 L870, L880, L892).
4. **Effective Policy Data Consumers (Runtime-Mediated via `BE-C058` `runtime.policy`, NOT direct consumers of `BE-C039`):**
   - `BE-C020` (`Rate Limiter`), `BE-C021` (`Concurrency Manager`), `BE-C023` (`Admission Controller`), `BE-C030` (`Response Processor`), `BE-C044` (`Timeout Manager`), `BE-C047` (`Idempotency Manager`) *(+ أي مكون تشغيلي يقرأ السياسة المثبتة في Runtime)*.

## 10. Ownership References

*Derived View — Authoritative Source: `../../../04_Shared/Ownership/Ownership_Registry.csv`*

| Ownership ID | Owned Item | Ownership Type | Owner ID | Evidence Status |
|---|---|---|---|---|
| `OWN-004` | API Engine Configuration Management | Configuration | `BE-C038` | Explicit in Architecture |
| `OWN-005` | API Engine Configuration Validation | Responsibility | `BE-C038` | Explicit in Architecture |
| `OWN-006` | Validated Configuration Snapshot Provision | Data / State | `BE-C038` | Explicit in Architecture |
| `OWN-007` | Effective Request Policy Resolution | Responsibility | `BE-C039` | Explicit in Architecture |
| `OWN-008` | Policy Merging | Responsibility | `BE-C039` | Explicit in Architecture |
| `OWN-009` | Hard Limits Preservation During Resolution | Responsibility | `BE-C039` | Explicit in Architecture |
| `OWN-010` | Resolved Policy Snapshot Production | Data / State | `BE-C039` | Explicit in Architecture |

> لا تُسجل مجموعة `BE-G016` مالكًا ثانيًا لهذه المسؤوليات.

## 11. Integration References

- لا يوجد HTTP Endpoint مستقل للمجموعة.
- لا يوجد تكامل برمجي مباشر مع Frontend `Configuration Manager` (`FE-C044`). التشابه في التسمية بين الفرونت والباك لا يعني اشتراكهما في نفس الملفات أو العقود.
- Authoritative Registry: `../../../04_Shared/Cross_System/Integration_Registry.csv`.

## 12. Design Order Reference

*Derived View — Authoritative Source: `../../../05_Order/Group_Order.csv` (`BE-G016`) & `../../../05_Order/Component_Order.csv`*

- **Group `BE-G016` Design Order:** `02` *(يمثل بداية المرحلة التنظيمية المبدئية `02–03`: `BE-C038 = 02`, `BE-C039 = 03`)* — `Provisional — Pending Dependency Review` (Revision `1`).
- **شروط التوفيق (`Reconciliation`):** اكتمال تصميم `BE-C039` مرتبط بحسم وتنسيق `BE-C064` (`Route Contract`), `BE-C070` (`Execution Policy Contract`), ومصدر الإعدادات (`Configuration source binding`).

## 13. Implementation Order Reference

*Derived View — Authoritative Source: `../../../05_Order/Group_Order.csv` (`BE-G016`) & `../../../05_Order/Component_Order.csv`*

- **Group `BE-G016` Implementation Order:** `02` *(يمثل بداية المرحلة التنظيمية المبدئية `02–03`: `BE-C038 = 02`, `BE-C039 = 03`)* — `Provisional — Pending Dependency Review` (Revision `1`).
- لا تمثل الأرقام جاهزية تنفيذ فوري قبل إتمام مراجعة مجموعات العقود والاعتماديات الكاملة.

## 14. Pending Decisions

*Derived View — Authoritative Source: `../../../04_Shared/Decisions/Pending_Decisions.csv`*

- **`BE-PD-01`:** الشكل النهائي للعقود التسعة و`ExecutionContext` و`RequestRuntime` والـ validation schemas (`BE-C064`, `BE-C070`, `BE-C058`, `BE-C039`).
- **`BE-PD-05`:** خوارزميات وقيم Admission وrate/concurrency/timeouts/priority التي تحدد الحدود العددية للسياسات (`BE-C070`, `BE-C038`, `BE-C039`).

## 15. Conflicts and Gaps

- **التفاصيل غير المحددة في الوثيقة المعمارية (`Unspecified in Architecture` / مؤجلة لمراحل التصميم اللاحقة):**
  - Configuration schema ومصدر الإعدادات النهائي (`Configuration source binding — TBD`).
  - آلية تحميل الإعدادات وتفاصيل الفحص والتحديث أثناء التشغيل (`Hot Reload` غير منصوص عليه).
  - ترتيب الأولوية الدقيق لدمج السياسات (`precedence`) ومعالجة التعارض والقيم الناقصة والفشل في الحل.
  - القيم الافتراضية والحدود الرقمية الصارمة (`numeric hard limits`).
  - التمثيل النهائي لـ `runtime.policy`.
- Authoritative Registry: `../../../04_Shared/Decisions/Conflicts_And_Gaps.csv`.

## 16. Validation Status

Draft Validated (BE-G016 Scope Only)

## 17. Approval Status

Pending Owner Approval
