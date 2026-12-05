# Архитектура

Статус: целева спецификация, не реализация. [PROJECT_CONTEXT](../PROJECT_CONTEXT.md) е източник за фактическото състояние. [DATA-MODEL](DATA-MODEL.md) и [SECURITY-PRIVACY](SECURITY-PRIVACY.md) определят договора на данните и trust boundaries.

## Сега

GitHub Pages → index.html (UI, parsing, charting, localStorage, auth/sync) → Firebase Auth и Firestore директно; Supabase само диагностика. Няма build/runtime backend. Repo Rules проверяват profile membership, не dossier access. Съществуващите данни и legacy адрес остават непокътнати до одобрен cutover.

## Предпочитана цел

```mermaid
flowchart TD
  B[Browser / UI] --> A[Firebase Auth]
  B -->|HTTPS ID token| C[Cloud Run API]
  C -->|Tenant-scoped access| F[Firestore]
  C -->|Scoped credentials| R[Private R2 EU]
  C --> S[Secret Manager]
  G[GitHub Actions] -->|Test / verified deploy| C
  F --> K[Independent backup]
  R --> K
```

Един модулен Cloud Run service (например Node.js LTS, по-късно избор на framework при реална нужда), same-origin UI и versioned API. Firebase удостоверява, API разрешава. Runtime service account с ADC, без exported JSON key. Firestore Admin SDK bypasses Rules; само API за медицински операции в целта; при cutover Rules deny direct client за мигрираните paths. Не включвай публичен R2/домейн. Backend по подразбиране stream-ва файловете; кратки signed URLs само за одобрени случаи, не са сами по себе си revocable. Firestore хранение на структурата и metadata, R2 на immutable bytes. Нито DB, нито R2 credentials в браузъра.

### API contract (предложение)

- `GET /api/v1/dossiers`: само активни grants; list pagination и минимална metadata.
- `/api/v1/dossiers/:dossierId/{observations,conditions,documents}`: read/write по operation-specific permission; tenant/dossier resolved server-side. IDs в request не са доказателство.
- `POST .../documents/uploads`, `.../finalize`, `GET .../content`: reserve, upload, validate, finalize, authorized download.
- `POST .../invitations`, `.../accept`, `.../revoke`: owner-controlled и auditable, без публичен join by ID.
- `POST .../exports`, `.../deletion-requests`: re-auth и отделно право, background job при нужда.
- 401 invalid identity, 403/404 без разкриване на existence, 409 revision conflict, 413 size cap, 429 rate limit. Error body безопасен, opaque correlation ID. Без MED/PHI в path/query; opaque IDs и sanitized request logging.
- Central middleware verify token issuer/audience/expiry/UID, disabled/revoked status; load current grant every operation, no role from client. Authorization и data mutation в transaction когато е необходимо, idempotency key за retries.

## Модулна структура (планирана)

| Модул | Отговорност |
| --- | --- |
| frontend/ | Shell, navigation, dossier selector, labs/conditions/documents UI, EN/BG, account state |
| frontend/ui/ | Theme tokens, dialog, table, chart, form, feedback, каталог |
| domain/ | Pure parsing, canonical concepts, data validation, reference status, legacy adapter (споделими само чисти функции) |
| server/ | API routing, authentication, authorization, errors, rate limits |
| server/dossiers, labs, documents, access | Domain services, schema checks, optimistic revisions, invitations, audit; storage adapter и upload lifecycle |
| server/lifecycle | Usage/reservation, export/delete, backup/recovery orchestration |
| tests/ | Unit, emulator/integration, browser, migration, security, release |
| docs/, .github/workflows/ | Standards, PR checks, candidate/prod deploy |

Не създавай празни модули. Запази текущия UX и чистия алгоритмичен код чрез characterization tests, отделяй постепенно. Избери зависимостите по security/license/maintenance, lock versions и self-host; API и domain отделени от UI.

## Файлов lifecycle и мащабиране

Upload request: token + current grant + valid metadata + per-file/pilot size limits → transaction reserve bytes and opaque document/upload ID → backend stream или short PUT в quarantine key (не canonical key) → verify actual bytes/type/magic/hash/size, scan and quarantine suspicious → finalize once в transaction (promote verified immutable object + create metadata, release reservation, charge actual bytes) → usable. Съгласуване на object+DB чрез states и idempotent retry, cleanup на abandoned temp/orphan; не pretend distributed transaction. Не позволявай повторен PUT да презапише finalized object; server copies verified content с version/checksum verification. Не давай signed DELETE. Download проверява grant и audit; streaming, no-store, safe Content-Disposition, no inline active content. DICOM later: multipart/chunk/resume, study/series/instance identifiers, protected tags, series metadata, limits, viewers only after justification. Не интерпретирай изображенията автоматично.

Един bucket за продукт/environment, не bucket per tenant; opaque prefixes and server enforcement. Account usage считай по tenant, owner/patient quota ако бъде нужно; transactional reservation + reconcile periodic inventory; bytes на originals/derivatives отделно. Entitlement интерфейс (plan code, limits, state) без checkout или provider. Не въвеждай queue/microservices до доказана нужда; дълги jobs могат да бъдат отделно одобрени и retry-safe. Billing alerts не са hard caps; rate, size, concurrency, max instances и storage guardrails.

## Миграция без big bang

1. Inventory/version baseline, deployed config read-only и backup/restore; изолирани synthetic fixtures.
2. Characterization tests, modularize frontend/domain, adapter Legacy JSON → normalized, сохранявай raw/unknown and source mappings, не редактирай production.
3. Изолиран Cloud Run candidate + API + deny matrix; legacy остава. Доказана съвместимост, no real upload.
4. Оригинали/R2, audit, export/delete, encryption decision и validated restore; DPA/DPIA gate.
5. След отделно одобрение: write freeze или versioned migration window, snapshot manifests, idempotent dry-run, compare counts/hashes/units/ranges/grants and sample synthetic restore, report exceptions; migrate only authorized data, map old IDs to stable new IDs. Не guess пациент или grant. Не duplicate upload на реални файлове без разрешение.
6. Atomic traffic cutover / no split brain; disable legacy writes/direct paths след проверка. Rollback runtime към съвместима ревизия; при schema change stop writes и restore/replay review, без автоматично връщане на стар snapshot. Legacy retention / retire само с одобрение.
