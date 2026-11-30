# Prispievanie — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · **Slovenčina** · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verzia: 0.2.1 · Naposledy aktualizované: 2026-11-20

1. Forknite tento repozitár.
2. Skopírujte `data/packs/example.json` do `data/packs/<your-pack-id>.json` (názov súboru je id balíka) a vyplňte ho, alebo zmeňte tabuľku na balík pomocou `node scripts/import_csv.mjs` (pozri `docs/contributor-guide.md`).
3. Spustite `python3 scripts/validate.py` a `npm test`, potom `node scripts/build.mjs`, aby bol balík v `index.html`.
4. Otvorte pull request — dátové príspevky nevyžadujú programovanie.
5. Programovanie nie je potrebné: vyskúšajte balík najprv na stránke (karta „Packs“, tlačidlo „Import“) a potom pošlite súbor v issue alebo pull requeste; správca ho pridá do `data/packs/`.

## Pravidlá

- Jeden balík = jeden súbor, pomenovaný podľa id balíka.
- Vždy uveďte zdroj.
- Prispievajte iba materiálom, ktorý môžete legálne zdieľať (žiadny skopírovaný text chránený autorským právom).
- Buďte láskaví: pozri Kódex správania.

## Pridanie balíka otázok

1. Najprv vyberte zdroj. Balík krajiny musí pochádzať z verejnej banky otázok tejto krajiny (alebo z iného zdroja, ktorý môžete legálne zdieľať): zapíšte si vydanie, dátum a webovú adresu. Nekopírujte z knihy, kurzu ani webovej stránky, pokiaľ to jej licencia nepovoľuje; ak nemôžete kopírovať, napíšte pôvodné otázky a uveďte to v `source`.
2. Skopírujte `data/packs/example.json` do `data/packs/<your-pack-id>.json`. Názov súboru je id balíka: malé písmená, číslice a spojovníky, napríklad `hu-ham-a`. Vyplňte hlavičku: `country`, `licence_class`, `lang`, `source`, `source_url`, `license` a pravidlá `exam` iba vtedy, keď sú oficiálne pravidlá zverejnené (s ich zdrojom).
3. Pridajte otázky: ručne v súbore, alebo z tabuľky uloženej ako CSV pomocou `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (stĺpce a voľby: `docs/contributor-guide.md`). Zachovajte oficiálne číslovanie v `id` a `source`.
4. Skontrolujte balík voči oficiálnej banke (`docs/verify-against-official-bank.md`): každý text otázky, každú odpoveď a každú správnu odpoveď; nechajte druhú osobu skontrolovať vzorku a v pull requeste uveďte, kto čo a ako skontroloval.
5. Spustite `python3 scripts/validate.py`, potom `node scripts/build.mjs` (vloží balík do `index.html`) a `npm test`. Balík môžete vyskúšať aj pred odoslaním: otvorte `index.html`, karta „Packs“, tlačidlo „Import“.
6. Otvorte pull request alebo issue a uveďte, ktoré vydanie ste použili a za akých podmienok ho môžete zdieľať. Balík bez uvedeného zdroja sa nezlúči.
