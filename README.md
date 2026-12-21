# Kufar Monitor

Мини-приложение внутри Telegram для поиска и мониторинга объявлений на Kufar.by.
Три раздела — Главная (`kufar.by`, 193 категории), Авто (`auto.kufar.by`) и
Недвижимость (`re.kufar.by`), у каждого свои фильтры: поиск с фильтрами,
анализ по запросу или категории, мониторинг новых лотов.

- Путешествия не поддерживаются.
- Анализ считается по объявлениям на балансе, мониторинг входит в пакет.
- Вёрстка и JSON-справочники (`categories.json`, `filters_auto.json`,
  `filters_re.json`, `regions.json`), без серверной части и без ключей.

Скриншот интерфейса — в кейсе сервиса: [kufarby-analytics](https://github.com/SkapWorks/kufarby-analytics).
Демо отчёта: https://skapworks.github.io/kufarby-analytics-demo/

Пет-проект и коммерческий продукт одновременно: не платформа, без SLA,
поддержка best-effort. Данные принадлежат Kufar.by.
