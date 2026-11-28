# BE-C105 — Shared Types

## 01. Identification

| Field | Value |
|---|---|
| Component ID | BE-C105 |
| Component Name | Shared Types |
| Group ID | BE-G043 |
| Group Name | Shared Resources |
| System | Backend |
| Current Stage | Stage 03 |
| Analysis Status | Analysis Draft Completed |

## 02. Classification

| Field | Value |
|---|---|
| Component Type | Data Structure |
| Architecture Status | Approved |
| Architecture Path | `src/shared/types/` |
| Design Complexity | Low |
| Required Design Level | Basic Specification |
| Architecture Scope | V1 Active Architecture Scope |

## 03. Architecture References

- **Architecture Section:** §2 #5, §3, §3.1–3.2, §5.3, §13 #1
- **Source Reference:** `Final_Backend_Architecture_Report_Updated.md` — §2 #5 (المبادئ الحاكمة), L55; §3 (الهيكل النهائي), L83; §3.1 (مسؤوليات الطبقات), L101; §3.2 (اتجاهات الاعتماديات), L107–L110; §5.3 (`business/types` مقابل `shared`), L204; §13 #1, L488
- **Grouped Inventory Reference:** `../../00_Previous_Stages/02_Technical_Inventory/Backend_Technical_Inventory_Grouped_V1.md` (`BE-C105`)

## 04. Architectural Responsibility

**الغرض المعماري:** تعريف الأنواع البرمجية العامة والمستقرة التي لا تنتمي حصريًا إلى موديول تجاري أو نظام تقني معين، بحيث يمكن استهلاكها من أجزاء مختلفة من الباك إند عند الحاجة (`Explicit in Architecture`, §2 #5 L55, §3.1 L101).

**نطاق المسؤولية:**
- توفير الأنواع العامة المشتركة (`General Shared Types`).
- الحفاظ على استقلال الأنواع العامة عن الطبقات الأعلى (`core`, `infrastructure`, `modules`).
- توفير تعريفات عامة قابلة لإعادة الاستخدام فقط عندما يثبت أنها عامة ومستقرة فعليًا.
- عدم امتلاك الأنواع الخاصة بنظام تقني أو موديول تجاري معين.

## 05. Responsibility Boundaries

- **القيود على الاتجاه المعماري (`Explicit in Architecture`, §3.2 L110):** لا يعتمد `shared` على `src/core/` أو `src/infrastructure/` أو `src/modules/`.
- **قاعدة عدم النقل العشوائي (§5.3 L204):** أنواع الموديولات (`modules/<name>/business/types/` و`errors/`) تبقى خاصة بالموديول ولا تنتقل إلى `src/shared/types/` إلا إذا ثبت أنها عامة فعلًا؛ ومجرد وجود تعريف متكرر في أكثر من مكان لا يكفي لنقله.
- **ما لا يمتلكه `BE-C105` تلقائيًا:**
  - `Request Runtime` (`BE-C058` في `api-engine/core/runtime/`).
  - `ExecutionContext` (`BE-C072`) و`GatewayStatus` (`BE-C073`).
  - API Engine Internal Types وDatabase Infrastructure Internal Types.
  - Business Entities (`BE-C083`) وModule-Specific Types (`BE-C087`) وModule-Specific Errors (`BE-C088`).
  - أي نوع ينص المصدر على ملكيته لمكوّن أو طبقة أخرى.

## 06. Internal Coverage

`Specific shared type definitions are unspecified in the approved architecture.`

- يشير المصدر في §3 (L83) و§3.1 (L101) إلى مجلد `src/shared/types/` باعتباره مخصصًا للـ types العامة والمستقرة فقط دون سرد أسماء أنواع TypeScript محددة أو ملفات فرعية داخل المجلد (`Unspecified in Architecture`).
- لم يتم إدراج أو اختراع أي أسماء أنواع غير موثقة في المرحلة الثالثة.

## 07. Responsibility Ownership

*Derived View — Authoritative Source: `../../../04_Shared/Ownership/Ownership_Registry.csv` (`OWN-001`)*

| Ownership ID | Ownership Type | Owned Item | Owner ID | Evidence Status |
|---|---|---|---|---|
| `OWN-001` | Responsibility | General Shared Types | `BE-C105` | Explicit in Architecture |

> تقتصر الملكية هنا على مسؤولية تعريف الأنواع العامة المشتركة فقط، دون امتلاك أنواع `API Engine` أو `Database` أو `Business Modules`.

## 08. Data Ownership

N/A — Unspecified in Architecture *(لا توجد ملكية Business Data أو Persistence Data محددة لهذا العنصر في الوثيقة المعمارية)*.

## 09. State Ownership

N/A — Unspecified in Architecture *(لا توجد ملكية Runtime State أو Cache أو Store أو Registry محددة لهذا العنصر في الوثيقة المعمارية)*.

## 10. Resource Ownership

N/A — Unspecified in Architecture *(لا توجد ملكية External Resources أو Connections محددة لهذا العنصر في الوثيقة المعمارية)*.

## 11. Required Dependencies

`No component-level dependency has been established yet.` *(TBD — Pending Further Evidence; Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`)*

- **Forbidden Dependencies (`Explicit in Architecture`, §3.2 L110):** `src/core/`, `src/infrastructure/`, `src/modules/`.
- **Internal Group Siblings (`BE-C106`, `BE-C107`):** غير مفترضة ولا مثبتة (`TBD — Pending Explicit Dependency Analysis`).
- **External Packages:** `Unspecified in Architecture`.

## 12. Optional Dependencies

`No component-level dependency has been established yet.` *(TBD — Pending Further Evidence; Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`)*

## 13. Conditional Dependencies

`No component-level dependency has been established yet.` *(TBD — Pending Further Evidence; Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`)*

## 14. Consumers

- **Allowed Consumer Zones (`Explicit in Architecture`, §3.2 L107–L109):** `Core`, `Infrastructure`, `Modules`.
- **Actual Component Consumers:** `TBD — Pending Consumer Analysis` *(تُحسب لاحقًا مركزيًا من `../../../04_Shared/Dependencies/Dependency_Registry.csv` عند تحليل المجموعات المستهلكة)*.

## 15. Required Contracts

N/A — Type definitions only *(لا يستهلك `BE-C105` عقودًا مثبتة في المصدر)*.

## 16. Provided Contracts

N/A — Type definitions only *(العقود المشتركة مسؤولية `BE-C106`؛ إذا احتاج عقد مستقبلي إلى نوع عام فتُوثق العلاقة في Stage 05 بعد التحقق من مالك النوع)*.

## 17. Required Data

Unspecified in Architecture *(لا توجد مدخلات بيانات تشغيلية محددة لهذا العنصر)*.

## 18. Provided Data

Unspecified in Architecture *(يمتلك تعريفات أنواع ساكنة وقت التصميم، لا مخرجات بيانات تشغيلية)*.

## 19. Lifecycle Relationships

N/A — No independent runtime lifecycle defined in the approved architecture (`Unspecified in Architecture`).

## 20. Configuration Relationships

N/A — No dedicated runtime configuration defined for `Shared Types` in the approved architecture (`Unspecified in Architecture`).

## 21. Cross-System Relationships

- لا توجد علاقة تكامل مباشرة محددة بين Backend `Shared Types` (`BE-C105`) وFrontend `Shared Types` (`FE-C203`–`FE-C205`).
- يظل الباك إند والفرونت إند مشروعين مستقلين (`FE Master §2.2 L135`) دون افتراض حزمة مشتركة أو توليد تلقائي عبر الطرفين.

## 22. Design Order Reference

*Derived View — Authoritative Source: `../../../05_Order/Component_Order.csv` (`BE-C105`)*

- **Component Design Order:** `TBD — Component Dependency Review`
- **Parent Group Design Order (`BE-G043`):** `01 — Provisional` (`../../../05_Order/Group_Order.csv`)

## 23. Implementation Order Reference

*Derived View — Authoritative Source: `../../../05_Order/Component_Order.csv` (`BE-C105`)*

- **Component Implementation Order:** `TBD — Component Dependency Review`
- **Parent Group Implementation Order (`BE-G043`):** `01 — Provisional` (`../../../05_Order/Group_Order.csv`)

## 24. Pending Decisions

- لا توجد قرارات معمارية معلقة خاصة بـ `BE-C105` مسجلة في `../../../04_Shared/Decisions/Pending_Decisions.csv`.
- التفاصيل النهائية للأنواع العامة وتنظيم ملفاتها مؤجلة إلى المراحل اللاحقة (`Stages 04–06`) وتظهر وفق الحاجة المثبتة دون اختراع مسبق.

## 25. Constraints

- عدم الاعتماد على الطبقات الأعلى (`core`, `infrastructure`, `modules`).
- عدم احتواء Domain-Specific Types أو Module-Specific Errors.
- عدم نقل ملكية أنواع المكونات والأنظمة الأخرى إلى `BE-C105`.
- عدم اختراع أنواع جديدة في Stage 03.
- عدم تحديد التمثيل البرمجي النهائي أو TypeScript schemas في هذه المرحلة.

## 26. Conflicts and Gaps

- **Conflicts:** لا توجد تعارضات معمارية مرصودة.
- **Documentation State:** الأسماء التفصيلية للأنواع والملفات الفرعية داخل `src/shared/types/` هي `Unspecified in Architecture`.
- Authoritative Registry: `../../../04_Shared/Decisions/Conflicts_And_Gaps.csv`.

## 27. Validation Status

Draft Validated (BE-G043 Scope Only)

## 28. Approval Status

Pending Owner Approval
