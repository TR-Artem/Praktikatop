# Отчёт по практической работе: день 02, пара 03

**Тема:** страница материала с чек-листом, переход по UTM-меткам от комментария к заявке, сценарий ManyChat.

**Статус:** часть сайта (`guide.html`, `guide.js`, передача четырёх UTM, `cta_click`, заявка в `leads`) выполнена и проверена 18.12.2026. Часть Instagram/ManyChat выполнена как **макет** (доступ к учебному Instagram и ManyChat отсутствует): подготовлены обложка, подпись, макет поста и схема ожидаемого сценария с текстами ответов и адресом. **Публикация поста, Preview, запуск ManyChat и доставка ответов не проверялись.** Ссылка на `guide.html` с метками открыта вручную, метки, `cta_click` и заявка в таблице проверены.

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
| Материалы | `work/day-02/pair-03/backend-guide.png` (обложка), `work/day-02/pair-03/messages.md` (тексты с подставленным доменом) |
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

`request_id` под формой и в таблице совпадает. Так как ManyChat не подключён, ссылка открыта вручную в браузере с теми же четырьмя UTM (это и есть проверка сайтовой части вместо перехода по кнопке из Direct).

## 3. Четыре метки: материал → форма → реестр

| Метка | Материал (`guide.html`) | Форма (`contacts.html`) | Реестр (`leads`, строка заявки) |
|---|---|---|---|
| `utm_source` | `instagram` | `instagram` (в URL и в скрытом поле) | `instagram` |
| `utm_medium` | `social` | `social` (в URL и в скрытом поле) | `social` |
| `utm_campaign` | `backend_guide` | `backend_guide` (в URL и в скрытом поле) | `backend_guide` |
| `utm_content` | `reel01` | `reel01` в адресе URL; скрытого поля `utm_content` в форме нет | **поле отсутствует в схеме** (нет в `HEADERS` в `Code.gs`) |

Таким образом, все четыре метки дошли от страницы материала до адреса формы; в скрытые поля формы и в строку реестра попали три метки (`utm_source`, `utm_medium`, `utm_campaign`), а `utm_content` в реестре не хранится, потому что такого столбца нет в схеме `HEADERS` (ограничение схемы таблицы, а не потеря при переходе).

## 4. Проверка потери метки

Открыт изменённый адрес материала без `utm_campaign`:
`https://tr-artem.github.io/Praktikatop/guide.html?utm_source=instagram&utm_medium=social&utm_content=reel01`.

- `page_view` страницы материала содержит `page_location` с этим адресом (без `utm_campaign`; `utm_content=reel01` на месте);
- ссылка `#lead-link` получила `href = https://tr-artem.github.io/Praktikatop/contacts.html?utm_source=instagram&utm_medium=social&utm_content=reel01` — `utm_campaign` отсутствует;
- после перехода на `contacts.html` адрес сохранил отсутствие `utm_campaign`; скрытые поля формы: `utm_source = instagram`, `utm_medium = social`, `utm_campaign = not_set` (сработала подстановка по умолчанию из `lead-form.js`: `params.get('utm_campaign')?.trim() || 'not_set'`), `utm_content` в скрытых полях отсутствует.

Итог: при удалении `utm_campaign` из ссылки материала метка не появляется в адресе формы, а в скрытое поле формы подставляется `not_set`; остальные метки (`instagram`, `social`, `reel01` в URL) сохраняются.

## 5. Instagram и ManyChat (макет — доступ отсутствует)

Доступ к учебному Instagram-профилю и ManyChat отсутствует, поэтому публикация поста и настройка сценария не выполнялись (вариант методички «Если нет доступа к Instagram или ManyChat»). Подготовлены материалы для выполнения при появлении доступа:

- обложка поста: `work/day-02/pair-03/backend-guide.png` (1080 × 1350, заголовок «Как начать изучать backend» и слово «ГАЙД»);
- тексты для копирования: `work/day-02/pair-03/messages.md` (подставлен домен `tr-artem.github.io/Praktikatop`);
- макет поста с обложкой и подписью: `screens/post-layout.png`;
- схема ожидаемого сценария от комментария до кнопки с текстами ответов и адресом: `screens/manychat-scheme.png`.

### Ожидаемый сценарий (в ManyChat не проверялся)

| Компонент | Ожидаемое значение / действие | Фактический статус |
|---|---|---|
| Публикация | Пост с обложкой `backend-guide.png`; подпись: «Хотите чек-лист «Как начать изучать backend»? Напишите ГАЙД в комментариях — получите ссылку в Direct.» | Не публиковался |
| Automation | Название `IG · Backend Guide · Reel 01` | Не создавался |
| Trigger | Instagram → User comments on your Post or Reel → **Specific Post or Reel** → свой пост «Как начать изучать backend»; Keywords: `ГАЙД` | Не настраивался |
| Public Reply | «Проверьте Direct — там будет ссылка на материал.» | Не проверялся |
| Private Reply | Instagram Send Message → As private reply: «Привет! Вот чек-лист «Как начать изучать backend». Нажмите «Получить материал», чтобы открыть его на сайте.» | Не проверялся |
| Кнопка | «Получить материал» → Open website → `https://tr-artem.github.io/Praktikatop/guide.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01` | Не настраивалась |
| Preview | Проверка текста сообщения и кнопки в ManyChat | Недоступен (нет доступа к ManyChat), не проверялся |
| Set Live / Update | Активация сценария на учебном профиле | Не выполнялась |
| Комментарий со второго аккаунта | Первый комментарий тестового аккаунта: `ГАЙД` | Не проверялся |
| Ответ под постом | Ожидается публичный ответ «Проверьте Direct — там будет ссылка на материал.» | Не проверялся |
| Сообщение в Direct / Запросы | Ожидается сообщение с текстом Private Reply и кнопкой «Получить материал» | Не проверялось |
| Переход по кнопке | Ожидается открытие `guide.html` с четырьмя метками; далее переход на `contacts.html` с сохранением меток | Проверено вручную по прямой ссылке с четырьмя UTM (без ManyChat): метки, `cta_click` и заявка подтверждены |
| Отрицательный пример | «Спасибо» под этим постом и «ГАЙД» под другим постом не запускают сценарий (Specific Post or Reel + Keyword `ГАЙД`) | По логике настройки; фактически не проверялось |
| Дополнительно: ветки Backend / Frontend / Analytics | Второй черновик с вопросом о направлении и тремя кнопками (Backend, Frontend, Analytics) с разными `utm_campaign` | Не выполнялось (дополнительное задание) |

### Проверка сайтовой части вместо Preview

Так как ManyChat недоступен и Preview недоступен, ссылка
`https://tr-artem.github.io/Praktikatop/guide.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01`
открыта вручную в браузере. Выполнена полная проверка меток на сайте (разделы 1–3): все 4 метки перешли в `contacts.html`, `cta_click` отправлен с `guide_to_form` / `backend_guide`, заявка `REQ-BF0EF877-C329-442E-ADF2-1409A8E86ABA` записана в `leads` с `instagram / social / backend_guide`. Дополнительно проверена потеря `utm_campaign` (раздел 4).

### Скриншоты (папка `screens/`)

- [x] `screens/post-layout.png` — макет поста: обложка «Как начать изучать backend» и подпись (публикация не выполнялась).
- [x] `screens/manychat-scheme.png` — схема ожидаемого сценария: комментарий «ГАЙД» → Trigger Specific Post or Reel + Keyword → Public Reply → Private Reply → кнопка «Получить материал» → Open Website с URL из 4 UTM; указан отрицательный пример.
- [x] `screens/guide-page.png` — опубликованная страница `guide.html` с чек-листом и кнопкой «Перейти к заявке →».
- [x] `screens/cta_click-guide-collect.png` — перехваченный запрос `collect` с параметрами `cta_click` (`guide_to_form`, `backend_guide`, `beacon`).
- [x] `screens/utm-matrix.png` — сравнение четырёх меток «материал → форма → реестр» и проверка потери `utm_campaign`.
- [ ] `screens/instagram-post.png`, `screens/manychat-flow.png`, `screens/instagram-comment-reply.png`, `screens/instagram-direct-button.png` — реальные скриншоты Instagram/ManyChat не приложены, потому что публикация и доставка не выполнялись (нет доступа).

## 6. Разбор ошибок доставки (раздел 4 методички)

Реальная доставка сообщения не проверялась, поэтому фактическая ошибка доставки не зафиксирована. Если появится доступ и сообщение в Direct не придёт при оставленном комментарии «ГАЙД», проверяются причины:

1. **Выбрана не та публикация:** в ManyChat → триггер → Specific Post or Reel должна стоять миниатюра и ссылка именно того поста, под которым оставлен комментарий; у двух похожих публикаций разные адреса.
2. **Сценарий не активен:** черновик (Draft) позволяет только Preview; реакции на комментарии появляются после **Set Live** (или Update для активной версии). Тестовый аккаунт должен комментировать пост впервые (первый комментарий этого аккаунта под публикацией).
3. **Подключён не тот Instagram-профиль:** в ManyChat → Settings → Instagram логин подключённого профиля должен совпадать с владельцем публикации; иначе пост не появится в списке публикаций для триггера.

Отдельно: если сообщение доставлено, но метки пропали, причина в цепочке сайта (URL кнопки без меток, ссылка `#lead-link`, `lead-form.js`), а не в ManyChat. В проверке сайта метки при переходе не теряются.

## 7. Ответы на контрольные вопросы раздела «Сдача»

### 1. Какой пост вы подготовили, что запускает правило и какие ответы вы получили?

Публикация в Instagram не выполнялась (нет доступа к учебному профилю). Подготовлен макет поста (`screens/post-layout.png`): обложка `backend-guide.png` с заголовком «Как начать изучать backend» и словом «ГАЙД», подпись: «Хотите чек-лист «Как начать изучать backend»? Напишите ГАЙД в комментариях — получите ссылку в Direct.». Тексты для ManyChat — в `work/day-02/pair-03/messages.md` (с доменом `tr-artem.github.io/Praktikatop`).

Правило должно запускаться первым комментарием **«ГАЙД»** под конкретным постом (Instagram → User comments on your Post or Reel → Specific Post or Reel → выбран свой пост, Keywords: `ГАЙД`; комментарий «Спасибо» или «ГАЙД» под другим постом правило не запускает). Ожидаемые ответы: публичный ответ под комментарием «Проверьте Direct — там будет ссылка на материал.» и личное сообщение (As private reply) «Привет! Вот чек-лист «Как начать изучать backend». Нажмите «Получить материал», чтобы открыть его на сайте.» с кнопкой «Получить материал» → Open website → `https://tr-artem.github.io/Praktikatop/guide.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01`. Схема — в `screens/manychat-scheme.png`.

Фактических ответов в Instagram/ManyChat не получено: публикация, Preview, Set Live и комментарий со второго аккаунта не выполнялись. Вместо перехода по кнопке из Direct ссылка с четырьмя UTM открыта вручную в браузере; на сайте проверены метки, `cta_click` и запись заявки в `leads`.

### 2. Какие метки дошли до формы и какие попали в реестр?

На странице материала `guide.html` присутствовали все четыре метки: `utm_source=instagram`, `utm_medium=social`, `utm_campaign=backend_guide`, `utm_content=reel01`. Скрипт `guide.js` перенёс все четыре в ссылку `#lead-link`, и после перехода на `contacts.html` все четыре сохранились в адресной строке формы.

В скрытые поля формы и в строку `leads` попали три метки: `utm_source=instagram`, `utm_medium=social`, `utm_campaign=backend_guide` (заявка `REQ-BF0EF877-C329-442E-ADF2-1409A8E86ABA`). Метка `utm_content=reel01` осталась в URL формы, но скрытого поля `utm_content` в форме нет и столбца для неё нет в схеме `HEADERS` в `Code.gs` — в реестре она не хранится («поле отсутствует в схеме»). При проверке потери метки (URL материала без `utm_campaign`) до формы дошли `utm_source=instagram`, `utm_medium=social`, `utm_content=reel01`; в скрытом поле формы `utm_campaign` подставилось значение `not_set`.

### 3. Что подтверждают ваши файлы и что осталось проверить?

**Что подтверждают файлы:**

- `guide.html`: Google Tag `G-VTNBLM8ZGM` в `<head>` (два вхождения), подключён `guide.js` с `defer`, ссылка `#lead-link` ведёт на `contacts.html`; страница открывается на GitHub Pages (200).
- `guide.js`: копирует `utm_source`, `utm_medium`, `utm_campaign`, `utm_content` из URL в ссылку `contacts.html` и отправляет `cta_click` с `button_name: 'guide_to_form'`, `page_section: 'backend_guide'`, `transport_type: 'beacon'`.
- `contacts.html` и `js/script.js` (из пары 2): форма `#lead-form` с `action` на Apps Script `/exec`, скрытыми полями `request_id`, `utm_source`, `utm_medium`, `utm_campaign`; обработчик читает три метки из URL (по умолчанию `direct`/`none`/`not_set`), генерирует `request_id`, отправляет `generate_lead`.
- `work/day-02/pair-03/backend-guide.png`, `messages.md`: обложка поста и готовые тексты с подставленным доменом.
- `work/day-02/pair-03/screens/post-layout.png` и `manychat-scheme.png`: макет поста с подписью и схема ожидаемого сценария с ответами, кнопкой, URL и отрицательным примером.
- `work/day-02/pair-03/screens/guide-page.png`, `cta_click-guide-collect.png`, `utm-matrix.png`: подтверждения страницы материала, параметров `cta_click` и сравнения четырёх меток.
- Google Таблица `leads`: строка `REQ-BF0EF877-C329-442E-ADF2-1409A8E86ABA` с метками `instagram / social / backend_guide` и направлением `backend`.

**Что осталось проверить (при появлении доступа к учебным Instagram и ManyChat):**

- опубликовать пост с обложкой `backend-guide.png` и подписью из `messages.md`, сохранить ссылку на пост и скриншот;
- подключить учебный Instagram к ManyChat, создать сценарий `IG · Backend Guide · Reel 01` с триггером User comments on your Post or Reel → Specific Post or Reel (свой пост), ключевым словом «ГАЙД», Public Reply, Private Reply и кнопкой «Получить материал» → Open website на URL с четырьмя UTM;
- проверить Preview, включить Set Live, оставить первый комментарий «ГАЙД» со второго аккаунта, проверить публичный ответ, сообщение в Direct / Запросах и переход по кнопке; сохранить реальные скриншоты `instagram-post.png`, `manychat-flow.png`, `instagram-comment-reply.png`, `instagram-direct-button.png`;
- проверить отрицательный пример («ГАЙД» под другим постом сценарий не запускает) и при необходимости — дополнительные ветки Backend / Frontend / Analytics;
- после завершения теста отключить учебное правило, если оно больше не нужно.
