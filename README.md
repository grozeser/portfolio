# Портфолио · Сергей (@grozeser)

[![GitHub](https://img.shields.io/badge/GitHub-grozeser-181717?logo=github&logoColor=white)](https://github.com/grozeser)
[![Публичных проектов](https://img.shields.io/badge/публичных%20проектов-8-38BDF8)](#сводная-матрица-проектов)
[![Живые демо](https://img.shields.io/badge/живые%20демо-АвтоСнаб%20·%20Омега-34D399)](#витрина-проектов)

![Обложка портфолио @grozeser](assets/banner.svg)

Подборка публичных проектов и инженерных прототипов с исходным кодом, автотестами, схемами архитектуры и живыми демо. В каждом репозитории отдельно указаны реальные метрики, границы демонстрации и вклад участников (для командных хакатонных работ).

![Подтверждённые метрики публичных проектов](assets/portfolio-overview.svg)

## Сводная матрица проектов

| Проект | Направление | Стек | Подтверждено в репозитории | Ссылки |
|---|---|---|---|---|
| **Штурман** | AI-агент путешествий (хакатон, команда) | Python, FastAPI, React 18, PostgreSQL, Leaflet | 47/47 эталон (0 ошибок стыковок), 118 тестов, 99 redteam | [Код](https://github.com/grozeser/shturman) |
| **Омега: кредитный кабинет** | Финтех-конвейер МСБ (хакатон, команда) | React 19, TypeScript, FastAPI, PostgreSQL, Playwright | 141 юнит + 29 API + 19 E2E + 263 сверки демо, 16 WCAG AA | [Код](https://github.com/grozeser/omega-hakaton) · [Демо](https://grozeser.github.io/omega-hakaton/) |
| **Фокус 1.0** | Компьютерное зрение для города (KANTKOD) | Python, PySide6, FastAPI, Qwen3-VL + LoRA, SQLite | 45 сценариев (3 категории), 15 карточек, релиз v1.0.0 Win x64 | [Код](https://github.com/grozeser/focus-kantkod) · [Релиз](https://github.com/grozeser/focus-kantkod/releases/tag/v1.0.0) |
| **АвтоСнаб** | ИИ-закупщик для ресторанов (хакатон, PWA) | Vanilla JS, Web Worker, Service Worker | 128/128 тестов, 24/24 (60/60), 1 318 аудит, 16/16 intent | [Код](https://github.com/grozeser/autosnab) · [Демо](https://grozeser.github.io/autosnab/) |
| **Отдел кадров** | Кадровый консалтинг и CRM | Node.js 24, встроенный SQLite, 0 зависимостей | Lighthouse 100/100/100 (P/A/BP), 5 демопрофилей, 320–1920 px | [Код](https://github.com/grozeser/otdel-kadrov) |
| **Калининград: очередь с ML** | Городская карта и маршрутизация обращений | FastAPI, PostGIS, React, MapLibre, MLflow | Macro-F1 0,831 (vs 0,611 правила), 0 уязвимостей audit | [Код](https://github.com/grozeser/kaliningrad-civic-queue) |
| **Школьная проходная** | Офлайн-очередь и идемпотентность | Rust, Tokio, SQLite, Java 21, Spring Modulith, OTel | 10 параллельных POST → 1×201 + 9×200, Jaeger trace | [Код](https://github.com/grozeser/school-gate-simulator) |
| **Городской реестр отчётов** | Импорт Excel, версии и поиск аномалий | Python 3.12, Django 5.2 LTS, PostgreSQL 17, scikit-learn | Isolation Forest Recall@14 0,818 (vs 0,545), CI pytest | [Код](https://github.com/grozeser/municipal-reports) |

## Витрина проектов

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/grozeser/shturman"><img src="https://raw.githubusercontent.com/grozeser/shturman/main/docs/screenshots/compare.png" alt="Штурман"></a><br>
<b>Штурман — AI-агент для путешествий</b><br>
Собирает поездку из одного запроса (транспорт, отель, трансфер), проверяет стыковки, объясняет выбор и пересобирает план при смене условий. Бронирование и оплата имитируются; командный проект с хакатона.<br>
<a href="https://github.com/grozeser/shturman">Репозиторий</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/grozeser/omega-hakaton"><img src="https://raw.githubusercontent.com/grozeser/omega-hakaton/main/docs/screenshots/client-dashboard.png" alt="Умный кредитный кабинет"></a><br>
<b>Умный кредитный кабинет предпринимателя</b><br>
Кредитный конвейер для малого бизнеса: подбор продукта по описанию задачи, автоматические проверки и скоринг, кабинет аналитика и управление сбоями. Командный проект с хакатона, банк вымышленный.<br>
<a href="https://github.com/grozeser/omega-hakaton">Репозиторий</a> · <a href="https://grozeser.github.io/omega-hakaton/">Живое демо</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/grozeser/focus-kantkod"><img src="https://raw.githubusercontent.com/grozeser/focus-kantkod/main/docs/focus-1.0-dashboard.jpg" alt="Фокус 1.0"></a><br>
<b>Фокус 1.0 — город под наблюдением ИИ</b><br>
Настольная система Windows (PySide6 + локальный Qwen3-VL + LoRA): анализирует кадры городских камер на подтопления, гололедицу и последствия шторма по 45 сценариям и маршрутизирует заявки.<br>
<a href="https://github.com/grozeser/focus-kantkod">Репозиторий</a> · <a href="https://github.com/grozeser/focus-kantkod/releases/tag/v1.0.0">Релиз v1.0.0</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/grozeser/autosnab"><img src="https://raw.githubusercontent.com/grozeser/autosnab/main/assets/desktop.png" alt="АвтоСнаб"></a><br>
<b>АвтоСнаб — ИИ-закупщик для ресторанов</b><br>
Разбирает заявки текстом или из CSV/XLSX, проверяет требования и замены, подбирает целые упаковки и считает оптимальную корзину в Web Worker. Полностью офлайн в браузере; 128/128 тестов, 24/24 на открытом наборе.<br>
<a href="https://github.com/grozeser/autosnab">Репозиторий</a> · <a href="https://grozeser.github.io/autosnab/">Живое демо</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/grozeser/otdel-kadrov"><img src="https://raw.githubusercontent.com/grozeser/otdel-kadrov/main/assets/hero-light.png" alt="Отдел кадров"></a><br>
<b>Отдел кадров — сервис кадрового консалтинга</b><br>
Полный цикл обращения на Node.js 24 и встроенном SQLite без зависимостей: подбор услуги, 5 демопрофилей, кабинет команды с приватными заметками, слоты консультаций и аналитика. Lighthouse 100/100/100.<br>
<a href="https://github.com/grozeser/otdel-kadrov">Репозиторий</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/grozeser/kaliningrad-civic-queue"><img src="https://raw.githubusercontent.com/grozeser/kaliningrad-civic-queue/main/preview.png" alt="Калининград ML"></a><br>
<b>Калининград — карта и очередь обращений с ML</b><br>
Рабочее место оператора с картой PostGIS/MapLibre и локальной ML-моделью (TF-IDF + LogReg в MLflow), которая подсказывает категорию и подразделение по тексту обращения.<br>
<a href="https://github.com/grozeser/kaliningrad-civic-queue">Репозиторий</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/grozeser/school-gate-simulator"><img src="https://raw.githubusercontent.com/grozeser/school-gate-simulator/main/journal.png" alt="Школьная проходная"></a><br>
<b>Школьная проходная</b><br>
Симулятор проходной на Rust/Tokio с офлайн-очередью SQLite, идемпотентным приёмом в Java 21 / Spring Modulith / PostgreSQL и трассировкой повторов в OpenTelemetry + Jaeger.<br>
<a href="https://github.com/grozeser/school-gate-simulator">Репозиторий</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/grozeser/municipal-reports"><img src="https://raw.githubusercontent.com/grozeser/municipal-reports/main/docs/registry.png" alt="Городской реестр отчётов"></a><br>
<b>Городской реестр отчётов</b><br>
Веб-приложение на Django 5.2 и PostgreSQL 17: импорт Excel-отчётов с указанием ошибочных ячеек, версионирование полных снимков, экспорт CSV и поиск аномалий (Isolation Forest).<br>
<a href="https://github.com/grozeser/municipal-reports">Репозиторий</a>
</td>
</tr>
</table>
