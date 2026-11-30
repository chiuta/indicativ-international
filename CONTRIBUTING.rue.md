# Прінос — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · **Русиньскый язык** · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версія: 0.2.1 · Остатня актуалізація: 2026-11-20

1. Зробте fork того репозиторію.
2. Скопіруйте `data/packs/example.json` до `data/packs/<your-pack-id>.json` (мено датотекы є id пакета) і выплньте го, або переробте таблічку на пакет з `node scripts/import_csv.mjs` (видзте `docs/contributor-guide.md`).
3. Пустіть `python3 scripts/validate.py` і `npm test`, потім `node scripts/build.mjs`, жебы пакет быв у `index.html`.
4. Отворте pull request — прінос даных не потребує кодованя.
5. Кодованя не треба: найперше пробуйте пакет на сторінці (картка „Packs“, ґомбик „Import“), потім пошліте датотеку у issue або pull request; зуправитель го додасть до `data/packs/`.

## Правила

- Єден пакет = єдна датотека, названа по id пакета.
- Все наведьте жрідло.
- Присперавайте лем матеріал, котры можете правно ділити (ніч скопірованого текст под авторскым правом).
- Будьте добры: видзте Кодекс поведіня.

## Додаваня пакета питань

1. Найперше выберте жрідло. Пакет країны мусі походити з публічной базы питань тоты країны (або з другого жрідла, котре можете правно ділити): запишіте выданя, датум і веб-адресу. Не копіруйте з книжкы, курсу або веб-сторінкы, кідь єй ліценція не дозвоює; кідь не можете копіровати, напишіте оріґіналны питаня і повійте то у `source`.
2. Скопіруйте `data/packs/example.json` до `data/packs/<your-pack-id>.json`. Мено датотекы є id пакета: малы буквы, чіслицы і дефісы, наприклад `hu-ham-a`. Выплньте заглавя: `country`, `licence_class`, `lang`, `source`, `source_url`, `license` і правила `exam` лем кідь су офіційны правила публіковане (з їх жрідлом).
3. Додайте питаня: рукамі у датотеці, або з таблічкы зохраненой як CSV з `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (стовпцы і опції: `docs/contributor-guide.md`). Задержте офіційне нумеровання у `id` і `source`.
4. Провірте пакет проти офіційной базы (`docs/verify-against-official-bank.md`): кажды текст питаня, кажду одповідь і кажду правдиву одповідь; нагайте другу особу провірити пробу і напишіте у pull request, хто што і як провіряв.
5. Пустіть `python3 scripts/validate.py`, потім `node scripts/build.mjs` (вложі пакет до `index.html`) і `npm test`. Можете тыж пакет спробовати перед посланьом: отворте `index.html`, картка „Packs“, ґомбик „Import“.
6. Отворте pull request або issue і повійте, котре выданя сте хасновали і на яких условіях го можете ділити. Пакет без наведзеного жрідла ся не злучі.
