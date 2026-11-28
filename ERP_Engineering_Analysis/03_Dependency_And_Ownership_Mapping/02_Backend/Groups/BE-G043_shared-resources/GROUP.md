# BE-G043 — Shared Resources

## 01. Group Information

| Field | Value |
|---|---|
| Group ID | BE-G043 |
| Group Name | Shared Resources |
| System | Backend |
| Architecture Area | Shared |
| Architecture Path | `src/shared/` |
| Architecture Section | §2 #5, §3, §3.1–3.2, §5.3, §13 #1, §15 |
| Total Inventory Items | 3 (`BE-C105`, `BE-C106`, `BE-C107`) |
| Group Inventory Status | ضمن الحصر الحالي؛ حالة التصميم حسب المصدر (All 3 items: `Approved`) |
| Design Complexity (Organizational) | Low (inherited across `BE-C105`–`BE-C107`) |
| Required Design Level (Organizational) | `Basic Specification` (`BE-C105`, `BE-C107`) / `Standard Technical Design` (`BE-C106`) |
| Current Stage | Stage 03 |
| Analysis Scope | Dependency & Ownership Mapping |
| Analysis Status | Analysis Draft Completed |

## 02. Source References

- Authoritative Grouped Inventory: `../../00_Previous_Stages/02_Technical_Inventory/Backend_Technical_Inventory_Grouped_V1.md` (§5 `BE-G043`, §6 `BE-C105`–`BE-C107`)
- Authoritative Backend Architecture: `../../00_Previous_Stages/01_Architecture_Baseline/Final_Backend_Architecture_Report_Updated.md`:
  - §2 #5 (Governing Principles — `shared` stability & non-accidental storage), L55
  - §3 (Final Project Structure — `src/shared/{types,contracts,utils}/`), L82–L85
  - §3.1 (Layer Responsibilities — `shared` responsibilities & exclusions), L101
  - §3.2 (Dependency Directions — `core/infrastructure/modules → shared`; `shared ↛ core/infrastructure/modules`), L107–L110
  - §5.3 (`business/types` & `errors` — module-local unless genuinely general), L204
  - §13 #1 (Implementation Roadmap — Foundation), L488
  - §15 (Approved Summary — 4-zone Modular Monolith), L516
- Frontend Reference (Independence Check Only): `../../00_Previous_Stages/01_Architecture_Baseline/Frontend_Architecture_Master.txt` — §2.2 (Frontend remains an independent project), L135

## 03. Group Purpose

الغرض من مجموعة `Shared Resources` هو توفير منطقة هندسية مشتركة داخل الباك إند (`src/shared/`) تحتوي على الموارد العامة والمستقرة القابلة لإعادة الاستخدام عبر أنظمة وموديولات التطبيق دون ربطها بتطبيق ERP معين أو موديول تجاري محدد (`Explicit in Architecture`, §2 #5 L55, §3.1 L101).

تساعد المجموعة على:
- توحيد الموارد البرمجية العامة الحقيقية (`types`, `contracts`, `utils`).
- الحفاظ على الحدود المعمارية الصارمة بين الطبقات الأربع.
- تقليل التكرار غير الضروري عند ثبوت العمومية والاستقرار.
- منع اعتماد الموارد المشتركة على موديول تجاري معين أو طبقة تشغيلية عليا.

> **معيار الإدراج المعماري:** مجرد استخدام مورد في أكثر من موضع لا يبرر نقله تلقائيًا إلى `src/shared/`؛ المعيار الأساسي هو عمومية المورد واستقلاله الحقيقي عن مسؤوليات الأنظمة والموديولات الأخرى (§2 #5 L55, §5.3 L204).

## 04. Group Responsibility

تمتلك المجموعة المسؤوليات العامة التالية على مستوى النطاق (`src/shared/`):
1. توفير `Shared Types` (`BE-C105`).
2. توفير `Shared Contracts` (`BE-C106`).
3. توفير `Shared Utilities` (`BE-C107`).
4. الحفاظ على استقلال الموارد المشتركة عن الطبقات الأعلى (`core`, `infrastructure`, `modules`).
5. الحفاظ على عمومية واستقرار الموارد الموجودة داخل `src/shared/`.

> تمثل هذه القائمة نطاق المجموعة التنظيمي فقط، ولا تعني إنشاء أي مكونات وظيفية إضافية (مثل `Shared Manager` أو `Shared Service` أو `Shared Registry`).

## 05. Group Boundaries

مجموعة `BE-G043` لا تمتلك ولا تحتوي على:
- Application Bootstrap أو Application Lifecycle.
- Module Management أو Dependency Resolution أو Availability Management.
- API Request Processing أو API Response Processing.
- Database Infrastructure أو SQL Execution.
- Business Logic أو Business Data أو Business Operations أو Domain-Specific Rules أو Module-Specific Entities.
- العقود الداخلية الخاصة بنظام تقني معين (مثل العقود التسعة لـ Backend API Engine في `src/infrastructure/api-engine/interfaces/` أو عقود التكامل داخل `src/modules/<name>/integration/contracts/`).
- الأنواع والأخطاء الداخلية الخاصة بموديول معين (`modules/<name>/business/{types,errors}/` تبقى محلية إلا إذا ثبتت عموميتها فعليًا — §5.3 L204).
- إعدادات التشغيل الخاصة بالمكونات الأخرى (`core/config/`, `modules/<name>/config/`).
- أي `Shared Manager` أو `Shared Service` أو `Shared Registry` أو دورة حياة تشغيلية مستقلة (`Initialize`, `Start`, `Stop`, `Destroy`, `Health Check` غير موجودة في المعمارية).

## 06. Component Inventory

| Component ID | Component Name | Component Type | Architecture Path | Responsibility | Architecture Status | Design Complexity | Required Design Level | Component File |
|---|---|---|---|---|---|---|---|---|
| `BE-C105` | Shared Types | Data Structure | `src/shared/types/` | توفير الأنواع العامة والمستقرة المشتركة بين Core وInfrastructure وModules | Approved | Low | Basic Specification | [./BE-C105_shared-types.md](./BE-C105_shared-types.md) |
| `BE-C106` | Shared Contracts | Contract | `src/shared/contracts/` | توفير العقود العامة المستقرة المشتركة عبر الطبقات دون business logic خاص | Approved | Low | Standard Technical Design | [./BE-C106_shared-contracts.md](./BE-C106_shared-contracts.md) |
| `BE-C107` | Shared Utils | Utility | `src/shared/utils/` | توفير الدوال والأدوات المساعدة العامة المستقرة عبر التطبيق | Approved | Low | Basic Specification | [./BE-C107_shared-utils.md](./BE-C107_shared-utils.md) |

## 07. Internal Relationships

تضم المجموعة ثلاثة عناصر مستقلة المسؤولية ضمن علاقة احتواء تنظيمي (`Containment Relationship`) فقط:

```text
Shared Resources (BE-G043 — src/shared/)
├── Shared Types (BE-C105 — src/shared/types/)
├── Shared Contracts (BE-C106 — src/shared/contracts/)
└── Shared Utils (BE-C107 — src/shared/utils/)
```

- يمثل الرسم أعلاه علاقة احتواء تنظيمي فقط، ولا يعبر عن ترتيب تشغيل أو اتجاه اعتماديات.
- الاعتماديات الداخلية بين `BE-C105` و`BE-C106` و`BE-C107`: `TBD — Pending Explicit Dependency Analysis` (لا توجد علاقات اعتمادية مثبتة في المصدر بين المكونات الثلاثة).

## 08. External Dependencies

- **Architectural Prohibitions (`Explicit in Architecture`, §3.2 L110):**
  - `src/shared/` ممنوع من الاعتماد على: `src/core/`, `src/infrastructure/`, `src/modules/`.
- **External Libraries / Packages:** `Unspecified in Architecture` (لا توجد حزم أو مكتبات خارجية محددة لـ `src/shared/` في الوثيقة المرجعية).
- **Actual Component-Level Dependencies (Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`):**
  - **0** علاقات اعتمادية مثبتة حاليًا في نطاق `BE-G043` (`No component-level dependency has been established yet` / `TBD — Pending Stage 03 Analysis`).

## 09. External Consumers

- **Allowed Dependency Directions (`Explicit in Architecture`, §3.2 L107–L109):**
  - المناطق المسموح لها معماريًا باستخدام موارد `src/shared/` عند الحاجة هي: **Backend Core**، **Backend Infrastructure**، و**Backend Modules**.
- **Potential Consumer Systems (على مستوى التحليل العام فقط — ليست اعتماديات مؤكدة):**
  - Core Configuration (`BE-C003`)، Application Bootstrap (`BE-C002`)، Module Manager (`BE-G002`–`BE-G004`)، Backend API Engine (`BE-G005`–`BE-G032`)، Database Infrastructure (`BE-G033`–`BE-G035`)، وStandard Backend Module (`BE-G036`–`BE-G042`).
- **Actual Consumers (Derived View from `../../../04_Shared/Dependencies/Dependency_Registry.csv`):**
  - `TBD — Pending Consumer Analysis` (يتم اشتقاق المستهلكين الفعليين لكل عنصر لاحقًا فقط عند إثبات علاقة استهلاك صريحة خلال تحليل المجموعات المستهلكة).

## 10. Ownership References

*Derived View — Authoritative Source: `../../../04_Shared/Ownership/Ownership_Registry.csv`*

| Ownership ID | Owned Item | Ownership Type | Owner ID | Evidence Status |
|---|---|---|---|---|
| `OWN-001` | General Shared Types | Responsibility | `BE-C105` | Explicit in Architecture |
| `OWN-002` | General Shared Contracts | Responsibility | `BE-C106` | Explicit in Architecture |
| `OWN-003` | General Shared Utilities | Responsibility | `BE-C107` | Explicit in Architecture |

> **منع الازدواجية:** مجموعة `BE-G043` تمثل نطاقًا تنظيميًا فقط وليست مالكًا ثانيًا لنفس المسؤوليات المملوكة حصريًا لـ `BE-C105`, `BE-C106`, و`BE-C107`.

## 11. Integration References

- لا يوجد عقد HTTP مستقل أو API Endpoint خاص بالمجموعة (`N/A` — لا تمثل خدمة تشغيلية).
- لا يوجد تكامل مباشر محدد في المعمارية بين Backend `src/shared/` وFrontend `src/shared/` (`FE-G069`–`FE-G078`).
- التشابه في التسمية (`shared/`) لا يعني مشاركة نفس الملفات أو وجود حزمة برمجية موحدة؛ يظل الباك إند والفرونت إند مشروعين مستقلين (`FE Master §2.2 L135`). أي مشاركة مستقبلية لعقود بين الطرفين تخضع لتصميم مستقل في Stage 05 / Stage 07.
- Authoritative Cross-System Registry: `../../../04_Shared/Cross_System/Integration_Registry.csv` (لا توجد سجلات مطلوبة لـ `BE-G043`).

## 12. Design Order Reference

*Derived View — Authoritative Source: `../../../05_Order/Group_Order.csv` (`BE-G043`)*

- **System Design Order (Backend Shared Resources):** `01` (`Provisional — Pending Review`)
- **Group Design Order (`BE-G043`):** `01` (`Provisional — Pending Review`, Order Revision `1`)
- **Component Design Orders (`BE-C105`, `BE-C106`, `BE-C107`):** `TBD` (راجع `../../../05_Order/Component_Order.csv`)
- **ملاحظة التنفيذ التدريجي:** الترتيب `01` يعكس تبعية الطبقات المعمارية المبدئية، ولا يعني وجوب بناء جميع الأنواع والعقود والأدوات العامة مسبقًا قبل ظهور احتياجات مثبتة.

## 13. Implementation Order Reference

*Derived View — Authoritative Source: `../../../05_Order/Group_Order.csv` (`BE-G043`)*

- **System Implementation Order (Backend Shared Resources):** `01` (`Provisional — Pending Review`)
- **Group Implementation Order (`BE-G043`):** `01` (`Provisional — Pending Review`, Order Revision `1`)
- **Component Implementation Orders (`BE-C105`, `BE-C106`, `BE-C107`):** `TBD` (راجع `../../../05_Order/Component_Order.csv`)
- **التنفيذ التدريجي:** تُستكمل عناصر `src/shared/` تدريجيًا وفق الاحتياجات الفعلية المثبتة أثناء تصميم وتنفيذ الأنظمة والموديولات المستهلكة.

## 14. Pending Decisions

- لا توجد قرارات معمارية معلقة خاصة بـ `BE-G043` مسجلة في `../../../04_Shared/Decisions/Pending_Decisions.csv`.
- التفاصيل المؤجلة بطبيعتها إلى المراحل اللاحقة (Stages 04–06 — ليست قرارات معمارية معلقة جديدة): الأسماء النهائية للأنواع العامة، التعريفات التفصيلية للعقود العامة، الوظائف المساعدة الفعلية وتوقيعاتها، تنظيم الملفات الفرعية، العلاقات الفعلية مع المستهلكين، والترتيب الفردي للمكونات الثلاثة.

## 15. Conflicts and Gaps

- **Conflicts Detected:** لا توجد تعارضات معمارية مرصودة لمجموعة `BE-G043`.
- **Unspecified Architectural Details (`Unspecified in Architecture`):** لم تحدد الوثيقة المعمارية أسماء ملفات فرعية أو أنواعًا أو عقودًا أو دوال مساعدة مسماة داخل `src/shared/{types,contracts,utils}/`، وهو متوقع قبل مرحلتي Contracts Design وDetailed Component Design.
- Authoritative Registry: `../../../04_Shared/Decisions/Conflicts_And_Gaps.csv`.

## 16. Validation Status

Draft Validated (BE-G043 Scope Only)

## 17. Approval Status

Pending Owner Approval
