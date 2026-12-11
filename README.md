# metrics-test-webpage

Тестовая статическая страница для проверки self-hosted систем веб-аналитики
[Rybbit](https://github.com/rybbit-io/rybbit),
[Openpanel](https://github.com/Openpanel-dev/openpanel) и
[OpenReplay](https://github.com/openreplay/openreplay).

Публикуется через GitHub Pages:
`https://kuribayashi444.github.io/metrics-test-webpage/`.

## Секции страницы

Разделы переключаются вкладками в шапке (с клавиатурной навигацией), без перезагрузки страницы:

- **Главная** — заголовок и CTA-кнопки («Начать», «Узнать больше»).
- **Форма** — демо-форма (имя + email) с валидацией и подтверждением отправки.
- **Кнопки** — скачивание демо-отчёта, копирование промокода, показ уведомления.

## Аналитика

Трекеры подключены в `<head>` единственной страницы `index.html`.

### Rybbit

- Скрипт: `<RYBBIT_HOST>/api/script.js?siteId=8ae159e0de32`
- Дашборд: `<RYBBIT_HOST>/`

### Openpanel

- API: `<OPENPANEL_HOST>/api`
- Скрипт: `<OPENPANEL_HOST>/op1.js`
- Client ID: `649648d9-d2a4-4a62-9600-f919195de7e6`
- Дашборд: `<OPENPANEL_HOST>/`

### OpenReplay

- Ingest: `<OPENREPLAY_HOST>/ingest`
- Скрипт: `//static.openreplay.com/18.2.0/openreplay-assist.js` (сборка с Assist)
- Project key: `MKVcHSYpLwlS9LpG88gg`
- Дашборд: `<OPENREPLAY_HOST>/`

Реальные адреса инстансов заданы только в `index.html` (в тегах подключения
трекеров) — без них страница не сможет отправлять события.

## События

Просмотры страниц собираются автоматически всеми трекерами.

Кастомные события:

| Событие | Где срабатывает | Свойства |
|---|---|---|
| `cta_click` | кнопка «Начать» | — |
| `demo_button_click` | кнопки раздела «Демо-кнопки» | `button_id` (`download` / `copy` / `toast`) |
| `form_submit` | успешная отправка формы | `form` |
| `promo_copied` | копирование промокода | `promo` |
| `tab_view` | переключение вкладок (разделов) | `tab` |

События отправляются в Rybbit (`rybbit.event`), Openpanel (`op('track', …)`) и OpenReplay (`OpenReplay.event`).

## Воронка

В дашбордах обоих инструментов настраивается воронка из 3 шагов:

`просмотр главной (page_view) → клик по CTA (cta_click) → отправка формы (form_submit)`
