# UI Components — регистър

Status: target shared implementations and future visual catalog; current inline elements are not yet extracted components. Reuse existing behavior during modularization. Do not add a catalog route with PHI.

| Component | Current anchor / status | Target contract |
| --- | --- | --- |
| AppShell / Navigation | header, nav, show() | shared responsive header, version, accessible active nav, EN/BG |
| DossierSwitcher | dossierBar/dossierSelect | authorized list, locked scope, stale-request and unsaved guard |
| Button / IconButton / Menu | primary, action-button, lab-more | variants, accessible name, focus, disabled/loading, safe actions |
| Dialog / Confirmation | catalogWizard, unmatchedDialog, native confirm | focus trap/restore, Escape, precise context, destructive variants |
| FormField / DateField | editor, testDate/calendarPicker | consistent labels, field errors, locale, valid precision |
| Status / Banner | authStatus, cloudSyncStatus, importStatus | aria-live, loading/error/conflict/no access; no PHI in diagnostics |
| LabFilterBar | search/category/indicatorFilter | filter state and reset/count, keyboard and mobile |
| LabTable / ResultCell | thead/tbody, status(), render() | semantic table, local scroll, raw units, reference snapshot, value/status label |
| LabTrendChart | canvas, drawChart(), graphs | accessible text/table alternative, compatible units/gaps, source band |
| QualitativeResults | qualRows/qualForm | text result, reference, specimen/source, no numerical inference |
| ImportReview / MappingWizard | pdfPreview, catalogWizard | draft/confirmed distinction, per-row edit, provenance and review |
| ConditionTimeline | conditionsList, conditionEditor | authorized events/documents, scoped actions |
| DocumentCard / UploadProgress | planned; extracted source list only | verified state, quarantine, cancel/retry, private preview, size |
| GrantEditor / Invitation | current UID add/revoke | dossier-scoped role/actions, expiry, audit |
| ExportDialog / DeletionRequest | partial local JSON/Excel and reset | full scope manifest, warning/re-auth, async status |
| Empty / Skeleton / Error | ad hoc | consistent empty/no access/offline/retry, no prior dossier content |

## Future catalog

Create only after shared implementation: synthetic fixtures for each component (normal/hover/focus/disabled/loading/empty/error/conflict/no access; lab high/low/unknown and review). Show all locales and widths 1400/900/390/320; use same runtime component code, not duplicate examples. Keep catalog version aligned with runtime, include accessibility notes and screenshot regressions in isolated CI. No auth token, patient info, source documents or real identifiers. Do not expose diagnostic account controls or catalog production endpoint unless approved.

Owner of visual contracts: [design system](UI-DESIGN-SYSTEM.md); behavior: [UX](UX-SPECIFICATION.md); tests: [Testing](TESTING.md). Update registry/catalog when an implementation changes; adding duplicate components requires documented reason.
