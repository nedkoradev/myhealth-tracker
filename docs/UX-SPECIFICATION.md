# UX Specification

Target behavior; v0.104 remains unchanged. Preserve core laboratory workflows, graphs, manual editing, imports and exports. [Design system](UI-DESIGN-SYSTEM.md) defines style; [data model](DATA-MODEL.md) defines authoritative status.

## Core flows

| Flow | Target behavior / acceptance |
| --- | --- |
| Sign in/out | EN default with BG selector at sign-in; Google sign-in, clear loading/deny/error, authenticated ≠ granted. Pilot allowlist for onboarding; sign-out cancels requests/listeners, clears sensitive UI/cache and resets selection; local legacy data stays until user-authorized migration/cleanup. |
| Dossier selection | Show only active grants, explicit name/relationship and current dossier indicator on every medical screen and dialog. Empty state for zero dossiers; prevent stale async response or save after switch; unsaved changes stay bound to prior dossier, prompt save/discard/cancel. |
| Sharing | Authorized owner selects exact dossier, verified recipient, role/actions, preview scope, confirm, expiry/accept; revoke with confirmation, update active session/read access. No implicit household-wide access. Explain downloaded copies cannot be recalled. |
| Labs | Numeric and qualitative tabs; category/indicator/date filters, sort, newest dates left (or readable mobile list); add/edit per report and repeated same-day sample. Clear unit/ref/date/source labels and status. Missing != zero. |
| Conditions | Create/edit and timeline by dossier, active/chronic/resolved, link authorized source documents, no health recommendations. Destructive confirm exact target. |
| Documents | Select dossier, choose file, show size/type, progress/cancel/retry, quarantine/verified states; no thumbnail before grant, safe preview/download and source link. Original remains unchanged. |
| Import | Choose PDF/photo, display scope and data-processing notice, no external service by default; parse locally where possible, draft with source page/snippet, review each row. Edit indicator/mapping, value/comparator, original unit, reference bounds including unknown, date/lab/specimen. Mark uncertain/unmatched; reject/skip, duplicate resolution without overwriting, preserve raw info. Require explicit confirmation; draft rows excluded from charts. |
| Export | Dossier selector locked for request; full archive incl originals and structured data, size/progress, re-auth + permission, safe packaged delivery with expiry. Separate partial lab JSON/Excel from full export. |
| Deletion | Differentiate local clear, single record, dossier, account; explain impact on members, backups and time; typed confirmation for whole dossier and re-auth; show request state, not claim completion until lifecycle verified. |

## Navigation and states

Home/dashboard, Labs, Conditions, Documents, Settings/account/sharing, language and version. Keep primary tasks prominent, overflow actions grouped, no feature hidden because screen narrow. Accessible error near field plus status; neutral copy (not “everything secure” or “only local” when sync active). Handle slow network, offline (read-only default in target; no PHI persistence by default), access lost mid-operation, no reference/unknown unit, parsing failure, duplicate/conflict (explicit reload/compare; no destructive silent overwrite), large archive, partial upload, service failure. On revoke stop further reads/writes and clear in-memory state; no promise of remote cache wipe.

## Clinical information UX

Show report/lab/date context on every value and chart. Range status reports relationship to actual source range, not health diagnosis. Don't present latest reference/hardcoded thresholds as historical clinical truth. Distinguish qualitative findings and missing results. User can inspect original, raw value/unit/comparator and verified mapping. Exports carry same provenance and status rules. No treatment guidance or AI diagnosis without separate regulatory scope.

## Validation

Desktop/tablet/mobile 1400/900/390/320 CSS px, EN/BG; keyboard/touch, large text, error/empty/loading states, focus/contrast, overflow checks. Use synthetic patient context only; verify two independent identities and role-specific visibility; UI hiding never replaces authorization. See [Testing](TESTING.md).
