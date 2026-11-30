# Ŝanĝaro

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · **Esperanto** · [Latina](CHANGELOG.la.md)

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kiam la retumilo blokas aŭ mankas konservejon (`localStorage`/`sessionStorage` ĵetas eraron aŭ mankas), la paĝo nun startas per provizora konservejo en memoro anstataŭ halti; datumoj ne restas post la fermo de la paĝo.
- fff-kit 1.8.1: la gvidilo, kiu pligrandigas malgrandajn kontrolojn al 44 px, nun mezuras ankaŭ la larĝon de la paĝa korpo kaj de la gepatro, tiel ke vico de butonoj ne plu povas elflui el la ekrano (la grupo restas netuŝita, kiam pligrandigo igus ĝin tro larĝa).

## [0.2.0] - 2026-11-17

### Added
- La motoro en `src/engine.mjs`: validigo de pakoj kaj figuroj, la kvinkesta ripeta horaro, vicoj de demandoj, ekzamenoj tiritaj el semo, taksado kaj progresaj dosieroj.
- La paĝo: langetoj “Train”, “Exam”, “Packs” kaj “Guide” en ok lingvoj; klavaraj ŝparvojoj, anoncoj por ekranlegiloj, ekzamena tempomezurilo, kiu travivas reŝargon; importo, elŝuto, restarigo kaj forigo de pakoj; savkopio de la progreso.
- Enkonstruita ekzerca pako de 50 originalaj demandoj (kun klarigoj, formuloj kaj du figuroj), skribita por ĉi tiu projekto kun AI-asistanto kaj kontrolita per kalkulo; ĝi ne estas oficiala demandobanko.
- La komuna pakformato: `schema.json`, la ŝablono `data/packs/example.json` kaj `docs/pack-format.md` (angla kaj rumana).
- `scripts/validate.py` aplikas la samajn regulojn kiel la paĝo; la testoj komparas ĝin kun la motoro sur la samaj kazoj.
- `scripts/import_csv.mjs`: kalkultabelo konservita kiel CSV fariĝas pako, kaj ĉiu problemo nomas sian linion en la dosiero.
- `scripts/pack_report.mjs`: resumo de pako (nombroj, mankantaj oficialaj numeroj, pozicioj de la ĝustaj respondoj, teksta listo, hazarda specimeno) por kontroli ĝin kontraŭ la oficiala banko.
- `docs/contributor-guide.md` kaj `docs/verify-against-official-bank.md` (angla kaj rumana).
- Testoj: `npm test` kaj retumilaj testoj en la hub.
- `src/` kaj `scripts/build.mjs`: la unuopa `index.html` nun estas konstruita el fontoj kun enigitaj pakoj, kaj `--check` kontrolas ĝin.
- ISSUES_GOOD_FIRST kaj CODE_OF_CONDUCT tradukitaj en ĉiujn ok lingvojn.
- README en la angla, rumana, franca, itala, hispana, portugala, germana kaj hungara: sekcioj pri stato kaj planita amplekso (derivitaj el `ISSUES_GOOD_FIRST.md`).
- Instalebla (PWA): `manifest.webmanifest`, `sw.js` kaj piktogramoj generitaj de la komuna ilaro (`fff-kit/pwa`); la paĝo funkcias senrete post la unua vizito per HTTPS.

### Changed
- La laborfluo funkcias sur Ubuntu 26.04 kun Node.js 26 kaj ankaŭ ruligas la testojn, la konstrukontrolon kaj la validigon.
- La datumoj nun estas pakoj: `data/packs/example.json` anstataŭas `data/questions/example.json`, kaj unu pako estas unu dosiero nomita laŭ sia identigilo; `scripts/validate.py`, la paŝoj de la README kaj la ŝablonoj ŝanĝiĝis laŭe.
- La listo de bonaj unuaj problemoj nun enhavas la taskojn, kiuj restas (landaj pakoj, instruprogramo, revizioj); la trejnilo, la ekzamena simulilo, figuroj kaj la kontrolo de `correct`, kiujn ĝi antaŭe listigis, nun ekzistas.

## [0.1.0] - 2026-11-13

### Added
- Komenca skeleto: strukturo, datuma skemo aŭ unuaj ekzemploj, kontribuaj gvidiloj en ok lingvoj.
