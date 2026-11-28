# BE-C064 — Route Contract

## 01. Identification

| Field | Value |
|---|---|
| Component ID | BE-C064 |
| Component Name | Route Contract |
| Group ID | BE-G029 |
| Group Name | Gateway & Route Contracts |
| System | Backend |
| Parent System | Backend API Engine |
| Core Contract Number | 2 of 9 |
| Current Stage | Stage 03 — Dependency & Ownership Mapping |
| Analysis Status | Analysis Draft Completed |

## 02. Classification

| Field | Value |
|---|---|
| Component Type | Contract |
| Architecture Status | Partially Approved |
| Architecture Path | `src/infrastructure/api-engine/interfaces/route.contract.ts` |
| Design Complexity | Medium |
| Required Design Level | Standard Technical Design |
| Architecture Scope | V1 Active Architecture Scope |

## 03. Architecture References

- **Architecture Section:** §4.1, §5.1, §7.2–§7.4, §8, §9, §14 #1/#2/#5/#8, §16.1, §16.4–§16.6, §19, §20.1, §20.3, §20.5, §21, §21.1, §21.3, §22
- **Source Reference:** [Final_Backend_Architecture_Report_Updated.md](../../../../00_Previous_Stages/01_Architecture_Baseline/Final_Backend_Architecture_Report_Updated.md) — §4.1 L139, L144; §5.1 L185–L187; §7.2 L295; §7.3 L300, L309; §7.4 L320–L328; §8 L362–L369, L378; §14 #1/#2/#5/#8 L503–L510; §16.1 L547; §16.4 L646; §16.5 L664, L673; §16.6 L677, L681; §19 L790–L791; §20.1 L837–L839; §20.3 L908–L913; §20.5 L957–L970; §21 L1112–L1122, L1163, L1166–L1174, L1185; §21.1 L1208–L1210; §21.3 L1266, L1269–L1285; §22.1 (`IN-06`, `IN-07`, `IN-13`, `IN-14`) L1319–L1327; §22.3 (`SH-27`) L1350
- **Grouped Inventory Reference:** [Backend_Technical_Inventory_Grouped_V1.md](../../../../00_Previous_Stages/02_Technical_Inventory/Backend_Technical_Inventory_Grouped_V1.md) (`BE-C064`)

## 04. Architectural Responsibility

**الغرض المعماري:** تحديد الشكل التعاقدي للمسارات التي يتم تسجيلها داخل محرك `Backend API Engine` (`Explicit in Architecture`, §7.3 L300, §16.5 L664, §21 L1112–L1122). يعمل العقد كحد هندسي يربط تسجيل المسارات بعمليات التوجيه وحل السياسات والمصادقة والصلاحيات والتفويض للتنفيذ، دون أن يعتمد المحرك على تفاصيل تنفيذ الموديولات التجارية.

**المسؤوليات التعريفية لـ `BE-C064`:**
يمتلك تعريف حقول عقد المسار التالية:
1. هوية المسار (`id`).
2. الارتباط بالموديول (`module`).
3. الارتباط بالوظيفة (`featureId`).
4. مسار `HTTP` (`path`).
5. طريقة `HTTP` (`method`).
6. متطلب المصادقة (`authenticationRequired`).
7. الصلاحية المطلوبة (`permission`).
8. مرجع سياسة التنفيذ (`policy`).
9. تعريف المعالج المسجل (`handler`).

> يمتلك `BE-C064` **التعريف التعاقدي فقط** لهذه الخصائص، ولا يمتلك تنفيذ أي مسؤولية تشغيلية مرتبطة بها.

## 05. Responsibility Boundaries

يجب الفصل الصارم بين تعريف `RouteContract` والحدود الثمانية التالية:

1. **حد هوية المسار (`Route Identity Boundary`):** الخاصية `id` تمثل معرف المسار في النموذج التوضيحي؛ ولا يعتمد `BE-C064` قواعد تكوين المعرف، أو نطاق التفرد النهائي، أو صيغة المعرفات أو ترقيم الإصدارات ما لم تنص عليها المعمارية. يتولى `Request Router` (`BE-C025`) مسؤولية اكتشاف تعارضات التسجيل ضمن نطاقه.
2. **حد الارتباط بالموديول (`Module Association Boundary`):** الخاصية `module` تربط المسار بالموديول المعني اسميًا في النموذج التوضيحي؛ ولا تجعل `BE-C064` مالكًا لـ `Module Registry` (`BE-C004`) ولا تجعله معتمدًا على تنفيذ الموديولات التجارية. وتُحلل آلية ربط تعريف الموديول بالمسارات ضمن المجموعة المختصة (`BE-G002` / `BE-G042`).
3. **حد الارتباط بالوظيفة (`Feature Association Boundary`):** الخاصية `featureId` تربط المسار بالوظيفة المسجلة (§4.1 L139, §5.1 L185, §21 L1115). يجب الفصل بين: معرف الوظيفة (`BE-C064`)، تسجيل الوظيفة (`BE-C006`)، حل الاعتماديات (`BE-G003`)، حالة إتاحة القدرة (`BE-C010` / `BE-C100`)، وتنفيذ الوظيفة (`BE-C081`). يمتلك `BE-C064` تعريف الحقل فقط؛ بينما يفحص `Request Dispatcher` (`BE-C026`) الإتاحة عبر `Availability Reader` (`BE-C108`) قبل استدعاء `handler` (§21.1 L1209). لا يجوز اختراع فحص إتاحة داخل العقد أو معاملة `featureId` كبديل عن الصلاحية (`permission`).
4. **حد التوجيه (`Routing Boundary`):** `path` و`method` جزء من تعريف المسار؛ بينما يمتلك `Request Router` (`BE-C025`) تسجيل المسارات، ومطابقتها، وحلها، ومعالجة تعارضاتها، وحالات `404/405` (§7.4 L327, §22.1 L1326). تبقى صيغة معاملات المسار النهائية معلقة (`BE-PD-01`، §7.3 L309, §16.5 L673) ولا يُعتمد أسلوب إطار `Express` أو تعبيرات نمطية غير موثقة.
5. **حد المصادقة (`Authentication Boundary`):** الخاصية `authenticationRequired` تمثل متطلب المصادقة المرتبط بالمسار؛ بينما ينفذ `Authentication Manager` (`BE-C018`) ومزوّد المصادقة (`BE-C113`) التحقق من الهوية. لا يتحقق `BE-C064` من الرموز أو الجلسات أو بيانات الاعتماد ولا يعالج فجوة تجديد الرمز (`GAP-002`) هنا.
6. **حد الصلاحيات (`Authorization Boundary`):** الخاصية `permission` تمثل متطلب الصلاحية على مستوى المسار؛ بينما يتعامل `Authorization Manager` (`BE-C019`) ومزوّد الصلاحيات (`BE-C114`) مع قرار السماح (`BE-C069`). لا يمنح `BE-C064` صلاحية ولا يُغني عن صلاحيات السجلات والأعمال داخل الموديول وقاعدة البيانات (§9 L385).
7. **حد السياسة (`Policy Boundary`):** ترتبط الخاصية `policy` بعقد `BE-C070` (`Execution Policy Contract`)؛ مع الفصل بين: تعريف سياسة المسار، وعقد `Execution Policy Contract` (`BE-C070`)، وإعدادات المحرك (`BE-C038`)، والسياسة العامة، وسياسة الموديول، والسياسة الفعلية للطلب (`Effective Request Policy` المملوكة لـ `BE-C039`)، والتطبيق التشغيلي للسياسة. لا يمتلك `BE-C064` حل السياسات ولا قواعد الأولوية بينها.
8. **حد المعالج (`Handler Boundary`):** تعتمد الخاصية `handler` في النموذج الحالي على `BE-C072` (`ExecutionContext`)، ويستدعيها `Request Dispatcher` (`BE-C026`) وفق الضوابط المعمارية. ينتمي المعالج إلى طبقة الموديول (`BE-C080`) لا إلى العقد؛ مع الحفاظ الصارم على الفصل بين `Request Runtime` (`BE-C058`) و`ExecutionContext` (`BE-C072`) والمعالج المسجل والعملية التجارية (`BE-C081`). يُمنع تمرير كامل `RequestRuntime` إلى المعالج بديلًا عن `ExecutionContext` (§7.2 L295, §16.4 L657).
9. **الحقول المستبعدة غير الموثقة:** لا يُسمح بإضافة خصائص غير موجودة في §21 مثل رقم الإصدار، معرف المستأجر، اسم المسار أو وصفه، مخطط التحقق، البرمجيات الوسيطة، الوسوم، سياسة التخزين المؤقت أو إعادة المحاولة، الأدوار المطلوبة، أو مخطط الاستجابة (`Explicit Constraint`).

## 06. Internal Coverage

### Source-Derived Illustrative Contract — Not Production-Final

الحقول التسعة التالية منقولة حرفيًا عن التعريف التوضيحي في §21 (L1112–L1122)؛ جميع الأنواع إرشادية وليست توقيعًا إنتاجيًا نهائيًا (`Not Production-Final`, §7.3 L309, §16.5 L673, §19 L791, §21 L1099):

| Field | Illustrative Type (§21 L1114–L1121) | Meaning |
|---|---|---|
| `id` | `string` | Route identifier |
| `module` | `string` | Module association |
| `featureId` | `string` | Feature identifier |
| `path` | `string` | Route path |
| `method` | `string` | HTTP method |
| `authenticationRequired` | `boolean` | Authentication requirement |
| `permission` | `string \| null` | Required permission |
| `policy` | `ExecutionPolicyContract` | Route execution policy (`BE-C070`) |
| `handler` | `(context: ExecutionContext) => Promise<unknown>` | Registered execution handler (`BE-C072`) |

## 07. Responsibility Ownership

*Derived View — Authoritative Source: [Ownership_Registry.csv](../../../04_Shared/Ownership/Ownership_Registry.csv) (`OWN-012`)*

- يمتلك `BE-C064` حصريًا **تعريف عقد المسار المسجل (`Registered Route Contract Definition` — `OWN-012`)**، ويشمل نطاق الحقول التعاقدية الموثقة وعلاقاتها بالتعريفات الأخرى.
- **ما لا يمتلكه:** القيم التشغيلية الفعلية لجميع المسارات، سجل المسارات (`BE-C025`), حالة الموديول (`BE-G004`), حالة إتاحة الوظيفة (`BE-C010`/`BE-C100`), لقطة السياسة الفعالة (`BE-C039`), أو تنفيذ المعالج (`BE-C080`).

## 08. Data Ownership

- يمتلك تعريف هيكل بيانات العقد فقط (`OWN-012`).
- تبقى البيانات التشغيلية وقيم المسارات المخزنة عند الجهات المسؤولة عن التسجيل والتنفيذ (`BE-C025`, `BE-C058`, الموديولات). لا يُعد `RouteContract` كيان قاعدة بيانات أو مخزن حالة تشغيلية.

## 09. State Ownership

- لا يمتلك `BE-C064` أي حالة تشغيلية (لا حالة مسارات مسجلة، ولا حالة إتاحة وظيفة، ولا حالة سياسة طلب، ولا حالة مصادقة/صلاحيات).

## 10. Resource Ownership

`N/A` — لا يمتلك `BE-C064` أي موارد خارجية أو تشغيلية مستقلة.

## 11. Required Dependencies

*Authoritative Registry: [Dependency_Registry.csv](../../../04_Shared/Dependencies/Dependency_Registry.csv)*

- `DEP-010`: `BE-C064 → BE-C070` (`Execution Policy Contract` — Contract): مثبت من خاصية `policy` (§21 L1120).
- `DEP-011`: `BE-C064 → BE-C072` (`ExecutionContext` — Data Structure Definition): مثبت من توقيع `handler` التوضيحي (§21 L1121).
- **قيود الاتجاه:** لا يعتمد `BE-C064` على تنفيذ البوابة (`BE-C052`) ولا يعتمد على `Policy Resolver` (`BE-C039`)؛ الاتجاه الصحيح هو `BE-C039 → BE-C064` (`DEP-002`).

## 12. Optional Dependencies

`TBD — Pending Stage 03 Analysis` *(لا توجد اعتمادية اختيارية مثبتة؛ ربط مخطط التحقق من الطلب في `BE-C016` مسجل ضمن القرار المعلق `BE-PD-01`)*.

## 13. Conditional Dependencies

`TBD — Pending Stage 03 Analysis` *(لا توجد اعتمادية مشروطة مثبتة)*.

## 14. Consumers

*Authoritative Registry: [Dependency_Registry.csv](../../../04_Shared/Dependencies/Dependency_Registry.csv)*

- **Confirmed Direct Definition & Functional Consumers (Registered):**
  - `BE-C063` (`Gateway Contract` — `DEP-006`): يستخدم `RouteContract` في تعريف عملية `registerRoute` (§21 L1108).
  - `BE-C052` (`Gateway` — `DEP-014`): يستقبل `RouteContract` ويمرر تسجيله إلى الموجه (§20.1 L837–L839).
  - `BE-C054` (`Gateway Bootstrap` — `DEP-018`): يستقبل مجموعة مسارات `Iterable<RouteContract>` ويسجلها عبر البوابة (§20.3 L908–L913).
  - `BE-C025` (`Request Router` — `DEP-021`): يخزن تعريف المسار ويحله أثناء معالجة الطلب لتثبيت `runtime.route` (§20.1 L838, §20.5 L957, §22.1 L1326).
  - `BE-C026` (`Request Dispatcher` — `DEP-022`): يقرأ `route.featureId` لفحص الإتاحة ويستدعي `route.handler(context)` (§20.5 L969, §21.1 L1208–L1210).
  - `BE-C039` (`Policy Resolver` — `DEP-002`): يستهلك بيانات المسار وسياسته عبر `resolve(runtime.route)` (§20.5 L958, §22.3 L1350).
  - `BE-C069` (`Authorization Contract` — `DEP-012`): يستند إلى `RouteContract` في توقيع `authorize(userId, route)` التوضيحي (§21 L1163).
  - `BE-C019` (`Authorization Manager` — `DEP-023`): يستخدم بيانات الصلاحيات المرتبطة بالمسار عبر عقد الصلاحيات (§20.5 L960, §22.1 L1320).
- **Consumer / Reference Relationships Pending Group Analysis (`Derived — Pending Review`):**
  - `BE-C018` (`Authentication Manager` — `BE-G007`): مثال §20.5 (L959) يمرر `(request, runtime)` دون إثبات استيراد مباشر لـ `BE-C064`؛ يرتبط عبر متطلب `authenticationRequired` في `runtime.route` (§21 L1118) — يُتحقق منه عند تحليل `BE-G007`.
  - `BE-C016` (`Request Validator` — `BE-G006`): مثال §20.5 (L964) يمرر `runtime.route` مع بقاء ربط مخطط التحقق بالمسار غير محسوم في §21 — يُتحقق منه عند تحليل `BE-G006`.
  - `BE-C005` / `BE-C012` (`Module Registration` / `Module Manager` — `BE-G002`/`BE-G004`): يجمع المسارات من الموديولات (`getRoutes()` في §4.1 L139، §21.3 L1281) ويمررها عبر `Application Core`؛ لا يُفترض استيراد مباشر قبل تحليل `BE-G002`/`BE-G004`.
  - `BE-C058` (`Request Runtime` — `BE-G027`): يحتفظ بحقل `runtime.route` للمسار المحلول للطلب النشط (§16.4 L646, §21.2 L1235) دون أن يمتلك `BE-C064` كائن Runtime.
  - `BE-C080` (`Module API / Handler` — `BE-G036`): يعرّف بيانات المسار الوصفية في `modules/<name>/api/` وفق الشكل التوضيحي (§5.1 L185, §21.3 L1269–L1278).

## 15. Required Contracts

- `BE-C070` (`Execution Policy Contract` — `DEP-010`).

## 16. Provided Contracts

- يوفر `BE-C064` نفسه بوصفه **العقد الأساسي رقم 2 من 9** (`Route Contract`) على حدود `src/infrastructure/api-engine/interfaces/route.contract.ts` ويُعاد تصدير نوعه عبر `src/infrastructure/api-engine/index.ts` (§21.3 L1266).

## 17. Required Data

- `BE-C072` (`ExecutionContext` — `DEP-011`، غير محسوم نهائيًا) لتحديد معامل المعالج المسجل في العقد.

## 18. Provided Data

- تعريف هيكل بيانات المسار (`Route Metadata` + `Policy Reference` + `Handler Signature Boundary`) للاستهلاك من عقود ومكونات المحرك.

## 19. Lifecycle Relationships

- لا توجد دورة حياة تشغيلية مستقلة لـ `BE-C064` (`Route Contract`).
- يرتبط توقيت تسجيل تعريفات المسارات بمرحلة الإقلاع عبر `BE-C005` / `BE-C012` و`BE-C054` و`BE-C025` قبل بدء استقبال الطلبات (§4 L119–L130, §4.1 L144, §20.3 L911–L913). لا تُخترع دورة حياة ديناميكية أو تسجيل مسارات أثناء التشغيل الحي (`Unspecified in Architecture`).

## 20. Configuration Relationships

- يحتوي تعريف المسار على مرجع لسياسة التنفيذ الخاصة بالمسار (`BE-C070`)، وتُدمج مع إعدادات المحرك (`BE-C038`) عبر `BE-C039` (`Policy Resolver`) أثناء معالجة الطلب. لا يمتلك `BE-C064` إعدادات المحرك أو الموديول.

## 21. Cross-System Relationships

- **الاستقلال عن Frontend:** لا يحصل Frontend على البنية الداخلية الكاملة لـ `RouteContract` (وبالأخص: `handler`, التفاصيل الداخلية للموديول، السياسات الداخلية، وآليات الصلاحيات الداخلية).
- لا يتحول `RouteContract` تلقائيًا إلى `Network API Schema` للعميل؛ أي معلومات قدرات أو واجهات متاحة للفرونت تخضع لعقد شبكي أو واجهة قدرات مخصصة مثل `BE-C110` (`GET /system/capabilities`، §9 L385) في المراحل اللاحقة (Stages 05 & 07).
- Authoritative Registry: [Integration_Registry.csv](../../../04_Shared/Cross_System/Integration_Registry.csv).

## 22. Design Order Reference

*Derived View — Authoritative Source: [Component_Order.csv](../../../05_Order/Component_Order.csv) (`BE-C064`)*

- **Design Order:** `TBD — Pending Contract Dependency Reconciliation` (`Order_Revision: 0`).
- **قيود الترتيب النسبية:** يلزم نضج `BE-C070` (`Execution Policy Contract`) و`BE-C072` (`ExecutionContext`) قبل اكتمال التصميم النهائي لـ `BE-C064`؛ كما يسبق استقرار `BE-C064` اكتمال التصميم النهائي لـ `BE-C063` والمستهلكين المعتمدين عليه (`BE-C039`, `BE-C025`, `BE-C026`, `BE-C069`, `BE-C019`). يُسمح بإعداد المسودات التكرارية بالتوازي، ولا تمثل هذه القيود ترتيب تشغيل `Runtime`.

## 23. Implementation Order Reference

*Derived View — Authoritative Source: [Component_Order.csv](../../../05_Order/Component_Order.csv) (`BE-C064`)*

- **Implementation Order:** `TBD — Pending Contract Dependency Reconciliation` (`Order_Revision: 0`).

## 24. Pending Decisions

*Derived View — Authoritative Source: [Pending_Decisions.csv](../../../04_Shared/Decisions/Pending_Decisions.csv)*

- **`BE-PD-01`:** الشكل النهائي لعقد المسار، وربط مخطط التحقق من الطلب بالمسار، وتمثيل معاملات المسار، والتعريف النهائي لـ `ExecutionContext` (`BE-C072`)، وتوقيع المعالج النهائي، ومتطلبات التحقق التعاقدية النهائية.
- **`BE-PD-02`:** مصادر `scope`/`tenant` وهيكلة مزودي المصادقة والصلاحيات المرتبطة بـ `BE-C069`.
- **`BE-PD-05`:** التعريف والقيم النهائية لـ `ExecutionPolicyContract` (`BE-C070`).
- **`BE-PD-08`:** الشكل النهائي لـ `Module Manifest` ومصدر `routes` وعقود الإتاحة المرتبطة بـ `featureId`.

## 25. Constraints

1. الاعتماد التوضيحي على §21 فقط دون ترقيته إلى عقد إنتاج نهائي قبل `Stage 05`.
2. عدم إضافة أي خصائص غير موثقة إلى `RouteContract`.
3. الحفاظ على استقلال العقد عن إطار `Express` وعن تنفيذ الموديولات التجارية وقاعدة البيانات.
4. عدم منح `BE-C064` ملكية سجل المسارات، أو حل السياسات، أو قرار الصلاحيات، أو فحص الإتاحة، أو تنفيذ المعالج.
5. عدم تمرير `RequestRuntime` إلى `handler` بدلًا من `ExecutionContext`.

## 26. Conflicts and Gaps

*Authoritative Registry: [Conflicts_And_Gaps.csv](../../../04_Shared/Decisions/Conflicts_And_Gaps.csv)*

- **Conflicts Detected:** لا يوجد تعارض معماري مباشر؛ الفجوة الوحيدة المسجلة عبر الوثيقتين بخصوص `featureId` / قدرات الإتاحة موثقة مسبقًا في `GAP-004`، وبخصوص المصادقة في `GAP-002` (خارج مسؤولية هذا العقد).
- **Unspecified Technical Details (`Unspecified in Architecture`):** قواعد تكوين ونطاق تفرد `id`، صيغة معاملات المسار، ربط مخطط التحقق، وتوقيع `handler` النهائي.

## 27. Validation Status

Draft Validated (BE-G029 Scope Only)

## 28. Approval Status

Pending Owner Approval
