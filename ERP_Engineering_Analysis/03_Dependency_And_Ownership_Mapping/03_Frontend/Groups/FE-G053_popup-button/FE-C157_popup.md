# FE-C157 — Popup

## 01. Identification

| Field | Value |
|---|---|
| Component ID | FE-C157 |
| Component Name | Popup |
| Group ID | FE-G053 |
| Group Name | Popup & Button |
| System | Frontend |
| Analysis Status | Not Started |

## 02. Classification

| Field | Value |
|---|---|
| Component Type | UI Component |
| Architecture Status | Approved |
| Architecture Path | `src/shared/components/popup/` (القالب الداخلي §10.3: `Component.jsx`, `component.contract.js`, `component.defaults.js`, `sections/`, `hooks/`, `utils/`, `styles/`, `tests/`, `index.js`) |
| Design Complexity | High |
| Required Design Level | Full Technical Design |
| Architecture Scope | V1 Active Architecture Scope |

## 03. Architecture References

- **Architecture Section:** §10–§13 Shared Components (§11.04)
- **Source Reference:** # Frontend Architecture — Master.txt — §10.1–10.3, §11.04 (Popup), §13, L1028–L1043

## 04. Architectural Responsibility

مسؤول عن النوافذ المنبثقة والمحتوى العائم.

## 05. Responsibility Boundaries

يدعم أنواع Modal, Confirm, Drawer, Alert, Popover, Fullscreen (§11.04 L1042)؛ يعتمد داخليًا على `Button`, `Layout`, `Feedback` (§13.2). لا يعتمد أي Shared Component على موديول تجاري ولا يُسمح بـ Circular Imports (§13.1).

## 06. Internal Coverage

**Level 1:** `Popup` — **Level 2 & Level 3 (حرفيًا من المصدر):** **Layout**: `width, height, position, padding, gap`; **Header**: `title, icon, content, showClose`; **Body**: `content`; **Actions**: `label, variant, disabled, onClick`; **Overlay**: `enabled, color, opacity, blur`; **Behavior**: `type, open, closeOnOutsideClick, closeOnEscape, loading, onOpen, onClose`; **Appearance**: `خصائص المظهر المشتركة` — **Standard Files (§10.3):** `Component.jsx`, `component.contract.js`, `component.defaults.js`, `index.js` (+ المجلدات الاختيارية عند الحاجة).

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

TBD — Derived from `../../../05_Order/Component_Order.csv` (`FE-C157`)

## 23. Implementation Order Reference

TBD — Derived from `../../../05_Order/Component_Order.csv` (`FE-C157`)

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
