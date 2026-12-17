# Отчёт по практической работе: день 02, пара 03

**Тема:** страница материала с чек-листом, переход по UTM-меткам от комментария к заявке, постановка сценария в ManyChat.

**Статус:** часть сайта (`guide.html`, `guide.js`, передача четырёх UTM, `cta_click`, заявка в `leads`) выполнена и проверена 18.12.2026. Часть Instagram/ManyChat отмечена как `[заполнить]` — требуется публикация поста в учебном Instagram и настройка сценария в ManyChat (см. раздел 5).

## Данные работы

| Поле | Значение |
|---|---|
| Репозиторий | <https://github.com/TR-Artem/Praktikatop> |
| Сайт (GitHub Pages) | <https://tr-artem.github.io/Praktikatop/> |
| Страница материала | <https://tr-artem.github.io/Praktikatop/guide.html> |
| Ссылка для ManyChat (4 метки) | `https://tr-artem.github.io/Praktikatop/guide.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01` |
| Страница формы | <https://tr-artem.github.io/Praktikatop/contacts.html> |
| Реестр заявок | [GA4 Analytics Lab — Leads](https://docs.google.com/spreadsheets/d/13mg-iFjGpZvMH86-jEHm08Hud6CFeOSYV0b-PGK10ZA/edit), лист `leads` |
| Ресурс GA4 | GA4 Lab Praktikatop (`properties/570821142`), поток Praktikatop GitHub Pages, `G-VTNBLM8ZGM` |
| Материалы | `work/day-02/pair-03/backend-guide.png` (обложка поста), `work/day-02/pair-03/messages.md` (тексты с подставленным доменом) |
| Дата проверки сайта | 18.12.2026, 00:28–00:32 MSK |
| Браузер / устройство | Chromium 152 (desktop, macOS), DevTools Network (`collect`), Google Sheets API, Apps Script `/exec`, GA4 Data API Realtime |

## 1. Страница материала `guide.html` и `guide.js`

В корень сайта рядом с `contacts.html` добавлены `guide.html` и `guide.js` (из `pair-03/site`):

- в `guide.html` оба вхождения `G-XXXXXXXXXX` заменены на `G-VTNBLM8ZGM` (Google Tag в `<head>`, два вхождения), подключён `guide.js` с `defer`;
- в `guide.js` массив из четырёх меток `utm_source`, `utm_medium`, `utm_campaign`, `utm_content` копируется из адреса `guide.html` в ссылку `#lead-link` на `contacts.html`; при клике отправляется `gtag('event', 'cta_click', { button_name: 'guide_to_form', page_section: 'backend_guide', transport_type: 'beacon' })`.

Изменения закоммичены (`700583d Add backend guide page`) и опубликованы на GitHub Pages; `/guide.html` и `/guide.js` отвечают 200.

**Проверка на опубликованной странице:** открыт адрес
`https://tr-artem.github.io/Praktikatop/guide.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01`.

- `page_view` для `guide.html` содержит в `page_location` все четыре метки;
- ссылка `#lead-link` получила `href = https://tr-artem.github.io/Praktikatop/contacts.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01`;
- при клике по ссылке перехвачен запрос `collect` с событием `cta_click` и параметрами `button_name = guide_to_form`, `page_section = backend_guide`, `transport_type = beacon`. В GA4 Realtime на момент проверки `cta_click` → 1.

## 2. Переход к форме и заявка из материала

После клика по «Перейти к заявке →» открылась страница:
`https://tr-artem.github.io/Praktikatop/contacts.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01`.

Скрытые поля формы заполнились из URL: `utm_source = instagram`, `utm_medium = social`, `utm_campaign = backend_guide`. Скрытого поля для `utm_content` в форме нет (в `contacts.html` есть только `request_id`, `utm_source`, `utm_medium`, `utm_campaign`), хотя `utm_content=reel01` остаётся в адресной строке.

На форме введены учебные данные «Тест» / `student@example.com`, направление **Backend**, нажата «Отправить заявку» один раз.

| Показатель | Значение |
|---|---|
| `request_id` под формой | `REQ-BF0EF877-C329-442E-ADF2-1409A8E86ABA` |
| События GA4 (Network `collect`) | `page_view` (guide.html) → `cta_click` → `page_view` (contacts.html) → `form_start` → `generate_lead` (`lead_source = contact_form`) → `form_submit` |
| Строка в `leads` | `REQ-BF0EF877-C329-442E-ADF2-1409A8E86ABA`, `created_at` = 18.12.2026 0:29:38, `name` = Тест, `email` = student@example.com, `direction` = backend, `utm_source` = instagram, `utm_medium` = social, `utm_campaign` = backend_guide, `status` = new |

`request_id` под формой и в таблице совпадает; запись появилась после клика по кнопке в Direct-переходе (в данной проверке URL открыт напрямую в браузере с теми же UTM — см. раздел 5 про доставку из ManyChat).

## 3. Четыре метки: материал → форма → реестр

| Метка | Материал (`guide.html`) | Форма (`contacts.html`) | Реестр (`leads`, строка заявки) |
|---|---|---|---|
| `utm_source` | `instagram` | `instagram` (в URL и в скрытом поле) | `instagram` |
| `utm_medium` | `social` | `social` (в URL и в скрытом поле) | `social` |
| `utm_campaign` | `backend_guide` | `backend_guide` (в URL и в скрытом поле) | `backend_guide` |
| `utm_content` | `reel01` | `reel01` в адресе URL; скрытого поля `utm_content` в форме нет | **поле отсутствует в схеме** (нет в `HEADERS` в `Code.gs`) |

Таким образом, все четыре метки дошли от страницы материала до адреса формы; в скрытые поля формы и в строку реестра попали три метки (`utm_source`, `utm_medium`, `utm_campaign`), а `utm_content` в реестре не хранится, потому что такого столбца нет в схеме `HEADERS` (это ограничение схемы таблицы, а не потеря при переходе).

## 4. Проверка потери метки

Открыт изменённый адрес материала без `utm_campaign`:
`https://tr-artem.github.io/Praktikatop/guide.html?utm_source=instagram&utm_medium=social&utm_content=reel01`.

- `page_view` страницы материала содержит `page_location` с этим адресом (без `utm_campaign`; `utm_content=reel01` на месте);
- ссылка `#lead-link` получила `href = https://tr-artem.github.io/Praktikatop/contacts.html?utm_source=instagram&utm_medium=social&utm_content=reel01` — `utm_campaign` отсутствует;
- после перехода на `contacts.html` адрес сохранил отсутствие `utm_campaign`; скрытые поля формы: `utm_source = instagram`, `utm_medium = social`, `utm_campaign = not_set` (сработала подстановка по умолчанию из `lead-form.js`: `params.get('utm_campaign')?.trim() || 'not_set'`), `utm_content` в скрытых полях отсутствует.

Итог: при удалении `utm_campaign` из ссылки материала метка не появляется в адресе формы, а в скрытое поле формы подставляется `not_set`; остальные метки (`instagram`, `social`, `reel01` в URL) сохраняются.

## 5. Instagram и ManyChat

> Раздел требует действий в учебном Instagram-профиле и ManyChat (публикация поста, подключение канала, запуск сценария и комментарий со второго аккаунта). Ниже — что подготовлено в репозитории и что нужно зафиксировать после выполнения.

**Подготовлено:**

- обложка поста: `work/day-02/pair-03/backend-guide.png` (из `pair-03/backend-guide.png`);
- тексты для копирования: `work/day-02/pair-03/messages.md` (подставлен ваш домен `tr-artem.github.io/Praktikatop`);
- ссылка для кнопки «Получить материал»: `https://tr-artem.github.io/Praktikatop/guide.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01`.

**Параметры публикации и сценария (заполнить после выполнения):**

| Параметр | Значение |
|---|---|
| Учебный Instagram-профиль (логин, тип аккаунта) | `[заполнить]` |
| Ссылка на пост | `[заполнить]` |
| Текст подписи | «Хотите чек-лист «Как начать изучать backend»? Напишите ГАЙД в комментариях — получите ссылку в Direct.» |
| ManyChat: подключённый профиль (Settings → Instagram) | `[заполнить]` |
| Название automation | `IG · Backend Guide · Reel 01` |
| Trigger | Instagram → User comments on your Post or Reel → **Specific Post or Reel** → выбран свой пост `[указать]` |
| Keyword | `ГАЙД` |
| Public Reply | «Проверьте Direct — там будет ссылка на материал.» |
| Private Reply | «Привет! Вот чек-лист «Как начать изучать backend». Нажмите «Получить материал», чтобы открыть его на сайте.» |
| Кнопка | «Получить материал» → Open Website → URL с четырьмя метками (см. выше) |
| Статус сценария | `[Set Live / Preview — указать дату и время]` |
| Preview | `[проверено: текст, кнопка, URL — дата]` |
| Комментарий со второго аккаунта | `[дата и время, текст «ГАЙД»]` |
| Public Reply под постом | `[пришёл / не пришёл, текст]` |
| Сообщение в Direct / Запросы | `[пришло / не пришло, текст, кнопка]` |
| Переход по кнопке из Direct | `[открылся guide.html с 4 UTM / не проверено]` |
| Отрицательный пример: «ГАЙД» под другим постом | `[сценарий не запустился / не проверялось]` |
| Дополнительно: ветки Backend / Frontend / Analytics | `[не выполнялось / макет — см. ниже]` |
| Правило после теста | `[оставлено активным / отключено — дата]` |

**Скриншоты (положить в `work/day-02/pair-03/screens/`):**

- [ ] `instagram-post.png` — свой опубликованный пост с обложкой «Как начать изучать backend», словом «ГАЙД» и подписью.
- [ ] `manychat-flow.png` — схема сценария в Flow Builder (When: комментарий к конкретному посту + ГАЙД → Send Message с кнопкой).
- [ ] `instagram-comment-reply.png` — комментарий «ГАЙД» со второго аккаунта и публичный ответ под постом.
- [ ] `instagram-direct-button.png` — сообщение в Direct / Запросах с кнопкой «Получить материал» (без имён и посторонней переписки).

Дополнительно в `screens/` уже лежат подтверждения сайтовой части: `guide-page.png`, `cta_click-guide-collect.png`, `utm-matrix.png`.

## 6. Разбор ошибок доставки (раздел 4 методички)

Если комментарий «ГАЙД» оставлен, а сообщение в Direct не пришло, проверяются три причины (зафиксировать фактическую причину, если проявится):

1. **Выбрана не та публикация:** в ManyChat → триггер → Specific Post or Reel должна стоять миниатюра и ссылка именно того поста, под которым оставлен комментарий; у двух похожих публикаций разные адреса.
2. **Сценарий не активен:** черновик (Draft) позволяет только Preview; реакции на комментарии появляются после **Set Live** (или Update для активной версии). Тестовый аккаунт должен комментировать пост впервые (первый комментарий этого аккаунта под публикацией).
3. **Подключён не тот Instagram-профиль:** в ManyChat → Settings → Instagram логин подключённого профиля должен совпадать с владельцем публикации; иначе пост не появится в списке публикаций для триггера.

Отдельно: если сообщение доставлено, но метки пропали, причина в цепочке сайта (URL кнопки без меток, ссылка `#lead-link`, `lead-form.js`), а не в ManyChat. В нашей проверке сайта метки при переходе не теряются.

**Если доступа к Instagram/ManyChat нет:** приложите макет поста (`backend-guide.png` + подпись из `messages.md`) и схему сценария (триггер Specific Post or Reel → ключевое слово ГАЙД → Public Reply → Private Reply с кнопкой «Получить материал» → Open Website на URL с четырьмя UTM). В отчёте укажите, что доставка сообщения и реальный комментарий не проверялись, а проверена только сайтовая часть (переход по ссылке с метками, `cta_click`, заявка в `leads`).

## 7. Ответы на контрольные вопросы раздела «Сдача»

### 1. Какой пост вы подготовили, что запускает правило и какие ответы вы получили?

Подготовлена обложка `backend-guide.png` с заголовком «Как начать изучать backend» и словом «ГАЙД», подпись: «Хотите чек-лист «Как начать изучать backend»? Напишите ГАЙД в комментариях — получите ссылку в Direct.». Тексты для ManyChat — в `messages.md`. `[Заполнить после публикации: ссылка на пост, дата публикации, логин учебного профиля.]`

Правило должно запускаться комментарием **«ГАЙД»** под конкретным постом (User comments on your Post or Reel → Specific Post or Reel → выбран свой пост, Keyword «ГАЙД»; комментарий «Спасибо» или «ГАЙД» под другим постом правило не запускает). Ожидаемые ответы: публичный ответ под комментарием «Проверьте Direct — там будет ссылка на материал.» и личное сообщение в Direct с текстом «Привет! Вот чек-лист «Как начать изучать backend». Нажмите «Получить материал», чтобы открыть его на сайте.» и кнопкой «Получить материал» (Open Website на URL с четырьмя UTM). `[Заполнить фактические результаты проверки со второго аккаунта: пришёл ли Public Reply, пришло ли сообщение в Direct/Запросы, открылась ли страница guide.html с метками.]`

### 2. Какие метки дошли до формы и какие попали в реестр?

На странице материала `guide.html` присутствовали все четыре метки: `utm_source=instagram`, `utm_medium=social`, `utm_campaign=backend_guide`, `utm_content=reel01`. Скрипт `guide.js` перенёс все четыре в ссылку `#lead-link`, и после перехода на `contacts.html` все четыре сохранились в адресной строке формы.

В скрытые поля формы и в строку `leads` попали три метки: `utm_source=instagram`, `utm_medium=social`, `utm_campaign=backend_guide` (заявка `REQ-BF0EF877-C329-442E-ADF2-1409A8E86ABA`). Метка `utm_content=reel01` осталась в URL формы, но скрытого поля `utm_content` в форме нет и столбца для неё нет в схеме `HEADERS` в `Code.gs` — в реестре она не хранится («поле отсутствует в схеме»). При проверке потери метки (URL материала без `utm_campaign`) до формы дошли `utm_source=instagram`, `utm_medium=social`, `utm_content=reel01`; в скрытом поле формы `utm_campaign` подставилось значение `not_set`.

### 3. Что подтверждают ваши файлы и что осталось проверить?

**Что подтверждают файлы:**

- `guide.html`: Google Tag `G-VTNBLM8ZGM` в `<head>` (два вхождения), подключён `guide.js` с `defer`, ссылка `#lead-link` ведёт на `contacts.html`; страница открывается на GitHub Pages (200).
- `guide.js`: копирует `utm_source`, `utm_medium`, `utm_campaign`, `utm_content` из URL в ссылку `contacts.html` и отправляет `cta_click` с `button_name: 'guide_to_form'`, `page_section: 'backend_guide'`, `transport_type: 'beacon'`.
- `contacts.html` и `js/script.js` (из пары 2): форма `#lead-form` с `action` на Apps Script `/exec`, скрытыми полями `request_id`, `utm_source`, `utm_medium`, `utm_campaign`; обработчик читает три метки из URL (по умолчанию `direct`/`none`/`not_set`), генерирует `request_id`, отправляет `generate_lead`.
- `work/day-02/pair-03/backend-guide.png` и `messages.md`: обложка поста и готовые тексты с подставленным доменом.
- `work/day-02/pair-03/screens/guide-page.png`, `cta_click-guide-collect.png`, `utm-matrix.png`: подтверждения страницы материала, параметров `cta_click` и сравнения четырёх меток.
- Google Таблица `leads`: строка `REQ-BF0EF877-C329-442E-ADF2-1409A8E86ABA` с метками `instagram / social / backend_guide` и направлением `backend`.

**Что осталось проверить:**

- выполнить часть Instagram/ManyChat: опубликовать пост, подключить учебный Instagram к ManyChat, настроить сценарий `IG · Backend Guide · Reel 01` с триггером на конкретный пост, ключевым словом «ГАЙД», публичным и приватным ответом и кнопкой Open Website на URL с четырьмя метками, включить Set Live;
- оставить комментарий «ГАЙД» со второго аккаунта, проверить публичный ответ, сообщение в Direct/Запросах и кнопку «Получить материал»; сохранить четыре скриншота (`instagram-post.png`, `manychat-flow.png`, `instagram-comment-reply.png`, `instagram-direct-button.png`);
- заполнить в разделе 5 фактические значения и при необходимости проверить отрицательный пример («ГАЙД» под другим постом не запускает сценарий);
- после завершения теста отключить или оставить учебное правило осознанно (отметить в отчёте).
