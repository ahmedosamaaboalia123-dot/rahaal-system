# Design & Implementation Ordering Rules

1. **Identity vs. Order Separation:** Component IDs (`BE-Cxxx`, `FE-Cxxx`) and Group IDs (`BE-Gxxx`, `FE-Gxxx`) are permanently fixed; `Design_Order` and `Implementation_Order` are independent, revisable sequencing fields.
2. **Dependency-Driven Design Order:** Design order depends strictly on engineering dependencies.
3. **Independent Implementation Order:** Implementation order is not required to match design order one-to-one.
4. **Parallelism Supported:** Independent groups or components may be designed or implemented in parallel.
5. **Shared Wave Numbers:** Independent items may share the same phase/wave number.
6. **Not Effort Estimates:** An order rank does not represent days, hours, or effort duration.
7. **Distinct from Runtime Execution Order:** Runtime startup/request flow is distinct from design and implementation order.
8. **Continuous Revision:** Order values may be revised cleanly as analysis uncovers new dependencies.
9. **Stable IDs Under Re-Ordering:** Changing an item's order never changes its Component or Group ID.
10. **Mandatory Change Logging:** Every revision to `Group_Order.csv` or `Component_Order.csv` must be logged in `Order_Change_Log.csv`.
11. **No Unreviewed Finalization:** No final order is approved prior to engineering review and cycle resolution.
12. **Deferred & Pending Exclusion:** Deferred items (`Future Evolution`, `Deferred to V2`) do not automatically receive V1 execution ranks, and unresolved blocking dependencies must not be bypassed by inventing ranks.
