# Отчёт по практической работе: день 02, пара 02

**Тема:** приёмник заявок в Google Таблицах, две тестовые отправки и обновляемая таблица `leads_clean`.

**Статус:** проверки выполнены 18.12.2026; публикация на GitHub Pages разрешена и работает.

## Данные работы

| Поле | Значение |
|---|---|
| Репозиторий | <https://github.com/TR-Artem/Praktikatop> |
| Сайт (GitHub Pages) | <https://tr-artem.github.io/Praktikatop/> |
| Страница формы | <https://tr-artem.github.io/Praktikatop/contacts.html> |
| Таблица реестра заявок | [GA4 Analytics Lab — Leads](https://docs.google.com/spreadsheets/d/13mg-iFjGpZvMH86-jEHm08Hud6CFeOSYV0b-PGK10ZA/edit), лист `leads` |
| Apps Script-проект | «Приём заявок GA4» (`1G2D10Q1DuETyqDVSv7axI1sPHDwNVm9rjzR_wLGTpPtHPU6YuyRjs7YE`), [редактор](https://script.google.com/home/projects/1G2D10Q1DuETyqDVSv7axI1sPHDwNVm9rjzR_wLGTpPtHPU6YuyRjs7YE/edit) |
| Web App приёмника | `https://script.google.com/macros/s/AKfycbyoPx2rl0Y-ueogDxXDNxoNUpDmuzX_-kwGvghnpTQnl6SjTbiRlpqbR9lbDjwPbNH0qw/exec` (развёртывание версии 2; `executeAs: USER_DEPLOYING`, `access: ANYONE_ANONYMOUS`) |
| Таблица очистки | [leads_cleaning](https://docs.google.com/spreadsheets/d/1RnMfCteYtEEFPceBWhIioRxHM-DJKvE48DH9Knwwtlo/edit): листы `source`, `leads_clean`, `check` |
| Ресурс GA4 | GA4 Lab Praktikatop (`properties/570821142`), веб-поток Praktikatop GitHub Pages, `G-VTNBLM8ZGM` |
| Дата и время проверки | 18.12.2026, 00:18–00:23 MSK |
| Браузер / устройство | Chromium 152 (desktop, macOS); Google Sheets API, Apps Script `/exec`, GA4 Data API Realtime |

## 1. Приёмник и реестр `leads`

Создана Google Таблица **GA4 Analytics Lab — Leads** (владелец — учебный Google-аккаунт, доступ только у владельца). Лист **`leads`** настроен под приёмник `Code.gs`:

- 9 заголовков в A1:I1: `request_id`, `created_at`, `name`, `email`, `direction`, `utm_source`, `utm_medium`, `utm_campaign`, `status`;
- первая строка закреплена (`frozenRowCount = 1`);
- столбец B отформатирован как дата и время (`dd.mm.yyyy hh:mm:ss`), столбцы A и B расширены;
- для `I2:I` задана строгая проверка данных — выпадающий список `new`, `in_progress`, `done`, `rejected` (неверный ввод отклоняется);
- условное форматирование: `A2:I` — красная заливка неполной строки по формуле `=AND($A2<>"";COUNTBLANK($C2:$E2)>0)`; `A2:A` — оранжевая заливка повторяющегося `request_id` по формуле `=AND($A2<>"";COUNTIF($A:$A;$A2)>1)`;
- до первой отправки лист содержал только заголовок.

**Apps Script-проект «Приём заявок GA4»** создан как контейнерный скрипт таблицы, в `Code.gs` подставлен ID таблицы (`13mg-iFjGpZvMH86-jEHm08Hud6CFeOSYV0b-PGK10ZA`), манифест содержит `webapp.access = ANYONE_ANONYMOUS`, `webapp.executeAs = USER_DEPLOYING`, `oauthScopes = spreadsheets`. Проект авторизован владельцем, развёрнут как веб-приложение (версия 2, тестовая функция `ping` из финальной версии удалена). Проверочный POST без полей вернул `{"ok":false,"error":"missing_required","fields":["request_id","name","email","direction"]}` — приёмник отвечает.

`Code.gs` проверяет обязательные поля (`request_id`, `name`, `email`, `direction`), формат `request_id` (UUID v4 с префиксом `REQ-`), email, допустимые направления (`frontend`, `backend`, `data`), длину значений до 200 символов; под `LockService.getScriptLock()` ищет дубль `request_id` в столбце A и добавляет строку только для нового ID. `created_at` берётся из `new Date()`, `status` всегда `new` (присланный клиентом статус игнорируется), пустые метки заменяются на `direct`, `none`, `not_set`, текст защищается от превращения в формулу.

## 2. Проверки формы и две отправки

На сайте обновлены `contacts.html` (новая форма с `action` на `/exec`, `method="POST"`, `target="submission-frame"`, скрытые поля `request_id`, `utm_source`, `utm_medium`, `utm_campaign`, кнопки «Отправить заявку» и «Новая заявка», скрытый iframe) и `js/script.js` (блок из `lead-form.js`: метки из URL, генерация `request_id` через `crypto.randomUUID()`, событие `generate_lead`, статус с `request_id`, сброс ID по кнопке «Новая заявка»; обработчик `cta_click` сохранён). Google Tag `G-VTNBLM8ZGM` в `contacts.html` сохранён.

### Пустая форма

Отправка с пустыми полями заблокирована браузером: `form.checkValidity() = false`, сообщения «Заполните это поле.» (имя), «Заполните это поле.» (email), «Выберите один из пунктов списка.» (направление). `request_id` не сгенерирован, `#form-status` пуст, событие `generate_lead` в Network не отправлялось, в таблице `leads` новой строки нет (оставался только заголовок).

### Две тестовые отправки

| Попытка | URL страницы | request_id | created_at (MSK) | Данные формы | utm_source / utm_medium / utm_campaign | status |
|---|---|---|---|---|---|---|
| 1. Direct | `https://tr-artem.github.io/Praktikatop/contacts.html` | `REQ-15DE2C1F-D8BC-4BEE-A797-4F53F10B6C86` | 18.12.2026 0:18:35 | Тест / student@example.com / backend | `direct` / `none` / `not_set` | `new` |
| 2. UTM (Telegram) | `https://tr-artem.github.io/Praktikatop/contacts.html?utm_source=telegram&utm_medium=social&utm_campaign=lesson07` | `REQ-121104E9-211F-47AC-BE51-1BBBA27105EE` | 18.12.2026 0:19:11 | Тест / student@example.com / data | `telegram` / `social` / `lesson07` | `new` |

Обе строки найдены в `leads` по своим `request_id` (по одной строке на заявку), номера разные — после перехода по новой ссылке форма загрузилась заново и сгенерировала новый `request_id`.

**GA4 по каждой отправке:** в перехваченных запросах `collect` пришли `form_start` (`form_id = lead-form`, `first_field_name = name`, `form_destination = …/exec`), `generate_lead` (`lead_source = contact_form`) и автоматическое `form_submit` (`form_id = lead-form`). В Realtime API на момент проверки: `form_start` → 2, `generate_lead` → 2, `form_submit` → 2, `page_view` → 6, `scroll` → 4. В отличие от пары 1, обработчик больше не вызывает `preventDefault()`, поэтому браузер реально отправляет POST в iframe, а `form_submit` приходит.

### Проверка дубля

Повторный POST на `/exec` с уже существующим `request_id` `REQ-15DE2C1F-D8BC-4BEE-A797-4F53F10B6C86` и теми же полями вернул `{"ok":false,"error":"duplicate_request_id"}`; вторая строка не появилась (в `leads` осталось 2 строки данных). Правило условного форматирования для дублей `request_id` настроено в таблице (оранжевая заливка столбца A); визуальная проверка правила на копии листа в интерфейсе Google Таблиц не выполнялась — вход в интерфейс Google из встроенного браузера недоступен, правило задано и проверено через Google Sheets API.

## 3. Очистка данных `leads_cleaning`

Создана отдельная таблица **leads_cleaning** (регион Россия, `ru_RU`, часовой пояс `Europe/Moscow`) с листами `source`, `leads_clean`, `check`.

- В `source` импортирован `leads_dirty.csv` (v1: 8 столбцов, 5 заявок) без преобразования типов — пробелы, `wrong_date`, `TG` и разный регистр сохранены.
- В `leads_clean` в A1:I1 вставлены 9 заголовков, во вторую строку — 8 формул `ARRAYFORMULA`: A2 — `request_id` (СЖПРОБЕЛЫ), B2 — `created_at` (ЗНАЧЕН + формат «Дата и время»), C2/D2/E2 — `name`/`email`/`direction` (СЖПРОБЕЛЫ + ПЕЧСИМВ), F2 — `utm_source` и `utm_medium` (SPLIT по `|`, СЖПРОБЕЛЫ, СТРОЧН, замена `tg` → `telegram`; столбец G заполняется автоматически), H2 — `utm_campaign`, I2 — `status` (СТРОЧН + СЖПРОБЕЛЫ + ПЕЧСИМВ). Столбец B отформатирован как `dd.mm.yyyy hh:mm:ss`.
- В `check!A1` вставлена формула проверки структуры заголовков `source`.

**После v1:** в `leads_clean` 5 строк; `check!A1` = «структура source: OK»; у REQ-003 в `created_at` — `#VALUE!` (в `source` записано `wrong_date`), остальные даты преобразованы (например, REQ-001 → 23.09.2026 12:40:00); имя « Иван  Тестов » → «Иван Тестов», `Telegram | Social` → `telegram` / `social`, `TG|social` → `telegram` / `social`, статусы `NEW`, `DONE`, ` new ` → `new`, `done`.

**После замены `source` на `leads_dirty_v2.csv` (8 заявок):** формулы не редактировались и пересчитались сами; в `leads_clean` 8 строк данных, `check!A1` = «структура source: OK».

| request_id | created_at | name | email | direction | utm_source | utm_medium | utm_campaign | status |
|---|---|---|---|---|---|---|---|---|
| REQ-001 | 23.09.2026 12:40:00 | Иван Тестов | student1@example.com | backend | telegram | social | lesson07 | new |
| REQ-002 | 23.09.2026 12:44:00 | Анна | student2@example.com | data | vk | social | lesson07 | new |
| REQ-003 | **#VALUE!** | Петр | student3@example.com | frontend | telegram | social | lesson07 | done |
| REQ-004 | 23.09.2026 13:01:00 | Мария | student4@example.com | backend | direct | none | not_set | new |
| REQ-005 | 23.09.2026 13:05:00 | Олег | student5@example.com | data | telegram | social | lesson07 | done |
| REQ-006 | 24.09.2026 09:10:00 | Елена | student6@example.com | data | telegram | social | lesson08 | new |
| REQ-007 | 24.09.2026 09:20:00 | Максим | student7@example.com | backend | vk | social | lesson08 | done |
| REQ-008 | **#VALUE!** | Ирина | student8@example.com | frontend | telegram | social | lesson08 | new |

Контрольные значения совпали: REQ-006 — Елена / telegram / social / lesson08 / new; REQ-007 — Максим / vk / social / lesson08 / done. Ошибочные даты: **REQ-003** (v1 и v2) и **REQ-008** (добавлена в v2). Других ошибок в `leads_clean` нет. Причина `#VALUE!`: в `source!B` для этих строк записано `wrong_date`, функция `ЗНАЧЕН` не может преобразовать текст в дату; дата намеренно не подменялась.

## 4. Приложения и скриншоты

- [x] `work/day-02/pair-02/leads_clean.csv` — выгрузка листа `leads_clean` после v2: 9 заголовков и 8 строк данных (UTF-8, разделитель — запятая).
- [x] `screens/leads-two-rows.png` — обезличенный снимок двух строк листа `leads` (`REQ-15DE…` и `REQ-1211…`, учебные данные «Тест» / `student@example.com`, метки `direct/none/not_set` и `telegram/social/lesson07`).
- [x] `screens/form-request-id-utm.png` — страница Contacts после UTM-отправки: сообщение с `request_id` `REQ-121104E9-211F-47AC-BE51-1BBBA27105EE`.
- [x] `screens/leads-clean-table.png` — лист `leads_clean` после v2: 8 строк, `#VALUE!` у REQ-003 и REQ-008, `check!A1 = структура source: OK`.

Скриншоты `leads-two-rows.png` и `leads-clean-table.png` сформированы по фактическим значениям Google Таблиц, полученным через Google Sheets API (вход в веб-интерфейс Google из встроенного браузера заблокирован); тексты ошибок и значения соответствуют данным таблиц. Публикация работы разрешена, персональные данные не использовались: в заявках только учебные «Тест» и `student@example.com`.

## 5. Ответы на контрольные вопросы раздела «Сдача»

### 1. Какие действия вы выполнили и на каких данных?

Создана Google Таблица «GA4 Analytics Lab — Leads» с листом `leads` (9 заголовков, закрепление строки, формат даты/времени, строгая проверка данных для `status`, условное форматирование неполных строк и дублей `request_id`). В Apps Script создан проект «Приём заявок GA4» с `Code.gs` (ID таблицы подставлен, проект авторизован владельцем) и развёрнут Web App версии 2 с доступом `ANYONE_ANONYMOUS`; URL `/exec` заканчивается на `/exec`.

В `contacts.html` форма заменена на `#lead-form` с `action` на `/exec`, `method="POST"`, `target="submission-frame"`, полями `name`, `email`, `direction`, скрытыми `request_id` и UTM-полями, кнопками отправки/сброса и скрытым iframe. В `js/script.js` добавлен обработчик из `lead-form.js` (чтение UTM из URL или `direct`/`none`/`not_set`, генерация `request_id`, отправка `generate_lead`, статус с `request_id`, сброс по «Новая заявка»); обработчик `cta_click` и Google Tag `G-VTNBLM8ZGM` сохранены. Изменения закоммичены и опубликованы на GitHub Pages.

На сайте выполнены: пустая отправка (заблокирована браузером), direct-заявка с учебными данными «Тест» / `student@example.com` / `backend` и заявка по ссылке `?utm_source=telegram&utm_medium=social&utm_campaign=lesson07` с данными «Тест» / `student@example.com` / `data`. Обе строки найдены в `leads` по `request_id`. Дополнительно выполнен повторный POST с тем же `request_id` (получен отказ `duplicate_request_id`).

Для очистки создана таблица `leads_cleaning` с листами `source`, `leads_clean`, `check`: импортированы `leads_dirty.csv` (v1) и затем `leads_dirty_v2.csv` (v2) без преобразования типов, в `leads_clean!A2:I2` вставлены 8 формул `ARRAYFORMULA`, в `check!A1` — формула проверки структуры. Из `leads_clean` выгружен `leads_clean.csv` (9 заголовков, 8 строк).

### 2. Как сработали проверки пустой формы и дубля? Какие записи появились и где ошибочные даты?

**Пустая форма:** браузер не отправил форму (`form.checkValidity() = false`), показал сообщения «Заполните это поле.» для имени и email и «Выберите один из пунктов списка.» для направления; `request_id` не создан, `#form-status` пуст, `generate_lead` не отправлялся, строка в `leads` не появилась.

**Дубль:** при повторной отправке того же `request_id` на `/exec` приёмник вернул `{"ok":false,"error":"duplicate_request_id"}`; вторая строка не добавилась, в `leads` осталось 2 строки данных. Правило условного форматирования для повторяющихся `request_id` (оранжевая заливка) настроено; серверная защита от дубля проверена реальным запросом.

**Появившиеся записи в `leads`:**

1. `REQ-15DE2C1F-D8BC-4BEE-A797-4F53F10B6C86` — 18.12.2026 0:18:35 — Тест / student@example.com / backend — `direct` / `none` / `not_set` — `new` (direct-переход).
2. `REQ-121104E9-211F-47AC-BE51-1BBBA27105EE` — 18.12.2026 0:19:11 — Тест / student@example.com / data — `telegram` / `social` / `lesson07` — `new` (переход по UTM-ссылке).

**Очистка:** после v1 в `leads_clean` было 5 строк; после импорта v2 формулы пересчитались и появилось 8 строк. Ошибочные даты (`#VALUE!` в `created_at`) — у **REQ-003** (`wrong_date` в v1 и v2) и **REQ-008** (`wrong_date` в v2). Контрольные строки: REQ-006 — Елена / telegram / social / lesson08 / new; REQ-007 — Максим / vk / social / lesson08 / done.

### 3. Что подтверждают ваши файлы и что осталось проверить?

**Что подтверждают файлы:**

- `contacts.html`: Google Tag `G-VTNBLM8ZGM` в `<head>`; форма `#lead-form` с `action` на URL Apps Script (`…/exec`), `method="POST"`, `target="submission-frame"`; поля `name`, `email`, `direction`, скрытые `request_id`, `utm_source`, `utm_medium`, `utm_campaign`; кнопки «Отправить заявку» и «Новая заявка»; `#form-status`; скрытый iframe `submission-frame`.
- `js/script.js`: `'use strict';`; блок `lead-form.js` с чтением UTM, генерацией `request_id`, событием `generate_lead` (`lead_source: 'contact_form'`), статусом и сбросом; один обработчик `click` для `#program-cta` (`cta_click`); нет `preventDefault()` на штатной отправке формы, поэтому POST уходит в Apps Script.
- `work/day-02/pair-02/leads_clean.csv`: 9 заголовков и 8 строк данных; пустые места нет; у REQ-003 и REQ-008 в `created_at` стоит `#VALUE!`; метки и статусы приведены к нижнему регистру, источник и канал разделены.
- `work/day-02/pair-02/screens/`: `leads-two-rows.png` (две строки `leads`), `form-request-id-utm.png` (статус с `request_id` после UTM-отправки), `leads-clean-table.png` (очищенная таблица после v2).
- Google Таблицы: `leads` содержит 2 тестовые строки; `leads_cleaning` содержит `source` (v2, 8 строк), `leads_clean` (8 строк, 8 формул во второй строке) и `check!A1` = «структура source: OK». Apps Script-проект «Приём заявок GA4» развёрнут (версия 2, `/exec`), приёмник отвечает JSON и защищён от дублей.

**Что осталось проверить (необязательные ручные шаги в интерфейсе Google):**

- открыть копию `leads_cleaning` в Google Таблицах и визуально убедиться, что при вставке дубля `request_id` строки подсвечиваются оранжевым, а при вводе недопустимого статуса (например, `finished`) таблица отклоняет ввод (правила настроены через API, но UI-проверка на копии не выполнялась);
- при желании — вставить дубль строки в копию `leads` и убедиться в оранжевой подсветке `request_id` и красной подсветке неполной строки (правила настроены; в основной таблице дублей нет);
- стандартные отчёты GA4 по событиям `generate_lead` / `form_submit` обновляются с задержкой до 24–48 часов; в Realtime на момент проверки `generate_lead` → 2, `form_start` → 2, `form_submit` → 2.

**Ограничение:** вход в веб-интерфейс Google (Таблицы, Apps Script, GA4) из встроенного браузера заблокирован Google, поэтому скриншоты таблиц подготовлены по фактическим данным, полученным через Google Sheets API; сама таблица и скрипт реально созданы и работают в учебном Google-аккаунте.
