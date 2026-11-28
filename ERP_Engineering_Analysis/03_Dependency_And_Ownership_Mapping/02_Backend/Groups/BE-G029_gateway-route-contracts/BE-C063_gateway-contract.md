# BE-C063 — Gateway Contract

## 01. Identification

| Field | Value |
|---|---|
| Component ID | BE-C063 |
| Component Name | Gateway Contract |
| Group ID | BE-G029 |
| Group Name | Gateway & Route Contracts |
| System | Backend |
| Parent System | Backend API Engine |
| Core Contract Number | 1 of 9 |
| Current Stage | Stage 03 — Dependency & Ownership Mapping |
| Analysis Status | Analysis Draft Completed |

## 02. Classification

| Field | Value |
|---|---|
| Component Type | Contract |
| Architecture Status | Partially Approved |
| Architecture Path | `src/infrastructure/api-engine/interfaces/gateway.contract.ts` |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |
| Architecture Scope | V1 Active Architecture Scope |

## 03. Architecture References

- **Architecture Section:** §7.1, §7.3, §14 #1/#4/#7/#8, §16.1, §16.3, §16.5, §16.7, §19, §20.1–§20.3, §20.8, §21, §21.3, §22
- **Source Reference:** [Final_Backend_Architecture_Report_Updated.md](../../../../00_Previous_Stages/01_Architecture_Baseline/Final_Backend_Architecture_Report_Updated.md) — §7.1 L281–L287; §7.3 L299, L309; §14 #1 L503; §16.1 L546; §16.3 L630, L638; §16.5 L663, L673; §19 L791; §20.1 L812–L860; §20.2 L869; §20.3 L906–L916; §20.8 L1047–L1055; §21 L1099–L1110, L1185; §21.3 L1265
- **Grouped Inventory Reference:** [Backend_Technical_Inventory_Grouped_V1.md](../../../../00_Previous_Stages/02_Technical_Inventory/Backend_Technical_Inventory_Grouped_V1.md) (`BE-C063`)

## 04. Architectural Responsibility

**الغرض المعماري:** تحديد الواجهة التعاقدية العامة لـ `Gateway` التي يعتمد عليها التطبيق و`HTTP Adapter` للتعامل مع محرك `Backend API Engine` (`Explicit in Architecture`, §7.3 L299, §16.5 L663, §21 L1102–L1110). يضمن العقد أن تتعامل الجهات المستهلكة مع حدود البوابة العامة دون الارتباط بتفاصيل تنفيذ `Lifecycle Manager` أو `Request Router` أو المنسقات الداخلية (`Request Orchestrator`, `Response Orchestrator`, `Completion Coordinator`).

**المسؤوليات المحددة في المصدر:**
يمتلك `BE-C063` تعريف العمليات العامة الست الخاصة بـ:
1. تهيئة المحرك (`initialize`).
2. تشغيل المحرك (`start`).
3. إيقاف المحرك (`stop`).
4. الاستعلام عن حالة المحرك (`getStatus`).
5. تسجيل المسارات (`registerRoute`).
6. تسليم الطلبات إلى المحرك للمعالجة (`handleRequest`).

> يحدد هذا العقد **حدًا تعاقديًا (`Contract Boundary`)** فقط، ولا يحدد آلية `Dependency Injection` النهائية ولا ينفذ أيًا من هذه العمليات تشغيليًا.

## 05. Responsibility Boundaries

`Gateway Contract` (`BE-C063`) لا يمتلك ولا يقوم بـ:
- تنفيذ عمليات البوابة أو تفويضها تشغيليًا (مملوك لـ `BE-C052` `Gateway`).
- إنشاء نسخة المحرك أو حقن الاعتماديات (مملوك لـ `BE-C053` `Gateway Factory`).
- تشغيل تسلسل تهيئة وتسجيل المسارات عند الإقلاع (مملوك لـ `BE-C054` `Gateway Bootstrap`).
- إدارة دورة الحياة أو حفظ حالاتها أو تنفيذها (مملوك لـ `BE-C051` `Lifecycle Manager`).
- تخزين المسارات المسجلة أو تنفيذ مطابقتها (مملوك لـ `BE-C025` `Request Router`).
- أي منطق أعمال (`Business Logic`) أو قواعد خاصة بموديول تجاري أو اعتماد على إطار `Express` (`Explicit in Architecture`, §7 L256, §16.7 L687).
- **العمليات المستبعدة غير الموثقة:** لا يُسمح بإضافة عمليات غير موجودة في المصدر مثل إعادة التشغيل، الإيقاف المؤقت أو الاستئناف، إلغاء تسجيل مسار أو تحديثه أو سرد المسارات، إعادة تحميل الإعدادات، فحص الصحة، الإغلاق الكامل غير الموثق، أو تنفيذ عملية عشوائية (`Explicit Constraint`).
- **حد التصدير والموقع:** يظل العقد داخل `src/infrastructure/api-engine/interfaces/` ومُصدرًا عبر `api-engine/index.ts` (§21.3 L1265)، ولا يُنقل إلى `src/shared/contracts/` (`BE-C106`).

## 06. Internal Coverage

### 06.1 Source-Derived Illustrative Contract — Not Production-Final

التوقيعات التالية منقولة حرفيًا عن التعريف التوضيحي في §21 (L1102–L1110)؛ وهي تمثل مرجعًا توضيحيًا وليست توقيعات إنتاج نهائية (`Not Production-Final`, §7.3 L309, §16.5 L673, §19 L791, §21 L1099):

| Operation | Source-Derived Illustrative Definition (§21 L1104–L1109) | Architectural Meaning |
|---|---|---|
| `initialize` | `initialize(): Promise<void>` | تعريف عملية تهيئة المحرك |
| `start` | `start(): Promise<void>` | تعريف عملية بدء قبول التشغيل في المحرك |
| `stop` | `stop(): Promise<void>` | تعريف عملية إيقاف المحرك وتنظيف موارده |
| `getStatus` | `getStatus(): GatewayStatus` | تعريف عملية إرجاع تمثيل حالة البوابة |
| `registerRoute` | `registerRoute(route: RouteContract): void` | تعريف عملية تسجيل عقد مسار داخل البوابة |
| `handleRequest` | `handleRequest(request: RequestContract, sendResponse: SendResponse): Promise<void>` | تعريف عملية استلام الطلب الموحد ودالة تسليم الاستجابة |

### 06.2 Operation Ownership Mapping (Contract Definition vs Runtime Responsibility)

استنادًا إلى §7.1 (L281–L287) والنموذج المرجعي في §20.1 (L821–L856):

| Operation | Contract Definition Owner | Runtime Execution / Delegation Owner |
|---|---|---|
| `initialize` | `BE-C063` | `BE-C051` (`Lifecycle Manager`) عبر تفويض `BE-C052` (`Gateway`) |
| `start` | `BE-C063` | `BE-C051` (`Lifecycle Manager`) عبر تفويض `BE-C052` (`Gateway`) |
| `stop` | `BE-C063` | `BE-C051` (`Lifecycle Manager`) عبر تفويض `BE-C052` (`Gateway`) |
| `getStatus` | `BE-C063` | `BE-C051` (`Lifecycle Manager`) عبر تفويض `BE-C052` (`Gateway`) |
| `registerRoute` | `BE-C063` | `BE-C025` (`Request Router`) عبر تفويض `BE-C052` (`Gateway`) |
| `handleRequest` | `BE-C063` | `BE-C052` (`Gateway`) ومكونات التنسيق (`BE-C055`, `BE-C056`, `BE-C057`) |

*(الجدول أعلاه يوضح توزيع المسؤولية فقط ولا يعتمد تواقيع الباني أو الربط التنفيذي النهائي).*

## 07. Responsibility Ownership

*Derived View — Authoritative Source: [Ownership_Registry.csv](../../../04_Shared/Ownership/Ownership_Registry.csv) (`OWN-011`)*

- يمتلك `BE-C063` حصريًا:
  - تعريف العقد العام للبوابة (`Public Gateway Contract Definition` — `OWN-011`).
  - نطاق العمليات الست المعروضة على حد الواجهة العامة وعلاقاتها التعاقدية بالمدخلات والمخرجات.
- **ما لا يمتلكه:** نسخة `Gateway` الفعلية (`BE-C052`), الحالة التشغيلية أو دورة الحياة (`BE-C051`), أو سجل المسارات (`BE-C025`).

## 08. Data Ownership

- لا يمتلك `Gateway Contract` أي بيانات تشغيلية.
- تبقى جميع الأنواع المشار إليها في عملياته مملوكة لعناصرها الهندسية المختصة:
  - `RouteContract` ← `BE-C064`
  - `RequestContract` ← `BE-C065`
  - `GatewayStatus` ← `BE-C073`
  - `SendResponse` ← حدود `Transport Contract` (`BE-C071`)

## 09. State Ownership

- لا يمتلك `BE-C063` أي حالة تشغيلية، وخاصة:
  - حالة دورة الحياة (`Lifecycle State` — مملوكة لـ `BE-C051`).
  - حالة الطلب (`Request State` — في `BE-C058` / `BE-C040`).
  - حالة التسليم (`Delivery State` — في `BE-C058` / `BE-C037`).
  - حالة التنفيذ (`Execution State` — في `BE-C058` / الموديول).
  - حالة إتاحة الموديولات والوظائف (`Module Availability State` — في `BE-C010` / `BE-C100` / `BE-C109`).

## 10. Resource Ownership

`N/A` — `BE-C063` عقد تعريفي وليس مالك موارد تشغيلية (`Runtime Resource Owner`)؛ لا يمتلك خادم `HTTP`، أو اتصالات شبكة، أو اتصالات قاعدة بيانات، أو `Runtime Store`، أو مؤقتات (`Timers`)، أو تصاريح تنفيذ (`Execution Permits`).

## 11. Required Dependencies

*Authoritative Registry: [Dependency_Registry.csv](../../../04_Shared/Dependencies/Dependency_Registry.csv)*

**اعتماديات تعريفية مباشرة على مستوى التعريفات التوضيحية (`Definition-Level Dependencies — Not Final Import Mechanics`):**
- `DEP-006`: `BE-C063 → BE-C064` (`Route Contract` — Contract): مطلوب في تعريف عملية `registerRoute`.
- `DEP-007`: `BE-C063 → BE-C065` (`Request Contract` — Contract): مطلوب في تعريف عملية `handleRequest`.
- `DEP-008`: `BE-C063 → BE-C071` (`Transport Contract` — Contract): مطلوب لأن نوع دالة `SendResponse` مُعرّف ضمن `interfaces/transport.contract.ts` (§21 L1177) ويُستخدم في `handleRequest`.
- `DEP-009`: `BE-C063 → BE-C073` (`GatewayStatus` — Data Structure Definition): مطلوب كنوع مرجَع في `getStatus`.

## 12. Optional Dependencies

`TBD — Pending Stage 03 Analysis` *(لا توجد اعتماديات اختيارية مثبتة في المصدر لـ `BE-C063`)*.

## 13. Conditional Dependencies

`TBD — Pending Stage 03 Analysis` *(لا توجد اعتماديات مشروطة مثبتة في المصدر لـ `BE-C063`)*.

## 14. Consumers

*Authoritative Registry: [Dependency_Registry.csv](../../../04_Shared/Dependencies/Dependency_Registry.csv)*

- **Confirmed Direct Consumers (Registered):**
  - `BE-C052` (`Gateway` — `DEP-013`): ينفذ الواجهة العامة للعقد ويفوض التنفيذ للمكونات المختصة (§20.1 L812–L857 — علاقة `Contract Implementation / Conformance` على مستوى التصميم).
  - `BE-C053` (`Gateway Factory` — `DEP-016`): يُرجع نسخة مطابقة لعقد `GatewayContract` في `createGateway(...)` (§20.2 L869) دون تنفيذ عمليات البوابة بنفسه.
  - `BE-C054` (`Gateway Bootstrap` — `DEP-017`): يستهلك الواجهة العامة في `bootstrapGateway(gateway: GatewayContract, ...)` لتنفيذ `initialize()` وتسجيل المسارات و`start()` (§20.3 L906–L916).
  - `BE-C060` (`Express Adapter` — `DEP-019`): يستقبل `GatewayContract` في البنّاء ويستدعي `handleRequest(request, sendResponse)` لتسليم الطلب الموحد ودالة الإرسال دون تسريب `Express` إلى العقد (§20.8 L1047–L1055).
- **Consumer Relationships Requiring Group Analysis (`Derived — Pending Review`):**
  - `BE-C002` (`Application Bootstrap` — `BE-G001`): يتعامل مع تركيب وتشغيل البوابة وفق تسلسل الإقلاع المقرر في المعمارية عبر `Gateway Factory` و`Gateway Bootstrap` (§4 L119–L130, §20.3 L920–L922)، دون افتراض استدعاء مباشر من كل أجزاء `src/core/`.

## 15. Required Contracts

- `BE-C064` (`Route Contract` — `DEP-006`).
- `BE-C065` (`Request Contract` — `DEP-007`).
- `BE-C071` (`Transport Contract` متضمنًا تعريف `SendResponse` — `DEP-008`).

## 16. Provided Contracts

- يوفر `BE-C063` نفسه بوصفه **العقد الأساسي رقم 1 من 9** (`Gateway Contract`) على حدود `src/infrastructure/api-engine/interfaces/gateway.contract.ts` ويُعاد تصدير نوعه عبر `src/infrastructure/api-engine/index.ts` (§21.3 L1265).

## 17. Required Data

- `BE-C073` (`GatewayStatus` — `DEP-009`، غير محسوم نهائيًا) لتحديد نوع المخرَج من `getStatus()`.
- *ملاحظة:* لا يطلب العقد بيانات تشغيلية مباشرة؛ المدخلات والمخرجات المذكورة (`RouteContract`, `RequestContract`, `SendResponse`, `GatewayStatus`) هي مراجع تعريفية على حد العقد فقط.

## 18. Provided Data

`N/A` — لا يُنتج العقد بيانات تشغيلية مستقلة؛ بل يُعرّف فقط حدود تمرير واستلام الأنواع المعتمدة لدى المكونات المنفذة والمستهلكة.

## 19. Lifecycle Relationships

- يعلن `BE-C063` عن العمليات العامة المرتبطة بدورة الحياة (`initialize`, `start`, `stop`, `getStatus`).
- **لا يمتلك العقد دورة حياة تشغيلية مستقلة ولا آلة حالات (`State Machine`)**؛ يتولى `BE-C051` (`Lifecycle Manager`) إدارة الانتقالات التشغيلية وتفويضها عبر `BE-C052` (`Gateway`).

## 20. Configuration Relationships

- `TBD — Pending Stage 03 Analysis` *(لا توجد علاقة مباشرة بين `BE-C063` و`BE-C038` أو `BE-C003`؛ حقن الإعدادات وإدارتها يتم داخليًا عند تركيب `LifecycleManager` و`ConfigurationManager` عبر `GatewayFactory`)*.

## 21. Cross-System Relationships

- لا يوجد أي اعتماد مباشر مثبت بين `Frontend API Engine` (`FE-G009`–`FE-G034`) و`Gateway Contract` (`BE-C063`) على مستوى الملفات أو استيراد `TypeScript`.
- يتعامل الفرونت إند عبر حدود الاتصال الشبكي وواجهات `HTTP`، وليس عبر استيراد العقد الداخلي لمحرك الباك إند.
- Authoritative Registry: [Integration_Registry.csv](../../../04_Shared/Cross_System/Integration_Registry.csv).

## 22. Design Order Reference

*Derived View — Authoritative Source: [Component_Order.csv](../../../05_Order/Component_Order.csv) (`BE-C063`)*

- **Design Order:** `TBD — Pending Contract Dependency Reconciliation` (`Order_Revision: 0`).
- **قيود الترتيب النسبي لاكتمال التصميم النهائي:** يتطلب استقرار `BE-C064`, `BE-C065`, `BE-C071` (`SendResponse`), و`BE-C073` (`GatewayStatus`). ولا يعني ذلك وجوب إتمام تنفيذ المكونات الوظيفية المرتبطة قبل إعداد تعريف العقد.

## 23. Implementation Order Reference

*Derived View — Authoritative Source: [Component_Order.csv](../../../05_Order/Component_Order.csv) (`BE-C063`)*

- **Implementation Order:** `TBD — Pending Contract Dependency Reconciliation` (`Order_Revision: 0`).
- يلزم استقرار تعريف العقد في `Stage 05` قبل اعتماد تنفيذ الجهات المنفذة والمستهلكة (`BE-C052`, `BE-C053`, `BE-C054`, `BE-C060`) في مراحل البناء.

## 24. Pending Decisions

*Derived View — Authoritative Source: [Pending_Decisions.csv](../../../04_Shared/Decisions/Pending_Decisions.csv)*

- **`BE-PD-01` (القرار المرجعي الرئيسي):** الشكل النهائي للعقود التسعة وتواقيع عمليات `GatewayContract`، وتعريف `GatewayStatus` (`BE-C073`)، و`RequestContract` (`BE-C065`) النهائي.
- **القرارات السياقية المرتبطة عبر العقود المرجعية:** `BE-PD-04` (حماية التسليم المفرد وملكية النقل المرتبطة بـ `BE-C071` / `SendResponse`)، `BE-PD-07` (`Graceful Shutdown` المؤثرة على `stop` و`GatewayStatus`)، و`BE-PD-08` (تفاصيل عقد تسجيل المسارات ومصدرها من `Module Manager`).
- *جميع هذه النقاط مسجلة مسبقًا دون تكرار قرارات جديدة ودون حسمها في Stage 03.*

## 25. Constraints

1. الاستقلال الكامل عن إطار `Express` أو أي `Framework Dependencies`.
2. عدم تضمين أي `Business Logic` أو معرفة بموديول تجاري محدد.
3. عدم تضمين تفاصيل تنفيذ `Gateway` أو `Lifecycle` أو `Routing` أو `Orchestration`.
4. عدم اعتماد التواقيع التوضيحية في §21 باعتبارها تواقيع إنتاج نهائية.
5. عدم نقل العقد إلى `src/shared/contracts/` (`BE-C106`).
6. عدم إضافة عمليات غير موثقة في المصدر.
7. الحفاظ الصارم على الفصل بين مالك تعريف العقد (`BE-C063`) ومالك التنفيذ (`BE-C052`).

## 26. Conflicts and Gaps

*Authoritative Registry: [Conflicts_And_Gaps.csv](../../../04_Shared/Decisions/Conflicts_And_Gaps.csv)*

- **Conflicts Detected:** لا يوجد تعارض معماري مباشر حول هوية أو دور `BE-C063`.
- **Unspecified Technical Details (`Unspecified in Architecture`):** التواقيع الإنتاجية النهائية، معاملات `start/stop` مع طبقة النقل، وتفصيل نوع `GatewayStatus`.
- **Analysis Gaps (`Derived — Pending Review`):** استكمال مراجعة اعتماديات `BE-G030` (`RequestContract`), `BE-G032` (`TransportContract`), و`BE-G001` (`Application Bootstrap`).

## 27. Validation Status

Draft Validated (BE-G029 Scope Only)

## 28. Approval Status

Pending Owner Approval
