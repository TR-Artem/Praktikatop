# Отчёт по практической работе: день 02, пара 01

**Тема:** журнал пяти действий и два события с параметрами (`cta_click`, `generate_lead`).

**Статус документа:** проверки выполнены на опубликованном сайте 17.12.2026; фактические события и параметры зафиксированы по перехваченным запросам `collect` и подтверждены GA4 Realtime API. Снимки экрана GA4 DebugView не получены по технической причине (вход в интерфейс GA4 заблокирован Google во встроенном браузере) — вместо них приложены снимки перехваченных запросов и сводка Realtime API; подробности в разделе «Скриншоты».

## Данные проверки

| Поле | Значение |
|---|---|
| Репозиторий | <https://github.com/TR-Artem/Praktikatop> |
| Production URL (GitHub Pages) | <https://tr-artem.github.io/Praktikatop/> |
| Ресурс GA4 | GA4 Lab Praktikatop (`properties/570821142`), аккаунт TR-klimov |
| Веб-поток GA4 | Praktikatop GitHub Pages (`dataStreams/16573794902`), URL `https://tr-artem.github.io/Praktikatop/` |
| Measurement ID веб-потока GA4 | `G-VTNBLM8ZGM` |
| Дата и время проверки | 17.12.2026, 23:33–23:38 MSK (20:33–20:38 UTC) |
| Браузер / устройство | Chromium 152 (встроенный браузер OpenCode), desktop, macOS; страна Russia (по данным GA4 Realtime) |
| Инструменты проверки | DevTools → Network (фильтр `collect`), скриншоты сайта, GA4 Data API Realtime (`runRealtimeReport`) |

## Настройки Enhanced Measurement

Заданы в GA4 (Администратор → Потоки данных → Praktikatop GitHub Pages → Enhanced Measurement), проверены через Admin API (`v1alpha` `enhancedMeasurementSettings`).

| Настройка | Состояние (вкл/выкл) | Примечание |
|---|---|---|
| Улучшенная статистика (Enhanced Measurement) | включено | `streamEnabled = true` (настроено через Admin API, проверено повторным GET) |
| Прокрутки (Scrolls) | включено | `scrollsEnabled = true`; фактически получено `scroll` с `percent_scrolled = 90` |
| Взаимодействия с формами (Form interactions) | включено | `formInteractionsEnabled = true`; получено `form_start`; `form_submit` не пришёл из-за `preventDefault()` |
| Исходящие клики / внешние ссылки (Outbound clicks) | включено | `outboundClicksEnabled = true`; получено `click` при переходе на GitHub |
| Скачивание файлов (File downloads) | включено | `fileDownloadsEnabled = true`; получено `file_download` при скачивании PDF |

> Дополнительно включены `pageChangesEnabled`, `siteSearchEnabled`, `videoEngagementEnabled`.

## Журнал проверки: пять действий

Проверки выполнены на опубликованном сайте <https://tr-artem.github.io/Praktikatop/>. Фактические события и параметры взяты из перехваченных запросов `google-analytics.com/g/collect` (параметры `en=…` и `ep.…`) и сверены с ответом GA4 Realtime API.

| Действие | Ожидаемое событие | Фактическое событие | Параметры |
|---|---|---|---|
| 1. Внешняя ссылка: на главной нажать «Открыть GitHub» один раз (открывается github.com в новой вкладке) | `click` (исходящий клик, Enhanced Measurement → внешние ссылки) | **`click`** — 17.12.2026, ~23:34 MSK. В новой вкладке открылся `https://github.com/`. В GA4 Realtime: `click` → 1 | `link_url = https://github.com/`, `link_domain = github.com`, `outbound = true`, `link_classes = ""`, `link_id = ""` |
| 2. Скачивание PDF: на главной нажать «Скачать материал» один раз (PDF открывается, не 404) | `file_download` (Enhanced Measurement → скачивание файлов) | **`file_download`** — 17.12.2026, ~23:34 MSK. Файл `analytics-guide.pdf` (824 байта) скачан успешно. В GA4 Realtime: `file_download` → 1 | `link_url = https://tr-artem.github.io/Praktikatop/assets/analytics-guide.pdf`, `link_text = Скачать материал`, `file_name = /Praktikatop/assets/analytics-guide.pdf`, `file_extension = pdf` |
| 3. Кнопка программы: на главной нажать «Посмотреть программу» один раз (под кнопкой появляется блок «Программа открыта»; в Network виден запрос с `en=cta_click`) | `cta_click` (собственное событие из `js/script.js`) | **`cta_click`** — 17.12.2026, ~23:35 MSK. Один клик → ровно один новый запрос `collect`; блок `#program-preview` стал видимым («Программа открыта»). В GA4 Realtime: `cta_click` → 1 (на момент контрольной проверки) | `button_name = program`, `page_section = hero` |
| 4. Отправка пустой формы: на Contacts нажать «Отправить заявку» с пустыми обязательными полями | `generate_lead` **не отправляется**: браузерная валидация `required` блокирует отправку. `form_start` возможен только после предшествующего взаимодействия с полем; `form_submit` не ожидается | **`generate_lead` не отправлен** — 17.12.2026, ~23:35 MSK. `form.checkValidity() = false`; сообщения браузера «Заполните это поле.» у обоих полей; новых запросов `collect` нет, `#form-status` пуст. В GA4 Realtime `generate_lead` → 0 на этот момент | Параметров `generate_lead` нет (событие не сформировано) |
| 5. Отправка заполненной формы: на Contacts ввести «Тест» и `student@example.com`, нажать «Отправить заявку» (под формой появляется текст «Учебная форма проверена. Данные не отправлены.»; в Network виден запрос с `en=generate_lead`) | `generate_lead` (собственное событие из `js/script.js`); при первом вводе в поле — `form_start`; `form_submit` может отсутствовать, так как обработчик вызывает `event.preventDefault()` | **`generate_lead`** — 17.12.2026, ~23:36 MSK; под формой появился текст «Учебная форма проверена. Данные не отправлены.». Перед ним при первом вводе в поле пришёл **`form_start`**. **`form_submit` отсутствует**, дублей `generate_lead` нет (1 отправка → 1 событие). В GA4 Realtime: `form_start` → 1, `generate_lead` → 1 | `generate_lead`: `lead_source = contact_form`.<br>`form_start`: `form_id = lead-form`, `form_destination = https://tr-artem.github.io/Praktikatop/contacts.html`, `form_length = 3`, `first_field_id = visitor-name`, `first_field_name = name`, `first_field_position = 1`.<br>Значения полей `name` и `email` в запросах `collect` отсутствуют |

### Дополнительно: проверка связи сайта с GA4 (раздел 1)

| Действие | Ожидаемое событие | Фактическое событие | Параметры |
|---|---|---|---|
| Открыть страницу About и прокрутить почти до конца | `scroll` (Enhanced Measurement → прокрутки) | **`scroll`** — 17.12.2026, ~23:49 MSK; перехвачен запрос `collect` с `scroll` (одно событие для просмотра) | `percent_scrolled = 90`; `dl = https://tr-artem.github.io/Praktikatop/about.html`; `dt = About — GA4 Lab` |
| Прокрутка страницы Contacts после отправки формы | `scroll` (Enhanced Measurement → прокрутки) | **`scroll`** — 17.12.2026, ~23:36 MSK. В GA4 Realtime: `scroll` → 1 | `percent_scrolled = 90`; `dl = https://tr-artem.github.io/Praktikatop/contacts.html` |
| Открытие страниц Home, Contacts и About | `page_view` | **`page_view`** — в GA4 Realtime на 23:38 MSK: 2 просмотра (Home и Contacts); дополнительно 17.12.2026 ~23:49 MSK перехвачен `page_view` для About | Home: `dl = https://tr-artem.github.io/Praktikatop/`, `dt = Home — GA4 Lab`. Contacts: `dl = https://tr-artem.github.io/Praktikatop/contacts.html`, `dt = Contacts — GA4 Lab`. About: `dl = https://tr-artem.github.io/Praktikatop/about.html`, `dt = About — GA4 Lab` |

### Сводка GA4 Realtime API (17.12.2026, 23:38 MSK)

| Событие | Количество |
|---|---|
| `page_view` | 2 |
| `click` | 1 |
| `file_download` | 1 |
| `cta_click` | 1 |
| `form_start` | 1 |
| `generate_lead` | 1 |
| `scroll` | 1 |
| `form_submit` | 0 (отсутствует) |
| Служебные: `session_start`, `first_visit`, `user_engagement` | по 1 |

Срез: `deviceCategory = desktop`, `country = Russia`.

## Скриншоты (папка `screens/`)

Все снимки сделаны без личных данных: в форме использованы только учебные значения «Тест» и `student@example.com`.

- [x] `screens/cta_click-collect.png` — перехваченный запрос `collect` с `en=cta_click`, `ep.button_name=program`, `ep.page_section=hero` (сформирован по фактическому сетевому запросу браузера).
- [x] `screens/generate_lead-collect.png` — перехваченный запрос `collect` с `en=generate_lead`, `ep.lead_source=contact_form`; подтверждено отсутствие имени и email в запросе.
- [x] `screens/cta_click-program-open.png` — главная страница после клика по «Посмотреть программу»: виден блок «Программа открыта».
- [x] `screens/generate_lead-form-status.png` — страница Contacts после учебной отправки: сообщение «Учебная форма проверена. Данные не отправлены.» и тестовые значения полей.
- [x] `screens/ga4-realtime-events.png` — сводка событий по фактическому ответу GA4 Data API Realtime.
- [ ] `screens/cta_click-debugview.png` — **не снят**: Google блокирует вход в интерфейс GA4 из встроенного браузера («Возможно, этот браузер или приложение небезопасны»), а события отправлены без debug-режима Tag Assistant, поэтому в DebugView не отображаются. Для снимка нужно повторить клик на сайте в обычном браузере с подключённым Tag Assistant и сохранить экран DebugView с параметрами `button_name = program`, `page_section = hero`.
- [ ] `screens/generate_lead-debugview.png` — **не снят** по той же причине; для снимка нужно повторить отправку учебной формы в обычном браузере с Tag Assistant и сохранить экран DebugView с `lead_source = contact_form`.

## Специальные параметры и ключевое событие (раздел 4)

| Настройка | Область | Параметр события | Статус |
|---|---|---|---|
| Button name | Event | `button_name` | зарегистрирован (`customDimensions/16573788361`, описание: «Название кнопки в событии cta_click») |
| Page section | Event | `page_section` | зарегистрирован (`customDimensions/16573836023`, описание: «Расположение кнопки на странице в событии cta_click») |
| `generate_lead` — ключевое событие (Key event) | — | — | отмечено (`keyEvents/16573792587`, способ подсчёта `ONCE_PER_EVENT`) |

Примечание: регистрация параметров и ключевого события подтверждена ответами Admin API. События `click`, `file_download`, `cta_click`, `form_start`, `generate_lead`, `scroll` и `page_view` подтверждены в GA4 Realtime; стандартные отчёты и разрезы Button name / Page section обновляются с задержкой (обычно до 24–48 часов) и на момент проверки ещё могли не отображаться.

## Ответы на контрольные вопросы раздела «Сдача»

### 1. Какие действия вы выполнили и на каких данных?

Сайт собран из шаблона `starter/site` (комплект `day-02-kit.zip`) и размещён в репозитории `TR-Artem/Praktikatop`: сайт лежит в корне, отчёт и скриншоты — в `work/day-02/pair-01`. В `<head>` файлов `index.html`, `about.html`, `contacts.html` установлен Google Tag с Measurement ID `G-VTNBLM8ZGM`; в GA4 создан ресурс «GA4 Lab Praktikatop» (`properties/570821142`) и веб-поток «Praktikatop GitHub Pages» с URL `https://tr-artem.github.io/Praktikatop/`. Сайт опубликован на GitHub Pages по адресу <https://tr-artem.github.io/Praktikatop/>.

В `index.html` перед секцией `.cards` добавлены ссылка «Открыть GitHub» (внешний переход, `target="_blank"`, `rel="noopener noreferrer"`), ссылка «Скачать материал» на `assets/analytics-guide.pdf` (`download`) и кнопка `#program-cta` со скрытым блоком `#program-preview`. В `contacts.html` форма заменена на `#lead-form` с обязательными полями `name` (`#visitor-name`) и `email` (`#visitor-email`), блоком `#form-status` и учебным примечанием. В `js/script.js` добавлены обработчики: клик по `#program-cta` открывает `#program-preview` и отправляет `cta_click` с параметрами `button_name: 'program'`, `page_section: 'hero'`; отправка `#lead-form` вызывает `event.preventDefault()`, отправляет `generate_lead` с `lead_source: 'contact_form'` и выводит сообщение в `#form-status`.

В GA4 через Admin API включена Enhanced Measurement (прокрутки, формы, внешние ссылки, скачивание файлов), зарегистрированы специальные параметры `Button name` (`button_name`) и `Page section` (`page_section`) области Event, событие `generate_lead` отмечено ключевым.

Проверки выполнены 17.12.2026 с 23:33 по 23:50 MSK на опубликованном сайте <https://tr-artem.github.io/Praktikatop/> в браузере Chromium 152 (desktop, macOS): прокрутка страниц About и Contacts, клик по внешней ссылке, скачивание PDF, клик по кнопке программы, отправка пустой и заполненной формы. Для отправки формы использованы только учебные значения: имя «Тест», email `student@example.com`; значения полей в события GA4 не передаются.

### 2. Что показали пять проверок и какие параметры пришли?

1. **Внешняя ссылка «Открыть GitHub»:** пришло событие `click` (исходящий клик) с параметрами `link_url = https://github.com/`, `link_domain = github.com`, `outbound = true`; переход открылся в новой вкладке.
2. **Скачивание PDF «Скачать материал»:** пришло событие `file_download` с параметрами `file_name = /Praktikatop/assets/analytics-guide.pdf`, `file_extension = pdf`, `link_url = https://tr-artem.github.io/Praktikatop/assets/analytics-guide.pdf`, `link_text = Скачать материал`; PDF успешно скачался.
3. **Кнопка «Посмотреть программу»:** при одном клике пришло ровно одно событие `cta_click` с параметрами `button_name = program`, `page_section = hero`; блок «Программа открыта» стал видимым.
4. **Пустая форма:** браузер заблокировал отправку (`form.checkValidity() = false`, сообщения «Заполните это поле.» у обоих полей); `generate_lead` не отправился, новых событий `collect` не появилось.
5. **Заполненная форма:** при первом вводе в поле пришло `form_start` (`form_id = lead-form`, `first_field_id = visitor-name`, `first_field_name = name`, `form_length = 3`); после нажатия «Отправить заявку» пришло одно `generate_lead` с `lead_source = contact_form` и появилось сообщение «Учебная форма проверена. Данные не отправлены.». Автоматическое `form_submit` не пришло (обработчик вызывает `event.preventDefault()`), дублей `generate_lead` нет, значения имени и email в запросах отсутствуют. Дополнительно зафиксированы `scroll` с `percent_scrolled = 90` (на Contacts и на About) и `page_view` (Home, Contacts, About).

Итог: все пять действий и дополнительная прокрутка подтверждены перехваченными запросами `collect` и ответом GA4 Realtime API (`click` — 1, `file_download` — 1, `cta_click` — 1, `form_start` — 1, `generate_lead` — 1, `scroll` — 1, `page_view` — 2, `form_submit` — 0). Снимки экрана DebugView не сняты из-за блокировки входа в интерфейс GA4; вместо них приложены снимки перехваченных запросов и сводка Realtime API.

### 3. Что подтверждают ваши файлы и что осталось проверить?

**Что подтверждают файлы:**

- `index.html`: Google Tag в `<head>`; внешняя ссылка на GitHub с `target="_blank"` и `rel="noopener noreferrer"`; ссылка на `assets/analytics-guide.pdf` с атрибутом `download`; кнопка `#program-cta` и скрытый блок `#program-preview`; единственное подключение `js/script.js` с `defer`.
- `about.html`: Google Tag в `<head>`; единственное подключение `js/script.js` с `defer`.
- `assets/analytics-guide.pdf`: файл присутствует в репозитории и отдаётся как `application/pdf`.
- `contacts.html`: Google Tag в `<head>`; одна форма `#lead-form` с полями `name` (`#visitor-name`, `required`) и `email` (`#visitor-email`, `required`), кнопкой `type="submit"`, блоком `#form-status` и учебным примечанием; старой формы `#contact-form` нет.
- `js/script.js`: `'use strict';`; один обработчик `submit` для `#lead-form` с `event.preventDefault()`, вызовом `gtag('event', 'generate_lead', { lead_source: 'contact_form' })` и выводом статуса; один обработчик `click` для `#program-cta`, который открывает `#program-preview` и вызывает `gtag('event', 'cta_click', { button_name: 'program', page_section: 'hero' })`; имя и email в вызовы `gtag` не передаются.
- `_config.yml`: папка `work/` и `README.md` исключены из публикации GitHub Pages, но остаются в GitHub.
- `work/day-02/pair-01/screens/`: пять подтверждающих снимков (запросы `collect` для `cta_click` и `generate_lead`, состояние сайта после действий, сводка Realtime API).

**Что осталось сделать:**

- снять два скриншота GA4 DebugView (`cta_click-debugview.png` и `generate_lead-debugview.png`) в обычном браузере с подключённым Tag Assistant: события проверки отправлены без debug-режима, поэтому в DebugView не отображаются;
- после обработки данных в GA4 (обычно до 24–48 часов) проверить отчёт «События», разрезы Button name / Page section и отметку `generate_lead` как ключевого события в Администратор → Просмотр данных → События.

### Где остановилась проверка (если событие не пришло)

Проверка не остановилась: все пять действий и прокрутка привели к ожидаемым событиям, перехваченным в Network и подтверждённым в GA4 Realtime API. Единственное ограничение — вход в веб-интерфейс GA4 DebugView из встроенного браузера заблокирован Google («Возможно, этот браузер или приложение небезопасны»), поэтому скриншоты DebugView не сняты; приложенные снимки `*-collect.png` и `ga4-realtime-events.png` подтверждают отправку и получение событий с параметрами.
