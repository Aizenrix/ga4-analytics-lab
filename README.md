| Материалы для зачёта | Ссылка |
|---|---|
| Репозиторий проекта | [GA4 Analytics Lab](https://github.com/Aizenrix/ga4-analytics-lab) |
| Сайт на Vercel | [Открыть сайт](https://ga4-analytics-lab-nine.vercel.app/) |
| Описание работы | [Описание и подтверждения проверок](docs/opisanie.md) |
| Презентация | [PDF для защиты](presentation/zashchita.pdf) |
| Схема | [Путь от публикации до реестра заявок](docs/scheme.png) |
| Реестр заявок | [Обезличенный снимок Google Таблиц](docs/screens/04-leads.jpg) |
| Сверка кампаний | [Отчёт, CSV и снимки сводной Google Таблицы](https://github.com/Aizenrix/winter-practice-2026/tree/main/work/day-04/pair-04) |
| Публикация Instagram | [Пост «Как начать изучать backend»](https://www.instagram.com/p/DhBRx13vRI9/) |
| Отчёты практики | [winter-practice-2026](https://github.com/Aizenrix/winter-practice-2026/tree/main/work) |

# Цифровая воронка для ТОП

Учебный проект группы РПО 23/1. Сайт публикует чек-лист по backend и передаёт UTM-метки в форму заявки. Apps Script проверяет запрос и записывает заявку в Google Таблицы. GA4 регистрирует просмотр страниц, нажатие кнопки и попытку отправки формы. Веб-поток GA4 — `G-5LLB3RGRD0`.

Пост опубликован, а кнопка со ссылкой проверена в Preview ManyChat. Проверка публичного автоответа и доставки в Direct со второго аккаунта ожидается. Сверка кампаний выполнена в Google Таблицах на учебном CSV. Живая запись заявок проверена в сессии владельца Apps Script.

## Файлы проекта

| Файлы | Назначение |
|---|---|
| `index.html`, `about.html` | Главная страница и программа |
| `guide.html`, `guide.js` | Чек-лист и перенос UTM на страницу формы |
| `contacts.html`, `js/script.js` | Форма заявки и клиентские события GA4 |
| `backend/Code.gs` | Обработчик Apps Script с проверкой полей и уникальности `request_id` |

## Локальный просмотр

Откройте корень проекта через локальный HTTP-сервер, например командой `python3 -m http.server 8000`, и перейдите на http://localhost:8000. Для проверки UTM воспользуйтесь [ссылкой на чек-лист с метками](https://ga4-analytics-lab-nine.vercel.app/guide.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01).
