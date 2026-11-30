# Придонесување — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · **Македонски** · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Верзија: 0.2.1 · Последно ажурирање: 2026-11-20

1. Направете fork на ова складиште.
2. Копирајте го `data/packs/example.json` во `data/packs/<your-pack-id>.json` (името на датотеката е id на пакетот) и пополнете го, или претворете табела во пакет со `node scripts/import_csv.mjs` (видете `docs/contributor-guide.md`).
3. Извршете `python3 scripts/validate.py` и `npm test`, потоа `node scripts/build.mjs` за пакетот да биде во `index.html`.
4. Отворете pull request — придонесите со податоци не бараат програмирање.
5. Не е потребно програмирање: прво пробајте го пакетот на страницата (јазиче „Пакети“, копче „Увези“), потоа испратете ја датотеката во issue или pull request; одржувач ја додава во `data/packs/`.

## Правила

- Еден пакет = една датотека, именувана по id на пакетот.
- Секогаш наведете извор.
- Придонесувајте само материјал што законски смеете да го споделите (без копиран текст заштитен со авторски права).
- Бидете љубезни: видете го Кодексот на однесување.

## Додавање пакет прашања

1. Прво изберете го изворот. Пакетот за држава мора да потекнува од јавната банка на прашања на таа држава (или од друг извор што законски смеете да го споделите): запишете го изданието, датумот и веб-адресата. Не копирајте од книга, курс или веб-страница освен ако нејзината лиценца дозволува; ако не можете да копирате, напишете оригинални прашања и кажете го тоа во `source`.
2. Копирајте го `data/packs/example.json` во `data/packs/<your-pack-id>.json`. Името на датотеката е id на пакетот: мали букви, цифри и цртички, на пример `hu-ham-a`. Пополнете го заглавјето: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, и правилата на `exam` само кога официјалните правила се објавени (со нивниот извор).
3. Додајте ги прашањата: рачно во датотеката, или од табела зачувана како CSV со `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (колони и опции: `docs/contributor-guide.md`). Задржете ја официјалната нумерација во `id` и `source`.
4. Проверете го пакетот спрема официјалната банка (`docs/verify-against-official-bank.md`): секој текст на прашање, секој одговор и секој точен одговор; нека втор човек провери примерок и напишете во pull request-от кој што проверил и како.
5. Извршете `python3 scripts/validate.py`, потоа `node scripts/build.mjs` (го става пакетот во `index.html`) и `npm test`. Можете и да го пробате пакетот пред да го испратите: отворете `index.html`, јазиче „Пакети“, копче „Увези“.
6. Отворете pull request или issue и кажете кое издание сте го користеле и под кои услови смеете да го споделите. Пакет без наведен извор не се спојува.
