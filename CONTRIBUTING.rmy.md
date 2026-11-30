# Kontribucia — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · **Romani čhib** · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versia: 0.2.1 · Palutno paruvipe: 2026-11-20

1. Fork-in kaja repozitorie.
2. Kopiin `data/packs/example.json` ke `data/packs/<your-pack-id>.json` (o anav le fișierosko si o id le paketosko) thaj pher les, vaj kere katar jekh spreadsheet jekh paketo le `node scripts/import_csv.mjs` (dikh `docs/contributor-guide.md`).
3. Ćel `python3 scripts/validate.py` thaj `npm test`, atunči `node scripts/build.mjs` te avel o paketo ando `index.html`.
4. Putr jekh pull request — e kontribucie le datenge na kamen programiba.
5. Na kamel programiba: probin angluno o paketo ando phurd (tab “Packs”, buton “Import”), atunči bičhal o fișieri ande jekh issue vaj jekh pull request; jekh maintainer thovel les ke `data/packs/`.

## Rukha

- Jekh paketo = jekh fișieri, le anavesa pala o id le paketosko.
- Sagda ćhin jekh sursa.
- Del numa material save šaj te des legalo (bi kopiime lilvara le autoreskere zakonenca).
- Av lašo: dikh o Code of Conduct.

## Te thos jekh paketo le pučibenca

1. Alosar angluno e sursa. Jekh paketo le themeskoro si te avel katar e publiko banka le pučibengiri kodole themeskiri (vaj katar aver sursa save šaj te des legalo): ramo e editia, e data thaj e web adresa. Ma kopiin katar jekh lil, jekh kursos vaj jekh web phurd te na mukhel la lesko licenca; te na šaj te kopiines, ramo originalne pučiba thaj phen kodo ando `source`.
2. Kopiin `data/packs/example.json` ke `data/packs/<your-pack-id>.json`. O anav le fișierosko si o id le paketosko: tikne literi, cifri thaj hyphen-a, sar e misal `hu-ham-a`. Pher o header: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, thaj e `exam` rukha numa kana e oficiale rukha si publikime (lengere sursasa).
3. Thov e pučiba: le vastenca ando fișieri, vaj katar jekh spreadsheet thovdo sar CSV le `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (kolone thaj opcie: `docs/contributor-guide.md`). Ačhav e oficialo numeroripe ando `id` thaj `source`.
4. Dikh o paketo pala e oficialo banka (`docs/verify-against-official-bank.md`): sako lilvaro le pučibasko, sako rezposta thaj sako ćaći rezposta; mang jekh dujto manuš te dikhel jekh sample, thaj ramo ando pull request ko so dikhlas thaj sar.
5. Ćel `python3 scripts/validate.py`, atunči `node scripts/build.mjs` (čhivel o paketo ando `index.html`) thaj `npm test`. Šaj ni te probines o paketo angla te bičhales les: putr `index.html`, tab “Packs”, buton “Import”.
6. Putr jekh pull request vaj jekh issue thaj phen save editia folosisardan thaj tele save kondicie šaj te des la. Jekh paketo bi phendi sursa na si lelo andre.
