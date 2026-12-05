# Firebase setup — историческа конфигурация и предпазни мерки

**Обновено 2026-12-05, source v0.104.** Това не е инструкция за активиране на production. Предишното описание (локален-only прототип и nested users/{uid}/profiles) вече не съответства на кода.

- index.html има Firebase web SDK 11.10.0, Google popup sign-in, директен Firestore клиент и cloud sync. Наличен MyHealth Firebase проект е посочен във web config. Текущи deployment, database location, IAM, billing и Rules не са проверени в конзола.
- Реални paths според кода: `users/{uid}` (profileIds index), `profiles/{profileId}` (ownerUid/members), `profiles/{profileId}/records/{recordId}` (dossier или condition).
- firestore.rules е repo копие, не доказателство за deployed правила. То допуска всички членове да CRUD всички records на профила; не е подходящо за отделно разрешение за всяко досие.
- Supabase JWT/storage диагностика е само за синтетични файлове; няма продукционен upload на оригинали.

## Преди бъдеща реализация

1. Read-only проверка на текущ MyHealth project, location на Firestore, Auth authorized domains, deployed rules, identities, данни/резервни копия без извличане на медицинско съдържание; отделяне от другите продукти.
2. Одобрение за всяка промяна на облак/Auth/IAM/rules. Ако проектът е подходящ, запази него и UID; ако не, опиши пренос с backup и explicit approval.
3. Изолиран emulator и синтетични тестове, след това Cloud Run API с Firebase Admin SDK verification и dossier-specific grants. След валидиран cutover ограничаване на директните клиентски правила.
4. Провери Firebase US Authentication processing, EU database location, DPA, GDPR основания, audit/backup/restore преди реална обработка.

Виж [контекст](PROJECT_CONTEXT.md), [модел](docs/DATA-MODEL.md), [сигурност](docs/SECURITY-PRIVACY.md), [тестове](docs/TESTING.md). Не публикувай токени, credentials, пациентски записи или архиви в repo.
