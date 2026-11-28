# BE-C073 — GatewayStatus

## 01. Identification

| Field | Value |
|---|---|
| Component ID | BE-C073 |
| Component Name | GatewayStatus |
| Group ID | BE-G029 |
| Group Name | Gateway & Route Contracts |
| System | Backend |
| Parent System | Backend API Engine |
| Current Stage | Stage 03 — Dependency & Ownership Mapping |
| Analysis Status | Analysis Draft Completed — Pending Definition Decision |

## 02. Classification

| Field | Value |
|---|---|
| Component Type | Data Structure |
| Architecture Status | Unresolved |
| Architecture Path | `Unspecified in Architecture` (مُرجع في `interfaces/gateway.contract.ts` و`core/lifecycle/`) |
| Design Complexity | N/A — Pending Decision |
| Required Design Level | Pending Decision |
| Architecture Scope | V1 Active Architecture Scope |

> **تصنيف حاسم:** `BE-C073` هو **بنية بيانات إضافية (`Data Structure`)** وليس عقدًا أساسيًا عاشرًا؛ تبقى العقود الأساسية تسعة فقط (`BE-C063`–`BE-C071`).

## 03. Architecture References

- **Architecture Section:** §7.1, §7.3, §14 #1/#7, §16.1, §16.3, §16.5, §19, §20.1, §20.4, §21, §21.1, §22.3 (`SH-39`)
- **Source Reference:** [Final_Backend_Architecture_Report_Updated.md](../../../../00_Previous_Stages/01_Architecture_Baseline/Final_Backend_Architecture_Report_Updated.md) — §7.1 L284; §7.3 L309; §14 #1 L503; §16.1 L534–L536, L546; §16.3 L633; §16.5 L673; §19 L791; §20.1 L833–L835; §20.4 L926–L943; §21 L1107; §21.1 L1192; §22.3 (`SH-39`) L1362
- **Grouped Inventory Reference:** [Backend_Technical_Inventory_Grouped_V1.md](../../../../00_Previous_Stages/02_Technical_Inventory/Backend_Technical_Inventory_Grouped_V1.md) (`BE-C073`)

## 04. Architectural Responsibility

**الغرض المعماري:** توفير تمثيل تعاقدي لنوع حالة البوابة (`Gateway Status Representation`) المُعاد من عملية `getStatus()` (`Explicit in Architecture`, §7.3 L309, §16.5 L673, §20.1 L833, §21 L1107). يثبت المصدر الحاجة إلى هذا النوع عند حد الواجهة العامة وإدارة دورة الحياة، دون حسم شكله النهائي.

**نطاق المسؤولية:** يمتلك `BE-C073` نطاق تعريف تمثيل حالة البوابة فقط (`Type Definition Scope`).

## 05. Responsibility Boundaries

`GatewayStatus` (`BE-C073`) لا يمتلك ولا يقوم بـ:
- إدارة انتقالات الحالة أو فرض قيودها (`BE-C051` `Lifecycle Manager`).
- تنفيذ دورة حياة المحرك أو تشغيله أو إيقافه (`BE-C051` عبر `BE-C052`).
- مراقبة الصحة أو الاعتماديات (`BE-C048` `Health Monitor`).
- مراقبة الموارد أو تتبعها (`BE-C050` `Resource Manager`).
- تتبع الطلبات النشطة أو المنتظرة (`BE-C040` `Request Registry` / `BE-C059` `Runtime Store` / `BE-C022` `Request Scheduler`).
- التحول إلى عقد أساسي عاشر.
- **الحقول المستبعدة غير الموثقة:** لا يُسمح بإضافة أو اعتماد أي حقول غير موثقة مثل مؤشرات الحالة الثنائية للتشغيل أو الجاهزية، زمن التشغيل، الطوابع الزمنية للتهيئة أو البدء أو الإيقاف، عدادات الطلبات النشطة أو المنتظرة، السعة المتاحة، رقم الإصدار، حالة الاعتماديات أو الصحة التفصيلية، استهلاك الذاكرة، أو آخر خطأ؛ بل حتى أسماء حقول الحالة نفسها لا تُعتمد كخصائص نهائية قبل حسم شكل النوع (`Explicit Constraint`).

## 06. Internal Coverage

### 06.1 Confirmed Source Usages

التغطية المثبتة في الوثيقة المعمارية تقتصر على مواضع الإرجاع والاستخدام التالية:
1. نوع المخرج في `GatewayContract.getStatus()` (§21 L1107).
2. نوع المخرج في `Gateway.getStatus()` المفوّض إلى `this.lifecycle.getStatus()` (§20.1 L833–L835).
3. الحالة المرجعة من `LifecycleManager.getStatus()` والمقروءة عند فحص الجاهزية في مثال `RequestReceiver` (§20.1 L834, §21.1 L1192).

أي حقول تفصيلية أخرى لـ `GatewayStatus`: **`Unspecified in Architecture`**.

### 06.2 Documented Lifecycle States (Reference Only — Not a Finalized Schema)

الحالات السبع الموثقة في §7.1 (L284) و§20.4 (L929–L941) لدورة حياة المحرك هي:
1. `Created`
2. `Initializing`
3. `Ready`
4. `Running`
5. `Stopping`
6. `Stopped`
7. `Failed`

> **تنبيه معماري:** تمثل القائمة أعلاه **حالات دورة الحياة الموثقة (`Documented Lifecycle States`)** لـ `Lifecycle Manager`، ولا تُعد مخططًا نهائيًا (`Schema`) لـ `GatewayStatus`؛ ولا يُفترض أن `GatewayStatus` مجرد تعداد (`Enum`) أو كائن مركب قبل صدور القرار المعماري المعلق (`BE-PD-01`).

## 07. Responsibility Ownership

*Derived View — Authoritative Source: [Ownership_Registry.csv](../../../04_Shared/Ownership/Ownership_Registry.csv) (`OWN-013`)*

| Concern | Owner ID | Ownership Boundary Note |
|---|---|---|
| `GatewayStatus` Type Definition Scope | `BE-C073` (`OWN-013`) | ملكية نطاق تعريف النوع فقط؛ الشكل النهائي وموضع الملف غير محسومين (`Unresolved`) |
| Actual Lifecycle State Management | `BE-C051` (`Lifecycle Manager`) | إدارة الحالة التشغيلية الفعلية والانتقالات (بما في ذلك `core/lifecycle/lifecycle.types.ts`) |
| Public Gateway `getStatus()` Operation Definition | `BE-C063` (`OWN-011`) | تحديد واجهة الاستعلام العامة عن الحالة |
| Gateway Public Operation Implementation & Delegation | `BE-C052` (`Gateway`) | تفويض `getStatus()` إلى `LifecycleManager` |

- لا يمتلك `BE-C073` القيمة التشغيلية الحالية لحالة البوابة.

## 08. Data Ownership

- يمثل `BE-C073` **نوعًا لتمثيل البيانات (`Data Structure Type`)** وليس مخزن بيانات، ولا يمتلك بيانات أعمال أو لقطات تشغيلية فعلية (التي تظل لدى `BE-C051` `Lifecycle Manager`).

## 09. State Ownership

- لا يمتلك `GatewayStatus` آلة حالات (`State Machine`)، ولا انتقالات حالات (`State Transitions`)، ولا مخزن حالات (`State Store`)، ولا آلية حفظ دائم (`Persistence`).

## 10. Resource Ownership

`N/A` — لا توجد موارد تشغيلية مستقلة مملوكة لـ `BE-C073` (متوافق مع تصنيفه كبنية بيانات).

## 11. Required Dependencies

*Authoritative Registry: [Dependency_Registry.csv](../../../04_Shared/Dependencies/Dependency_Registry.csv)*

- **Confirmed Direct Dependencies:** **0** اعتماديات مباشرة مثبتة من `BE-C073` نحو أي مكون آخر.
- **منع العلاقة العكسية:** يُمنع تسجيل اعتماد مباشر من `BE-C073` على `BE-C051` (`Lifecycle Manager`)؛ إذ إن `BE-C051` هو المستهلك/المنتج التشغيلي لتمثيل الحالة، ويجب تجنب خلق دورة أو اعتماد عكسي يجعل تعريف النوع معتمدًا على المكون التشغيلي الذي يستخدمه.
- **تفصيل تصميمي معلق (`Pending Design Detail`):** قد يرتبط التعريف النهائي لـ `BE-C073` مستقبلًا بتمثيل حالات دورة الحياة (المشار إليه في مسار `core/lifecycle/lifecycle.types.ts` ضمن §16.1 L536)، لكن موضع التعريف وشكل العلاقة يبقيان غير محسومين حتى حسم القرار المعلق (`BE-PD-01`).

## 12. Optional Dependencies

`TBD — Pending Stage 03 Analysis` *(لا توجد اعتمادية اختيارية مثبتة؛ يعتمد أي ربط إضافي على قرار `BE-PD-01`)*.

## 13. Conditional Dependencies

`TBD — Pending Stage 03 Analysis` *(لا توجد اعتمادية مشروطة مثبتة)*.

## 14. Consumers

*Authoritative Registry: [Dependency_Registry.csv](../../../04_Shared/Dependencies/Dependency_Registry.csv)*

- **Confirmed Direct Consumers (Registered):**
  - `BE-C063` (`Gateway Contract` — `DEP-009`): استهلاك نوع المخرج في تعريف `getStatus(): GatewayStatus` (`Return Type Definition`, §21 L1107).
  - `BE-C051` (`Lifecycle Manager` — `DEP-020`): إنتاج وإرجاع قيمة متوافقة مع `GatewayStatus` من `lifecycle.getStatus()` (`State Representation`, §20.1 L834, §21.1 L1192).
  - `BE-C052` (`Gateway` — `DEP-015`): عرض وإرجاع نتيجة `GatewayStatus` في `getStatus()` عبر التفويض إلى `LifecycleManager` (`Status Exposure`, §20.1 L833–L835).
- **Indirect / Derived Consumers (`Derived — Pending Review`):**
  - `BE-C013` (`Request Receiver` — `BE-G005`): يفحص جاهزية التشغيل بمقارنة نتيجة `this.lifecycle.getStatus() !== "Running"` في مثال §21.1 (L1192) — عبر `BE-C051`.
  - `BE-C048` (`Health Monitor` — `BE-G023`): يقرأ حالة الحياة من `LifecycleManager` وفق §16.3 (L633) و§22.3 (`SH-36` L1359).

## 15. Required Contracts

`N/A` — `TBD — Pending Definition Decision` *(لا يستهلك `BE-C073` أي عقد من العقود التسعة حاليًا)*.

## 16. Provided Contracts

`N/A` — لا يُعد `BE-C073` عقدًا أساسيًا مستقلاً، بل يُوفر تمثيل نوع البيانات المعاد من عملية `getStatus` في `BE-C063`.

## 17. Required Data

- `TBD — Pending Definition Decision` *(الارتباط المستقبلي بتمثيل حالات دورة الحياة السبع غير محسوم في المصدر)*.

## 18. Provided Data

- تمثيل نوع البيانات التعريفي لحالة البوابة (`GatewayStatus Type Definition`) لعمليات الاستعلام عن الحالة (`BE-C063`, `BE-C051`, `BE-C052`).

## 19. Lifecycle Relationships

- يعكس `GatewayStatus` في نموذج §20.1/§21.1 نتيجة الحالة المرتبطة بدورة حياة المحرك التي يديرها `BE-C051`.
- **لا يمتلك `BE-C073` دورة حياة تشغيلية مستقلة**، ولا يملك عمليات تهيئة أو تحديث أو إتلاف.

## 20. Configuration Relationships

`N/A` — لا يستهلك أو يدير أي إعدادات؛ قد تعكس حالة البوابة نجاح أو فشل تهيئة الإعدادات في `BE-C051`, لكن هذا يظل خارج نطاق `BE-C073` حتى قرار التصميم النهائي.

## 21. Cross-System Relationships

- لا يوجد أي دليل معماري على إرسال `GatewayStatus` بصورته الداخلية إلى `Frontend`.
- يجب عدم الخلط بين المفاهيم المستقلة التالية:
  - `GatewayStatus` (تمثيل حالة محرك `API Engine` في الباك إند — `BE-C073`).
  - `Health Response` و`Readiness Response` (مخرجات مراقبة الصحة والجاهزية في `BE-C048` — `liveness ≠ readiness`).
  - `Module Capability Status` (`BE-C110` `GET /system/capabilities`).
  - `Frontend Application Status` (حالة تطبيق الفرونت إند).
- Authoritative Registry: [Integration_Registry.csv](../../../04_Shared/Cross_System/Integration_Registry.csv).

## 22. Design Order Reference

*Derived View — Authoritative Source: [Component_Order.csv](../../../05_Order/Component_Order.csv) (`BE-C073`)*

- **Design Order:** `TBD — Pending GatewayStatus Definition Decision` *(تم ربطه في السجل المركزي بحالة `Pending Contract Dependency Reconciliation` لحين حسم `BE-PD-01`)*.
- **القيد النسبي:** يجب تحديد تعريف `GatewayStatus` بدرجة كافية قبل اعتماد التوقيع النهائي لعملية `getStatus()` في `BE-C063`؛ ولا يلزم إنهاء تنفيذ `Lifecycle Manager` (`BE-C051`) بالكامل قبل تعريف هذا النوع.

## 23. Implementation Order Reference

*Derived View — Authoritative Source: [Component_Order.csv](../../../05_Order/Component_Order.csv) (`BE-C073`)*

- **Implementation Order:** `TBD — Pending GatewayStatus Definition Decision`.

## 24. Pending Decisions

*Derived View — Authoritative Source: [Pending_Decisions.csv](../../../04_Shared/Decisions/Pending_Decisions.csv)*

- **`BE-PD-01` (القرار المرجعي المسجل مسبقًا):** يظل الشكل النهائي لـ `GatewayStatus` غير محسوم (§7.3 L309, §14 #1 L503, §16.5 L673). الجوانب الواجب حسمها في مرحلة `Contracts Design` (Stage 05) دون استباق هنا هي:
  1. التمثيل النهائي للنوع (`Final representation`).
  2. طبيعة العلاقة مع حالات دورة الحياة (`Relationship with lifecycle states`).
  3. ملكية تعريفات دورة الحياة الأساسية (`BE-C051` / `lifecycle.types.ts` مقابل `interfaces/`).
  4. الفصل بين معلومات الحالة العامة ومعلومات الحالة الداخلية (`Public versus internal status information`).
  5. موضع الملف النهائي للعقد/النوع (`Final contract location`).
- **`BE-PD-07` (سياقي):** تفاصيل سياسة الإغلاق الآمن في `BE-C051` التي تؤثر على سلوك حالات الإيقاف.

## 25. Constraints

1. الحفاظ على تصنيف `Component Type = Data Structure` و`Architecture Status = Unresolved` دون ترقيتهما إلى `Contract` أو `Approved`.
2. عدم اختراع حقول أو خصائص أو مسار ملف جديد.
3. عدم إنشاء اعتماد عكسي من `BE-C073` إلى `BE-C051`.
4. إبقاء القرار النهائي للشكل والتمثيل معلقًا ضمن `BE-PD-01`.

## 26. Conflicts and Gaps

*Authoritative Registry: [Conflicts_And_Gaps.csv](../../../04_Shared/Decisions/Conflicts_And_Gaps.csv)*

- **Architecture Gap (`Unresolved`):** غياب تعريف صريح وموقع ملف محدد لـ `GatewayStatus` في §16.1 و§21 مقابل استخدامه الصريح في `BE-C063`, `BE-C052`, و`BE-C051` (مغطى بالفعل ضمن `BE-PD-01`).
- **Conflicts Detected:** لا يوجد تعارض معماري مع بقية مكونات النظام طالما حُفظ الفصل عن `Lifecycle Manager` و`Health Monitor`.

## 27. Validation Status

Draft Validated (BE-G029 Scope Only)

## 28. Approval Status

Pending Owner Approval
