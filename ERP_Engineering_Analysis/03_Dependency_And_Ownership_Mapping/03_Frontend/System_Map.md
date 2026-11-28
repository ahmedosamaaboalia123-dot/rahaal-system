# System-Level Dependency Map — Frontend

## 01. Scope

Universal Reusable ERP Frontend Architecture (`src/main.jsx`, `src/core/`, `src/infrastructure/`, `src/modules/`, `src/shared/`, `scripts/`, `templates/`, `tests/`) — `FE-G001`..`FE-G091`, `FE-C001`..`FE-C256`.

## 02. Source Documents

- `../../00_Previous_Stages/01_Architecture_Baseline/Frontend_Architecture_Master.txt`
- `../../00_Previous_Stages/02_Technical_Inventory/Frontend_Technical_Inventory_Grouped_V1.md`

## 03. System Inventory

Explicit architectural zones and subsystems named in `Frontend_Architecture_Master.txt` (no new system IDs created; no ordering assigned):
- Core (`src/core/` — Bootstrap, Config, Routing, Providers, Application, Lifecycle, Application Shell, Module Manager, 7 Core Services)
- Frontend API Engine (`src/infrastructure/api-engine/` — Core, 10 Request, 5 Response, 12 Shared incl. Lifecycle, 4 Public Interfaces, 32 Data Shapes)
- Storage Infrastructure (`src/infrastructure/storage/`)
- Realtime Infrastructure (`src/infrastructure/realtime/`)
- Shared Identifier (`src/shared/identifier/` — 23 Visual Sections + 5 Runtime Functions)
- Shared Components Foundation (`src/shared/components/foundation/` — 11 Units)
- Shared Components Library (`src/shared/components/` — 33 UI Components)
- Shared General Resources (`src/shared/` — 7 Hooks, 9 Utilities, Types, Contracts, Constants, Styles, Assets)
- Universal Standard Module Template (`src/modules/<module-name>/` — Presentation, Operations, Business, Data Gateway, Integration, Config, Tests)
- Development, Build & Testing (`scripts/create-module.js`, `templates/standard-module/`, Root Config, `tests/`)

## 04. System Responsibilities

TBD — Pending Stage 03 Analysis

## 05. System Boundaries

TBD — Pending Stage 03 Analysis

## 06. Direct Dependencies

TBD — Pending Stage 03 Analysis

## 07. Indirect Dependencies

TBD — Pending Stage 03 Analysis

## 08. System Interfaces

TBD — Pending Stage 03 Analysis

## 09. Ownership Boundaries

TBD — Pending Stage 03 Analysis

## 10. Lifecycle Dependencies

TBD — Pending Stage 03 Analysis

## 11. Integration Relationships

TBD — Pending Stage 03 Analysis

## 12. Design Order Reference

TBD — See `05_Order/System_Order.md` (Pending Stage 03 Analysis)

## 13. Implementation Order Reference

TBD — See `05_Order/System_Order.md` (Pending Stage 03 Analysis)

## 14. Pending Decisions

TBD — See `04_Shared/Decisions/Pending_Decisions.csv`

## 15. Validation

Not Reviewed

## 16. Approval

Pending
