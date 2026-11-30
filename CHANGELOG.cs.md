# Seznam změn

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · **Čeština** · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formát: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: když prohlížeč úložiště blokuje nebo nemá (`localStorage`/`sessionStorage` vyvolají chybu nebo chybí), stránka se nyní spustí s dočasným úložištěm v paměti místo zastavení; data se po zavření stránky neuchovají.
- fff-kit 1.8.1: pomůcka, která zvětšuje malé ovládací prvky na 44 px, nyní měří také šířku těla stránky a rodiče, takže řada tlačítek už nemůže přesáhnout obrazovku (skupina se nechá beze změny, pokud by zvětšení způsobilo, že by byla příliš široká).

## [0.2.0] - 2026-11-17

### Added
- Engine v `src/engine.mjs`: validace balíčků a obrázků, pětipřihrádkový plán opakování, fronty otázek, zkoušky losované ze seedu, hodnocení a soubory průběhu.
- Stránka: karty „Trénink“, „Zkouška“, „Balíčky“ a „Průvodce“ v osmi jazycích; klávesové zkratky, oznámení pro čtečky obrazovky, časovač zkoušky, který přežije opětovné načtení; import, stažení, reset a odstranění balíčků; záloha průběhu.
- Vestavěný cvičný balíček 50 původních otázek (s vysvětlivkami, vzorci a dvěma obrázky), napsaný pro tento projekt s pomocí AI asistenta a ověřený výpočtem; není to oficiální databanka otázek.
- Sdílený formát balíčků: `schema.json`, šablona `data/packs/example.json` a `docs/pack-format.md` (angličtina a rumunština).
- `scripts/validate.py` uplatňuje stejná pravidla jako stránka; testy ho porovnávají s enginem na stejných případech.
- `scripts/import_csv.mjs`: tabulka uložená jako CSV se stane balíčkem a každý problém uvádí svůj řádek v souboru.
- `scripts/pack_report.mjs`: souhrn balíčku (počty, chybějící oficiální čísla, pozice správných odpovědí, textový výpis, náhodný vzorek) pro porovnání s oficiální databankou.
- `docs/contributor-guide.md` a `docs/verify-against-official-bank.md` (angličtina a rumunština).
- Testy: `npm test` a testy v prohlížeči v hubu.
- `src/` a `scripts/build.mjs`: jediný `index.html` se nyní sestavuje ze zdrojů s vloženými balíčky a `--check` ho ověřuje.
- ISSUES_GOOD_FIRST a CODE_OF_CONDUCT přeloženy do všech osmi jazyků.
- README v angličtině, rumunštině, francouzštině, italštině, španělštině, portugalštině, němčině a maďarštině: sekce o stavu a plánovaném rozsahu (odvozené z `ISSUES_GOOD_FIRST.md`).
- Instalovatelné (PWA): `manifest.webmanifest`, `sw.js` a ikony generované sdílenou sadou (`fff-kit/pwa`); stránka po první návštěvě přes HTTPS funguje offline.

### Changed
- Workflow běží na Ubuntu 26.04 s Node.js 26 a spouští také testy, kontrolu sestavení a validaci.
- Data jsou nyní balíčky: `data/packs/example.json` nahrazuje `data/questions/example.json` a jeden balíček je jeden soubor pojmenovaný podle svého id; `scripts/validate.py`, kroky v README a šablony se podle toho změnily.
- Seznam úloh vhodných pro začátek nyní obsahuje zbývající úkoly (balíčky zemí, osnovy, revize); trenér, simulátor zkoušky, obrázky a kontrola `correct`, které dříve uváděl, nyní existují.

## [0.1.0] - 2026-11-13

### Added
- Úvodní kostra: struktura, datové schéma nebo první příklady, příručky pro přispěvatele v osmi jazycích.
