# Ngang 1.0.31 companion for Unified 1.0.22

Base `34b917f3b56d8aefcb23854051ea2b0856f1f70a`. Authority: https://github.com/wilson86/KTS/issues/6#issuecomment-7342074198.

Adds a read-only `KTS_AUTO_REGION_IDLE_V1` capability over private source/result/ledger/Undo/timer/clipboard state. Standalone parser, allocation, money and generated engine/calendar remain unchanged. Embedded date initialization can read the parent's offline GMT+7 clock. Cache cleanup now deletes only older `tach-dai-ngang-` caches, preserving Mobile/Unified siblings on the same origin. Header, APP_VERSION, metadata and SW fallback/cache are 1.0.31.

Local qualification covers native regression, duplicate selectors, money boundaries, source/Cut/Undo, metadata and the paired actual Chromium offline/cross-frame suite in Mobile. Legacy source-action fixtures were corrected to use the existing result controls and native allocation count; the old fixture failure reproduces on the immutable base.

Pair with Mobile 2.0.33 / Unified 1.0.22. At most READY_FOR_HUMAN_RELEASE_REVIEW; physical Android, human approval and deployed-byte verification remain separately gated. No source/ledger storage migration. Code rollback uses the base commit and must retain the namespace cache fix when running alongside sibling apps; never clear browser financial/source storage.

No merge/deploy, production/Telegram/customer mutation, E:/F: access or paid CI. COST_USD=0.
