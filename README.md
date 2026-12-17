# Praktikatop — учебный сайт GA4 Lab (день 02, пара 01)

Учебный сайт из `starter/site` (комплект `day-02-kit.zip`) с настроенными событиями GA4 для пары 01.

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
├── work/day-02/pair-01/
│   ├── report-01.md           # шаблон отчёта (заполняется после проверки в GA4)
│   └── screens/               # скриншоты DebugView без личных данных
├── .vercelignore              # work/ и README.md не попадают в публичный деплой
└── README.md
```

Сайт лежит в корне репозитория, поэтому Vercel публикует его без настройки Root Directory. Папка `work/` остаётся в GitHub, но исключена из деплоя файлом `.vercelignore`.

## Важно: Measurement ID пока не установлен

Веб-потока GA4 ещё нет, поэтому в `<head>` файлов `index.html`, `about.html`, `contacts.html` стоит явный placeholder `G-XXXXXXXXXX` (по два вхождения в каждом файле). Перед проверкой его нужно заменить на реальный Measurement ID вида `G-…`:

1. Опубликуйте репозиторий на Vercel и получите Production URL.
2. В GA4 создайте ресурс и веб-поток с этим Production URL (Администратор → Потоки данных → Создать поток → Веб).
3. Скопируйте Measurement ID потока.
4. Замените `G-XXXXXXXXXX` на свой ID в трёх HTML-файлах (оба вхождения в каждом).
5. Закоммитьте и отправьте изменения — Vercel переопубликует сайт автоматически.

## Публикация на Vercel

1. Откройте <https://vercel.com/new> и импортируйте репозиторий `TR-Artem/Praktikatop`.
2. Framework Preset: `Other`. Root Directory: `./` (корень репозитория). Build Command и Output Directory оставьте пустыми.
3. Нажмите **Deploy** и дождитесь статуса **Ready / Production**.
4. Запишите Production URL — он понадобится для веб-потока GA4 и проверок.

## Что уже настроено в коде

- **Google Tag** в `<head>` всех трёх страниц (пока с placeholder `G-XXXXXXXXXX`).
- **`index.html`**: перед `<section class="cards">` добавлены ссылка на GitHub (`target="_blank" rel="noopener noreferrer"`), ссылка на скачивание `assets/analytics-guide.pdf` (`download`), кнопка `#program-cta` и скрытый блок `#program-preview`.
- **`contacts.html`**: форма заменена на `<form id="lead-form">` с полями `name` (`#visitor-name`, `required`) и `email` (`#visitor-email`, `required`), кнопкой отправки, `<p id="form-status" role="status"></p>` и учебным примечанием.
- **`js/script.js`**: `'use strict';`, обработчик `#program-cta` отправляет `cta_click` с `{ button_name: 'program', page_section: 'hero' }` и открывает `#program-preview`; обработчик `#lead-form` вызывает `event.preventDefault()`, отправляет `generate_lead` с `{ lead_source: 'contact_form' }` и выводит статус в `#form-status`. Имя и email в GA4 не передаются.

## Проверка в GA4 (после публикации и замены Measurement ID)

1. В GA4: Администратор → Потоки данных → ваш веб-поток → шестерёнка «Улучшенная статистика» (Enhanced Measurement). Убедитесь, что включены прокрутки, взаимодействия с формами, исходящие клики и скачивание файлов.
2. Подключите Production URL в Tag Assistant (<https://tagassistant.google.com/>) и откройте вкладку с параметром `gtm_debug`.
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

и откройте <http://localhost:8000/>. Для реальной проверки событий нужен опубликованный HTTPS-адрес из Vercel.
