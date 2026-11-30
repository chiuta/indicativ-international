# Принос — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · **Български** · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версия: 0.2.1 · Последно обновяване: 2026-11-20

1. Направете fork на това хранилище.
2. Копирайте `data/packs/example.json` в `data/packs/<your-pack-id>.json` (името на файла е идентификаторът на пакета) и го попълнете, или превърнете електронна таблица в пакет с `node scripts/import_csv.mjs` (вижте `docs/contributor-guide.md`).
3. Изпълнете `python3 scripts/validate.py` и `npm test`, после `node scripts/build.mjs`, за да попадне пакетът в `index.html`.
4. Отворете pull request — приносът на данни не изисква програмиране.
5. Не е нужно програмиране: първо опитайте пакета на страницата (раздел „Пакети“, бутон „Импорт“), после изпратете файла в issue или pull request; поддържащият го добавя в `data/packs/`.

## Правила

- Един пакет = един файл, наименуван по идентификатора на пакета.
- Винаги цитирайте източник.
- Допринасяйте само материал, който можете законно да споделяте (без копиран текст, защитен с авторско право).
- Бъдете любезни: вижте Кодекса за поведение.

## Добавяне на пакет с въпроси

1. Първо изберете източника. Пакетът за държава трябва да идва от публичната банка с въпроси на тази държава (или от друг източник, който можете законно да споделяте): запишете изданието, датата и уеб адреса. Не копирайте от книга, курс или уебсайт, освен ако лицензът му не го позволява; ако не можете да копирате, напишете оригинални въпроси и го кажете в `source`.
2. Копирайте `data/packs/example.json` в `data/packs/<your-pack-id>.json`. Името на файла е идентификаторът на пакета: малки букви, цифри и тирета, например `hu-ham-a`. Попълнете заглавната част: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, и правилата на `exam` само когато официалните правила са публикувани (с източника им).
3. Добавете въпросите: на ръка във файла или от електронна таблица, запазена като CSV, с `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (колони и опции: `docs/contributor-guide.md`). Запазете официалната номерация в `id` и `source`.
4. Сверете пакета с официалната банка (`docs/verify-against-official-bank.md`): всеки текст на въпрос, всеки отговор и всеки верен отговор; нека втори човек провери извадка и напишете в pull request кой какво е проверил и как.
5. Изпълнете `python3 scripts/validate.py`, после `node scripts/build.mjs` (поставя пакета в `index.html`) и `npm test`. Можете да опитате пакета и преди да го изпратите: отворете `index.html`, раздел „Пакети“, бутон „Импорт“.
6. Отворете pull request или issue и кажете кое издание сте използвали и при какви условия можете да го споделяте. Пакет без посочен източник не се слива.
