# Модел на данните

Статус: действителна схема на v0.104 и предложен v1 domain schema. Не е migration script. Използвай [Architecture](ARCHITECTURE.md), [Security](SECURITY-PRIVACY.md).

## Съществуващ модел

| Path / storage | Полета и ограничения |
| --- | --- |
| users/{uid} | profileIds, profileIndexUpdatedAt; самодостъп; index не доказва membership |
| profiles/{profileId} | UUID, name, ownerUid, members map (owner/editor), timestamps |
| profiles/{profileId}/records/{recordId} | kind=dossier (name, timestamps, medicalDataJson string, medicalFormat=json-v1, medicalUpdatedAt; legacy medicalData fallback) |
| същата records collection | kind=condition, dossierRecordId, name, state=active/chronic/resolved, diagnosedAt, notes, events[{date,text}], updatedAt |
| localStorage | mht_demo_v07 (fallback v05), mht_dossier_<profileId>_<recordId>, cloud_baseline, before_* backups и _documents_v1 извлечен текст; profileIds по UID, общ каталог/custom concepts |

Medical JSON: dates[], labNames{}, custom[[category,name,unit]], values[][], refs keyed name+date (lo/hi), qualitative[]. JSON export format myhealth-tracker-private-import-v1; не включва всички cloud conditions, originals или grants. UI cap 850000 bytes. Няма устойчиви observation IDs; допуска се ограничено една дата в editor. Rules разрешават всички records на всеки member, не грантове по досие. Не приемай current live schema/rules за доказани единствено от repo.

## Целева логическа схема (Firestore)

Една tenant boundary (напр. лична/семейна група), независима от identity и dossier. Няма blanket access за tenant staff/admin. Dossier е едно лице, не username; immutable global random UUID, scoped path; server maintains unique registry (minimal ID/tenant) и reverse index за grants. При прехвърляне — само отделно одобрение, без reuse ID или cross-tenant reference. IDs opaque; никакви имена, ЕГН, email в document ID/object key. Всеки child наследява tenantId/dossierId от server-resolved parent.

| Колекция / path (предложение) | Минимални полета |
| --- | --- |
| users/{uid} | minimal account metadata, locale, status, timestamps; без диагнози |
| tenants/{tenantId} | status, name optional, ownerId / admins, planCode, schemaVersion, timestamps |
| tenants/{tenantId}/members/{uid} | tenant participation, active/revoked, administrative permissions (not medical grants) |
| tenants/{tenantId}/dossiers/{dossierId} | displayName, subject metadata minimum needed, status, owner/access stewards, revision, schemaVersion, timestamps |
| .../dossiers/{dossierId}/grants/{uid} | role, permissions, state, grantedBy, validity, revokedAt; grant authoritative |
| .../dossiers/{dossierId}/invitations/{inviteId} | target verified identity, hashed single-use token (if used), role, expiry, status, createdBy |
| .../dossiers/{dossierId}/reports/{reportId} | specimen/collection date/time precision, lab, source documentId, status, revision, notes, timestamps |
| .../reports/{reportId}/observations/{observationId} | conceptId nullable, originalName, resultType, rawValue, parsedValue, rawUnit, normalizedUnit optional, reference snapshot, method/specimen, date, source pointer, validation state, revision |
| .../dossiers/{dossierId}/conditions/{conditionId} | name/code optional, status, onset/diagnosedAt, notes, revision, related source IDs |
| .../conditions/{conditionId}/events/{eventId} | date/time precision, event type, text, source IDs, revision |
| .../dossiers/{dossierId}/documents/{documentId} | immutable original object key, sizeBytes, SHA-256, mediaType, encrypted displayName, source kind, state, upload time, creator, envelope key metadata if approved |
| .../dossiers/{dossierId}/imports/{importId} | documentId, parser/model version, status, draft items in bounded child docs, review metadata, errors sanitized |
| .../dossiers/{dossierId}/audit/{eventId} | actor opaque ID, action, target IDs, outcome, timestamp, correlation/revision; protected append-only, no result values/text |
| tenants/{tenantId}/usage/current | finalized, reserved, derivatives bytes, revision; reservation per upload |
| tenants/{tenantId}/jobs/{jobId} | type, scope, requestor, state, idempotencyKey, progress, expiry, manifestRef |

Ellipses denote descendants of exact tenant-scoped paths above. Global public indicator catalog may contain only non-personal concepts/aliases/version; custom concept private within authorized dossier/tenant scope, not global mixed PHI. Define indexes for tenant/dossier/grant state, date+concept/report, status+time, pagination; avoid indexing large raw text/opaque encrypted fields. Each document bounded below Firestore limit (1 MiB); no giant archive string. Timestamps UTC, collection date as source date with precision/timezone when known; distinguish missing/null, zero, negative, invalid, less/greater-than, qualitative; stable IDs allow same-day repeated tests.

### Provenance and integrity

- Preserve original byte stream/hash; extracted result references documentId, page/region or text span, raw text (sensitive), parser version and extraction time; manual result has explicit manual provenance. Original data, proposed mapping, confirmed data and revisions are distinct. Source metadata access same as dossier.
- Typed result (number+comparator, text, coded/qualitative); retain original decimal string and unit. UCUM/LOINC mapping optional only after validation; never infer a unit or convert silently. Reference: lower/upper optional, inclusive/exclusive, raw text, source, lab/method/demographic applicability and unit; no fabricated generic range, latest value or universal target. Clinical target distinct and separately sourced. No status when unavailable/incompatible.
- Draft → reviewed (accepted/edited/rejected by authorized editor, timestamp/reason) → confirmed observation; drafts excluded from confirmed charts. Require explicit confirmation of indicator, value, unit, reference/unknown, date and dossier. Corrections create traceable revision, not in-place loss of source. Validation for finite number, comparator, date precision, reference consistency, foreign IDs.
- Transactions for membership/roles, updates with expectedRevision, ownership invariants, usage reserve/finalize; server timestamps, idempotency keys; audit on access/change/export/revocation incl denial (restricted, minimized). Do not log raw content.

### Roles, lifecycle and portability

Owner/steward manages grants and explicitly authorized export/delete; editor read/create/update/confirm observations, upload; viewer read only (document downloads only if granted); delete, export and sharing are separate permissions, default deny. Tenant admin without dossier grant gets no medical metadata. Multi-account identity -> active grant; revoke future access promptly, signed links remain bounded until expiration; offline copies cannot be recalled.

Exports: schemaVersion, generated timestamp, manifest with IDs, provenance/revisions, observations/conditions/events, originals and SHA-256, human-readable index; machine JSON/CSV plus original bytes; no other dossier or secrets. Secure short-lived delivery, re-auth, expiry and cleanup. Deletion: verify authority/subject request, legal hold/retention, block access and new writes, remove descendants, derived data, indexes, R2 originals and temp, reconcile usage, backup expiration/tombstones and audit minimal lawful record. Account deletion is not automatically all shared-dossier deletion. Independent encrypted backups incl grants and keys; restore into isolated environment, audit and re-apply deletion markers/permissions before resuming.

### Compatibility migration

Versioned adapter for old JSON, conditions, references and extracted text; exact source key mapping, stable IDs on retry, preserve raw unknowns, duplicate dates/ambiguous unit/ref go into review not guessed. Never call extracted text an original. Reconcile counts, null/0, dates, raw units and refs, original hashes (where originals exist), grant matrix and backups. No production migration authorized.
