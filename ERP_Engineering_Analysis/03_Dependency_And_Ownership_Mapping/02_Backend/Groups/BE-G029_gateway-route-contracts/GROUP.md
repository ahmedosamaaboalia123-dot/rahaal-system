# BE-G029 — Gateway & Route Contracts

## 01. Group Information

| Field | Value |
|---|---|
| Group ID | BE-G029 |
| Group Name | Gateway & Route Contracts |
| System | Backend |
| Parent System | Backend API Engine |
| Architecture Area | Interfaces (`src/infrastructure/api-engine/interfaces/`) |
| Inventory Count | 3 (`BE-C063`, `BE-C064`, `BE-C073`) |
| Functional Components | 0 |
| Core Contracts | 2 (`BE-C063`, `BE-C064` — ضمن العقود الأساسية التسعة) |
| Additional Data Structures | 1 (`BE-C073`) |
| Architecture Section | §7.3, §16.1, §16.5, §20.1, §21 |
| Group Inventory Status | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر (`BE-C063`: `Partially Approved`، `BE-C064`: `Partially Approved`، `BE-C073`: `Unresolved`) |
| Order Status | Pending Contract Dependency Reconciliation |
| Current Stage | Stage 03 — Dependency & Ownership Mapping |
| Analysis Status | Analysis Draft Completed |

## 02. Source References

- **Authoritative Grouped Inventory:** [Backend_Technical_Inventory_Grouped_V1.md](../../../../00_Previous_Stages/02_Technical_Inventory/Backend_Technical_Inventory_Grouped_V1.md) (`BE-G029`, `BE-C063`, `BE-C064`, `BE-C073`)
- **Authoritative Backend Architecture:** [Final_Backend_Architecture_Report_Updated.md](../../../../00_Previous_Stages/01_Architecture_Baseline/Final_Backend_Architecture_Report_Updated.md):
  - §3 (الهيكل النهائي للمشروع، L64–L114)، §3.1 (مسؤوليات الطبقات، L93–L101)، §3.2 (اتجاهات الاعتماديات، L103–L113)
  - §4 (تشغيل التطبيق وربط الموديولات، L117–L134)، §4.1 (`Module Manager`، L135–L145)
  - §5.1 (`api/`، L183–L188)
  - §7 (Backend API Engine، L254–L278)، §7.1 (Core، L279–L288)، §7.2 (Runtime، L289–L296)، §7.3 (العقود الأساسية التسعة، L297–L309)، §7.4 (Inbound، L311–L329)
  - §8 (مسار طلب HTTP النهائي، L354–L379)
  - §13 (خارطة التنفيذ العملية، L486–L498)
  - §14 (القرارات المعلقة قبل الإنتاج — #1 L503، #2 L504، #4 L506، #5 L507، #7 L509، #8 L510)
  - §16.1 (شجرة الملفات الكاملة — `interfaces/` L545–L554، `lifecycle/` L534–L536)
  - §16.2 (العلاقات الداخلية وقواعد المسارات، L609–L625)، §16.3 (واجهات Core التفصيلية، L626–L638)، §16.4 (Runtime وملكية حقوله، L640–L658)
  - §16.5 (العقود التسعة واستعمالها، L659–L673)، §16.6 (تفصيل التشغيل المتخصص، L675–L681)، §16.7 (HTTP Adapter، L683–L687)
  - §19 (سجل الاكتمال وحدود الاعتماد، L783–L796)
  - §20.1 (`Gateway` نموذج توضيحي مرجعي، L802–L860)، §20.2 (`Gateway Factory` وDependency Injection، L862–L900)، §20.3 (`Gateway Bootstrap` وعلاقته بـ `Application Bootstrap`، L901–L925)، §20.4 (`Lifecycle` الحالات والسلوك، L926–L943)، §20.5 (`Request Orchestrator`، L945–L974)، §20.8 (`Express Adapter` وmappers، L1039–L1094)
  - §21 (التعريفات التوضيحية الكاملة للعقود التسعة، L1097–L1185: `GatewayContract` L1102–L1110، `RouteContract` L1112–L1122، `RequestContract` L1124–L1132، `AuthorizationContract` L1160–L1164، `ExecutionPolicyContract` L1166–L1174، `TransportContract`/`SendResponse` L1176–L1182، المستهلكون L1185)
  - §21.1 (أمثلة المكونات الصغيرة المتاحة سابقًا: `RequestReceiver` L1190–L1197، `RequestDispatcher` L1207–L1210)
  - §21.3 (`Public API` و`Module Registration`، L1259–L1285)
  - §22 (مصفوفة المكونات الوظيفية الـ39، L1308–L1364: `IN-01` L1314، `IN-04` L1317، `IN-06` L1319، `IN-07` L1320، `IN-12` L1325، `IN-13` L1326، `IN-14` L1327، `SH-27` L1350، `SH-36` L1359، `SH-39` L1362)

## 03. Group Purpose

تهدف مجموعة `BE-G029` (`Gateway & Route Contracts`) إلى تحديد الحدود التعاقدية العامة للتعامل مع محرك `Backend API Engine`، وتحديد الهيكل التعاقدي للمسارات المسجلة داخله، وتحديد نطاق تمثيل حالة البوابة (`GatewayStatus`) دون الخلط بين التعريف التعاقدي والتنفيذ التشغيلي (`Explicit in Architecture`, §7.3, §16.5, §21).

تدعم المجموعة الفصل المعماري بين:
- `Application Core` (`BE-C002`) و`Module Registration` (`BE-C005` / `BE-C012`).
- `HTTP Adapter` (`BE-C060`).
- `Gateway Implementation` (`BE-C052`).
- `Lifecycle Management` (`BE-C051`).
- `Routing` (`BE-C025`).
- `Policy Resolution` (`BE-C039`).
- `Request Dispatch` (`BE-C026`).

> **قاعدة الفصل المعماري:** يجب التمييز الصارم بين **تعريف العقد (`Contract Definition`)**، و**تنفيذ العقد (`Contract Implementation`)**، و**تعريف بنية البيانات (`Data Structure Definition`)**، و**الحالة التشغيلية (`Runtime State`)**، و**المكون الوظيفي (`Functional Component`)**، و**مستهلك العقد (`Contract Consumer`)**. العقد يضبط حدود التعامل ولا ينفذ المسؤولية، و`GatewayStatus` يظل `Data Structure` إضافيًا وليس عقدًا أساسيًا عاشرًا.

## 04. Group Responsibility

تشمل مسؤوليات مجموعة `BE-G029` ما يلي:
1. تحديد واجهة `Gateway` العامة (`BE-C063`).
2. تحديد تعريف المسارات المسجلة (`BE-C064`).
3. تحديد نطاق تمثيل حالة `Gateway` (`BE-C073`).
4. الحفاظ على الفصل بين تعريفات العقود وتنفيذ المسؤوليات *(حد تنظيمي للتحليل وليس مكونًا تشغيليًا جديدًا)*.
5. توثيق العلاقات بين العقود الأساسية والأنواع الإضافية *(حد تنظيمي للتحليل وليس مكونًا تشغيليًا جديدًا)*.

## 05. Group Boundaries

مجموعة `BE-G029` لا تمتلك ولا تنفذ أيًا مما يلي:
- تنفيذ دوال `Gateway` (`BE-C052`) أو إنشاء نسخة المحرك (`BE-C053` / `BE-C054`).
- إدارة دورة الحياة الفعلية أو انتقالات الحالة (`BE-C051`).
- تشغيل خادم `HTTP` أو الاعتماد على `Express` (`BE-C060`).
- تسجيل المسارات فعليًا، أو حفظ سجل المسارات، أو مطابقة المسارات، أو كشف تعارضاتها، أو معالجة `404/405` (`BE-C025`).
- تنفيذ خط معالجة الطلبات الواردة (`Request Orchestrator` `BE-C055`) أو خط الاستجابة الصادرة (`Response Orchestrator` `BE-C056`) أو تنظيف الطلب (`Completion Coordinator` `BE-C057`).
- إدارة `Request Runtime` أو `Runtime Store` (`BE-C058`, `BE-C059`).
- تنفيذ المصادقة أو الصلاحيات (`BE-C018`, `BE-C019`).
- تحديد إتاحة الموديولات والوظائف (`BE-C010`, `BE-C011`, `BE-C108`).
- دمج السياسات وحلها أو فرض حدود التنفيذ (`BE-C039`, `BE-C020`, `BE-C021`, `BE-C023`, `BE-C044`, `BE-C047`).
- تنفيذ معالجات الأعمال (`BE-C080`–`BE-C088`) أو عمليات قاعدة البيانات (`BE-G033`–`BE-G035`).

## 06. Component Inventory

| Component ID | Component Name | Component Type | Architecture Status | Core Contract # | Architecture Path | Component File |
|---|---|---|---|---|---|---|
| `BE-C063` | Gateway Contract | Contract | Partially Approved | 1 of 9 | `src/infrastructure/api-engine/interfaces/gateway.contract.ts` | [./BE-C063_gateway-contract.md](./BE-C063_gateway-contract.md) |
| `BE-C064` | Route Contract | Contract | Partially Approved | 2 of 9 | `src/infrastructure/api-engine/interfaces/route.contract.ts` | [./BE-C064_route-contract.md](./BE-C064_route-contract.md) |
| `BE-C073` | GatewayStatus | Data Structure | Unresolved | N/A (Additional Type) | `Unspecified in Architecture` | [./BE-C073_gatewaystatus.md](./BE-C073_gatewaystatus.md) |

## 07. Internal Relationships

### 07.1 Group Containment Diagram (Containment Only — Not Dependency or Execution Order)

```text
BE-G029 Gateway & Route Contracts
├── BE-C063 Gateway Contract (Contract — 1 of 9)
├── BE-C064 Route Contract (Contract — 2 of 9)
└── BE-C073 GatewayStatus (Data Structure — Unresolved)
```

### 07.2 Confirmed Internal Definition Dependencies

- `BE-C063 → BE-C064` (`DEP-006`): يحتاج `GatewayContract` تعريف `RouteContract` في توقيع عملية تسجيل المسارات (`registerRoute`).
- `BE-C063 → BE-C073` (`DEP-009`): يحتاج `GatewayContract` تعريف `GatewayStatus` كنوع مرجع من عملية الاستعلام عن الحالة (`getStatus`).
- **طبيعة العلاقات:** علاقات اعتماد تعريفي بين العقود وهياكل البيانات (`Definition-Level Dependencies`)، وليست استدعاءات تشغيلية (`Runtime Calls`).
- لا توجد علاقة مباشرة مثبتة بين `BE-C064` (`Route Contract`) و`BE-C073` (`GatewayStatus`) لمجرد انتمائهما إلى نفس المجموعة.

### 07.3 Definition Dependency Diagram (Consumer → Provider)

*ملاحظة: يمثل الرسم التالي اتجاه الاعتماديات التعريفية المثبتة في `Dependency_Registry.csv` (`DEP-006`–`DEP-011`) على مستوى النماذج التوضيحية، ولا يمثل ترتيب تشغيل `Runtime`.*

```mermaid
graph TD
    G["BE-C063 Gateway Contract"]
    R["BE-C064 Route Contract"]
    Q["BE-C065 Request Contract"]
    T["BE-C071 Transport Contract"]
    S["BE-C073 GatewayStatus"]
    P["BE-C070 Execution Policy Contract"]
    C["BE-C072 ExecutionContext"]

    G --> R
    G --> Q
    G --> T
    G --> S
    R --> P
    R --> C
```

### 07.4 Gateway Responsibility Delegation View

*ملاحظة: هذا رسم فصل وتفويض المسؤوليات (`Responsibility Delegation View`)، ولا يُعد رسمًا للاعتماديات التعريفية.*

```mermaid
graph TD
    GC["BE-C063 Gateway Contract (Public Interface Definition Only)"]
    GW["BE-C052 Gateway (Contract Implementation & Public Facade)"]
    LM["BE-C051 Lifecycle Manager"]
    RR["BE-C025 Request Router"]
    RO["BE-C055 Request Orchestrator"]
    SO["BE-C056 Response Orchestrator"]
    CC["BE-C057 Completion Coordinator"]

    GW -. "Conforms To" .-> GC
    GW --> LM
    GW --> RR
    GW --> RO
    GW --> SO
    GW --> CC
```

### 07.5 Ownership Boundary View (Route Contract vs Operational Owners)

*ملاحظة: يوضح الرسم عدم تنفيذ `BE-C064` لأي من العمليات التشغيلية المرتبطة بخصائصه.*

```mermaid
graph LR
    RC["BE-C064 Route Contract (Definition Scope Only)"]
    REG["BE-C005 / BE-C025 (Route Registration & Registry)"]
    RES["BE-C025 Request Router (Matching & Resolution)"]
    POL["BE-C039 Policy Resolver (Effective Policy Snapshot)"]
    AUT["BE-C019 Authorization Manager (Route Access Decision)"]
    AVL["BE-C010 / BE-C108 (Feature Availability State & Guard)"]
    EXE["BE-C026 / BE-C080 (Dispatch & Module Handler Execution)"]

    REG -. "Reads/Registers" .-> RC
    RES -. "Stores/Resolves" .-> RC
    POL -. "Resolves route.policy" .-> RC
    AUT -. "Evaluates permission" .-> RC
    AVL -. "Guards featureId" .-> RC
    EXE -. "Dispatches handler" .-> RC
```

## 08. External Dependencies

*Authoritative Registry: [Dependency_Registry.csv](../../../04_Shared/Dependencies/Dependency_Registry.csv)*

- **Confirmed External Definition Dependencies (Illustrative Contracts Level — Not Production-Final):**
  - `DEP-007`: `BE-C063 → BE-C065` (`Request Contract` — مدخل طلب البوابة الموحد في `handleRequest`، §21 L1109, L1124–L1132).
  - `DEP-008`: `BE-C063 → BE-C071` (`Transport Contract` — نوع دالة الإرسال `SendResponse` المُعرّفة داخل `interfaces/transport.contract.ts` دون معرف مكون مستقل، §21 L1109, L1177).
  - `DEP-010`: `BE-C064 → BE-C070` (`Execution Policy Contract` — خاصية `policy` في تعريف المسار، §21 L1120, L1166–L1174).
  - `DEP-011`: `BE-C064 → BE-C072` (`ExecutionContext` — نوع معامل الـ `handler` في تعريف المسار، §21 L1121, §7.2 L295).
- **Indirect / Transitive Effects (NOT registered as direct dependencies):**
  - يتأثر `BE-C063` بصورة غير مباشرة بتعريفات `BE-C070` (`Execution Policy Contract`) و`BE-C072` (`ExecutionContext`) عبر اعتماده المباشر على `BE-C064` (`Route Contract`)؛ ولا تُسجل هذه العلاقات غير المباشرة كاعتماديات مباشرة إضافية في `Dependency_Registry.csv`.

## 09. External Consumers

*Authoritative Registry: [Dependency_Registry.csv](../../../04_Shared/Dependencies/Dependency_Registry.csv)*

| Consumer ID | Consumer Name | Relationship Type | Target in `BE-G029` | Registry / Evidence Status |
|---|---|---|---|---|
| `BE-C052` | Gateway | Contract Implementation & Conformance / Forwarding | `BE-C063`, `BE-C064`, `BE-C073` | `DEP-013`, `DEP-014`, `DEP-015` (`Explicit in Architecture`, §20.1) |
| `BE-C053` | Gateway Factory | Composition Return Boundary | `BE-C063` | `DEP-016` (`Explicit in Architecture`, §20.2 L869) |
| `BE-C054` | Gateway Bootstrap | Contract Consumption (Lifecycle & Route Registration) | `BE-C063`, `BE-C064` | `DEP-017`, `DEP-018` (`Explicit in Architecture`, §20.3 L906–L916) |
| `BE-C060` | Express Adapter | HTTP Adapter Contract Consumption (`handleRequest`) | `BE-C063` | `DEP-019` (`Explicit in Architecture`, §20.8 L1047–L1055) |
| `BE-C069` | Authorization Contract | Contract-to-Contract Definition Reference (`authorize`) | `BE-C064` | `DEP-012` (`Explicit in Architecture`, §21 L1163) |
| `BE-C051` | Lifecycle Manager | Status State Representation Return (`getStatus`) | `BE-C073` | `DEP-020` (`Explicit in Architecture`, §20.1 L834, §21.1 L1192) |
| `BE-C025` | Request Router | Functional Consumption (Route Registration & Resolution) | `BE-C064` | `DEP-021` (`Explicit in Architecture`, §20.1 L838, §20.5 L957) |
| `BE-C026` | Request Dispatcher | Functional Consumption (`featureId` Guard & `handler` Invocation) | `BE-C064` | `DEP-022` (`Explicit in Architecture`, §20.5 L969, §21.1 L1208–L1210) |
| `BE-C039` | Policy Resolver | Functional Consumption (Effective Policy Resolution) | `BE-C064` | `DEP-002` (`Explicit in Architecture`, §20.5 L958, §22.3 L1350) |
| `BE-C019` | Authorization Manager | Functional Consumption (Route Permission Evaluation) | `BE-C064` | `DEP-023` (`Explicit in Architecture`, §20.5 L960, §22.1 L1320) |
| `BE-C002` | Application Bootstrap | Composition Orchestration (`getRoutes()` → Bootstrap) | `BE-C063`, `BE-C064` | `Derived — Pending Review` (§4 L119, §20.3 L903, §21.3 L1281 — pending `BE-G001`) |
| `BE-C005` / `BE-C012` | Module Registration / Module Manager | Route Metadata Supply (`getRoutes()`) — لا يُفترض Import مباشر قبل تحليل `BE-G002`/`BE-G004` | `BE-C064` | `Derived — Pending Review` (§4.1 L139, §20.3 L903, §21.3 L1281) |
| `BE-C018` | Authentication Manager | Conditional / Policy-Linked Consumption via `runtime.route` | `BE-C064` | `Derived — Pending Review` (§20.5 L959, §21 L1118 — pending `BE-G007`) |
| `BE-C016` | Request Validator | Route Schema Validation via `runtime.route` (Schema binding unresolved) | `BE-C064` | `Derived — Pending Review` (§20.5 L964, §22.1 L1317 — pending `BE-G006`) |
| `BE-C058` | Request Runtime | Data Structure Slot (`runtime.route`) | `BE-C064` | `Derived — Pending Review` (§16.4 L646, §21.2 L1235 — pending `BE-G027`) |
| `BE-C013` / `BE-C048` | Request Receiver / Health Monitor | Operational Status Check via `BE-C051` | `BE-C073` *(indirectly via `BE-C051`)* | `Derived — Pending Review` (§21.1 L1192, §22.3 L1359) |

## 10. Ownership References

*Derived View — Authoritative Source: [Ownership_Registry.csv](../../../04_Shared/Ownership/Ownership_Registry.csv)*

| Ownership ID | Owned Item | Ownership Type | Owner ID | Notes |
|---|---|---|---|---|
| `OWN-011` | Public Gateway Contract Definition | Contract | `BE-C063` | تعريف العقد التوضيحي فقط؛ لا يمتلك `Gateway` التنفيذي (`BE-C052`) أو حالة الحياة (`BE-C051`) |
| `OWN-012` | Registered Route Contract Definition | Contract | `BE-C064` | تعريف هيكل المسار المسجل فقط؛ لا يمتلك `Route Registry` أو `Policy Resolution` أو `Handler` |
| `OWN-013` | GatewayStatus Type Definition Scope | Responsibility | `BE-C073` | نطاق تعريف نوع الحالة غير المحسوم نهائيًا؛ لا يمتلك إدارة حالة دورة الحياة الفعلية (`BE-C051`) |

- **منع التداخل مع المجموعات السابقة:**
  - `BE-C106` (`Shared Contracts` — `BE-G043`) يمتلك العقود العامة المشتركة في `src/shared/contracts/` فقط؛ لا تُنقل عقود `BE-G029` إليه.
  - `BE-C039` (`Policy Resolver` — `BE-G016`) يمتلك حساب `Effective Policy Snapshot` فقط، ولا يمتلك تعريف `Route Contract` (`BE-C064`) أو `Execution Policy Contract` (`BE-C070`).

## 11. Integration References

- تمثل المجموعة نقطة تكامل **داخلية في الباك إند** بين `Application Core` و`Backend API Engine` و`HTTP Adapter` عبر حدود `src/infrastructure/api-engine/interfaces/`.
- **الاستقلال عن Frontend:** لا يوجد دليل معماري على استيراد Frontend (`API Engine` أو غيره) لـ `GatewayContract` أو `RouteContract` أو `GatewayStatus` مباشرة؛ ولا تُنشأ حزمة مشتركة (`Shared Package`) بين Frontend وBackend.
- العقود الحالية ليست تلقائيًا `Public HTTP Wire Contracts`، وتُحدد أي عقود شبكية أو مخرجات قدرات للمستخدم في مرحلتي `Contracts Design` (Stage 05) و`System Integration Design` (Stage 07).
- Authoritative Cross-System Registry: [Integration_Registry.csv](../../../04_Shared/Cross_System/Integration_Registry.csv).

## 12. Design Order Reference

*Derived View — Authoritative Source: [Group_Order.csv](../../../05_Order/Group_Order.csv) (`BE-G029`, `BE-G016`) & [Component_Order.csv](../../../05_Order/Component_Order.csv)*

- **Group `BE-G029` Design Order:** `TBD` — `Pending Contract Dependency Reconciliation` *(لا يُعتمد رقم `DO` نهائي قبل استكمال مجموعات العقود المرتبطة وحسم `GatewayStatus`)*.
- **القيود النسبية لتصميم المجموعة:**

| Prerequisite Definition | Dependent Definition | Impact on `BE-G029` |
|---|---|---|
| `BE-C070` (`Execution Policy Contract`) | `BE-C064` (`Route Contract`) | مطلوب لاكتمال حقل السياسة في `RouteContract` |
| `BE-C072` (`ExecutionContext`) | `BE-C064` (`Route Contract`) | مطلوب لاكتمال نوع معامل `handler` في `RouteContract` |
| `BE-C064` (`Route Contract`) | `BE-C063` (`Gateway Contract`) | مطلوب لاكتمال توقيع `registerRoute` |
| `BE-C065` (`Request Contract`) | `BE-C063` (`Gateway Contract`) | مطلوب لاكتمال توقيع `handleRequest` |
| `BE-C071` (`Transport Contract` / `SendResponse`) | `BE-C063` (`Gateway Contract`) | مطلوب لاكتمال توقيع `handleRequest` |
| `BE-C073` (`GatewayStatus`) | `BE-C063` (`Gateway Contract`) | مطلوب لاكتمال توقيع `getStatus` |

- **مجموعات العقود المنتظرة للتوفيق الموحد:** `BE-G030` (`Request & Response Contracts`)، `BE-G031` (`Security Contracts`)، و`BE-G032` (`Policy & Transport Contracts`). يسمح بإعداد مسودات عقود متوازية، دون اعتماد الإغلاق النهائي لأي عقد قبل استيفاء اعتمادياته.
- **مراجعة ترتيب `BE-G016` (من TASK 002):** تم الإبقاء على الأرقام المبدئية `BE-G016 = 02` (`BE-C038 = 02`, `BE-C039 = 03`) مع ترقية حالة `BE-G016` و`BE-C039` إلى `Provisional — Pending Contract Dependency Reconciliation` (Revision `2` في `Order_Change_Log.csv` عبر `OCL-009`–`OCL-012`) لأن `BE-C039` يعتمد تعاقديًا على `BE-C064` و`BE-C070` و`BE-C072` عبر السلسلة المباشرة وغير المباشرة.

## 13. Implementation Order Reference

*Derived View — Authoritative Source: [Group_Order.csv](../../../05_Order/Group_Order.csv) (`BE-G029`) & [Component_Order.csv](../../../05_Order/Component_Order.csv)*

- **Group `BE-G029` Implementation Order:** `TBD` — `Pending Contract Dependency Reconciliation`.
- **التمييز الهندسي في التنفيذ:** يجب الفصل بين: (1) تصميم العقد (`Stage 05`)، (2) إنشاء ملف التعريف التعاقدي في `interfaces/`، (3) تنفيذ المكون الملتزم بالعقد (`BE-C052`, `BE-C025`, `BE-C039`)، (4) تشغيل المكون، و(5) اختبار التكامل. مطلوب استقرار تعريفات العقود بدرجة كافية قبل إتمام تنفيذ المستهلكين.

## 14. Pending Decisions

*Derived View — Authoritative Source: [Pending_Decisions.csv](../../../04_Shared/Decisions/Pending_Decisions.csv)*

| Decision ID | Relevance to `BE-G029` | Dependency Analysis (Stage 03) | Contracts Design (Stage 05) | Detailed Design (Stage 06) | Implementation | Integration Testing |
|---|---|---|---|---|---|---|
| `BE-PD-01` | القرار الرئيسي: التوقيع النهائي للعقود التسعة، `GatewayStatus` (`BE-C073`)، `ExecutionContext` (`BE-C072`)، صيغة `path parameters`، ربط مخططات التحقق من الطلب/الاستجابة، وموضع الملفات النهائي | Non-blocking (يسمح بتوثيق الحدود والعلاقات الموضحة) | **Blocking** (لا اعتماد نهائي لـ `BE-C063`, `BE-C064`, `BE-C073` بدونه) | **Blocking** (على `BE-C052`, `BE-C025`, `BE-C051`, `BE-C039`) | **Blocking** | **Blocking** |
| `BE-PD-02` | توسيع سياق المصادقة والصلاحيات و`tenant/scope` المؤثر على `AuthorizationContract` (`BE-C069`) وحدود `RouteContract` (`BE-C064`) و`ExecutionContext` (`BE-C072`) | Non-blocking | **Blocking** لربط `BE-C064`/`BE-C069` النهائي | **Blocking** | **Blocking** | **Blocking** |
| `BE-PD-04` | ملكية `single final response guard` وتفاصيل النقل والـ wire response المؤثرة على حدود `SendResponse` و`TransportContract` | Non-blocking | **Blocking** لحسم حدود `BE-C071` / `BE-C063` | **Blocking** | **Blocking** | **Blocking** |
| `BE-PD-05` | الحدود والقيم والأولويات الخاصة بـ `ExecutionPolicyContract` (`BE-C070`) المستخدم داخل `RouteContract.policy` | Non-blocking | **Blocking** لحسم حقل `policy` في `BE-C064` | **Blocking** | **Blocking** | **Blocking** |
| `BE-PD-07` | سياسة `Graceful Shutdown` وتصرف `LifecycleManager` (`BE-C051`) المنعكس على حالات `GatewayStatus` (`BE-C073`) | Non-blocking | Indirect Constraint | **Blocking** | **Blocking** | **Blocking** |
| `BE-PD-08` | شكل `Module Manifest` ومصدر `getRoutes()` النهائي وعقود الإتاحة ومزامنة القدرات المرتبطة بتسجيل `RouteContract` و`featureId` | Non-blocking | **Blocking** لعقد مصدر المسارات | **Blocking** | **Blocking** | **Blocking** |

## 15. Conflicts and Gaps

*Authoritative Registry: [Conflicts_And_Gaps.csv](../../../04_Shared/Decisions/Conflicts_And_Gaps.csv)*

1. **Explicit Architecture Pending Decisions:** حسم `BE-C073` (`GatewayStatus`) و`BE-C072` (`ExecutionContext`) والتواقيع النهائية للعقود في `BE-PD-01` وبقية القرارات المجدولة أعلاه.
2. **Unspecified Technical Details (`Unspecified in Architecture` — مؤجلة إلى المراحل 04–06):** التوقيعات الإنتاجية النهائية لعمليات `BE-C063`، التمثيل النهائي لمعاملات المسار، قواعد تكوين ونطاق تفرد معرف المسار (`id`)، ربط مخطط التحقق، وموقع الملف النهائي لـ `BE-C073`.
3. **Newly Detected Architecture Conflicts:** لا يوجد تعارض معماري مباشر؛ التوصيف التوضيحي في §20.1–§20.3 و§21 متسق مع §7.3 و§16.5 و§22.
4. **Dependency Analysis Gaps (Tracked for Remaining Groups):** روابط المستهلكين المصنفة `Derived — Pending Review` (`BE-C002`, `BE-C005`/`BE-C012`, `BE-C016`, `BE-C018`, `BE-C058`) وتكامل `BE-G030` و`BE-G031` و`BE-G032` وتقييم الحلقات والحدود الشامل للنظام ككل تبقى مفتوحة لحين تحليل بقية المجموعات.

## 16. Validation Status

Draft Validated (BE-G029 Scope Only)

## 17. Approval Status

Pending Owner Approval
