# Jak přispívat — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · **Čeština** · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verze: 0.2.1 · Naposledy aktualizováno: 2026-11-20

1. Forkněte tento repozitář.
2. Zkopírujte `data/packs/example.json` do `data/packs/<your-pack-id>.json` (název souboru je id balíčku) a vyplňte ho, nebo převeďte tabulku na balíček pomocí `node scripts/import_csv.mjs` (viz `docs/contributor-guide.md`).
3. Spusťte `python3 scripts/validate.py` a `npm test`, poté `node scripts/build.mjs`, aby se balíček dostal do `index.html`.
4. Otevřete pull request — datové příspěvky nevyžadují programování.
5. Programování není potřeba: nejdřív balíček vyzkoušejte na stránce (karta „Balíčky“, tlačítko „Importovat“), poté soubor pošlete v issue nebo pull requestu; správce ho přidá do `data/packs/`.

## Pravidla

- Jeden balíček = jeden soubor, pojmenovaný podle id balíčku.
- Vždy uveďte zdroj.
- Přispívejte jen materiálem, který smíte legálně sdílet (žádný zkopírovaný text chráněný autorským právem).
- Buďte laskaví: viz Kodex chování.

## Přidání balíčku otázek

1. Nejdřív zvolte zdroj. Balíček země musí pocházet z veřejné databanky otázek dané země (nebo z jiného zdroje, který smíte legálně sdílet): zapište si vydání, datum a webovou adresu. Nekopírujte z knihy, kurzu ani webu, pokud to jeho licence nedovoluje; pokud kopírovat nelze, napište původní otázky a uveďte to ve `source`.
2. Zkopírujte `data/packs/example.json` do `data/packs/<your-pack-id>.json`. Název souboru je id balíčku: malá písmena, číslice a pomlčky, například `hu-ham-a`. Vyplňte hlavičku: `country`, `licence_class`, `lang`, `source`, `source_url`, `license` a pravidla `exam` jen tehdy, když jsou oficiální pravidla zveřejněna (s jejich zdrojem).
3. Přidejte otázky: ručně v souboru, nebo z tabulky uložené jako CSV pomocí `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (sloupce a volby: `docs/contributor-guide.md`). Oficiální číslování ponechte v `id` a `source`.
4. Zkontrolujte balíček proti oficiální databance (`docs/verify-against-official-bank.md`): každý text otázky, každou odpověď a každou správnou odpověď; nechte druhou osobu zkontrolovat vzorek a napište do pull requestu, kdo co a jak kontroloval.
5. Spusťte `python3 scripts/validate.py`, poté `node scripts/build.mjs` (vloží balíček do `index.html`) a `npm test`. Balíček můžete také vyzkoušet před odesláním: otevřete `index.html`, karta „Balíčky“, tlačítko „Importovat“.
6. Otevřete pull request nebo issue a uveďte, které vydání jste použili a za jakých podmínek ho smíte sdílet. Balíček bez uvedeného zdroje se nesloučí.
