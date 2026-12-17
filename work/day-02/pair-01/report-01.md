# Отчёт по практической работе: день 02, пара 01

**Тема:** журнал пяти действий и два события с параметрами (`cta_click`, `generate_lead`).

**Статус документа:** шаблон. Настройки GA4 и код готовы; фактические события, параметры, время проверки и скриншоты заполняются после выполнения проверок на опубликованном сайте.

## Данные проверки

| Поле | Значение |
|---|---|
| Репозиторий | <https://github.com/TR-Artem/Praktikatop> |
| Production URL (GitHub Pages) | <https://tr-artem.github.io/Praktikatop/> |
| Ресурс GA4 | GA4 Lab Praktikatop (`properties/570821142`), аккаунт TR-klimov |
| Веб-поток GA4 | Praktikatop GitHub Pages (`dataStreams/16573794902`), URL `https://tr-artem.github.io/Praktikatop/` |
| Measurement ID веб-потока GA4 | `G-VTNBLM8ZGM` |
| Дата и время проверки | `[указать]` |
| Браузер / устройство | `[указать]` |
| Инструменты проверки | Tag Assistant, GA4 DebugView, Reports → Realtime, DevTools → Network (фильтр `collect`) |

## Настройки Enhanced Measurement

Заполняется в GA4: Администратор → Потоки данных → веб-поток → шестерёнка рядом с «Улучшенной статистикой».

| Настройка | Состояние (вкл/выкл) | Примечание |
|---|---|---|
| Улучшенная статистика (Enhanced Measurement) | включено | `streamEnabled = true` (настроено через Admin API, проверено повторным GET) |
| Прокрутки (Scrolls) | включено | для проверки `scroll` на длинной странице About |
| Взаимодействия с формами (Form interactions) | включено | нужны `form_start`; `form_submit` может не приходить из-за `preventDefault()` |
| Исходящие клики / внешние ссылки (Outbound clicks) | включено | нужны для `click` при переходе на GitHub |
| Скачивание файлов (File downloads) | включено | нужно для `file_download` при скачивании PDF |

> Дополнительно включены `pageChangesEnabled`, `siteSearchEnabled`, `videoEngagementEnabled`. Настройки заданы в GA4 (Администратор → Потоки данных → Praktikatop GitHub Pages → Enhanced Measurement).

## Журнал проверки: пять действий

Проверки выполняются на опубликованной Production-версии сайта в отладочной вкладке Tag Assistant. Для каждой строки в колонку «Фактическое событие» вписывается то, что реально пришло в DebugView / Realtime, а в колонку «Параметры» — фактические значения из DebugView.

| Действие | Ожидаемое событие | Фактическое событие | Параметры |
|---|---|---|---|
| 1. Внешняя ссылка: на главной нажать «Открыть GitHub» один раз (открывается github.com в новой вкладке) | `click` (исходящий клик, Enhanced Measurement → внешние ссылки) | `[заполнить: событие и время; если события нет — где остановилась проверка]` | Ожидаемые: `link_url = https://github.com/`, `link_domain = github.com`, `outbound = true`.<br>Фактические: `[заполнить]` |
| 2. Скачивание PDF: на главной нажать «Скачать материал» один раз (PDF открывается, не 404) | `file_download` (Enhanced Measurement → скачивание файлов) | `[заполнить: событие и время]` | Ожидаемые: `file_name` содержит `analytics-guide.pdf`, `link_url` содержит `/assets/analytics-guide.pdf`, `file_extension = pdf`.<br>Фактические: `[заполнить]` |
| 3. Кнопка программы: на главной нажать «Посмотреть программу» один раз (под кнопкой появляется блок «Программа открыта»; в Network виден запрос с `en=cta_click`) | `cta_click` (собственное событие из `js/script.js`) | `[заполнить: событие и время; при повторе должна добавиться ровно одна запись]` | Ожидаемые: `button_name = program`, `page_section = hero`.<br>Фактические: `[заполнить]` |
| 4. Отправка пустой формы: на Contacts нажать «Отправить заявку» с пустыми обязательными полями | `generate_lead` **не отправляется**: браузерная валидация `required` блокирует отправку. `form_start` возможен только после предшествующего взаимодействия с полем; `form_submit` не ожидается | `[заполнить: сообщение браузера и какие события появились/не появились]` | Ожидаемые: параметров `generate_lead` нет.<br>Фактические: `[заполнить]` |
| 5. Отправка заполненной формы: на Contacts ввести «Тест» и `student@example.com`, нажать «Отправить заявку» (под формой появляется текст «Учебная форма проверена. Данные не отправлены.»; в Network виден запрос с `en=generate_lead`) | `generate_lead` (собственное событие из `js/script.js`); при первом вводе в поле — `form_start`; `form_submit` может отсутствовать, так как обработчик вызывает `event.preventDefault()` | `[заполнить: событие и время; проверить, что нет дублей generate_lead и нет form_submit]` | Ожидаемые: `lead_source = contact_form`. Значения полей `name` и `email` в событие не попадают.<br>Фактические: `[заполнить]` |

### Дополнительно: проверка связи сайта с GA4 (раздел 1)

| Действие | Ожидаемое событие | Фактическое событие | Параметры |
|---|---|---|---|
| Открыть длинную страницу About и прокрутить почти до конца | `scroll` (Enhanced Measurement → прокрутки) | `[заполнить]` | Ожидаемые: `percent_scrolled = 90`.<br>Фактические: `[заполнить]` |
| Открыть любую страницу сайта | `page_view` | `[заполнить]` | Ожидаемые: `page_location` содержит адрес опубликованной страницы.<br>Фактические: `[заполнить]` |

## Скриншоты (папка `screens/`)

Снимки должны быть без личных данных. После проверки положите файлы в `work/day-02/pair-01/screens/` и отметьте пункты.

- [ ] `screens/cta_click-debugview.png` — DebugView с раскрытым событием `cta_click`, видны `button_name = program` и `page_section = hero`.
- [ ] `screens/generate_lead-debugview.png` — DebugView с раскрытым событием `generate_lead`, виден `lead_source = contact_form`; имени и email из формы в параметрах нет.
- [ ] `screens/realtime-events.png` — (по желанию) Realtime / DebugView с событиями проверки (`page_view`, `scroll`, `click`, `file_download`, `form_start`, `cta_click`, `generate_lead`).
- [ ] `screens/github-pages.png` — (по желанию) GitHub Actions / Settings → Pages с успешной публикацией сайта.

## Специальные параметры и ключевое событие (раздел 4)

| Настройка | Область | Параметр события | Статус |
|---|---|---|---|
| Button name | Event | `button_name` | зарегистрирован (`customDimensions/16573788361`, описание: «Название кнопки в событии cta_click») |
| Page section | Event | `page_section` | зарегистрирован (`customDimensions/16573836023`, описание: «Расположение кнопки на странице в событии cta_click») |
| `generate_lead` — ключевое событие (Key event) | — | — | отмечено (`keyEvents/16573792587`, способ подсчёта `ONCE_PER_EVENT`) |

Примечание: `[указать, где видны события — DebugView, Realtime, отчёт «События»; что ещё обрабатывается]`.

## Ответы на контрольные вопросы раздела «Сдача»

### 1. Какие действия вы выполнили и на каких данных?

> Черновик ответа — конкретные значения в квадратных скобках заполняются после проверки.

Сайт собран из шаблона `starter/site` (комплект `day-02-kit.zip`) и размещён в репозитории `TR-Artem/Praktikatop`: сайт лежит в корне, отчёт и скриншоты — в `work/day-02/pair-01`. В `<head>` файлов `index.html`, `about.html`, `contacts.html` установлен Google Tag с Measurement ID `G-VTNBLM8ZGM` (ресурс GA4 «GA4 Lab Praktikatop», веб-поток «Praktikatop GitHub Pages»); сайт опубликован на GitHub Pages по адресу <https://tr-artem.github.io/Praktikatop/>.

В `index.html` перед секцией `.cards` добавлены ссылка «Открыть GitHub» (внешний переход), ссылка «Скачать материал» на `assets/analytics-guide.pdf` и кнопка `#program-cta` со скрытым блоком `#program-preview`. В `contacts.html` форма заменена на `#lead-form` с обязательными полями `name` и `email`, блоком `#form-status` и учебным примечанием. В `js/script.js` добавлены обработчики: клик по `#program-cta` отправляет `cta_click` с параметрами `button_name: 'program'`, `page_section: 'hero'`; отправка `#lead-form` вызывает `event.preventDefault()`, отправляет `generate_lead` с `lead_source: 'contact_form'` и выводит сообщение в `#form-status`.

Проверки выполнены `[дата и время]` в браузере `[браузер/устройство]` на опубликованном сайте через Tag Assistant, GA4 DebugView и Realtime. Использованы только учебные данные: имя «Тест», email `student@example.com`; реальные персональные данные не вводились.

### 2. Что показали пять проверок и какие параметры пришли?

> Черновик ответа — заполняется по фактическим результатам из журнала и скриншотов.

1. **Внешняя ссылка «Открыть GitHub»:** `[событие и параметры из DebugView; если события нет — что видно в Network и на каком шаге остановилась проверка]`.
2. **Скачивание PDF «Скачать материал»:** `[событие и параметры; PDF открылся / не открылся]`.
3. **Кнопка «Посмотреть программу»:** `[событие и параметры; блок программы открылся; сколько записей добавилось при одном клике]`.
4. **Пустая форма:** `[сообщение браузера; пришёл ли generate_lead (ожидается: нет); какие события формы появились]`.
5. **Заполненная форма:** `[событие и параметры; появилось ли сообщение под формой; пришёл ли form_submit (ожидается: нет); нет ли дублей generate_lead; не попали ли имя и email в параметры]`.

Итог: `[какие события и параметры подтверждены в DebugView/Realtime, что не подтвердилось и почему]`.

### 3. Что подтверждают ваши файлы и что осталось проверить?

**Что подтверждают файлы:**

- `index.html`: Google Tag в `<head>`; внешняя ссылка на GitHub с `target="_blank"` и `rel="noopener noreferrer"`; ссылка на `assets/analytics-guide.pdf` с атрибутом `download`; кнопка `#program-cta` и скрытый блок `#program-preview`; единственное подключение `js/script.js` с `defer`.
- `assets/analytics-guide.pdf`: файл присутствует в репозитории и открывается как PDF.
- `contacts.html`: Google Tag в `<head>`; одна форма `#lead-form` с полями `name` (`#visitor-name`, `required`) и `email` (`#visitor-email`, `required`), кнопкой `type="submit"`, блоком `#form-status` и учебным примечанием; старой формы `#contact-form` нет.
- `js/script.js`: `'use strict';`; один обработчик `submit` для `#lead-form` с `event.preventDefault()`, вызовом `gtag('event', 'generate_lead', { lead_source: 'contact_form' })` и выводом статуса; один обработчик `click` для `#program-cta`, который открывает `#program-preview` и вызывает `gtag('event', 'cta_click', { button_name: 'program', page_section: 'hero' })`; имя и email в вызовы `gtag` не передаются.
- `_config.yml`: папка `work/` и `README.md` исключены из публикации GitHub Pages, но остаются в GitHub.

**Что осталось проверить (на момент составления шаблона):**

- выполнить пять действий на опубликованном сайте (<https://tr-artem.github.io/Praktikatop/>) и заполнить фактическую часть журнала (события, параметры, время проверки);
- сохранить скриншоты параметров `cta_click` и `generate_lead` в `screens/`;
- проверить, что для одной отправки формы приходит ровно одно `generate_lead`, а `form_submit` не дублирует его;
- проверить, что значения `button_name = program`, `page_section = hero` и `lead_source = contact_form` дошли в DebugView / Realtime и не содержат имени и email;
- дождаться обновления стандартных отчётов GA4 и при необходимости проверить разрезы Button name / Page section в свободном исследовании.

### Где остановилась проверка (если событие не пришло)

`[заполнить, если применимо: шаг, действие, что видно в DebugView, Realtime, Network (collect), консоли браузера; что уже подтверждено]`
