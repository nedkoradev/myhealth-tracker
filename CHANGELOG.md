# Changelog

Историческите версии са запазени както са в GitHub. Бъдещи runtime releases: SemVer; docs-only не променя версията и не се представя като release.

## Unreleased — документация (2026-12-05)

- Проектен baseline, multi-tenant/dossier authorization, модел на данни и план за Cloud Run + R2, GDPR и security gates.
- UX/UI стандарти, CI/CD и тестови критерии; без промяна на runtime, облак или данни.
- Актуализация на остарялото Firebase ръководство.

## v0.104 — 2026-10-14
- `9262728` — отрицателният Supabase Storage тест разпознава HTTP 400 с AccessDenied като отказ (не общо разрешение за всички 400).

## v0.103–v0.99 — 2026-10-14
- v0.103 `d533950`: отрицателна storage диагностика.
- v0.102 `0f2e8a1`: синтетичен PNG round-trip.
- v0.101 `e81e35d`: upload/read/delete тест на private storage.
- v0.100 `018d3a9`: корекция на project URL.
- v0.99 `76498a5`: Firebase → Supabase Auth диагностика.

## v0.98–v0.91 — 2026-10-14
- v0.98 `57902e5`: облачен editor на заболявания и хронология.
- v0.97–v0.94: live listener, baseline/conflict protection, защита на cloud copy при local reset, transactional auto-save.
- v0.93: синхронизация на profile index; v0.92: JSON string за Firestore, legacy compatibility; v0.91: opt-in cloud upload/download.

## v0.90–v0.85 — 2026-10-13
- v0.90: local reset с typed confirmation/backup; v0.89: action grouping; v0.88: филтър за сходни показатели; v0.87: startup/chart fix; v0.86: печат на избрани графики; v0.85: изолиране на проблемна графика.

Извадка, не пълна реконструкция на старите release notes. [Пълна commit история](https://github.com/nedkoradev/myhealth-tracker/commits/main/). Кодова версия не доказва deployment.
