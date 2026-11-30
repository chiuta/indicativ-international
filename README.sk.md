# INDICATIV International

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzia: 0.2.1 · Posledná aktualizácia: 22. novembra 2026

🌐 https://indicativ-international.chiuta.ro

> Banky otázok ku skúškam rádioamatérov pre každú krajinu v jednom spoločnom formáte.

Bez obchodovania: bez sledovania, bez reklám, bez účtov, funguje offline.

## Stav

Alfa, použiteľné: jediný súbor `index.html` je trenažér a simulátor skúšok pre otázky k rádioamatérskej licencii. Cvičí podľa opakovacieho plánu s piatimi škatuľkami, spúšťa časovo obmedzené skúšobné testy s hranicou úspešnosti a importuje balíky otázok v jednom spoločnom formáte JSON. Vstavaný balík obsahuje 50 pôvodných cvičných otázok napísaných pre tento projekt; nie je to oficiálna banka otázok a zatiaľ nie je zahrnutý žiadny balík pre konkrétnu krajinu. Všetko zostáva vo vašom prehliadači, bez účtov, sledovania a sieťových požiadaviek.

## Čo robí

- „Tréning“: vyberte balík, tému a otázky na precvičovanie (splatné a nové, ľubovoľná otázka alebo vaše slabé miesta); každá odpoveď sa hneď skontroluje a vysvetlí so zdrojom. Správne odpovede sa vracajú po 1, 3, 7, 14 a 30 dňoch; nesprávne sa vracajú dnes a ešte raz na konci relácie. Klávesy 1–6 alebo A–F vyberú odpoveď, Enter pokračuje.
- „Skúška“: časovo obmedzený test náhodne vybraný z balíka, s odpočtom, mapou otázok, „Označiť na kontrolu“ a hranicou úspešnosti; nič sa nehodnotí, kým neskončíte (alebo kým nevyprší čas). Výsledok ukazuje skóre podľa tém a otázky, na ktoré ste odpovedali nesprávne; rovnaké semienko zopakuje skúšku; začatá skúška pokračuje po opätovnom načítaní. Pravidlá (otázky, minúty, hranica úspešnosti, penalizácia za nesprávne odpovede) pochádzajú z balíka spolu so zdrojom; bez nich stránka používa cvičné predvolené hodnoty (20 otázok, 30 minút, 75 %).
- „Balíky“: vstavaný cvičný balík a balíky, ktoré importujete vložením JSON alebo výberom súboru (najviac 8 naraz), každý so zdrojom, licenciou a pravidlami skúšky; pokrok podľa tém; stiahnutie balíka, vynulovanie jeho pokroku alebo odstránenie; záloha pokroku do súboru a jeho načítanie na inom zariadení. Balík s problémami sa vypíše riadok po riadku a môžete importovať iba jeho platné otázky.
- Formát: vzorce v otázkach zapísané ako `f_{o}` alebo `10^{-6}`; malé kresby ako obmedzené SVG s textovou alternatívou; voliteľné osnovy s `syllabus_ref` pri každej otázke; jeden súbor JSON na balík v `data/packs/`, opísaný súbormi `schema.json` a `docs/pack-format.md`.
- Nástroje pre prispievateľov: `scripts/validate.py` kontroluje balíky rovnakými pravidlami ako stránka; `scripts/import_csv.mjs` premení tabuľku uloženú ako CSV na balík a uvedie riadok každého problému; `scripts/pack_report.mjs` zhrnie balík na porovnanie s oficiálnou bankou. Rozhranie je v ôsmich jazykoch a dá sa používať klávesnicou aj čítačkou obrazovky.
- Inštalovateľné ako aplikácia a po prvej návšteve dostupné offline, ak sa poskytuje cez HTTPS (service worker uchová stránku; nič iné sa neukladá ani neodosiela). Otvorené zo stiahnutého súboru funguje rovnako, bez inštalácie.

## Ako to funguje

- `schema.json` opisuje balík; `scripts/validate.py` kontroluje každý súbor v `data/packs/` voči nemu a voči pravidlám, ktoré schéma nevie vyjadriť: súbor je pomenovaný podľa id balíka, id a otázky sú v rámci balíka jedinečné, `syllabus_ref` existuje v osnovách, obrázky používajú iba povolené prvky a pravidlá skúšky zodpovedajú balíku.
- `src/engine.mjs` je jadro (bez obrazovky, bez siete): validácia, plán s piatimi škatuľkami, fronty otázok, skúšky vyberané zo semienka, hodnotenie a súbory pokroku. `scripts/validate.py` a `scripts/import_csv.mjs` uplatňujú rovnaké pravidlá; testy porovnávajú implementácie na rovnakých prípadoch.
- `src/ui.js`, `src/i18n.mjs` a `src/app.css` tvoria rozhranie; `scripts/build.mjs` zostaví jediný `index.html` zo `src/` a vloží do neho balíky z `data/packs/` (všetky okrem `example.json`); `node scripts/build.mjs --check` zlyhá, keď je stránka zastaraná.
- Prehliadač uchováva tri položky (importované balíky, pokrok, rozpracovanú skúšku); každá sa pri načítaní stránky znova skontroluje, takže poškodený alebo nepriateľský uložený stav sa ignoruje, nie je mu dôverované. Nič sa nikam neodosiela.
- Testy: `npm test` (jadro, zhoda validátorov, import CSV, texty rozhrania, dáta, dokumentácia, zostavenie) a testy v prehliadači v hube (osem jazykov, prístupnosť, nepriateľský uložený stav, import, časovanie skúšky). Vývoj vyžaduje Node.js 24 alebo novší a Python 3 s `jsonschema`; samotná stránka potrebuje iba prehliadač podporujúci ES2017.
- `manifest.webmanifest`, `sw.js` a ikony vytvára `node scripts/build.mjs` prostredníctvom spoločnej súpravy (`pwa` v `src/app.json`); `--check` ich tiež overuje a `npm test` kontroluje, či manifest, verzia service workera a CSP zodpovedajú stránke.

## Úprimné obmedzenia

- Vstavaný balík je malá sada cvičných otázok napísaných s pomocou AI asistenta a overených výpočtom alebo učebnicovými faktami. Nie je to oficiálna banka otázok a žiadny skúšajúci ju neskontroloval.
- Nie je zahrnutý žiadny balík pre krajinu: verejné banky otázok Maďarska, Talianska, Nemecka a ďalších sa tu nepodarilo stiahnuť a overiť, preto sú úlohou pre prispievateľov. Každý balík porovnajte s oficiálnou bankou, skôr než mu uveríte.
- Pravidlá skúšok (počet otázok, čas, hranica úspešnosti) skutočných krajín nie sú zabudované. Balík ich môže uviesť spolu so zdrojom; bez toho simulátor používa cvičné predvolené hodnoty a úspech tu nič nedokazuje o skutočnej skúške.
- Opakovacia schéma je jednoduchá schéma s piatimi škatuľkami a pevnými intervalmi, nie vyladený algoritmus. Pokrok zostáva v tomto prehliadači; vymazanie údajov stránky ho zmaže, ak ste si nestiahli zálohu.
- Mapovanie osnov je také dobré ako balík: stránka kontroluje, či «syllabus_ref» v balíku existuje, ale nevie posúdiť, či je mapovanie správne. Osnovy CEPT HAREC nie sú zahrnuté.
- Preklady rozhrania vznikli strojovo a nekontrolovali ich rodení hovoriaci; otázky sa zobrazujú v jazyku balíka.

## Prispejte za 5 minút

1. Forknite tento repozitár.
2. Skopírujte `data/packs/example.json` do `data/packs/<your-pack-id>.json` (názov súboru je id balíka) a vyplňte ho, alebo premeňte tabuľku na balík pomocou `node scripts/import_csv.mjs` (pozri `docs/contributor-guide.md`).
3. Spustite `python3 scripts/validate.py` a `npm test`, potom `node scripts/build.mjs`, aby bol balík v `index.html`.
4. Otvorte pull request — príspevky s dátami nevyžadujú programovanie.
5. Programovanie nie je potrebné: najprv vyskúšajte balík na stránke (karta „Balíky“, tlačidlo „Importovať“), potom pošlite súbor v issue alebo pull requeste; správca ho pridá do `data/packs/`.

## Dobré prvé úlohy

Hotové úlohy nájdete v `ISSUES_GOOD_FIRST.md`.

## Licencia

Kód: MIT. Prispievané dáta: uveďte ich zdroj; vydávajú sa pod rovnakou licenciou, pokiaľ súbor neuvádza inak.

## Podpora

Ak je tento projekt užitočný, môžete mi [kúpiť kávu](https://buymeacoffee.com/echo.of.the.strings).

## Prispievatelia

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pridajte sa pomocou `@all-contributors please add @you for data` vo svojom pull requeste.
