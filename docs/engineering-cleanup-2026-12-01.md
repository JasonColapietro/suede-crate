# Suede Crate engineering spec — 2026-12-01

Baseline 7327eefc125137884170da01f39af52be778121c. No open PR at inventory. Public repo; standard Ubuntu CI. Vercel project prj_nzolmDFXis1CwK6Dv5vXSq21JN09, latest production dpl_3hT47g8t1Y2XVdr9EnhEcMDyTmpL READY. Live homepage 200; /api/status returns configured:false. No Qloo calls made.

## Completed cleanup — streamed Unicode JSON
readBody previously converted each incoming Buffer independently to a string. A UTF-8 character split across chunks became replacement characters. It now bounds accumulated raw bytes and decodes once after the complete body arrives. Regression sends Björk + guitar emoji one byte per chunk; oversized streamed input still returns 413. Existing body/method/origin/MCP protections preserved.
Acceptance: all 27 Node tests pass and build checks 19 modules/7 HTML pages. Browser fixture suite is separate from actual Qloo evidence.
Rollback: revert isolated parser commit; no persisted data changes.

## P1 — Complete provider readiness without fabricated results
Evidence: live configured:false and README explicitly says real integration unverified. Obtain an already-authorized key via approved secret channel; do not purchase access or expose key values. Keep disconnected UI until verification is complete.
Acceptance: within an approved provider allowance, exact artist disambiguation, artist/movie/book requests, follow/exclude/refine and MCP tool calls work against real provider; empty/rate-limited/unavailable states remain honest; do not claim readiness based solely on environment presence. Capture redacted protocol evidence and mobile behavior.
Rollback: remove/disable provider integration via existing deployment config, retain clear unavailable state; no listening-history persistence.

## P1 — Deployment association and preview verification
GitHub deployments list is empty despite existing Vercel production; verify whether deployment is CLI or linked Git before promotion. Preserve access protections. Establish immutable preview for exact SHA and CI result.
Acceptance: public CI test/build/browser pass, preview static and disconnected-state UI work, no secret in client assets, production alias maps to tested SHA after promotion.
Rollback: promote dpl_3hT47g8t1Y2XVdr9EnhEcMDyTmpL if still confirmed baseline; no database migration.

## P2 — Capacity and resilience
Evidence: traffic guard is per instance, cache expires after five minutes, provider timeout is 12 seconds. Avoid implying global quotas.
Define permitted traffic and provider budget before adding distributed rate limits. Add bounded streaming failure tests and cache/limit metrics that exclude artist-query contents where possible.
Acceptance: no unbounded provider requests, safe error responses, no Qloo payload retention beyond documented cache; load checks use local stub only without spend authorization.
Rollback: configuration flag to previous in-memory behavior; no user data migration.
