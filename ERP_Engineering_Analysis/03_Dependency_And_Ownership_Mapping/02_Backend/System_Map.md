# System-Level Dependency Map — Backend

## 01. Scope

Backend Modular Monolith (`src/main.ts`, `src/core/`, `src/infrastructure/`, `src/modules/`, `src/shared/`, `tests/`) — `BE-G001`..`BE-G050`, `BE-C001`..`BE-C124`.

## 02. Source Documents

- `../../00_Previous_Stages/01_Architecture_Baseline/Final_Backend_Architecture_Report_Updated.md`
- `../../00_Previous_Stages/02_Technical_Inventory/Backend_Technical_Inventory_Grouped_V1.md`

## 03. System Inventory

Explicit architectural zones and subsystems named in `Final_Backend_Architecture_Report_Updated.md` (no new system IDs created; no ordering assigned):
- Application Entry & Bootstrap (`src/main.ts`, `src/core/bootstrap.ts`, `src/core/config/`)
- Module Manager (`src/core/module-manager/` — Registry, Registration, Capabilities, Dependencies, Availability)
- Backend API Engine (`src/infrastructure/api-engine/` — Core, 14 Inbound, 11 Outbound, 14 Shared, HTTP Adapter, 9 Base Contracts)
- Database Infrastructure (`src/infrastructure/database/`)
- Standard Backend Module Template (`src/modules/<module-name>/` — API, Operations, Business, Internal Data Gateway, Integration, Config, Tests)
- Shared Resources (`src/shared/` — Types, Contracts, Utils)
- Cross-System & Distributed Readiness Reference (`BE-G044`..`BE-G050`)

## 04. System Responsibilities

- **Partial Update (TASK 001 — Backend Shared Resources `BE-G043` / `src/shared/` Only):** توفير `Shared Types` (`BE-C105`), `Shared Contracts` (`BE-C106`), و`Shared Utils` (`BE-C107`) القابلة لإعادة الاستخدام عبر الباك إند مع الحفاظ على استقلالها عن `core/` و`infrastructure/` و`modules/` (`BE Report §2 #5, §3.1 L101`).
- **Remaining Backend Systems:** TBD — Pending Stage 03 Analysis

## 05. System Boundaries

- **Partial Update (TASK 001 — Backend Shared Resources `BE-G043` Only):** لا يمتلك `src/shared/` أي Business Logic، أو Data/Operations/Rules/Entities للموديولات، أو العقود الداخلية للـ API Engine/Integration، ولا يمتلك دورة حياة تشغيلية مستقلة أو `Shared Manager/Service/Registry` (`BE Report §2 #5, §3.1, §5.3 L204`).
- **Remaining Backend Systems:** TBD — Pending Stage 03 Analysis

## 06. Direct Dependencies

- **Partial Update (TASK 001 — Backend Shared Resources `BE-G043` Only):**
  - *Allowed Dependency Directions (`BE Report §3.2 L107–L109`):* `Core → Shared`، `Infrastructure → Shared`، `Modules → Shared` *(أذون معمارية وليست اعتماديات فعلية مؤكدة بعد)*.
  - *Forbidden Dependency Directions (`BE Report §3.2 L110`):* `Shared ↛ Core`، `Shared ↛ Infrastructure`، `Shared ↛ Modules`.
  - *Actual Direct Dependencies Established for `BE-G043`:* 0 rows in `04_Shared/Dependencies/Dependency_Registry.csv` (`TBD — Pending Consumer & Further Analysis`).
- **Remaining Backend Systems:** TBD — Pending Stage 03 Analysis

## 07. Indirect Dependencies

TBD — Pending Stage 03 Analysis

## 08. System Interfaces

TBD — Pending Stage 03 Analysis

## 09. Ownership Boundaries

- **Partial Update (TASK 001 — Backend Shared Resources `BE-G043` Only):** مسجلة في `../04_Shared/Ownership/Ownership_Registry.csv` (`OWN-001` General Shared Types → `BE-C105`, `OWN-002` General Shared Contracts → `BE-C106`, `OWN-003` General Shared Utilities → `BE-C107`).
- **Remaining Backend Systems:** TBD — Pending Stage 03 Analysis

## 10. Lifecycle Dependencies

TBD — Pending Stage 03 Analysis

## 11. Integration Relationships

TBD — Pending Stage 03 Analysis

## 12. Design Order Reference

- **Partial Update (TASK 001 — Backend Shared Resources `BE-G043` Only):** `System Design Order = 01 (Provisional — Pending Review)`؛ موروث مبدئيًا إلى `BE-G043` في `../05_Order/Group_Order.csv` (مع إبقاء ترتيب المكونات الفردية `TBD`).
- **Remaining Backend Systems:** TBD — See `05_Order/System_Order.md` (Pending Stage 03 Analysis)

## 13. Implementation Order Reference

- **Partial Update (TASK 001 — Backend Shared Resources `BE-G043` Only):** `System Implementation Order = 01 (Provisional — Pending Review)`؛ موروث مبدئيًا إلى `BE-G043` في `../05_Order/Group_Order.csv` وفق التنفيذ التدريجي (`BE-C105`–`BE-C107` تظل `TBD`).
- **Remaining Backend Systems:** TBD — See `05_Order/System_Order.md` (Pending Stage 03 Analysis)

## 14. Pending Decisions

TBD — See `04_Shared/Decisions/Pending_Decisions.csv`

## 15. Validation

Not Reviewed

## 16. Approval

Pending
