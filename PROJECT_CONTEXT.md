# MyHealth Tracker — проектен контекст

**База на прегледа:** 2026-12-05, main `92627288333fa130494cd1d49c633d5f9ef1d127` (2026-10-14), видима версия v0.104. **Статус:** прототип; този документ утвърждава проектна посока, не доклад за завършена миграция. [AGENTS.md](AGENTS.md) е оперативният стандарт.

## Продукт

Лично здравно досие за потребител и хора, за които има право да се грижи. Потребителят може да участва в различни независими групи/tenants, но всяко досие е отделна граница за медицински достъп. Предназначение: архив и визуализация, не диагностика/лечение. Първи етап: ограничен пилот със синтетични данни, без публична регистрация на клиенти и без плащания. Комерсиализация едва след сигурност, правна проверка, проверено възстановяване и пригодност на продукта.

## Проверено в GitHub

| Елемент | Наблюдение |
| --- | --- |
| Хранилище | Публично nedkoradev/myhealth-tracker, main; няма отворени PR при прегледа, branch metadata показва main без protection. |
| Runtime | Един index.html (~170 KB, 1188 реда): HTML/CSS, вградени JS блокове, Firebase web SDK 11.10.0 и динамично зареждане на PDF.js 3.11.174, Tesseract.js 5.1.1, ExcelJS 4.4.0 от CDN. |
| Firestore | firestore.rules: membership на profile ниво, owner управлява членовете, всеки член може да CRUD всички records. Кодът записва директно от браузъра. Няма API backend. |
| Документация | README беше едноредов; FIREBASE_SETUP.md описваше по-стар локален прототип и различни collection paths. |
| Release | Версия в HTML title/header/footer и диагностиката; няма release.json, package/lock, Dockerfile, тестове или .github/workflows. |
| Hosting | Известен GitHub Pages адрес, без потвърден live SHA/версия в този преглед. |

## Функционалности (наличен код, не нови E2E тестове)

- Начало, изследвания (числови, микробиология/текстови), заболявания, акаунт; BG интерфейс. Таблични дати, филтри, редактор, графики и печат.
- Каталог и alias/suggestion mapping, проверка за дубликати, контролирано обединяване, JSON архив/импорт, Excel експорт.
- PDF парсване в браузъра с лабораторни шаблони (Synevo, Cibalab, Ramus), OCR на снимка на BG/EN, preview и прехвърляне към редактор. Съхранение на извлечен PDF текст локално; не оригинала.
- Firebase Google sign-in; профил с owner и editors, споделяне по Firebase UID и profile ID, отнемане; няколко досиета в профил. Синхронизация на index на профилите между устройства.
- Локален JSON на досие, opt-in първо качване, cloud load, onSnapshot, transaction-based auto-save с baseline/conflict safeguards. Ръчният overwrite остава отделен риск. Условия/заболявания като отделни records, хронология и notes, клиентски филтър по dossierRecordId.
- Supabase диагностика за Firebase JWT, синтетичен PNG upload/read/delete, отрицателен тест за произволен profile ID. Предишна сесия отчита успешен round-trip и AccessDenied; реално независими акаунти, изолация на конкретно съществуващо досие и всички операции не са доказани. Не са повторени тестове или качвани данни при този преглед.

## Инфраструктура: състояние и посока

| Слой | Наблюдавано / исторически потвърдено | Цел (не е provisioned) |
| --- | --- | --- |
| GitHub | Публичен код; Pages адрес от предишна работа | Код/документация, PR и Actions; без данни |
| Google Cloud / Firebase | Web конфигурация на съществуващ MyHealth Firebase проект; исторически използван Auth/Firestore; фактически регион, deployed rules, IAM, billing и текущ статус не са сверени в конзола | Отделен MyHealth проект от NED-IQ/Family Albums; предпочитай reuse на съществуващия, ако изолиран и подходящ. Не създавай нов само заради архитектурата. |
| Cloud Run | Не е наличен в repo; няма потвърден service | Един same-origin API и UI, EU регион (кандидат europe-west1 при съвместимост), отделен runtime service account |
| Firestore | `profiles/{profileId}/records/{recordId}` и `users/{uid}`; `medicalDataJson` | Нормализирани tenant/dossier scoped документи; EU location проверка |
| Supabase | Legacy диагностичен проект/medical-documents; получено предупреждение за inactivity pause; текущ pause/bucket/RLS не са проверени | Запази до отделно одобрена миграция/retirement. Не използвай keep-alive като гаранция. |
| R2 | Не е потвърден MyHealth bucket или R2 интеграция | Отделен private bucket, jurisdiction eu, scoped credentials, без споделяне с Family Albums |
| Secret Manager / CI | Няма потвърдени MyHealth secrets, WIF, pipeline | Минимални права, отделни identities, automatic verified deployment |
| Backup | Локални snapshot/JSON export, не независим restore | Съгласуван backup на база, оригинали, manifest, grants и ключове; проверен restore |

Cloud Run може да scale-to-zero при одобрена конфигурация, което е различно от пауза на проект. R2 има usage-based разходи и няма абсолютна гаранция срещу прекъсване/закриване; Supabase Free low-activity pausing е документирано. Не е извършено provision, billing или миграция.

## Приоритетни несъответствия

| Приоритет | Наблюдение и риск | Следващо приемане |
| --- | --- | --- |
| P0 | Всеки член на profile в repo rules може да чете/променя/трие всички records; UI филтрирането и роля „преглед“ не са security controls. | Реални independent tenants и dossier grants, server API deny; 2+ идентичности, matrix. |
| P0 | Чувствителен localStorage, включително baseline/backups, shared origin и глобални custom concepts; logout/revoke не доказват заличаване на копия. | Inventory, auth-scoped state, изчистване на memory/cache и политика за локални архиви; без автоматично изтриване на съществуващи данни. |
| P0 | Няма доказан файл lifecycle, audit, backup/restore, GDPR основания/region checks. | Gate преди реални документи. |
| P1 | JSON blob максимум 850000 bytes в UI; Firestore doc limit ~1 MiB. Идентификатори по име+дата и duplicate date ограничават повтарящи се проби. | Нормализирани immutable ID, versioned migrator и reconciliation. |
| P1 | status/latestReference fallback използва последна граница и специален hardcoded HDL праг; parser/alias може да нормализира единици, OCR чернова не нулира ясно всички source полета. | Клинична/даннова проверка, per-observation raw value/unit/range, no silent inference, тест за stale import. Не променяй исторически стойности. |
| P1 | Ръчният upload прави read+update извън transaction; membership редакция read+write; възможни races и загуба. | Optimistic concurrency/transactions и idempotency. |
| P1 | Противоречиви UI текстове „само локално/без лични данни“ въпреки cloud sync. CDN scripts, inline HTML/handlers и unverified dependencies. | Accurate copy, dependency & XSS/CSP review, self-hosted dependencies, synthetic regressions. |
| P2 | BG-only, липса на общи модули, CI и verified release. | Базова автоматизация, responsive EN/BG, UI registry. |

## Пътна карта (отделни PR и одобрения)

1. Документация (текуща задача); запази runtime v0.104.
2. Read-only inventory на облачен проект/региони/договори, разходи, IAM и deployed policy; планирай backup и определяне на lawful processing. Не използвай реални записи за тест.
3. Синтетични regression/Rules emulator, lockfile, CI и branch policy; одобрено укрепване на зависимости и локална изолация. Прототип остава достъпен без ново реално качване.
4. Модулен Cloud Run кандидат, Auth gate и tenant/dossier authorization, versioned API; нормализиран Firestore, compatibility adapter. Протестирай преди cutover.
5. Одобрено EU R2 provision, original/metadata lifecycle и usage accounting; controlled import review, audit, export/delete, independent backup/restore. Само синтетични acceptance tests.
6. Отделна одобрена миграция след inventory/backup/dry-run/reconciliation и rollback; затвори legacy директен достъп едва след проверка. Пилот с реални данни само след правен и security gate.
7. След доказан пилот EN/BG UX refinement, каталог, DICOM според нужда, service entitlements и абонаменти в отделен продуктови етап.

Запазваме каталог, лабораторните workflows, parser heuristics като кандидати след тест, графики, архивния формат, Google UID ако проектът се запази, и conflict UX. Не пренасяме директния доверен клиент, глобалния localStorage или целия JSON като трайно решение. Виж [Architecture](docs/ARCHITECTURE.md), [Data Model](docs/DATA-MODEL.md), [Security](docs/SECURITY-PRIVACY.md), [Testing](docs/TESTING.md), [Deployment](docs/DEPLOYMENT.md) и UX/UI документите.
