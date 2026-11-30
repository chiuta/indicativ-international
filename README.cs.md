# INDICATIV International

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verze: 0.2.1 · Naposledy aktualizováno: 22. listopadu 2026

🌐 https://indicativ-international.chiuta.ro

> Banky otázek ke zkouškám radioamatérů pro každou zemi v jednom společném formátu.

Bez obchodování: bez sledování, bez reklam, bez účtů, funguje offline.

## Stav

Alfa, použitelné: jediný soubor `index.html` je trenažér a simulátor zkoušek pro otázky k radioamatérské licenci. Cvičí podle opakovacího plánu s pěti přihrádkami, spouští časově omezené zkušební testy s hranicí úspěšnosti a importuje balíčky otázek v jednom společném formátu JSON. Vestavěný balíček obsahuje 50 původních cvičných otázek napsaných pro tento projekt; není to oficiální banka otázek a zatím není zahrnut žádný balíček pro konkrétní zemi. Vše zůstává ve vašem prohlížeči, bez účtů, sledování a síťových požadavků.

## Co umí

- „Trénink“: vyberte balíček, téma a otázky k procvičování (splatné a nové, libovolná otázka nebo vaše slabá místa); každá odpověď se okamžitě zkontroluje a vysvětlí se zdrojem. Správné odpovědi se vracejí po 1, 3, 7, 14 a 30 dnech; špatné se vracejí dnes a ještě jednou na konci relace. Klávesy 1–6 nebo A–F vyberou odpověď, Enter pokračuje.
- „Zkouška“: časově omezený test náhodně vybraný z balíčku, s odpočtem, mapou otázek, „Označit ke kontrole“ a hranicí úspěšnosti; nic se nehodnotí, dokud neskončíte (nebo dokud nevyprší čas). Výsledek ukazuje skóre podle témat a otázky, na které jste odpověděli špatně; stejné semínko zkoušku zopakuje; zahájená zkouška pokračuje po opětovném načtení. Pravidla (otázky, minuty, hranice úspěšnosti, penalizace za špatné odpovědi) pocházejí z balíčku spolu se svým zdrojem; bez nich stránka používá cvičné výchozí hodnoty (20 otázek, 30 minut, 75 %).
- „Balíčky“: vestavěný cvičný balíček a balíčky, které importujete vložením JSON nebo výběrem souboru (nejvýše 8 najednou), každý se zdrojem, licencí a pravidly zkoušky; pokrok podle témat; stažení balíčku, vynulování jeho pokroku nebo odebrání; záloha pokroku do souboru a její načtení na jiném zařízení. Balíček s problémy se vypíše řádek po řádku a můžete importovat jen jeho platné otázky.
- Formát: vzorce v otázkách zapsané jako `f_{o}` nebo `10^{-6}`; malé kresby jako omezené SVG s textovou alternativou; volitelné osnovy se `syllabus_ref` u každé otázky; jeden soubor JSON na balíček v `data/packs/`, popsaný soubory `schema.json` a `docs/pack-format.md`.
- Nástroje pro přispěvatele: `scripts/validate.py` kontroluje balíčky stejnými pravidly jako stránka; `scripts/import_csv.mjs` změní tabulku uloženou jako CSV na balíček a uvede řádek každého problému; `scripts/pack_report.mjs` shrne balíček pro porovnání s oficiální bankou. Rozhraní je v osmi jazycích a lze je používat klávesnicí i čtečkou obrazovky.
- Instalovatelné jako aplikace a po první návštěvě dostupné offline, pokud je poskytováno přes HTTPS (service worker uchová stránku; nic jiného se neukládá ani neodesílá). Otevřené ze staženého souboru funguje stejně, bez instalace.

## Jak to funguje

- `schema.json` popisuje balíček; `scripts/validate.py` kontroluje každý soubor v `data/packs/` vůči němu a vůči pravidlům, která schéma nedokáže vyjádřit: soubor je pojmenován podle id balíčku, id a otázky jsou v rámci balíčku jedinečné, `syllabus_ref` existuje v osnovách, obrázky používají jen povolené prvky a pravidla zkoušky odpovídají balíčku.
- `src/engine.mjs` je jádro (bez obrazovky, bez sítě): validace, plán s pěti přihrádkami, fronty otázek, zkoušky vybírané ze semínka, hodnocení a soubory pokroku. `scripts/validate.py` a `scripts/import_csv.mjs` uplatňují stejná pravidla; testy porovnávají implementace na stejných případech.
- `src/ui.js`, `src/i18n.mjs` a `src/app.css` tvoří rozhraní; `scripts/build.mjs` sestaví jediný `index.html` ze `src/` a vloží do něj balíčky z `data/packs/` (všechny kromě `example.json`); `node scripts/build.mjs --check` selže, když je stránka zastaralá.
- Prohlížeč uchovává tři položky (importované balíčky, pokrok, rozpracovanou zkoušku); každá se při načtení stránky znovu zkontroluje, takže poškozený nebo nepřátelský uložený stav se ignoruje, není mu důvěřováno. Nic se nikam neodesílá.
- Testy: `npm test` (jádro, shoda validátorů, import CSV, texty rozhraní, data, dokumentace, sestavení) a testy v prohlížeči v hubu (osm jazyků, přístupnost, nepřátelský uložený stav, import, časování zkoušky). Vývoj vyžaduje Node.js 24 nebo novější a Python 3 s `jsonschema`; samotná stránka potřebuje jen prohlížeč znalý ES2017.
- `manifest.webmanifest`, `sw.js` a ikony vytváří `node scripts/build.mjs` prostřednictvím společné sady (`pwa` v `src/app.json`); `--check` je také ověřuje a `npm test` kontroluje, že manifest, verze service workeru a CSP odpovídají stránce.

## Upřímná omezení

- Vestavěný balíček je malá sada cvičných otázek napsaných s pomocí AI asistenta a ověřených výpočtem nebo učebnicovými fakty. Není to oficiální banka otázek a žádný zkoušející jej nezkontroloval.
- Není zahrnut žádný balíček pro zemi: veřejné banky otázek Maďarska, Itálie, Německa a dalších se zde nepodařilo stáhnout a ověřit, proto jsou úkolem pro přispěvatele. Každý balíček porovnejte s oficiální bankou, než mu uvěříte.
- Pravidla zkoušek (počet otázek, čas, hranice úspěšnosti) skutečných zemí nejsou zabudována. Balíček je může uvést spolu se zdrojem; bez toho simulátor používá cvičné výchozí hodnoty a úspěch zde nic nedokazuje o skutečné zkoušce.
- Opakovací schéma je jednoduché schéma s pěti přihrádkami a pevnými intervaly, nikoli vyladěný algoritmus. Pokrok zůstává v tomto prohlížeči; vymazání dat webu jej smaže, pokud jste si nestáhli zálohu.
- Mapování osnov je tak dobré jako balíček: stránka kontroluje, zda «syllabus_ref» v balíčku existuje, ale nedokáže posoudit, zda je mapování správné. Osnovy CEPT HAREC nejsou zahrnuty.
- Překlady rozhraní vznikly strojově a nekontrolovali je rodilí mluvčí; otázky se zobrazují v jazyce balíčku.

## Přispějte za 5 minut

1. Forkněte tento repozitář.
2. Zkopírujte `data/packs/example.json` do `data/packs/<your-pack-id>.json` (název souboru je id balíčku) a vyplňte jej, nebo změňte tabulku na balíček pomocí `node scripts/import_csv.mjs` (viz `docs/contributor-guide.md`).
3. Spusťte `python3 scripts/validate.py` a `npm test`, poté `node scripts/build.mjs`, aby byl balíček v `index.html`.
4. Otevřete pull request — příspěvky s daty nevyžadují programování.
5. Programování není potřeba: nejprve vyzkoušejte balíček na stránce (karta „Balíčky“, tlačítko „Importovat“), poté pošlete soubor v issue nebo pull requestu; správce jej přidá do `data/packs/`.

## Dobré první úkoly

Hotové úkoly najdete v `ISSUES_GOOD_FIRST.md`.

## Licence

Kód: MIT. Přispívaná data: uveďte jejich zdroj; vydávají se pod stejnou licencí, pokud soubor neuvádí jinak.

## Podpora

Pokud je tento projekt užitečný, můžete mi [koupit kávu](https://buymeacoffee.com/echo.of.the.strings).

## Přispěvatelé

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Přidejte se pomocí `@all-contributors please add @you for data` ve svém pull requestu.
