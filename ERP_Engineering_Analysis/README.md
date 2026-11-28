# ERP Engineering Analysis Workspace

> **Current Workspace Status:** `Workspace Initialized — Engineering Analysis Not Started`

## 1. Project Purpose

This workspace manages the end-to-end engineering analysis and pre-implementation design of the **Universal Reusable ERP Architecture**, comprising an independent yet integrated **Backend** (`Node.js / TypeScript / Express Adapter / PostgreSQL / Raw SQL`) and **Frontend** (`React / Vite`). The architecture separates the reusable platform engine, module management, and shared primitives from domain-specific ERP modules so the foundation can power multiple business verticals (starting with `rahaal-system` as an application built on top of it).

## 2. Architecture Overview

Both Backend and Frontend follow a symmetric four-zone modular monolith structure inside `src/`:
- **Core:** Application bootstrap, configuration, lifecycle, routing/shell (FE), and centralized `Module Manager` (capabilities, dependency collection/validation/resolution, and read-only availability distribution).
- **Infrastructure:** Centralized `API Engine` (Backend: 39 functional components + 9 base contracts; Frontend: 27 V1 functional components + 32 data shapes + 4 public interfaces), `Database` (BE), `Storage` & `Realtime` (FE).
- **Modules:** Standardized domain module template (`BE`: 25 template units across API, Operations, Business, Internal Data Gateway, Integration, Config; `FE`: 30 template units across Presentation, Operations, Business, Data Gateway, Integration, Config) communicating strictly via capability contracts rather than internal imports.
- **Shared:** Domain-agnostic types, contracts, utilities, plus Frontend `Identifier` (23 visual sections + 5 runtime units), `Foundation` (11 units), and `33 UI Components`.

## 3. Engineering Stages

The engineering lifecycle progresses across eight controlled stages:
1. **Stage 01 — Architecture Baseline** *(Preserved in `00_Previous_Stages/01_Architecture_Baseline/`)*
2. **Stage 02 — Technical Inventory** *(Preserved in `00_Previous_Stages/02_Technical_Inventory/`)*
3. **Stage 03 — Dependency & Ownership Mapping** *(Active Workspace: `03_Dependency_And_Ownership_Mapping/`)*
4. **Stage 04 — Technical Standards** *(Future Stage: `04_Technical_Standards/`)*
5. **Stage 05 — Contracts Design** *(Future Stage: `05_Contracts_Design/`)*
6. **Stage 06 — Detailed Component Design** *(Future Stage: `06_Detailed_Component_Design/`)*
7. **Stage 07 — System Integration Design** *(Future Stage: `07_System_Integration_Design/`)*
8. **Stage 08 — Final Engineering Validation** *(Future Stage: `08_Final_Engineering_Validation/`)*

> Future stages (`04`–`08`) are **reserved placeholders only** and are neither started nor ready for execution.

## 4. Current Stage

- **Active Stage:** `03_Dependency_And_Ownership_Mapping`
- **Current Phase:** Structure Initialization Complete — Engineering Analysis Not Started
- **Next Gate:** Begin Stage 03 analysis starting from System-Level mapping upon explicit engineering prompt.

## 5. Workspace Structure

```text
ERP_Engineering_Analysis/
├── README.md
├── AI_INSTRUCTIONS.md
├── 00_Previous_Stages/
│   ├── README.md
│   ├── Source_Checksums.csv
│   ├── 01_Architecture_Baseline/
│   └── 02_Technical_Inventory/
│       └── History/
├── 03_Dependency_And_Ownership_Mapping/
│   ├── README.md
│   ├── AI_INSTRUCTIONS.md
│   ├── 01_Control/
│   ├── 02_Backend/
│   ├── 03_Frontend/
│   ├── 04_Shared/
│   ├── 05_Order/
│   └── 06_Validation/
├── 04_Technical_Standards/
├── 05_Contracts_Design/
├── 06_Detailed_Component_Design/
├── 07_System_Integration_Design/
└── 08_Final_Engineering_Validation/
```

## 6. Source Document Locations

- **Architecture Baseline (Read-Only):**
  - `00_Previous_Stages/01_Architecture_Baseline/Final_Backend_Architecture_Report_Updated.md`
  - `00_Previous_Stages/01_Architecture_Baseline/Frontend_Architecture_Master.txt`
- **Technical Inventory (Read-Only Reference):**
  - `00_Previous_Stages/02_Technical_Inventory/Backend_Technical_Inventory_Grouped_V1.md`
  - `00_Previous_Stages/02_Technical_Inventory/Frontend_Technical_Inventory_Grouped_V1.md`
- **Prior Order Draft (Unapproved Historical Reference):**
  - `03_Dependency_And_Ownership_Mapping/05_Order/History/Master_Design_And_Implementation_Order.md`
- **Checksum Manifest:** `00_Previous_Stages/Source_Checksums.csv`

## 7. Group and Component Identification

- **Group IDs:** `BE-G001`..`BE-G050` (50 Backend groups), `FE-G001`..`FE-G091` (91 Frontend groups).
- **Component / Inventory Item IDs:** `BE-C001`..`BE-C124` (124 Backend items), `FE-C001`..`FE-C256` (256 Frontend items).
- Using `C` as an inventory item identifier does **not** promote contracts, configurations, data structures, deferred items, or pending decisions into functional components; each item's true `Component Type` is preserved.
- IDs are permanently stable and **never** represent design or implementation order.

## 8. Central Registries

All authoritative analytical relationships live exclusively in centralized CSV registries inside `03_Dependency_And_Ownership_Mapping/`:
- `01_Control/Group_Index.csv` and `01_Control/Component_Index.csv`
- `04_Shared/Dependencies/Dependency_Registry.csv`
- `04_Shared/Ownership/Ownership_Registry.csv`
- `04_Shared/Cross_System/Integration_Registry.csv`
- `04_Shared/Decisions/Pending_Decisions.csv` and `04_Shared/Decisions/Conflicts_And_Gaps.csv`
- `05_Order/Group_Order.csv`, `05_Order/Component_Order.csv`, and `05_Order/Order_Change_Log.csv`

## 9. Single Source of Truth Rules

| Information | Authoritative Source |
|---|---|
| Architecture Decisions | Architecture Documents (`00_Previous_Stages/01_Architecture_Baseline/`) |
| Component Definitions & Group Membership | Technical Inventory (`00_Previous_Stages/02_Technical_Inventory/`) |
| Component & Group File Locations | `01_Control/Component_Index.csv` & `01_Control/Group_Index.csv` |
| Direct Dependencies | `04_Shared/Dependencies/Dependency_Registry.csv` |
| Ownership | `04_Shared/Ownership/Ownership_Registry.csv` |
| Cross-System Integration | `04_Shared/Cross_System/Integration_Registry.csv` |
| Pending Decisions | `04_Shared/Decisions/Pending_Decisions.csv` |
| Conflicts & Gaps | `04_Shared/Decisions/Conflicts_And_Gaps.csv` |
| Design & Implementation Order | `05_Order/Group_Order.csv` & `05_Order/Component_Order.csv` |
| Order History | `05_Order/Order_Change_Log.csv` |

Group and component Markdown files reference central registries by ID and must never duplicate authoritative dependency/ownership/order records independently.

## 10. AI Collaboration Workflow

1. Read `AI_INSTRUCTIONS.md` at workspace root and in the active stage directory.
2. Read `01_Control/Progress.md` and `01_Control/Methodology.md` before executing any step.
3. Read only relevant architecture/inventory sources before editing target files.
4. Update central registries first, then link/derive views consistently, and run programmatic validation after every change.

## 11. File Modification Rules

- Files in `00_Previous_Stages/` and original files outside `ERP_Engineering_Analysis/` are strictly **Read-Only**.
- Do not modify Group/Component IDs, original `Component Type`, or `Architecture Status`.
- Do not overwrite existing analytical work; mark unanalyzed items `TBD` and missing architectural details `Unspecified in Architecture`.
- Use relative paths exclusively (`/` separators, valid Windows filenames).

## 12. Progress Tracking

Live counts and phase gates are tracked in `03_Dependency_And_Ownership_Mapping/01_Control/Progress.md` and backed by `Group_Index.csv` and `Component_Index.csv`.

## 13. Validation Workflow

Validation is explicitly split into:
- **Workspace Structure Validation:** Automated checks verifying file/folder existence, ID uniqueness, index consistency, checksum integrity, and template completeness.
- **Engineering Analysis Validation:** Performed only after dependency, ownership, cycle, cross-system, and ordering analyses are completed.

## 14. Approval Workflow

Tracked in `03_Dependency_And_Ownership_Mapping/06_Validation/Approval_Checklist.md`. Stage completion and `Project Owner Approval` checkboxes remain unchecked until explicitly verified and approved by the project owner.
