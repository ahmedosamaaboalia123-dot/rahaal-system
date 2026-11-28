# AI Instructions — Stage 03 (Dependency & Ownership Mapping)

1. Inherit and obey all rules in `../AI_INSTRUCTIONS.md`.
2. Follow `01_Control/Methodology.md` strictly top-down:
   `System-Level → Group-Level → Component-Level → Ownership Mapping → Cross-System Mapping → Ordering → Validation & Approval`.
3. Never start analysis of any system, group, or component until explicitly instructed by the project owner's prompt.
4. Record every confirmed direct dependency (`Consumer → Provider`) in `04_Shared/Dependencies/Dependency_Registry.csv` with source evidence; never store indirect (transitive) dependencies as direct records.
5. Record authoritative ownership in `04_Shared/Ownership/Ownership_Registry.csv`; keep component/group files as derived references without duplicating central registry state.
6. Never use `None` for unanalyzed dependencies or relationships; always use `TBD — Pending Stage 03 Analysis` until verified.
7. Never assign arbitrary numeric `Design_Order` or `Implementation_Order` ranks before completing dependency and cycle analysis; keep deferred (`Future Evolution`, `Deferred to V2`) and `Unresolved` items excluded from V1 execution ranks.
8. Keep `Validation_Status` and `Approval_Status` accurate to work actually executed and verified.
