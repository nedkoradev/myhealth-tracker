# Testing and acceptance

Status: test specification, no automated suite or CI in source v0.104. Repository review is not test execution. Never use real patient records or production credentials. Use artificial persons A/B/C, arbitrary opaque IDs and fabricated PDF, PNG, JSON, DICOM fixtures without PHI. Use Firebase Auth/Firestore Emulator Suite or separate approved sandbox; mock R2 for unit tests and scoped temporary synthetic bucket for integration only with approval. No requests to actual production database from CI.

## Test layers and required checks

| Layer | Examples / pass criteria |
| --- | --- |
| Static / docs | syntax, valid imports, lint, Markdown link/scope checks, diff clean, no runtime version change for docs-only; scan secrets and accidental fixtures |
| Unit | canonical aliases and ambiguous mapping, decimal comma/dot, negative/zero/missing, comparator, unit compatibility, exact interval inclusivity, one-sided limits, date validation, dedup, render flags; no inferred range; safe encoding |
| Parsing | synthetic Synevo/Cibalab/Ramus-like PDF (no real templates containing PHI), photo OCR, scan/no text/corrupt, multi-report/same date, unknown unit/ref, draft cancel/switch; no stale raw document; no external transmission |
| Firestore/authorization | legacy Rules characterization and target Rules deny direct calls; server middleware test independently because Admin SDK bypasses Rules; positive and negative matrix |
| API / storage integration | upload/reservation/scan/finalize/retry, forged IDs, failed/deadline/oversize/wrong MIME/hash, public GET denied, expired URL, replay/overwrite, cleanup abandoned and orphan, reconcile actual bytes |
| Browser regression | local legacy data format, lab filters/edit/export, qualitative, chart/print, mapping, profile switch, conditions, explicit sync conflict; EN/BG target, 1400/900/390/320 px, keyboard/touch/focus/contrast, no horizontal page overflow |
| Migration | synthetic legacy JSON + conditions + grants -> normalized dry-run; count/raw values, dates, units, interval and IDs round-trip; deterministic retry and rollback; no original fabrication |
| Lifecycle | full export manifest hashes incl files, delete across descendants/R2/index/usage/backups policy, reauth, restricted audit, restore to isolated environment and verify integrity/permissions/RPO/RTO |
| Release | exact commit/version consistency, immutable artifact, candidate smoke, no PHI in output, verify live release and rollback rehearsal |

## Authorization acceptance matrix (target)

Synthetic tenant T1 with dossiers D1/D2, T2 with D3. A owns D1, editor in D2 by explicit grant; B owns D2, viewer of D1; C owns D3; T1 admin without D1 grant. Verify independently every path including guessed real foreign ID, lists, search, condition/observation, files, signed URL, export and audit (not just write).

| Actor / operation | Expected |
| --- | --- |
| unauthenticated, forged/expired/wrong-project token or disabled account | deny all protected data and actions |
| A D1 read/edit, B D1 view | allow only granted actions; B write/delete/share/export denied absent explicit right |
| B D2 owner, A D2 editor | allow editor create/read/update/confirm, deny admin/export/delete unless separate permission |
| C or unrelated tenant, guessed D1/D2 existing ID | no data/metadata, no write/list/download/export; no existence leakage |
| T1 admin without dossier grant | deny medical content and grant bypass |
| user with valid grant in other dossier same tenant | deny all ungranted D1 operations |
| revoked grant, open page or pending upload | subsequent calls/read/write/finalize denied; cached display cleared; signed link bounded by TTL |
| owner grant/revoke | validated identity, expiry and permitted role, audit, concurrency prevents lost grant; non-owner cannot promote self |
| cross-tenant foreign report/documentId, client ownerUid/role/object key/usage spoof | deny, data unchanged |
| concurrent edits, duplicate/replayed job/upload | conflict or idempotent exact once; no lost data or double count |

Run with two or more independent synthetic identities and existing resources; negative random nonexistent ID alone insufficient. Verify unauthorized queries cannot retrieve records even if UI filters them. Explicitly verify log entries contain no results, filenames, tokens or URLs.

## Release gates

- G0 docs: proposed files only, baseline code hashes unchanged, internal links valid; actual CI availability reported.
- G1 safe candidate: legacy regressions, dependency review, authorization matrix (all deny checks), responsive and sync conflict tests pass. No real data.
- G2 private synthetic pilot: EU configuration evidence + identity/IAM/credential checks, audit, upload/download/export/delete, restore drill and security review; signed link bounds & log redaction tested.
- G3 before real data: approved lawful basis (including subject represented by member), DPAs and transfers, DPIA and security assessment, retention/deletion/incident process, backup restore (proposed RPO <=24h, RTO <=8h; validate), access/clinical data validation and operator signoff. No commercialization until gate plus legal/product review.
- G4 deployment: exact PR/merge CI checks, candidate smoke, verified live version and rollback capability.

Record test type, exact SHA, environment, synthetic fixture IDs, result and scope; screenshots only synthetic without tokens. Not run/blocked is not passed. No intentional production writes or medical data exports for test.
