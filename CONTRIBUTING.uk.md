# Участь у проєкті — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · **Українська** · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версія: 0.2.1 · Останнє оновлення: 2026-11-20

1. Зробіть форк цього репозиторію.
2. Скопіюйте `data/packs/example.json` до `data/packs/<your-pack-id>.json` (назва файлу є ідентифікатором пакета) і заповніть його або перетворіть електронну таблицю на пакет за допомогою `node scripts/import_csv.mjs` (див. `docs/contributor-guide.md`).
3. Запустіть `python3 scripts/validate.py` і `npm test`, потім `node scripts/build.mjs`, щоб пакет потрапив до `index.html`.
4. Відкрийте pull request — внески даних не потребують програмування.
5. Програмування не потрібне: спершу спробуйте пакет на сторінці (вкладка «Пакети», кнопка «Імпорт»), потім надішліть файл у задачі або pull request; супровідник додасть його до `data/packs/`.

## Правила

- Один пакет = один файл, названий за ідентифікатором пакета.
- Завжди вказуйте джерело.
- Вносьте лише матеріал, яким ви можете законно ділитися (без скопійованого тексту, захищеного авторським правом).
- Будьте привітні: див. Кодекс поведінки.

## Додавання пакета запитань

1. Спершу оберіть джерело. Пакет країни повинен походити з публічного банку запитань цієї країни (або з іншого джерела, яким ви можете законно ділитися): запишіть видання, дату та вебадресу. Не копіюйте з книги, курсу чи вебсайту, якщо його ліцензія цього не дозволяє; якщо копіювати не можна, напишіть оригінальні запитання й скажіть про це в `source`.
2. Скопіюйте `data/packs/example.json` до `data/packs/<your-pack-id>.json`. Назва файлу є ідентифікатором пакета: малі літери, цифри та дефіси, наприклад `hu-ham-a`. Заповніть заголовок: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, а правила `exam` — лише тоді, коли офіційні правила опубліковано (з їхнім джерелом).
3. Додайте запитання: вручну у файлі або з електронної таблиці, збереженої як CSV, за допомогою `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (стовпці та параметри: `docs/contributor-guide.md`). Зберігайте офіційну нумерацію в `id` і `source`.
4. Звірте пакет з офіційним банком (`docs/verify-against-official-bank.md`): кожен текст запитання, кожну відповідь і кожну правильну відповідь; попросіть другу особу перевірити вибірку й напишіть у pull request, хто що перевіряв і як.
5. Запустіть `python3 scripts/validate.py`, потім `node scripts/build.mjs` (він поміщає пакет до `index.html`) і `npm test`. Ви також можете спробувати пакет, перш ніж надсилати його: відкрийте `index.html`, вкладка «Пакети», кнопка «Імпорт».
6. Відкрийте pull request або задачу й скажіть, яке видання ви використали та на яких умовах ви можете ним ділитися. Пакет без зазначеного джерела не зливається.
