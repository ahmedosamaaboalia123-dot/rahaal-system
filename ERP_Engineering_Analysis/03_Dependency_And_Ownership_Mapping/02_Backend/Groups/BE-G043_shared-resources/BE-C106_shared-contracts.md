# BE-C106 — Shared Contracts

## 01. Identification

| Field | Value |
|---|---|
| Component ID | BE-C106 |
| Component Name | Shared Contracts |
| Group ID | BE-G043 |
| Group Name | Shared Resources |
| System | Backend |
| Current Stage | Stage 03 |
| Analysis Status | Analysis Draft Completed |

## 02. Classification

| Field | Value |
|---|---|
| Component Type | Contract |
| Architecture Status | Approved |
| Architecture Path | `src/shared/contracts/` |
| Design Complexity | Low |
| Required Design Level | Standard Technical Design |
| Architecture Scope | V1 Active Architecture Scope |

## 03. Architecture References

- **Architecture Section:** §2 #5, §3, §3.1–3.2, §13 #1
- **Source Reference:** `Final_Backend_Architecture_Report_Updated.md` — §2 #5 (المبادئ الحاكمة), L55; §3 (الهيكل النهائي), L84; §3.1 (مسؤوليات الطبقات), L101; §3.2 (اتجاهات الاعتماديات), L107–L110; §13 #1, L488
- **Grouped Inventory Reference:** `../../00_Previous_Stages/02_Technical_Inventory/Backend_Technical_Inventory_Grouped_V1.md` (`BE-C106`)

## 04. Architectural Responsibility

**الغرض المعماري:** توفير العقود البرمجية العامة والمستقرة المشتركة فعليًا بين أجزاء الباك إند دون الانتماء الحصري إلى نظام تقني أو موديول تجاري محدد (`Explicit in Architecture`, §2 #5 L55, §3.1 L101).

**نطاق المسؤولية:**
- توفير العقود العامة المشتركة (`General Shared Contracts`).
- دعم الفصل بين المستهلك والمزوّد عندما يكون العقد عامًا ومستقرًا فعليًا.
- الحفاظ على استقلال العقود العامة عن تفاصيل التنفيذ في الطبقات الأعلى.
- عدم امتلاك العقود الخاصة التي تملكها أنظمة تقنية أو موديولات تجارية أخرى.

## 05. Responsibility Boundaries

- **القيود على الاتجاه المعماري (`Explicit in Architecture`, §3.2 L110):** لا يجوز لـ `Shared Contracts` الاعتماد على `src/core/`, `src/infrastructure/`, أو `src/modules/`.
- **الفصل الصارم عن عقود الأنظمة والموديولات الأخرى:**
  - العقود الأساسية التسعة لـ Backend API Engine (`BE-C063`–`BE-C071`) تظل داخل `src/infrastructure/api-engine/interfaces/*.contract.ts` ولا تُنقل إلى `src/shared/contracts/`.
  - عقود التكامل بين الموديولات (`BE-C095`) تظل داخل `src/modules/<module-name>/integration/contracts/`.
  - عقود التخزين والتشغيل المتخصصة في المحرك/البنية (مثل `RateLimitStore` `BE-C111` و`IdempotencyStore` `BE-C112`) لا تُدمج تلقائيًا في `src/shared/contracts/` ما لم يثبت نقلها معماريًا.
  - لا يُجمع أي عقد داخل `src/shared/contracts/` لمجرد التشابه في التسمية؛ يجب ألا يصبح `shared` مخزنًا لكود بزنس مشترك بالصدفة (§2 #5 L55).

## 06. Internal Coverage

`Specific shared contracts are unspecified in the approved architecture.`

- يذكر المصدر مجلد `src/shared/contracts/` في §3 (L84) و§3.1 (L101) دون تسمية عقود عامة محددة أو ملفات فرعية داخله (`Unspecified in Architecture`).
- تصميم العقود التفصيلية وتوقيعاتها يندرج ضمن Stage 05 (`05_Contracts_Design`) وفق الاحتياجات المثبتة فقط.

## 07. Responsibility Ownership

*Derived View — Authoritative Source: `../../../04_Shared/Ownership/Ownership_Registry.csv` (`OWN-002`)*

| Ownership ID | Ownership Type | Owned Item | Owner ID | Evidence Status |
|---|---|---|---|---|
| `OWN-002` | Responsibility | General Shared Contracts | `BE-C106` | Explicit in Architecture |

> تخص الملكية تعريفات العقود العامة المشتركة فقط، لا تنفيذ الجهات المطبّقة لها ولا العقود الخاصة بأنظمة أخرى.

## 08. Data Ownership

N/A — Unspecified in Architecture *(لا توجد ملكية Business Data أو Runtime State محددة لهذا العنصر في الوثيقة المعمارية)*.

## 09. State Ownership

N/A — Unspecified in Architecture *(لا توجد ملكية Runtime State أو Store أو Registry محددة لهذا العنصر في الوثيقة المعمارية)*.

## 10. Resource Ownership

N/A — Unspecified in Architecture *(لا توجد ملكية External Resources محددة لهذا العنصر في الوثيقة المعمارية)*.

## 11. Required Dependencies

`No component-level dependency has been established yet.` *(TBD — Pending Further Evidence; Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`)*

- **Forbidden Dependencies (`Explicit in Architecture`, §3.2 L110):** `src/core/`, `src/infrastructure/`, `src/modules/`.
- **Internal Group Siblings:** لا يُفترض اعتماد `BE-C106` على `BE-C105` أو `BE-C107` دون تعريف أو دليل صريح (`TBD — Pending Explicit Dependency Analysis`).
- **External Packages:** `Unspecified in Architecture`.

## 12. Optional Dependencies

`No component-level dependency has been established yet.` *(TBD — Pending Further Evidence; Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`)*

## 13. Conditional Dependencies

`No component-level dependency has been established yet.` *(TBD — Pending Further Evidence; Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`)*

## 14. Consumers

- **Allowed Consumer Zones (`Explicit in Architecture`, §3.2 L107–L109):** `Core`, `Infrastructure`, `Modules`.
- **Actual Component Consumers:** `TBD — Pending Consumer Analysis` *(تُحدد لاحقًا من `../../../04_Shared/Dependencies/Dependency_Registry.csv`؛ ولا تُمنح جميع المكونات علاقة `Required Dependency` على `BE-C106` افتراضيًا)*.

## 15. Required Contracts

لا يوجد عقد مطلوب محدد يمكن تسجيله دون دليل (`TBD — Pending Further Evidence`).

## 16. Provided Contracts

`Unspecified in Architecture` *(لا توجد أسماء عقود عامة محددة تابعة صراحةً لـ `src/shared/contracts/` في الوثيقة المعمارية؛ التحديد والتصميم التفصيلي مؤجلان إلى Stage 05)*.

## 17. Required Data

Unspecified in Architecture

## 18. Provided Data

Unspecified in Architecture

## 19. Lifecycle Relationships

N/A — No independent runtime lifecycle defined in the approved architecture (`Unspecified in Architecture`).

## 20. Configuration Relationships

N/A — No dedicated runtime configuration defined for `Shared Contracts` in the approved architecture (`Unspecified in Architecture`).

## 21. Cross-System Relationships

- لا يُفترض أن `Shared Contracts` في الباك إند (`BE-C106`) هو نفسه `Shared Contracts` في الفرونت إند (`FE-C206`–`FE-C209`).
- لا يُفترض وجود Shared npm Package، أو Monorepo Package، أو Automatic Contract Generation، أو OpenAPI Generator، أو Shared TypeScript Workspace.
- يظل الباك إند والفرونت إند مشروعين مستقلين (`FE Master §2.2 L135`)، وأي آلية مشاركة فعلية بين الطرفين تتطلب قرارًا وتصميمًا هندسيًا منفصلًا في المراحل المخصصة.

## 22. Design Order Reference

*Derived View — Authoritative Source: `../../../05_Order/Component_Order.csv` (`BE-C106`)*

- **Component Design Order:** `TBD — Component Dependency Review`
- **Parent Group Design Order (`BE-G043`):** `01 — Provisional` (`../../../05_Order/Group_Order.csv`)

## 23. Implementation Order Reference

*Derived View — Authoritative Source: `../../../05_Order/Component_Order.csv` (`BE-C106`)*

- **Component Implementation Order:** `TBD — Component Dependency Review`
- **Parent Group Implementation Order (`BE-G043`):** `01 — Provisional` (`../../../05_Order/Group_Order.csv`)

## 24. Pending Decisions

- لا توجد قرارات معمارية معلقة خاصة بـ `BE-C106` مسجلة في `../../../04_Shared/Decisions/Pending_Decisions.csv`.
- التعريفات التفصيلية للعقود العامة وتوقيعاتها مؤجلة إلى Stage 05 (`05_Contracts_Design`).

## 25. Constraints

- عدم امتلاك العقود الداخلية للأنظمة التقنية الأخرى.
- عدم نقل عقود الموديولات التجارية إلى `shared`.
- عدم الاعتماد على تفاصيل التنفيذ في الطبقات الأعلى.
- عدم إنشاء عقود دون حاجة مثبتة.
- عدم بدء Contracts Design أو تحديد Signatures/Schemas في Stage 03.

## 26. Conflicts and Gaps

- **Conflicts:** لا توجد تعارضات معمارية مرصودة.
- **Documentation State:** العقود العامة داخل `src/shared/contracts/` غير مسماة تفصيليًا في الوثيقة المعمارية (`Unspecified in Architecture`).
- Authoritative Registry: `../../../04_Shared/Decisions/Conflicts_And_Gaps.csv`.

## 27. Validation Status

Draft Validated (BE-G043 Scope Only)

## 28. Approval Status

Pending Owner Approval
