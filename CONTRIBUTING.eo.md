# Kontribui — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · **Esperanto** · [Latina](CONTRIBUTING.la.md)

Versio: 0.2.1 · Laste ĝisdatigita: 2026-11-20

1. Forku ĉi tiun deponejon.
2. Kopiu `data/packs/example.json` al `data/packs/<your-pack-id>.json` (la dosiernomo estas la pako-identigilo) kaj plenigu ĝin, aŭ konvertu kalkultabelon en pakon per `node scripts/import_csv.mjs` (vidu `docs/contributor-guide.md`).
3. Ruligu `python3 scripts/validate.py` kaj `npm test`, poste `node scripts/build.mjs`, por ke la pako estu en `index.html`.
4. Malfermu tirpeton (pull request) — datumaj kontribuoj ne bezonas programadon.
5. Neniu programado necesas: provu la pakon unue sur la paĝo (langeto “Packs”, butono “Import”), poste sendu la dosieron en problemo (issue) aŭ tirpeto; prizorganto aldonas ĝin al `data/packs/`.

## Reguloj

- Unu pako = unu dosiero, nomita laŭ la pako-identigilo.
- Ĉiam citu fonton.
- Kontribuu nur materialon, kiun vi laŭleĝe rajtas kunhavigi (neniu kopiita kopirajtigita teksto).
- Estu afabla: vidu la Konduto-Kodon.

## Aldono de demanda pako

1. Elektu la fonton unue. Lando-pako devas veni el la publika demandobanko de tiu lando (aŭ el alia fonto, kiun vi rajtas laŭleĝe kunhavigi): notu la eldonon, la daton kaj la retan adreson. Ne kopiu el libro, kurso aŭ retejo, krom se ĝia licenco permesas; se vi ne povas kopii, skribu originalajn demandojn kaj diru tion en `source`.
2. Kopiu `data/packs/example.json` al `data/packs/<your-pack-id>.json`. La dosiernomo estas la pako-identigilo: minuskloj, ciferoj kaj streketoj, ekzemple `hu-ham-a`. Plenigu la kapon: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, kaj la regulojn `exam` nur kiam la oficialaj reguloj estas publikigitaj (kun ilia fonto).
3. Aldonu la demandojn: permane en la dosiero, aŭ el kalkultabelo konservita kiel CSV per `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (kolumnoj kaj opcioj: `docs/contributor-guide.md`). Konservu la oficialan numeradon en `id` kaj `source`.
4. Kontrolu la pakon kontraŭ la oficiala banko (`docs/verify-against-official-bank.md`): ĉiun demandan tekston, ĉiun respondon kaj ĉiun ĝustan respondon; petu duan personon kontroli specimenon, kaj skribu en la tirpeto, kiu kontrolis kion kaj kiel.
5. Ruligu `python3 scripts/validate.py`, poste `node scripts/build.mjs` (ĝi metas la pakon en `index.html`) kaj `npm test`. Vi povas ankaŭ provi la pakon antaŭ ol sendi ĝin: malfermu `index.html`, langeto “Packs”, butono “Import”.
6. Malfermu tirpeton aŭ problemon kaj diru, kiun eldonon vi uzis kaj laŭ kiuj kondiĉoj vi rajtas kunhavigi ĝin. Pako sen deklarita fonto ne estas kunfandita.
