# Praktikatop — учебный сайт GA4 Lab (день 02, пара 01)

Учебный сайт из `starter/site` (комплект `day-02-kit.zip`) с настроенными событиями GA4 для пары 01. Опубликован на GitHub Pages: <https://tr-artem.github.io/Praktikatop/>.

## Структура репозитория

```
.
├── index.html                 # главная: Google Tag, внешняя ссылка, PDF, кнопка программы
├── about.html                 # About: Google Tag
├── contacts.html              # Contacts: Google Tag, учебная форма #lead-form
├── assets/
│   └── analytics-guide.pdf    # материал для скачивания
├── css/style.css
├── js/script.js               # обработчики cta_click и generate_lead
├── _config.yml                # GitHub Pages (Jekyll): исключает work/ и README.md из публикации
├── work/day-02/pair-01/
│   ├── report-01.md           # шаблон отчёта (заполняется после проверки в GA4)
│   └── screens/               # скриншоты DebugView без личных данных
└── README.md
```

Сайт лежит в корне репозитория и публикуется GitHub Pages из ветки `main` (Settings → Pages → Deploy from a branch: `main`, `/ (root)`). Папка `work/` и `README.md` остаются в GitHub, но исключены из публикации списком `exclude` в `_config.yml`.

## Подключённый GA4

- Аккаунт GA4: `TR-klimov` (`accounts/295751073`)
- Ресурс: «GA4 Lab Praktikatop» (`properties/570821142`), часовой пояс `Europe/Moscow`, валюта `RUB`
- Веб-поток: «Praktikatop GitHub Pages» (`properties/570821142/dataStreams/16573794902`), URL `https://tr-artem.github.io/Praktikatop/`
- Measurement ID: `G-VTNBLM8ZGM` — установлен в `<head>` файлов `index.html`, `about.html`, `contacts.html` (по два вхождения в каждом)
- Enhanced Measurement: включена (`streamEnabled`: прокрутки, внешние клики, скачивание файлов, взаимодействия с формами, изменения страницы, поиск по сайту, видео)
- Специальные параметры уровня события: `Button name` → `button_name`, `Page section` → `page_section`
- Ключевое событие: `generate_lead` (способ подсчёта `ONCE_PER_EVENT`)

Каждый push в `main` автоматически обновляет опубликованный сайт на GitHub Pages.

## Публикация на GitHub Pages

Публикация уже включена: Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, folder: **/ (root)**. Каждый push в `main` запускает сборку в GitHub Actions (workflow «pages build and deployment»); через некоторое время изменения появляются на <https://tr-artem.github.io/Praktikatop/>.

Если нужно включить Pages заново в другом репозитории:

```sh
printf '{"source":{"branch":"main","path":"/"}}' | gh api -X POST repos/TR-Artem/Praktikatop/pages --input -
```

## Что уже настроено в коде

- **Google Tag** в `<head>` всех трёх страниц с Measurement ID `G-VTNBLM8ZGM`.
- **`index.html`**: перед `<section class="cards">` добавлены ссылка на GitHub (`target="_blank" rel="noopener noreferrer"`), ссылка на скачивание `assets/analytics-guide.pdf` (`download`), кнопка `#program-cta` и скрытый блок `#program-preview`.
- **`contacts.html`** (пара 2): форма `<form id="lead-form">` отправляет POST в Apps Script Web App (`action="https://script.google.com/macros/s/…/exec"`, `target="submission-frame"`), поля `name`, `email`, `direction`, скрытые `request_id` и UTM-поля, кнопки «Отправить заявку» и «Новая заявка», `<p id="form-status">`, скрытый iframe `submission-frame`.
- **`js/script.js`** (пара 2): `'use strict';`, обработчик `#program-cta` отправляет `cta_click` с `{ button_name: 'program', page_section: 'hero' }`; блок `lead-form.js` читает UTM из URL (или `direct`/`none`/`not_set`), генерирует `request_id`, отправляет `generate_lead` с `{ lead_source: 'contact_form' }`, показывает статус с `request_id` и сбрасывает ID по кнопке «Новая заявка». Имя и email в GA4 не передаются.

## Пара 2: Google Таблицы и очистка

- **Реестр заявок:** [GA4 Analytics Lab — Leads](https://docs.google.com/spreadsheets/d/13mg-iFjGpZvMH86-jEHm08Hud6CFeOSYV0b-PGK10ZA/edit), лист `leads` (9 столбцов, закреплённая строка, формат даты/времени, выпадающий список статусов, условное форматирование неполных строк и дублей).
- **Приёмник:** Apps Script-проект «Приём заявок GA4», `Code.gs` развёрнут как Web App (версия 2, доступ `ANYONE_ANONYMOUS`), URL `/exec` зашит в `contacts.html`.
- **Очистка:** [leads_cleaning](https://docs.google.com/spreadsheets/d/1RnMfCteYtEEFPceBWhIioRxHM-DJKvE48DH9Knwwtlo/edit) — листы `source` (v2, 8 заявок), `leads_clean` (8 формул `ARRAYFORMULA`), `check` (`структура source: OK`).
- **Результат:** `work/day-02/pair-02/leads_clean.csv` (9 заголовков, 8 строк), отчёт `work/day-02/pair-02/report-02.md`, скриншоты в `work/day-02/pair-02/screens/`.

## Пара 3: страница материала и метки

- `guide.html` (Google Tag `G-VTNBLM8ZGM`, ссылка `#lead-link`, `guide.js` с `defer`) и `guide.js`: переносят четыре UTM-метки (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`) из адреса материала в ссылку на `contacts.html` и отправляют `cta_click` с `button_name: 'guide_to_form'`, `page_section: 'backend_guide'`.
- Проверочная ссылка: `https://tr-artem.github.io/Praktikatop/guide.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01`.
- Материалы для Instagram/ManyChat: `work/day-02/pair-03/backend-guide.png`, `work/day-02/pair-03/messages.md`.
- Отчёт: `work/day-02/pair-03/report-03.md`; скриншоты: `work/day-02/pair-03/screens/`. Часть Instagram/ManyChat требует выполнения в учебных аккаунтах.

## Пара 4: сверка показателей

- Исходные данные: `work/day-02/pair-04/example.csv` (учебный CSV, период 2026-12-01..2026-12-07).
- Условия: `work/day-02/pair-04/analysis-template.md`.
- Сверка: `work/day-02/pair-04/reconciliation.csv` (instagram / backend_guide: 120 сеансов, 11 событий, 9 уникальных заявок, 6 обработанных, `match_status = match`).
- Сводная таблица с фильтром `source = instagram` выполнена в Google Таблицах (замена DataLens): [Сводка заявок — пара 04](https://docs.google.com/spreadsheets/d/1M9okQTcB93L2Wztfo4y0-2f5U5y5jwnyMfwNoAPZfQU/edit).
- Отчёт: `work/day-02/pair-04/report-04.md`; снимок: `work/day-02/pair-04/screens/pivot-filter-instagram.png`.

## Проверка в GA4

1. В GA4: Администратор → Потоки данных → ваш веб-поток → шестерёнка «Улучшенная статистика» (Enhanced Measurement). Убедитесь, что включены прокрутки, взаимодействия с формами, исходящие клики и скачивание файлов.
2. Подключите Production URL <https://tr-artem.github.io/Praktikatop/> в Tag Assistant (<https://tagassistant.google.com/>) и откройте вкладку с параметром `gtm_debug`.
3. В GA4 откройте Администратор → Просмотр данных → DebugView и выберите своё устройство.
4. Выполните пять действий на опубликованном сайте и заполните журнал в `work/day-02/pair-01/report-01.md`:
   - клик по внешней ссылке «Открыть GitHub» → ожидается `click` (исходящий клик);
   - клик по «Скачать материал» → ожидается `file_download`;
   - клик по «Посмотреть программу» → ожидается `cta_click` с `button_name=program`, `page_section=hero`;
   - отправка пустой формы → `generate_lead` не отправляется, браузер блокирует отправку;
   - отправка заполненной формы («Тест», `student@example.com`) → ожидается `generate_lead` с `lead_source=contact_form`, `form_submit` может отсутствовать из-за `preventDefault()`.
5. Сохраните в `work/day-02/pair-01/screens/` скриншоты DebugView с раскрытыми параметрами `cta_click` и `generate_lead` (без личных данных).
6. Дополнительно по методичке: зарегистрируйте специальные параметры `button_name` (Button name, Event) и `page_section` (Page section, Event), отметьте `generate_lead` как ключевое событие. Результат также зафиксируйте в отчёте.

## Локальный просмотр

```sh
python3 -m http.server 8000
```

и откройте <http://localhost:8000/>. Для реальной проверки событий нужен опубликованный HTTPS-адрес GitHub Pages.
