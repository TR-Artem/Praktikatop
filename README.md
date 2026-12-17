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

## Важно: Measurement ID пока не установлен

Веб-потока GA4 ещё нет, поэтому в `<head>` файлов `index.html`, `about.html`, `contacts.html` стоит явный placeholder `G-XXXXXXXXXX` (по два вхождения в каждом файле). Перед проверкой его нужно заменить на реальный Measurement ID вида `G-…`:

1. Создайте веб-поток GA4 с Production URL <https://tr-artem.github.io/Praktikatop/>.
2. Скопируйте Measurement ID потока.
3. Замените `G-XXXXXXXXXX` на свой ID в трёх HTML-файлах (оба вхождения в каждом).
4. Закоммитьте и отправьте изменения в `main` — GitHub Pages переопубликует сайт автоматически.

## Публикация на GitHub Pages

Публикация уже включена: Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, folder: **/ (root)**. Каждый push в `main` запускает сборку в GitHub Actions (workflow «pages build and deployment»); через некоторое время изменения появляются на <https://tr-artem.github.io/Praktikatop/>.

Если нужно включить Pages заново в другом репозитории:

```sh
printf '{"source":{"branch":"main","path":"/"}}' | gh api -X POST repos/TR-Artem/Praktikatop/pages --input -
```

## Что уже настроено в коде

- **Google Tag** в `<head>` всех трёх страниц (пока с placeholder `G-XXXXXXXXXX`).
- **`index.html`**: перед `<section class="cards">` добавлены ссылка на GitHub (`target="_blank" rel="noopener noreferrer"`), ссылка на скачивание `assets/analytics-guide.pdf` (`download`), кнопка `#program-cta` и скрытый блок `#program-preview`.
- **`contacts.html`**: форма заменена на `<form id="lead-form">` с полями `name` (`#visitor-name`, `required`) и `email` (`#visitor-email`, `required`), кнопкой отправки, `<p id="form-status" role="status"></p>` и учебным примечанием.
- **`js/script.js`**: `'use strict';`, обработчик `#program-cta` отправляет `cta_click` с `{ button_name: 'program', page_section: 'hero' }` и открывает `#program-preview`; обработчик `#lead-form` вызывает `event.preventDefault()`, отправляет `generate_lead` с `{ lead_source: 'contact_form' }` и выводит статус в `#form-status`. Имя и email в GA4 не передаются.

## Проверка в GA4 (после замены Measurement ID)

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
