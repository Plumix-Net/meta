# NetBench — тексты витрины App Store, Mac App Store и Google Play

Актуально на 2026-12-23 (desktop 1.2.0, iPhone 1.3.0, Android 1.3.1). Копирайт витрины App Store (iPhone и Mac) и Google Play. Выгружает его fastlane
из `NetBench/fastlane/metadata` — при правке текста меняйте оба места (при расхождении верен репозиторий). Технические ответы
(App Review notes, Data safety, рейтинг) — в `NetBench/store/README.md`.

Статус витрин на 2026-12-23: App Store (iPhone, <https://apps.apple.com/app/id6826672326>) — опубликована 1.1.1, 1.3.0 (редизайн мобилы) отправлена на ревью; Google Play — 1.3.1 (исправление кнопки «Назад») отправлена в production, проверка Google не подтверждена;
Mac App Store — опубликована 1.1.0, 1.2.0 (редизайн desktop) отправлена на ревью; desktop-установщики 1.2.0 — на GitHub Releases.
Тексты мобильного описания — под редизайн 1.3.0 (один экран сценария, эталон, проверка запроса).

Лимиты символов указаны в скобках. Конкурентов (k6, wrk, JMeter) в ключевых словах
и описании не упоминаем — Apple отклоняет чужие торговые марки в метаданных.

## Общие поля

| Поле | Значение |
|---|---|
| Bundle ID / applicationId | `net.plumix.netbench` |
| Категория App Store | Developer Tools (основная), Utilities (вторая) |
| Категория Google Play | Tools (приложение) |
| Возраст | 4+ (App Store), Everyone / PEGI 3 (IARC) |
| Цена | бесплатно, без встроенных покупок и рекламы |
| Политика конфиденциальности | https://plumix.net/netbench/privacy |
| Условия использования | https://plumix.net/netbench/terms |
| Сайт / Support URL | https://plumix.net/netbench |
| Маркетинговый URL | https://plumix.net/netbench |
| Контакт | GitHub issues — https://github.com/Plumix-Net/NetBench/issues; **Play требует email разработчика — не выбран** |
| Copyright (App Store) | © 2026 Plumix-Net |

## English (en-US) — основной язык листинга

**App Store name (30):** NetBench – Powered by Plumix
*(в App Store Connect сейчас «Netbench - Powered by Plumix» — бренд пишется с заглавной B)*

**Google Play title (30):** NetBench: HTTP load testing

**App Store subtitle (30):** HTTP load testing for your API

**Google Play short description (80):**
Load test your own HTTP API from your phone: RPS, latency percentiles, errors.

**App Store promotional text (170):**
Point NetBench at your API, pick users and duration, and watch requests per second,
p95 latency and error rate update live. Share the report as HTML, CSV or JSON.

**Keywords — App Store (100, через запятую без пробелов):**
`load test,http,api,benchmark,latency,rps,performance,stress test,rest,server,backend,throughput`

**Description (App Store 4000 / Google Play 4000):**

NetBench is an HTTP load-testing tool for developers who want a quick, honest answer
to "how does my API hold up?" — right from their phone.

Enter a URL, choose how many virtual users to simulate and for how long, and start
the run. NetBench shows live metrics while the test is running:

• p95 latency with a live chart, updated four times per second
• Requests per second and the total number of requests
• Error rate

When the run finishes you get a full report: total requests, requests per second,
errors, p50, p95 and p99 latency, and status codes. Mark a run as the baseline, and
NetBench tells you what got worse in the next ones. Share a report as a text summary,
an HTML report, a CSV table or JSON data.

Save frequent targets as scenarios with their own method, headers, body, users and
duration. Each one keeps its recent runs. “Check” sends a single request first,
without load.

Built for testing your own services:
• Runs from a phone are limited to 50 virtual users and 5 minutes
• Plain http:// is allowed, so you can test local and staging servers
• Nothing leaves your device except the requests you send to your own targets —
  no account, no analytics, no ads, no tracking

Use NetBench only against servers you own or are allowed to test.

NetBench is open source and is a showcase app for Plumix, a Flutter-like UI framework
for .NET: the whole mobile UI is written in C# with Plumix widgets.

**What's new (1.0.0):** см. `NetBench/fastlane/metadata/ios/en-US/release_notes.txt`.

## Русский (ru-RU)

**App Store name (30):** NetBench – Powered by Plumix

**Google Play title (30):** NetBench: нагрузочный тест
*(«…нагрузочный тест HTTP» — 31 символ, не влезает)*

**App Store subtitle (30):** Нагрузочный тест своего API

**Google Play short description (80):**
Нагрузочное тестирование своего HTTP API с телефона: RPS, задержки, ошибки.

**App Store promotional text (170):**
Укажите адрес API, выберите число пользователей и длительность — и смотрите,
как меняются запросы в секунду, p95 задержки и доля ошибок. Отчёт — в HTML, CSV или JSON.

**Keywords — App Store (100):**
`нагрузочный тест,http,api,бенчмарк,задержка,rps,производительность,стресс тест,сервер,бэкенд`

**Description:**

NetBench — инструмент нагрузочного тестирования HTTP для разработчиков, которым нужен
быстрый и честный ответ на вопрос «как держит нагрузку мой API?» — прямо с телефона.

Введите адрес, выберите, сколько виртуальных пользователей имитировать и как долго,
и запустите прогон. Пока он идёт, NetBench показывает метрики в реальном времени:

• p95 задержки с живым графиком — обновляется четыре раза в секунду
• Запросы в секунду и общее число запросов
• Доля ошибок

По завершении — полный отчёт: число запросов, запросы в секунду, ошибки, задержки p50,
p95 и p99 и коды ответов. Сделайте прогон эталоном — и NetBench скажет, что стало хуже
в следующих. Отчётом можно поделиться текстом, HTML-отчётом, таблицей CSV или данными
JSON.

Частые цели сохраняются как сценарии со своим методом, заголовками, телом, числом
пользователей и длительностью, и у каждого — свои последние прогоны. «Проверить»
сначала отправит один запрос, без нагрузки.

Для тестирования своих сервисов:
• С телефона — до 50 виртуальных пользователей и 5 минут за прогон
• Можно http:// — удобно для локальных и стейджинговых стендов
• С устройства уходят только запросы к вашим целям — без аккаунта, аналитики,
  рекламы и отслеживания

Запускайте NetBench только против своих серверов или тех, что вам разрешено тестировать.

NetBench — открытое приложение-витрина Plumix, Flutter-подобного UI-фреймворка
для .NET: весь мобильный интерфейс написан на C# виджетами Plumix.

**Что нового (1.0.0):** см. `NetBench/fastlane/metadata/ios/ru/release_notes.txt`.

## Mac App Store

Та же запись App Store Connect, что у iPhone: название, подзаголовок, категории, возраст, цена и политика
конфиденциальности — общие (см. выше). Свои у macOS-версии — описание, промо-текст, ключевые слова и скриншоты:
`NetBench/fastlane/metadata/macos/{en-US,ru}/`. Отличия от iPhone-текста:

- без «прямо с телефона» и мобильных лимитов (на Mac лимитов нет — заявляем «высокую нагрузку с одного Mac»);
- в описании — то, чего нет на мобиле: разгон, пауза между запросами, шаги запросов с заголовками и телом, сравнение прогонов с эталоном;
- последний абзац: desktop написан на .NET и Avalonia, iPhone-версия — витрина Plumix (не «весь интерфейс на Plumix»).

Скриншоты Mac (2880×1800, en/ru): «Watch RPS, p95 latency and errors live» / «RPS, p95 и ошибки в реальном времени»,
«Percentiles, status codes and exports» / «Перцентили, коды ответов и экспорт», «Compare every run with your baseline» /
«Сравнение каждого прогона с эталоном», «Scenarios with ramp-up, think time and steps» / «Сценарии с разгоном, паузами и шагами».

## Графика

| Что | Где | Статус |
|---|---|---|
| Иконка App Store 1024×1024 | `NetBench/NetBench/NetBench.iOS/Assets.xcassets/AppIcon.appiconset` (из `scripts/generate_icons.py`) | готова |
| Иконка Google Play 512×512 | `NetBench/fastlane/metadata/android/<язык>/images/icon.png` (`scripts/generate_icons.py`) | готова |
| Feature graphic Google Play 1024×500 (ru/en) | `NetBench/fastlane/metadata/android/<язык>/images/featureGraphic.png` (`scripts/generate_store_graphics.py`) | готова |
| Скриншоты iPhone 6.9" (1320×2868), ru/en | `NetBench/fastlane/screenshots/ios/<язык>/` (`fastlane screenshots`) | готовы |
| Скриншоты телефона Google Play (1080×1920), ru/en | `NetBench/fastlane/metadata/android/<язык>/images/phoneScreenshots/` | готовы |
