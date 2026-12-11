# MyCarLedger — паспорт проекта

Проверено по коду и конфигам на 2026-12-10. Значений секретов здесь нет, см. [SECRETS.md](SECRETS.md) (в .gitignore).

## 1. Что это

- Личное приложение для учёта автомобиля: заправки и расход л/100 км, прочие расходы, сервис, напоминания о ТО, статистика по месяцам и годам.
- Один пользователь, одна машина (`car.id = 1`). Интерфейс RU/EN.
- Данные только на телефоне (SQLite). Облака, аккаунтов и сети нет.
- Версия 1.0.0, applicationId `com.escobarte.autoapp`.

## 2. Где что лежит

| Что | Где |
|---|---|
| Репозиторий | GitHub `git@github.com:escobarte/car_app.git`, локально `/mnt/a/car_app` (ветка `main`) |
| Готовые APK (тестовые сборки) | `/mnt/c/Users/Admin/OneDrive/car_apk/1latest_versions_apks` |
| Релиз 1.0 + бэкап данных | `/mnt/c/Users/Admin/OneDrive/car_apk/Go Live` и Google Drive `Мой диск / MyCarLedger` (по STATE.md) |
| Keystore | `/mnt/a/car_app/car_release.jks` (старый: `car_release_OLD.jks`), копия `~/keys_backup/car_release.jks` |
| key.properties | `~/keys_backup/key.properties` → копируется в `android/app/key.properties` (оба вне git) |
| Экспорты данных | JSON `car_backup_ГГГГ-ММ-ДД_ЧЧММ.json` в папку, выбранную в приложении; регрессионная копия `scripts/fixtures/car_backup_Latest_v4.json` |

## 3. Стек

| Слой | Технология | Версия |
|---|---|---|
| Фреймворк | React Native + Expo | RN 0.81.5, Expo ~54.0.33 (установлено 54.0.34) |
| Язык | TypeScript | ~5.9.2 |
| UI | React, новая архитектура, React Compiler | 19.1.0 |
| Навигация | expo-router (файловая) | ~6.0.23 |
| БД | expo-sqlite | ~16.0.10 |
| Файлы / импорт / экспорт | expo-file-system (legacy API), expo-sharing, expo-document-picker | 19 / 14 / 14 |
| Уведомления | expo-notifications | ~0.32.17 |
| Локализация | i18next, react-i18next, expo-localization | 26 / 17 / 17 |
| Анимации | reanimated, worklets | 4.1 / 0.5.1 |
| Сборка Android | Gradle (wrapper), `expo prebuild` | 8.14.3 |
| Среда | Node (на машине), WSL2 | v22.23.2 |
| Android | minSdk 29, только arm64-v8a, Hermes, R8 включён | |

## 4. Архитектура

```
app/ (экраны expo-router)
  (tabs): index · history · add · service · explore    add-fuel · add-expense · add-reminder · settings · onboarding
        │ вызовы
        ▼
db/repositories/*  (cars · fuel · expenses · services · reminders · categories · settings)
        │ SQL
        ▼
db/database.ts → SQLite car_app.db   (миграции по PRAGMA user_version)
        ▲
        │ колбэк setOdometerRecalcListener (после каждого пересчёта одометра)
notifications/engine.ts → expo-notifications (локальные, канал "reminders")
utils/reminders.ts — расчёт статусов ok / soon / due на лету
db/backup.ts — экспорт / импорт JSON
```

Ключевые решения:
- `car.current_odometer` производный: `MAX(base_odometer, odometer всех записей)`, пересчитывается `recalcCurrentOdometer()`.
- Статусы напоминаний не хранятся, считаются в `utils/reminders.ts`; в БД только `notified_status` для одноразового push.
- Расход считается по сегментам «полный бак → полный бак», средневзвешенно (сумма литров ÷ сумма км × 100).
- Слой БД не импортирует уведомления (избегаем цикла): связь через колбэк.
- Экспорт без скрытого перехода в «Поделиться»; записанный файл перечитывается и сверяется по длине.

## 5. Структура репозитория

| Путь | Назначение |
|---|---|
| `app/` | Экраны и маршруты |
| `components/` | UI-компоненты (часть из шаблона Expo, не используется) |
| `db/` | `database.ts` (миграции, сид), `schema.ts`, `backup.ts`, `legacy-import.ts`, `dev-tools.ts`, `repositories/` |
| `notifications/engine.ts` | Планировщик уведомлений |
| `i18n/` | `index.ts`, `locales/ru.ts`, `locales/en.ts` |
| `utils/`, `hooks/`, `contexts/`, `constants/` | Утилиты, хуки, тема, валюты |
| `plugins/` | `withAndroidSigning.js` (подпись, arm64, суффикс `.clean`), `withDarkWindowBackground.js` |
| `scripts/` | `verify_*.mjs`, фикстура, `reset-project.js` (шаблон) |
| `app.config.js` / `app.json` | Конфиг Expo (используется `app.config.js`) |
| `build_clean.sh`, `restore_signing.sh` | Сборка и восстановление key.properties |
| `docs/` | Документация и архив промптов по этапам |
| `android/` | Генерируется prebuild, не в git |

## 6. Данные

- Файл `car_app.db` (expo-sqlite).
- Таблицы: `car` (машина, базовый и текущий пробег, валюта) · `fuel_entry` (заправки, расход) · `expense` (расходы) · `category` (12 встроенных + свои) · `service_record` (записи обслуживания) · `reminder` (регламенты, start_*/last_*, notified_status) · `app_settings` (язык, тема, уведомления, онбординг).
- Схема: `SCHEMA_VERSION = 4`, миграции v0→v4 в `db/database.ts` (каждая в своей транзакции, идемпотентна, `user_version` ставится после коммита).
- Экспорт JSON: `version: 1`, поля `exportDate, car, settings, categories, reminders, fuelEntries, expenses, serviceRecords`. Версия формата не менялась при росте схемы (поля start_* и base_odometer при импорте подставляются, если их нет).
- Импорт: проверка `version === 1` и массивов, затем всё в одной эксклюзивной транзакции (очистка → вставка), при ошибке откат; после — пересчёт одометра и расхода. Старый формат бэкапа обрабатывает подстановка `base_odometer` и `start_*`.
- `db/legacy-import.ts` — разовый идемпотентный импорт старых данных из Google-таблицы (данные захардкожены в файле, дубли не создаются).
- `allowBackup: false`: Android Auto Backup выключен. При смене телефона данные сами не переедут, нужен JSON-экспорт со старого телефона и импорт на новом.

## 7. Уведомления и разрешения Android

- Локальные уведомления, канал `reminders`, планировщик `scheduleReminderNotifications()` (очередь, один вызов за раз).
- По времени: CALENDAR-триггеры на 9:00 по часовому поясу телефона (ok → за `warn_before` дней, soon → в день срока, due → ежедневно).
- По пробегу: немедленный push при ухудшении статуса, один раз на переход (`notified_status`).
- Разрешения в итоговом манифесте: `POST_NOTIFICATIONS` (запрашивается в рантайме, Android 13+), `RECEIVE_BOOT_COMPLETED`, `VIBRATE`, `WAKE_LOCK`, `INTERNET`, `WRITE_EXTERNAL_STORAGE`, `SYSTEM_ALERT_WINDOW`, `ACCESS_NETWORK_STATE`. Точных будильников (`SCHEDULE_EXACT_ALARM`) нет: время 9:00 может сдвигаться на минуты.
- В Expo Go планирование отключено.

## 8. Варианты сборки

| | data | clean |
|---|---|---|
| Переменная | `APP_VARIANT=data` (по умолчанию) | `APP_VARIANT=clean` |
| applicationId | `com.escobarte.autoapp` | `com.escobarte.autoapp.clean` |
| Стартовые регламенты (масло, мойка и т.д.) | создаются | не создаются |
| Назначение | рабочая версия с тестовыми данными | чистая установка для обычного использования |

`build_clean.sh` собирает только `clean`. Два варианта ставятся на телефон рядом, данные у них раздельные.

## 9. Подпись и ключи

- Release подписывается keystore `car_release.jks`. Плагин `plugins/withAndroidSigning.js` вшивает в `android/app/build.gradle` чтение `android/app/key.properties` (поля `storeFile`, `storePassword`, `keyAlias`, `keyPassword`).
- `android/` пересоздаётся при каждом prebuild, поэтому `key.properties` восстанавливается `restore_signing.sh` из `~/keys_backup/`.
- Значения и пути копий — в SECRETS.md.
- Потеря keystore: обновить установленное приложение нельзя (другая подпись). Придётся удалить и поставить заново, данные сохранятся только через JSON-экспорт. Копии лежат только на этом ноутбуке.

## 10. Локальная разработка

```bash
cd /mnt/a/car_app
npm install                 # зависимости
npx expo start -c           # Metro (в Expo Go уведомления отключены)
npm run lint                # expo lint
npx tsc --noEmit            # типы
node scripts/verify_expenses.mjs
node scripts/verify_fuel_consumption.mjs
node scripts/verify_reminders.mjs
```

Verify-скрипты работают на Node, читают `scripts/fixtures/car_backup_Latest_v4.json`.

## 11. Сборка и установка APK

1. `bash build_clean.sh` из `/mnt/a/car_app`. Шаги: prebuild `--clean` с `APP_VARIANT=clean` → `restore_signing.sh` → проверка `applicationIdSuffix '.clean'` и наличия `key.properties` → `./gradlew assembleRelease` → копия APK.
2. Результат: `/mnt/c/Users/Admin/OneDrive/car_apk/1latest_versions_apks/apk_clean_vГГГГ-ММ-ДД_ЧЧ-ММ.apk`.
3. Вариант `data`: команды в `docs/build_instructions2.md` (`export APP_VARIANT=data`, prebuild, `restore_signing.sh`, `gradlew assembleRelease`).
4. Установка: перенести APK на телефон (OneDrive / Drive) и открыть. Ставить поверх старой версии: подпись та же, `versionCode` должен быть выше (сейчас он всегда 1, см. раздел 13), данные остаются.

## 12. Резервные копии данных

- Что хранить: JSON-экспорт из Настроек (в папку; запасной путь через «Поделиться»). Сам `car_app.db` копировать с телефона без root нельзя.
- Экспорт: Настройки → экспорт; файл `car_backup_ДАТА_ЧЧММ.json`. Копию положить вне телефона (Drive / OneDrive).
- Новый телефон: поставить APK, в Настройках выбрать импорт и JSON-файл. Импорт полностью заменяет данные.
- Не проверено: импорт на реально чистом втором телефоне; поведение при JSON из будущей версии схемы; повторные push после импорта (см. раздел 13); экспорт в папку Google Drive (известно, что нестабилен).

## 13. Известные проблемы и техдолг

| Важность | Проблема | Статус |
|---|---|---|
| Важно | Ключи только на одном ноутбуке, без внешней копии | актуально |
| Важно | `versionCode` не задан в конфиге (в build.gradle всегда 1): обновление поверх старой версии не пройдёт, пока не увеличить | актуально |
| Важно | Импорт не пересоздаёт напоминания явно и не переносит `notified_status` (после импорта возможен повторный push по просроченным) | актуально |
| Важно | Формат бэкапа `version: 1` при схеме v4, проверка только `=== 1`, типы записей не проверяются | актуально |
| Важно | `npm audit`: 51 уязвимость (3 critical, 17 high, 31 moderate), все в транзитивных dev/CLI-зависимостях Expo | актуально, не чинить без обновления SDK |
| Важно | Личные данные под git: `docs/*.csv`, `scripts/fixtures/car_backup_Latest_v4.json` | актуально |
| Важно | `app.json` и `app.config.js` дублируются и расходятся (плагины, `allowBackup`) | актуально |
| Мелочь | `.gitignore` не закрывал `*.apk`, `.env`, `local.properties` | исправлено в этой задаче |
| Мелочь | В `explore.tsx` «сегодня» берётся через `toISOString()` (UTC), около полуночи дата может сдвинуться | актуально |
| Мелочь | Нет юнит-тестов, только verify-скрипты | актуально |
| Мелочь | Шаблонные файлы Expo без использования: `hello-wave`, `parallax-scroll-view`, `external-link`, `ui/collapsible`, `scripts/reset-project.js` | актуально |
| Мелочь | `README.md` шаблон Expo, `DELL_NOTEBOOK.md` мусор | актуально |
| Мелочь | Lint: 0 ошибок, 52 warning (STATE.md говорит про 3) | актуально |
| Мелочь | Экспорт в папку Google Drive нестабилен | известное ограничение |

## 14. История

Все коммиты датированы 2026-10-21; реальные даты работ взяты из `docs/CHANGELOG_work.md`.

| Дата | Что |
|---|---|
| 2026-06-30 / 07-02 | Первые правки интерфейса, тап по напоминанию (по заметкам в `updates/`) |
| 2026-07-20 | Возвращение к проекту, разбор ошибок |
| 2026-07-22…23 | Сборка и подпись (data/clean), онбординг |
| 2026-07-27…28 | Полировка онбординга, пересчёт одометра и статусов (этапы 21–22) |
| 2026-10-08…09 | Возобновление: баги, экспорт/импорт |
| 2026-10-12…20 | Статистика по месяцам, расход по пробегу, иконки категорий, расходы и напоминания |
| 2026-10-21 | Вкладка «Год», фикс экспорта, скрыт DEBUG в release, релиз 1.0 |

## 15. Другие документы

Пути от корня репозитория (из этого файла ссылки идут через `../../`).

| Файл | Что |
|---|---|
| [`CLAUDE.md`](../../CLAUDE.md), [`AGENTS.md`](../../AGENTS.md) | Правила для Claude Code: без git, журнал в CHANGELOG, Expo 54 |
| [`README.md`](../../README.md) | Короткий вход: стек, запуск, сборка |
| [`docs/STATE.md`](../STATE.md) | Текущий статус и открытые хвосты |
| [`docs/CHANGELOG_work.md`](../CHANGELOG_work.md) | Журнал выполненных задач |
| [`docs/ТЗ_приложение_авто_финал.md`](../ТЗ_приложение_авто_финал.md) | Спецификация |
| [`docs/how_it_works_simple.md`](../how_it_works_simple.md), [`how_it_works_tech.md`](../how_it_works_tech.md) | Как считает приложение (простая и техническая версии) |
| [`docs/дизайн_система.md`](../дизайн_система.md) | Цвета и стили (частично устарел, расхождения указаны вверху файла) |
| [`docs/build_instructions.md`](../build_instructions.md), [`build_instructions2.md`](../build_instructions2.md) | Заметки по сборке (актуальный порядок: раздел 11 этого файла) |
| [`docs/archive/`](../archive/) | Выполненные промпты этапов 19–22 и ToDo, только история |
| `SECRETS.md` (рядом с этим файлом) | Подпись и аккаунты (не в git) |
