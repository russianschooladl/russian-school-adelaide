# Русская школа им. Ломоносова (Russian School of Adelaide), сайт

Сайт опубликован на GitHub Pages: https://russianschooladl.github.io/russian-school-adelaide/

Репозиторий содержит готовые страницы сайта. Каждая страница — отдельный файл `.html`, который открывается прямо в браузере. Ниже описано, какой файл за что отвечает.

## Основные страницы

| Файл | Что это |
|---|---|
| `index.html` | Главная страница (русская версия) |
| `en.html` | Главная страница (английская версия) |
| `team.html` | Наша команда |
| `schedule.html` | Расписание на 2027 год |
| `payment.html` | Оплата |
| `results.html` | Результаты экзаменов по SACE |
| `contact.html` | Контакты |
| `reviews.html` | Отзывы |
| `photos.html` | Фото и видео: общая плитка альбомов (собирается из `albums.json`) |
| `album.html` | Универсальная страница нового альбома: открывается как `album.html?id=имя-папки` и собирается из файла в `data/albums/` |
| `novyi-albom.html` | Инструмент для добавления нового альбома (фото и видео) без Claude. Инструкция: `KAK-DOBAVIT-ALBOM.md` |
| `admin.html` | Панель администратора: ссылки на все служебные инструменты и инструкции (в меню не показывается, скрыта от поисковиков). Новый инструмент добавляется строкой в списке `TOOLS` |
| `novyi-raspisanie.html` | Служебная форма: PDF с расписанием → проверка и правка таблицы → файл `schedule.json` (в меню не показывается) |
| `schedule.json` | Данные расписания, из них собирается страница `schedule.html` (см. `KAK-OBNOVIT-RASPISANIE.md`) |
| `KAK-OBNOVIT-RASPISANIE.md` | Инструкция: как обновить расписание |
| `novyi-prepodavateli.html` | Служебная форма: добавить, изменить или убрать преподавателя → `team.json` и фото (в меню не показывается) |
| `team.json` | Данные страницы «Наша команда» (`team.html`), фото в `images/team/` (см. `KAK-OBNOVIT-PREPODAVATELEI.md`) |
| `KAK-OBNOVIT-PREPODAVATELEI.md` | Инструкция: как обновить преподавателей |
| `SEO.md` | Что сделано для поисковиков и как запустить домен |
| `sitemap.xml`, `robots.txt` | Карта сайта и правила для поисковиков |
| `images/og.jpg` | Картинка-превью для соцсетей и мессенджеров |
| `about.html`, `teachers.html`, `page123….html` и др. | Страницы-перенаправления со старых адресов Tilda на новые (не удалять) |
| `gallery.html` | Работы наших художников |
| `404.html` | Страница «Страница не найдена» (открывается при неверном адресе) |

## Страницы альбомов «Фото и видео»

Имя файла начинается с `album-`, затем год (и дата для занятий 2021 года) и название латиницей. Например, `album-2026-novogodniy-prazdnik.html` — «Новогодний праздник» 2026 года. Список альбомов, от новых к старым (в таком же порядке они показаны на странице «Фото и видео»):

| Файл | Название альбома |
|---|---|
| `album-2026-novogodniy-prazdnik.html` | Новогодний праздник |
| `album-2026-zanyatiya-4-chetvert.html` | Занятия 4 четверть 2026г. |
| `album-2026-den-papy.html` | День папы |
| `album-2026-zanyatiya-3-chetvert.html` | Занятия 3 четверть 2026г. |
| `album-2026-zanyatiya-2-chetvert.html` | Занятия 2 четверть 2026г. |
| `album-2026-den-mamy.html` | День мамы |
| `album-den-skazki.html` | День сказки |
| `album-2026-zanyatiya-1-chetvert.html` | Занятия 1 четверть 2026г. |
| `album-2025-zanyatiya-4-chetvert.html` | Занятия 4 четверть 2025г. |
| `album-2025-novogodniy-prazdnik.html` | Новогодний праздник 2025г. |
| `album-2025-zanyatiya-3-chetvert.html` | Занятия 3 четверть 2025г. |
| `album-2025-zanyatiya-2-chetvert.html` | Занятия 2 четверть 2025г. |
| `album-2025-den-mamy.html` | День мамы |
| `album-2025-zanyatiya-1-chetvert.html` | Занятия 1 четверть 2025г. |
| `album-2024-novogodniy-prazdnik.html` | Новогодний праздник 2024г. |
| `album-2024-zanyatiya-3-chetvert.html` | Занятия 3 четверть 2024г. |
| `album-2024-zanyatiya-2-chetvert.html` | Занятия 2 четверть 2024г. |
| `album-2024-zanyatiya-1-chetvert.html` | Занятия 1 четверть 2024г. |
| `album-2023-novogodniy-prazdnik.html` | Новогодний праздник 2023г. |
| `album-2023-zanyatiya-4-chetvert.html` | Занятия 4 четверть 2023г. |
| `album-2023-zanyatiya-3-chetvert.html` | Занятия 3 четверть 2023г. |
| `album-2023-zanyatiya-2-chetvert.html` | Занятия 2 четверть 2023г. |
| `album-2023-zanyatiya-1-chetvert.html` | Занятия 1 четверть 2023г. |
| `album-den-kosmonavtiki.html` | День космонавтики |
| `album-den-smekha.html` | День смеха |
| `album-prazdnik-maslenitsy.html` | Праздник масленицы |
| `album-rezultaty-ekzamenov-sace.html` | Результаты экзаменов SACE |
| `album-2022-novogodniy-prazdnik.html` | Новогодний праздник 2022г. |
| `album-2022-student-art-writing-creative-competition.html` | 2022 student art/writing/creative competition |
| `album-mir-rasteniy.html` | Мир растений |
| `album-den-imeninnika.html` | День именинника |
| `album-den-chistoty.html` | День чистоты |
| `album-2022-den-papy.html` | День папы |
| `album-den-druzhby.html` | День дружбы |
| `album-den-professii.html` | День профессии |
| `album-den-zdorovya.html` | День здоровья |
| `album-den-pitomtsa.html` | День питомца |
| `album-2022-zanyatiya-1-chetvert.html` | Занятия 1 четверть 2022г. |
| `album-rezultaty-ekzamenov-sace-stage-2.html` | Результаты экзаменов SACE Stage 2 |
| `album-2021-novogodniy-prazdnik.html` | Новогодний праздник 2021г. |
| `album-2021-12-05-zanyatiya.html` | Занятия 05.12.2021 |
| `album-vypusk-2021.html` | Выпуск 2021 |
| `album-2021-10-22-zanyatiya.html` | Занятия 22.10.2021 |
| `album-2021-09-25-zanyatiya.html` | Занятия 25.09.2021 |
| `album-2021-09-18-zanyatiya.html` | Занятия 18.09.2021 |
| `album-2021-09-04-zanyatiya.html` | Занятия 04.09.2021 |
| `album-2021-08-28-zanyatiya.html` | Занятия 28.08.2021 |
| `album-2021-08-21-zanyatiya.html` | Занятия 21.08.2021 |
| `album-2021-08-14-zanyatiya.html` | Занятия 14.08.2021 |
| `album-2021-08-07-zanyatiya.html` | Занятия 07.08.2021 |
| `album-2021-07-03-zanyatiya.html` | Занятия 03.07.2021 |
| `album-2021-06-26-zanyatiya.html` | Занятия 26.06.2021 |
| `album-2021-06-19-zanyatiya.html` | Занятия 19.06.2021 |
| `album-2021-06-12-zanyatiya.html` | Занятия 12.06.2021 |
| `album-2021-06-05-zanyatiya.html` | Занятия 05.06.2021 |
| `album-2021-05-29-zanyatiya.html` | Занятия 29.05.2021 |
| `album-2021-05-22-zanyatiya.html` | Занятия 22.05.2021 |
| `album-2021-05-15-zanyatiya.html` | Занятия 15.05.2021 |
| `album-2021-05-08-zanyatiya.html` | Занятия 08.05.2021 |
| `album-2021-05-01-zanyatiya.html` | Занятия 01.05.2021 |
| `album-2021-04-10-zanyatiya.html` | Занятия 10.04.2021 |
| `album-2021-03-27-zanyatiya.html` | Занятия 27.03.2021 |
| `album-2021-03-20-zanyatiya.html` | Занятия 20.03.2021 |
| `album-2021-03-13-zanyatiya.html` | Занятия 13.03.2021 |
| `album-2021-03-06-zanyatiya.html` | Занятия 06.03.2021 |
| `album-2021-02-27-zanyatiya.html` | Занятия 27.02.2021 |
| `album-2021-02-20-zanyatiya.html` | Занятия 20.02.2021 |

## Папки и служебные файлы

| Что | Описание |
|---|---|
| `albums.json` | Список альбомов от новых к старым. Первые шесть показываются на главной в блоке «Фото и видео» |
| `data/albums/` | Данные новых альбомов (название, текст, список фото, видео), по одному файлу на альбом |
| `docs/` | Документы для скачивания: `pravila-uchenikov.pdf` (Code of Conduct Policy), открывается из меню «Правила учеников» |
| `images/albums/` | Фото из альбомов (`pNNNN.jpg`), в подпапке `t/` уменьшенные копии для плиток |
| `images/gallery/` | Рисунки из галереи «Работы наших художников» (`oNN.jpg` старые, `NN.jpg` новые), в подпапке `t/` уменьшенные копии |
| `icons/` | Значки сайта в формате SVG (отдельные файлы) |
| `.nojekyll` | Служебный файл, нужен для работы GitHub Pages. Не удалять |

Новые альбомы добавляются через страницу `novyi-albom.html` (см. `KAK-DOBAVIT-ALBOM.md`). Видео находятся на YouTube и вставлены в страницы альбомов.

## Заметки

* Ссылки между страницами относительные, поэтому сайт работает на любом адресе, в том числе на своём домене.
* Страницы «Учебники» — страница uchebniki.html; «Правила учеников» открывает PDF, «Community Language Schools SA Policy» ведёт на сайт политик CLSSA.
