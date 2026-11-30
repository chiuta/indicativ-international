# Допринос — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · **Српски** · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Верзија: 0.2.1 · Последње ажурирање: 2026-11-20

1. Направите fork овог репозиторијума.
2. Копирајте `data/packs/example.json` у `data/packs/<your-pack-id>.json` (име датотеке је id пакета) и попуните га, или претворите табелу у пакет помоћу `node scripts/import_csv.mjs` (видети `docs/contributor-guide.md`).
3. Покрените `python3 scripts/validate.py` и `npm test`, затим `node scripts/build.mjs` да пакет буде у `index.html`.
4. Отворите pull request — доприноси подацима не захтевају програмирање.
5. Програмирање није потребно: прво испробајте пакет на страници (картица „Пакети”, дугме „Увези”), затим пошаљите датотеку у issue или pull request; одржавалац је додаје у `data/packs/`.

## Правила

- Један пакет = једна датотека, названа по id-у пакета.
- Увек наведите извор.
- Доприносите само материјалом који смете законито да делите (без копираног текста заштићеног ауторским правом).
- Будите љубазни: видети Кодекс понашања.

## Додавање пакета питања

1. Прво изаберите извор. Пакет земље мора потицати из јавне банке питања те земље (или из другог извора који смете законито да делите): запишите издање, датум и веб адресу. Не копирајте из књиге, курса или веб сајта осим ако то његова лиценца дозвољава; ако не можете да копирате, напишите оригинална питања и то наведите у `source`.
2. Копирајте `data/packs/example.json` у `data/packs/<your-pack-id>.json`. Име датотеке је id пакета: мала слова, цифре и цртице, на пример `hu-ham-a`. Попуните заглавље: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, а правила `exam` само када су службена правила објављена (са њиховим извором).
3. Додајте питања: ручно у датотеци, или из табеле сачуване као CSV помоћу `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (колоне и опције: `docs/contributor-guide.md`). Задржите службену нумерацију у `id` и `source`.
4. Проверите пакет према званичној банци (`docs/verify-against-official-bank.md`): сваки текст питања, сваки одговор и сваки тачан одговор; нека друга особа провери узорак, а у pull request-у напишите ко је шта проверио и како.
5. Покрените `python3 scripts/validate.py`, затим `node scripts/build.mjs` (он ставља пакет у `index.html`) и `npm test`. Пакет можете и испробати пре слања: отворите `index.html`, картица „Пакети”, дугме „Увези”.
6. Отворите pull request или issue и реците које сте издање користили и под којим условима га смете делити. Пакет без наведеног извора се не спаја.
