# Doprinos — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · **Hrvatski** · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verzija: 0.2.1 · Zadnje ažuriranje: 2026-11-20

1. Forkajte ovaj repozitorij.
2. Kopirajte `data/packs/example.json` u `data/packs/<your-pack-id>.json` (naziv datoteke je id paketa) i popunite ga ili pretvorite proračunsku tablicu u paket pomoću `node scripts/import_csv.mjs` (vidi `docs/contributor-guide.md`).
3. Pokrenite `python3 scripts/validate.py` i `npm test`, zatim `node scripts/build.mjs` kako bi paket bio u `index.html`.
4. Otvorite pull request — doprinosi podacima ne zahtijevaju programiranje.
5. Programiranje nije potrebno: prvo isprobajte paket na stranici (kartica „Packs”, gumb „Import”), zatim pošaljite datoteku u issueu ili pull requestu; održavatelj je dodaje u `data/packs/`.

## Pravila

- Jedan paket = jedna datoteka, nazvana prema id-u paketa.
- Uvijek navedite izvor.
- Doprinosite samo građom koju smijete zakonito dijeliti (bez kopiranog teksta zaštićenog autorskim pravom).
- Budite ljubazni: vidi Kodeks ponašanja.

## Dodavanje paketa pitanja

1. Najprije odaberite izvor. Paket neke države mora potjecati iz javne banke pitanja te države (ili iz drugog izvora koji smijete zakonito dijeliti): zapišite izdanje, datum i web-adresu. Ne kopirajte iz knjige, tečaja ili web-stranice osim ako to dopušta njezina licenca; ako ne možete kopirati, napišite izvorna pitanja i recite to u `source`.
2. Kopirajte `data/packs/example.json` u `data/packs/<your-pack-id>.json`. Naziv datoteke je id paketa: mala slova, znamenke i crtice, na primjer `hu-ham-a`. Popunite zaglavlje: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, a pravila `exam` samo kada su službena pravila objavljena (s njihovim izvorom).
3. Dodajte pitanja: ručno u datoteci ili iz proračunske tablice spremljene kao CSV pomoću `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (stupci i opcije: `docs/contributor-guide.md`). Zadržite službeno numeriranje u `id` i `source`.
4. Provjerite paket prema službenoj banci (`docs/verify-against-official-bank.md`): svaki tekst pitanja, svaki odgovor i svaki točan odgovor; neka druga osoba provjeri uzorak i u pull requestu napišite tko je što i kako provjerio.
5. Pokrenite `python3 scripts/validate.py`, zatim `node scripts/build.mjs` (stavlja paket u `index.html`) i `npm test`. Paket možete isprobati i prije slanja: otvorite `index.html`, kartica „Packs”, gumb „Import”.
6. Otvorite pull request ili issue i recite koje ste izdanje koristili i pod kojim uvjetima ga smijete dijeliti. Paket bez navedenog izvora ne spaja se.
