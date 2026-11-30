# Dnevnik promjena

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · **Hrvatski** · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kada preglednik blokira pohranu ili je nema (`localStorage`/`sessionStorage` bacaju iznimku ili nedostaju), stranica sada počinje s privremenom pohranom u memoriji umjesto da stane; podaci se ne čuvaju nakon zatvaranja stranice.
- fff-kit 1.8.1: vodič koji povećava male kontrole na 44 px sada mjeri i širinu tijela stranice i roditelja, pa red gumba više ne može iskliznuti sa zaslona (skupina se ne dira kada bi povećanje bilo preširoko).

## [0.2.0] - 2026-11-17

### Added
- Pogon u `src/engine.mjs`: provjera paketa i slika, raspored ponavljanja s pet kutija, redovi pitanja, ispiti izvučeni iz sjemena, ocjenjivanje i datoteke napretka.
- Stranica: kartice „Train”, „Exam”, „Packs” i „Guide” na osam jezika; tipkovnički prečaci, najave za čitače zaslona, mjerač vremena ispita koji preživljava ponovno učitavanje; uvoz, preuzimanje, poništavanje i uklanjanje paketa; sigurnosna kopija napretka.
- Ugrađeni paket za vježbu od 50 izvornih pitanja (s objašnjenjima, formulama i dvjema slikama), napisan za ovaj projekt uz AI asistenta i provjeren računanjem; nije službena banka pitanja.
- Zajednički format paketa: `schema.json`, predložak `data/packs/example.json` i `docs/pack-format.md` (engleski i rumunjski).
- `scripts/validate.py` primjenjuje ista pravila kao stranica; testovi ga uspoređuju s pogonom na istim slučajevima.
- `scripts/import_csv.mjs`: proračunska tablica spremljena kao CSV postaje paket, a svaki problem navodi svoj redak u datoteci.
- `scripts/pack_report.mjs`: sažetak paketa (brojevi, nedostajući službeni brojevi, položaji točnih odgovora, tekstualni popis, nasumični uzorak) radi usporedbe sa službenom bankom.
- `docs/contributor-guide.md` i `docs/verify-against-official-bank.md` (engleski i rumunjski).
- Testovi: `npm test` i testovi preglednika u hubu.
- `src/` i `scripts/build.mjs`: jedinstveni `index.html` sada se gradi iz izvora s ugrađenim paketima, a `--check` ga provjerava.
- ISSUES_GOOD_FIRST i CODE_OF_CONDUCT prevedeni na svih osam jezika.
- README na engleskom, rumunjskom, francuskom, talijanskom, španjolskom, portugalskom, njemačkom i mađarskom: odjeljci o statusu i planiranom opsegu (izvedeni iz `ISSUES_GOOD_FIRST.md`).
- Instalabilno (PWA): `manifest.webmanifest`, `sw.js` i ikone koje generira zajednički komplet (`fff-kit/pwa`); stranica radi izvan mreže nakon prvog posjeta preko HTTPS-a.

### Changed
- Tijek rada radi na Ubuntu 26.04 s Node.js 26 i također pokreće testove, provjeru izgradnje i provjeru valjanosti.
- Podaci su sada paketi: `data/packs/example.json` zamjenjuje `data/questions/example.json`, a jedan paket je jedna datoteka nazvana prema svojem id-u; `scripts/validate.py`, koraci u README-u i predlošci promijenjeni su u skladu s tim.
- Popis dobrih prvih zadataka sada sadrži preostale zadatke (paketi po državama, nastavni plan, pregledi); trener, simulator ispita, slike i provjera `correct` koje je prije navodio sada postoje.

## [0.1.0] - 2026-11-13

### Added
- Početni kostur: struktura, shema podataka ili prvi primjeri, vodiči za doprinos na osam jezika.
