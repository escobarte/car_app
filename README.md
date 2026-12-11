# MyCarLedger

Личное приложение для учёта автомобиля: заправки и расход л/100 км, расходы, сервис, напоминания о ТО, статистика по месяцам и годам. Один пользователь, данные только на телефоне (SQLite), без облака. Интерфейс RU/EN.

Паспорт проекта (архитектура, данные, подпись, сборка, техдолг): [docs/about_the_project/README_PROJECT.md](docs/about_the_project/README_PROJECT.md).

## Стек

React Native 0.81 + Expo SDK 54 (expo-router), TypeScript, expo-sqlite, expo-notifications, i18next. Android, applicationId `com.escobarte.autoapp`, Gradle 8.14.3.

## Запуск локально

```bash
cd /mnt/a/car_app
npm install
npx expo start -c      # Metro; в Expo Go уведомления отключены
npm run lint
npx tsc --noEmit
node scripts/verify_fuel_consumption.mjs   # также verify_expenses.mjs, verify_reminders.mjs
```

## Сборка APK

```bash
bash build_clean.sh
```

Скрипт делает prebuild, восстанавливает подпись и собирает release-APK варианта `clean`; результат копируется в `/mnt/c/Users/Admin/OneDrive/car_apk/1latest_versions_apks`. Нужен `~/keys_backup/key.properties`. Подробности и вариант `data`: раздел 11 паспорта проекта.

## Правила работы с Claude Code

См. `CLAUDE.md` и `AGENTS.md` (git ведёт пользователь вручную, журнал в `docs/CHANGELOG_work.md`).
