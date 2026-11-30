# Как внести вклад — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · **Русский** · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версия: 0.2.1 · Последнее обновление: 2026-11-20

1. Сделайте форк этого репозитория.
2. Скопируйте `data/packs/example.json` в `data/packs/<your-pack-id>.json` (имя файла — это идентификатор набора) и заполните его либо превратите таблицу в набор с помощью `node scripts/import_csv.mjs` (см. `docs/contributor-guide.md`).
3. Выполните `python3 scripts/validate.py` и `npm test`, затем `node scripts/build.mjs`, чтобы набор попал в `index.html`.
4. Откройте запрос на слияние — вклад в данные не требует программирования.
5. Программирование не нужно: сначала попробуйте набор на странице (вкладка «Наборы», кнопка «Импорт»), затем отправьте файл в задаче или запросе на слияние; сопровождающий добавит его в `data/packs/`.

## Правила

- Один набор = один файл, названный по идентификатору набора.
- Всегда указывайте источник.
- Вносите только тот материал, которым вы вправе делиться по закону (никакого скопированного текста, защищённого авторским правом).
- Будьте доброжелательны: см. Кодекс поведения.

## Добавление набора вопросов

1. Сначала выберите источник. Набор для страны должен происходить из публичного банка вопросов этой страны (или из другого источника, которым вы вправе делиться): запишите издание, дату и веб-адрес. Не копируйте из книги, курса или веб-сайта, если его лицензия этого не допускает; если копировать нельзя, пишите оригинальные вопросы и укажите это в `source`.
2. Скопируйте `data/packs/example.json` в `data/packs/<your-pack-id>.json`. Имя файла — это идентификатор набора: строчные буквы, цифры и дефисы, например `hu-ham-a`. Заполните заголовок: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, а правила `exam` — только когда официальные правила опубликованы (с их источником).
3. Добавьте вопросы: вручную в файле или из таблицы, сохранённой как CSV, с помощью `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (столбцы и параметры: `docs/contributor-guide.md`). Сохраняйте официальную нумерацию в `id` и `source`.
4. Сверьте набор с официальным банком (`docs/verify-against-official-bank.md`): каждый текст вопроса, каждый ответ и каждый правильный ответ; пусть второй человек проверит выборку, и напишите в запросе на слияние, кто что и как проверял.
5. Выполните `python3 scripts/validate.py`, затем `node scripts/build.mjs` (он помещает набор в `index.html`) и `npm test`. Вы также можете попробовать набор до отправки: откройте `index.html`, вкладка «Наборы», кнопка «Импорт».
6. Откройте запрос на слияние или задачу и укажите, какое издание вы использовали и на каких условиях вы вправе им делиться. Набор без указанного источника не принимается.
