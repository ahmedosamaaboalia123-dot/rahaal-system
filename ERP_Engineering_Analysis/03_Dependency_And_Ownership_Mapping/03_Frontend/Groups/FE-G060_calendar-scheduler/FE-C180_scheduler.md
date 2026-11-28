# FE-C180 — Scheduler

## 01. Identification

| Field | Value |
|---|---|
| Component ID | FE-C180 |
| Component Name | Scheduler |
| Group ID | FE-G060 |
| Group Name | Calendar & Scheduler |
| System | Frontend |
| Analysis Status | Not Started |

## 02. Classification

| Field | Value |
|---|---|
| Component Type | UI Component |
| Architecture Status | Partially Approved |
| Architecture Path | `src/shared/components/scheduler/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Design Complexity | Very High |
| Required Design Level | Full Technical Design |
| Architecture Scope | V1 Active Architecture Scope |

## 03. Architecture References

- **Architecture Section:** §10–§13 Shared Components (§12.27)
- **Source Reference:** # Frontend Architecture — Master.txt — §10.1–10.3, §12.27 (Scheduler), §13, L1422–L1438

## 04. Architectural Responsibility

مسؤول عن جدولة وتوزيع الموارد على الفترات الزمنية.

## 05. Responsibility Boundaries

يتضمن وظائف `Planner` المدمجة لتوزيع الموارد والقدرات الاستيعابية (§12.27 L1437, §13.3 L1637)؛ يعتمد على `Layout`, `Popup`, `Display` (§13.2) ويدعم Virtualization (§28.2)؛ لا يحل مسائل تخطيط الموارد التجارية تلقائيًا. العقود L2/L3 مقترحة وتنتظر الاعتماد (§11 L949, §37.1 L3776). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1).

## 06. Internal Coverage

**Level 1:** `Scheduler` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, resourceWidth, rowHeight`; **Resources**: `id, name, group, capacity, availability, render`; **Events**: `id, resourceId, start, end, title, status, content, render`; **Time**: `startDate, endDate, timezone, interval, workingHours`; **View**: `type, zoom, grouping, currentDate`; **Constraints**: `visibleConflicts, blockedPeriods, capacityDisplay`; **Behavior**: `draggable, resizable, selectable, onAssign, onMove, onResize, onSelect`; **Appearance**: `colors, eventStyle, resourceStyle` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة).

## 07. Responsibility Ownership

TBD — Pending Stage 03 Analysis (Authoritative Registry: `../../../04_Shared/Ownership/Ownership_Registry.csv`)

## 08. Data Ownership

TBD — Pending Stage 03 Analysis (Authoritative Registry: `../../../04_Shared/Ownership/Ownership_Registry.csv`)

## 09. State Ownership

TBD — Pending Stage 03 Analysis (Authoritative Registry: `../../../04_Shared/Ownership/Ownership_Registry.csv`)

## 10. Resource Ownership

TBD — Pending Stage 03 Analysis (Authoritative Registry: `../../../04_Shared/Ownership/Ownership_Registry.csv`)

## 11. Required Dependencies

TBD — Pending Stage 03 Analysis (Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`)

## 12. Optional Dependencies

TBD — Pending Stage 03 Analysis (Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`)

## 13. Conditional Dependencies

TBD — Pending Stage 03 Analysis (Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`)

## 14. Consumers

TBD — Pending Stage 03 Analysis (Authoritative Registry: `../../../04_Shared/Dependencies/Dependency_Registry.csv`)

## 15. Required Contracts

TBD — Pending Stage 03 Analysis

## 16. Provided Contracts

TBD — Pending Stage 03 Analysis

## 17. Required Data

TBD — Pending Stage 03 Analysis

## 18. Provided Data

TBD — Pending Stage 03 Analysis

## 19. Lifecycle Relationships

TBD — Pending Stage 03 Analysis

## 20. Configuration Relationships

TBD — Pending Stage 03 Analysis

## 21. Cross-System Relationships

TBD — Pending Stage 03 Analysis (Authoritative Registry: `../../../04_Shared/Cross_System/Integration_Registry.csv`)

## 22. Design Order Reference

TBD — Derived from `../../../05_Order/Component_Order.csv` (`FE-C180`)

## 23. Implementation Order Reference

TBD — Derived from `../../../05_Order/Component_Order.csv` (`FE-C180`)

## 24. Pending Decisions

TBD — Pending Stage 03 Analysis (Authoritative Registry: `../../../04_Shared/Decisions/Pending_Decisions.csv`)

## 25. Constraints

TBD — Pending Stage 03 Analysis *(See §§04–06 above for architectural boundaries extracted from source)*

## 26. Conflicts and Gaps

TBD — Pending Stage 03 Analysis (Authoritative Registry: `../../../04_Shared/Decisions/Conflicts_And_Gaps.csv`)

## 27. Validation Status

Not Reviewed

## 28. Approval Status

Pending
