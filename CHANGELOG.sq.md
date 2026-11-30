# Ditari i ndryshimeve

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · **Shqip** · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formati: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kur shfletuesi bllokon ose nuk ka ruajtje (`localStorage`/`sessionStorage` hedhin gabim ose mungojnë), faqja tani niset me ruajtje të përkohshme në memorie në vend që të ndalojë; të dhënat nuk mbahen pasi faqja mbyllet.
- fff-kit 1.8.1: udhëzuesi që zmadhon kontrollet e vogla në 44 px tani mat edhe gjerësinë e trupit të faqes dhe të prindit, kështu që një rresht butonash nuk mund të dalë më jashtë ekranit (grupi lihet i paprekur kur zmadhimi do ta bënte shumë të gjerë).

## [0.2.0] - 2026-11-17

### Added
- Motori te `src/engine.mjs`: validim i paketave dhe figurave, orari i përsëritjes me pesë kuti, radhë pyetjesh, provime të nxjerra nga një farë, vlerësim dhe skedarë ecurie.
- Faqja: skedat “Stërvitu”, “Provim”, “Paketa” dhe “Udhëzues” në tetë gjuhë; shkurtore tastiere, njoftime për lexuesit e ekranit, një kohëmatës provimi që mbijeton një rinisje; import, shkarkim, rivendosje dhe heqje paketash; një kopje rezervë e ecurisë.
- Një paketë praktike e brendshme me 50 pyetje origjinale (me shpjegime, formula dhe dy figura), shkruar për këtë projekt me një asistent AI dhe kontrolluar me llogaritje; nuk është bankë zyrtare pyetjesh.
- Formati i përbashkët i paketave: `schema.json`, shablloni `data/packs/example.json` dhe `docs/pack-format.md` (anglisht dhe rumanisht).
- `scripts/validate.py` zbaton të njëjtat rregulla si faqja; testet e krahasojnë me motorin në të njëjtat raste.
- `scripts/import_csv.mjs`: një fletë llogaritjeje e ruajtur si CSV bëhet paketë, dhe çdo problem emërton rreshtin e tij në skedar.
- `scripts/pack_report.mjs`: një përmbledhje e një pakete (numërime, numra zyrtarë që mungojnë, pozicionet e përgjigjeve të sakta, një listim teksti, një mostër e rastësishme) për ta kontrolluar kundrejt bankës zyrtare.
- `docs/contributor-guide.md` dhe `docs/verify-against-official-bank.md` (anglisht dhe rumanisht).
- Teste: `npm test` dhe teste shfletuesi në hub.
- `src/` dhe `scripts/build.mjs`: `index.html` i vetëm tani ndërtohet nga burimet me paketat të ngulitura, dhe `--check` e verifikon.
- ISSUES_GOOD_FIRST dhe CODE_OF_CONDUCT u përkthyen në të tetë gjuhët.
- README në anglisht, rumanisht, frëngjisht, italisht, spanjisht, portugalisht, gjermanisht dhe hungarisht: seksionet e gjendjes dhe të shtrirjes së planifikuar (nga `ISSUES_GOOD_FIRST.md`).
- I instalueshëm (PWA): `manifest.webmanifest`, `sw.js` dhe ikona të gjeneruara nga kiti i përbashkët (`fff-kit/pwa`); faqja funksionon jashtë linje pas vizitës së parë mbi HTTPS.

### Changed
- Workflow-ja ekzekutohet në Ubuntu 26.04 me Node.js 26 dhe ekzekuton edhe testet, kontrollin e ndërtimit dhe validimin.
- Të dhënat tani janë paketa: `data/packs/example.json` zëvendëson `data/questions/example.json`, dhe një paketë është një skedar me emrin e identifikuesit të saj; `scripts/validate.py`, hapat e README dhe shabllonet ndryshuan sipas kësaj.
- Lista e çështjeve të mira për fillim tani përmban detyrat që mbeten (paketa vendesh, program mësimor, rishikime); stërvituesi, simulatori i provimit, figurat dhe kontrolli i `correct` që listonte më parë tani ekzistojnë.

## [0.1.0] - 2026-11-13

### Added
- Skeleti fillestar: struktura, skema e të dhënave ose shembujt e parë, udhëzues kontributi në tetë gjuhë.
