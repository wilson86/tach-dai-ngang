# Paired Issue 6 local candidate — Ngang 1.0.32

Base `ed26dd46b320f3bff958bdaaa0f4ba602f6ce6d5`.
Companion for Mobile 2.0.34 / Unified 1.0.23 at Issue 6 checkpoint 7374125080.

Adds region/date to Undo snapshots, detaches only explicitly cleared and fully
scoped Undo from idle, and retains snapshots when cross-scope Undo is rejected.
Original-scope Undo restores exact source/results and persisted partial ledger.
Unknown history, active data/ledger, debounce and clipboard continue to HOLD.
Standalone date uses fixed GMT+7. V2 capability fails closed with a V1 shell.
All release/cache metadata advances together. Allocation and generated business
engine/calendar are byte-identical to base; horizontal Ngang semantics preserved.

Paired qualification: 36 local suites, 59 actual Windows Chromium assertions,
8 synthetic warm-cache upgrade/rollback assertions PASS. Ngang synthetic money
matrix 792/792 PASS. Logs, exact candidate hashes, rollback ZIPs and cross-surface
matrix are in the caller workspace outputs/issue6-* artifacts.

READY_FOR_HUMAN_RELEASE_REVIEW only; COST_USD=0; production mutation NO.
CI and physical Android NOT_RUN. No push/merge/deploy. Separate exact-SHA release
approval required. Preserve storage during any future paired rollback.
