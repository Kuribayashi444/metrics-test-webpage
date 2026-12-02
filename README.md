# metrics-test-webpage

Тестовая статическая страница для проверки self-hosted систем веб-аналитики
[Rybbit](https://github.com/rybbit-io/rybbit) и
[Openpanel](https://github.com/Openpanel-dev/openpanel).

Публикуется через GitHub Pages:
`https://kuribayashi444.github.io/metrics-test-webpage/`.

## Секции страницы

- **Главная** (`#home`) — заголовок и CTA-кнопки («Начать», «Узнать больше»).
- **Форма** (`#form`) — демо-форма (имя + email) с валидацией и подтверждением отправки.
- **Кнопки** (`#buttons`) — скачивание демо-отчёта, копирование промокода, показ уведомления.

## Аналитика

Трекеры подключены в `<head>` единственной страницы `index.html`.

### Rybbit

- Скрипт: `https://rybbit.dev.altcraft.com/api/script.js?siteId=8ae159e0de32`
- Дашборд: `https://rybbit.dev.altcraft.com/`

### Openpanel

- API: `https://openpanel.dev.altcraft.com/api`
- Скрипт: `https://openpanel.dev.altcraft.com/op1.js`
- Client ID: `649648d9-d2a4-4a62-9600-f919195de7e6`
- Дашборд: `https://openpanel.dev.altcraft.com/`

## События

Просмотры страниц собираются автоматически обоими трекерами.

Кастомные события:

| Событие | Где срабатывает | Свойства |
|---|---|---|
| `cta_click` | кнопка «Начать» | — |
| `demo_button_click` | кнопки раздела «Демо-кнопки» | `button_id` (`download` / `copy` / `toast`) |
| `form_submit` | успешная отправка формы | `form` |
| `promo_copied` | копирование промокода | `promo` |

## Воронка

В дашбордах обоих инструментов настраивается воронка из 3 шагов:

`просмотр главной (page_view) → клик по CTA (cta_click) → отправка формы (form_submit)`
