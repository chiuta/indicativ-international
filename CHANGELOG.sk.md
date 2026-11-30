# Zoznam zmien

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · **Slovenčina** · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formát: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: keď prehliadač blokuje úložisko alebo ho nemá (`localStorage`/`sessionStorage` vyhadzujú chybu alebo chýbajú), stránka sa teraz spustí s dočasným úložiskom v pamäti namiesto zastavenia; dáta sa po zatvorení stránky neuchovajú.
- fff-kit 1.8.1: sprievodca, ktorý zväčšuje malé ovládacie prvky na 44 px, teraz meria aj šírku tela stránky a rodičovského prvku, takže rad tlačidiel už nemôže vybehnúť mimo obrazovky (skupina sa nechá nedotknutá, keď by zväčšenie spôsobilo príliš veľkú šírku).

## [0.2.0] - 2026-11-17

### Added
- Engine v `src/engine.mjs`: validácia balíkov a obrázkov, päťškatuľkový plán opakovania, rady otázok, skúšky losované zo seedu, hodnotenie a súbory pokroku.
- Stránka: karty „Train“, „Exam“, „Packs“ a „Guide“ v ôsmich jazykoch; klávesové skratky, oznamy pre čítačky obrazovky, časovač skúšky, ktorý prežije opätovné načítanie; import, sťahovanie, reset a odstraňovanie balíkov; záloha pokroku.
- Vstavaný cvičný balík 50 pôvodných otázok (s vysvetleniami, vzorcami a dvoma obrázkami), napísaný pre tento projekt s pomocou AI asistenta a skontrolovaný výpočtom; nie je to oficiálna banka otázok.
- Spoločný formát balíka: `schema.json`, šablóna `data/packs/example.json` a `docs/pack-format.md` (angličtina a rumunčina).
- `scripts/validate.py` uplatňuje rovnaké pravidlá ako stránka; testy ho porovnávajú s enginom na rovnakých prípadoch.
- `scripts/import_csv.mjs`: tabuľka uložená ako CSV sa stane balíkom a každý problém uvádza svoj riadok v súbore.
- `scripts/pack_report.mjs`: súhrn balíka (počty, chýbajúce oficiálne čísla, pozície správnych odpovedí, textový výpis, náhodná vzorka) na kontrolu voči oficiálnej banke.
- `docs/contributor-guide.md` a `docs/verify-against-official-bank.md` (angličtina a rumunčina).
- Testy: `npm test` a testy v prehliadači v hube.
- `src/` a `scripts/build.mjs`: jediný `index.html` sa teraz zostavuje zo zdrojov s vloženými balíkmi a `--check` ho overuje.
- ISSUES_GOOD_FIRST a CODE_OF_CONDUCT preložené do všetkých ôsmich jazykov.
- README v angličtine, rumunčine, francúzštine, taliančine, španielčine, portugalčine, nemčine a maďarčine: sekcie o stave a plánovanom rozsahu (odvodené z `ISSUES_GOOD_FIRST.md`).
- Inštalovateľné (PWA): `manifest.webmanifest`, `sw.js` a ikony generované zdieľanou súpravou (`fff-kit/pwa`); stránka po prvej návšteve cez HTTPS funguje offline.

### Changed
- Workflow beží na Ubuntu 26.04 s Node.js 26 a spúšťa aj testy, kontrolu zostavenia a validáciu.
- Dáta sú teraz balíky: `data/packs/example.json` nahrádza `data/questions/example.json` a jeden balík je jeden súbor pomenovaný podľa svojho id; `scripts/validate.py`, kroky v README a šablóny sa zodpovedajúco zmenili.
- Zoznam dobrých prvých úloh teraz obsahuje zostávajúce úlohy (balíky krajín, osnova, recenzie); trenažér, simulátor skúšky, obrázky a kontrola `correct`, ktoré predtým uvádzal, teraz existujú.

## [0.1.0] - 2026-11-13

### Added
- Úvodná kostra: štruktúra, dátová schéma alebo prvé príklady, príručky pre prispievateľov v ôsmich jazykoch.
