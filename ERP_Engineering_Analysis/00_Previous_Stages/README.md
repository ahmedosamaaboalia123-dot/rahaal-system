# 00 — Previous Stages (Read-Only Reference Baseline)

This directory preserves the immutable reference artifacts from Stages 01 and 02:

- `01_Architecture_Baseline/`:
  - `Final_Backend_Architecture_Report_Updated.md` — verbatim copy of `docs/backend-structure-plan/Final_Backend_Architecture_Report_Updated.md`
  - `Frontend_Architecture_Master.txt` — verbatim copy of `docs/frontend-structure-plan/# Frontend Architecture — Master.txt` *(filename normalized on copy; content identical byte-for-byte)*
- `02_Technical_Inventory/`:
  - `Backend_Technical_Inventory_Grouped_V1.md` — verbatim copy of `docs/backend-structure-plan/Backend_Technical_Inventory_Grouped_V1_Renumbered.md` *(already renumbered to `BE-G001`–`BE-G050` and `BE-C001`–`BE-C124`)*
  - `Frontend_Technical_Inventory_Grouped_V1.md` — verbatim copy of `docs/frontend-structure-plan/Frontend_Technical_Inventory_Grouped_V1_Renumbered.md` *(already renumbered to `FE-G001`–`FE-G091` and `FE-C001`–`FE-C256`)*
  - `History/` — reserved for pre-renumbering or earlier inventory versions. Note: `Technical_Inventory_V1.md` (pre-grouping flat inventory) was not present in the source workspace and was not fabricated.
- `Source_Checksums.csv`: Cryptographic SHA-256 verification ledger for all copied baseline and historical reference files.

**Rule:** Never edit any file inside `00_Previous_Stages/`.
