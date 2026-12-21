# Kufar Monitor

[![tests](https://github.com/SkapWorks/kufar-monitor/actions/workflows/tests.yml/badge.svg)](https://github.com/SkapWorks/kufar-monitor/actions/workflows/tests.yml)

Мини-приложение внутри Telegram для поиска и мониторинга объявлений на Kufar.by.
Три раздела — Главная (`kufar.by`, 193 категории), Авто (`auto.kufar.by`) и
Недвижимость (`re.kufar.by`), у каждого свои фильтры: поиск с фильтрами,
анализ по запросу или категории, мониторинг новых лотов.

- Путешествия не поддерживаются.
- Анализ считается по объявлениям на балансе, мониторинг входит в пакет.
- Вёрстка и JSON-справочники (`categories.json`, `filters_auto.json`,
  `filters_re.json`, `regions.json`), без серверной части и без ключей.
  Приложение работает внутри Telegram: открывается кнопкой бота [@kufar_analyzer_bot](https://t.me/kufar_analyzer_bot).
- Тесты — `tests/` (pytest + Node-харнесс), CI на каждый push.

Скриншот интерфейса — в кейсе сервиса: [kufarby-analytics](https://github.com/SkapWorks/kufarby-analytics).
Демо отчёта: https://skapworks.github.io/kufarby-analytics-demo/

Небольшой сервис без SLA, поддержка best-effort. Данные принадлежат Kufar.by.
