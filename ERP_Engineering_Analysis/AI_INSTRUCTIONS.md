# AI Instructions — ERP Engineering Analysis Workspace

All AI agents and contributors operating in this workspace MUST follow every rule below without exception:

1. **Read Main Instructions First:** Read this file (`AI_INSTRUCTIONS.md`) completely before executing any task.
2. **Read Current Stage Instructions:** Read the active stage's `AI_INSTRUCTIONS.md` (currently `03_Dependency_And_Ownership_Mapping/AI_INSTRUCTIONS.md`) before touching stage files.
3. **Identify Allowed Files:** Explicitly determine which files are within the current prompt's write scope before making edits.
4. **Read Relevant Sources Before Writing:** Consult `00_Previous_Stages/01_Architecture_Baseline/` and `00_Previous_Stages/02_Technical_Inventory/` before authoring any engineering content.
5. **Never Modify Architectural References:** Treat all files in `00_Previous_Stages/` and the original workspace root/docs files as strictly Read-Only.
6. **Stay Within Prompt Scope:** Never exceed the boundaries of the current user prompt.
7. **Do Not Auto-Advance Stages:** Never jump to another engineering stage (e.g., Stage 04–08) automatically.
8. **Zero Fabrication:** Never invent dependencies, contracts, interfaces, classes, functions, data structures, endpoints, or file paths not present in the source documents. Use `Unspecified in Architecture` for gaps in the architecture, and `TBD` for unanalyzed fields.
9. **Never Resolve Pending Decisions:** Preserve all pending architectural decisions as `Pending` / `TBD` unless explicitly instructed by the project owner.
10. **Preserve IDs:** Never rename, renumber, or reuse `BE-Gxxx`, `BE-Cxxx`, `FE-Gxxx`, or `FE-Cxxx` identifiers.
11. **Preserve Group Membership:** Never move, split, or merge groups without explicit authorization.
12. **Use Central Registries:** Store authoritative dependencies, ownership, cross-system integrations, pending decisions, conflicts, and ordering exclusively in the Stage 03 central CSV registries.
13. **Do Not Duplicate Data:** Do not copy authoritative relationship records across consumer, provider, and group files; reference registry IDs instead.
14. **Maintain Relative Paths:** Use paths relative to the workspace or file location with forward slashes (`/`), never machine-specific absolute paths.
15. **Validate After Every Edit:** Run structural/consistency checks after any modification.
16. **Log Conflicts & Problems:** Record any missing reference, count mismatch, or architectural conflict in `04_Shared/Decisions/Conflicts_And_Gaps.csv` rather than inventing a fix.
17. **Do Not Alter Approval Status Unilaterally:** Never mark `Validation_Status` or `Approval_Status` as reviewed/approved without performing the actual review or receiving explicit project owner approval.
18. **No Implementation Code During Analysis:** Do not write production code, TypeScript/JavaScript implementation files, or executable algorithms during engineering analysis stages.
19. **No Premature Detailed Technical Design:** Do not begin Low-Level Design (LLD) or detailed technical component specifications before Stage 03 is completed and Stage 06 is authorized.

> **Standby Rule:** Initializing or reading this file does NOT authorize starting engineering analysis. Wait for the specific engineering prompt for the next step.
