# INDICATIV International

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

Versio: 0.2.1 · Laste ĝisdatigita: 2026-11-22

🌐 https://indicativ-international.chiuta.ro

> Demandobankoj por radioamatora ekzameno de ĉiu lando, en unu komuna formato.

Trade-free (sen komerco): sen spurado, sen reklamoj, sen kontoj, funkcias senkonekte.

## Stato

Alfa, uzebla: la sola dosiero `index.html` estas trejnilo kaj ekzamen-simulilo por demandoj de la radioamatora licenco. Ĝi ekzercas per ripetoplano kun kvin kestoj, aranĝas tempolimigitajn provekzamenojn kun sukcesa poentaro kaj enportas demandopakaĵojn en unu komuna JSON-formato. La enigita pakaĵo enhavas 50 originalajn ekzercajn demandojn verkitajn por tiu ĉi projekto; ĝi ne estas oficiala demandobanko, kaj neniu landa pakaĵo estas ankoraŭ inkluzivita. Ĉio restas en via retumilo, sen kontoj, spurado aŭ retaj petoj.

## Kion ĝi faras

- “Train” (Trejni): elektu pakaĵon, temon kaj kiujn demandojn ekzerci (la ĝistempajn kaj novajn, ajnan demandon, aŭ viajn malfortajn punktojn); ĉiu respondo estas kontrolata tuj kaj klarigata, kun sia fonto. Ĝustaj respondoj revenas post 1, 3, 7, 14 kaj 30 tagoj; malĝustaj revenas hodiaŭ kaj ankoraŭ unufoje ĉe la fino de la sesio. La klavoj 1–6 aŭ A–F elektas respondon, Enter pluiras.
- “Exam” (Ekzameno): tempolimigita testo hazarde elektita el la pakaĵo, kun retronombrado, demandomapo, “Mark for review” (Marki por revizio) kaj sukcesa poentaro; nenio estas taksata ĝis vi finas (aŭ la tempo finiĝas). La rezulto montras la poentaron laŭ temo kaj la demandojn, kiujn vi respondis malĝuste; la sama greno (seed) ripetas ekzamenon; ekzameno, kiun vi komencis, daŭras post reŝargo. La reguloj (demandoj, minutoj, sukcesa poentaro, puno por malĝustaj respondoj) venas el la pakaĵo kune kun sia fonto; sen ili la paĝo uzas ekzercajn defaŭltojn (20 demandoj, 30 minutoj, 75 %).
- “Packs” (Pakaĵoj): la enigita ekzerca pakaĵo kaj la pakaĵoj, kiujn vi enportas algluante JSON-on aŭ elektante dosieron (maksimume 8 samtempe), ĉiu kun sia fonto, licenco kaj ekzamenaj reguloj; progreso laŭ temo; elŝuti pakaĵon, rekomenci ĝian progreson aŭ forigi ĝin; savkopii vian progreson en dosieron kaj ŝargi ĝin en alia aparato. Pakaĵo kun problemoj estas listigita linio post linio, kaj vi povas enporti nur ĝiajn validajn demandojn.
- Formato: formuloj en demandoj skribitaj kiel `f_{o}` aŭ `10^{-6}`; malgrandaj desegnaĵoj kiel limigita SVG kun teksta alternativo; laŭvola instruplano per `syllabus_ref` ĉe ĉiu demando; unu JSON-dosiero por pakaĵo en `data/packs/`, priskribita de `schema.json` kaj `docs/pack-format.md`.
- Iloj por kontribuantoj: `scripts/validate.py` kontrolas la pakaĵojn per la samaj reguloj kiel la paĝo; `scripts/import_csv.mjs` konvertas kalkultabelon konservitan kiel CSV en pakaĵon kaj nomas la linion de ĉiu problemo; `scripts/pack_report.mjs` resumas pakaĵon por kontroli ĝin kontraŭ la oficiala banko. La interfaco ekzistas en ok lingvoj kaj uzeblas per klavaro kaj per ekranlegilo.
- Instalebla kiel apliko kaj disponebla senkonekte post la unua vizito, kiam servata per HTTPS (service worker konservas la paĝon; nenio alia estas konservata aŭ sendata). Malfermita el elŝutita dosiero ĝi funkcias same, sen instalo.

## Kiel ĝi funkcias

- `schema.json` priskribas pakaĵon; `scripts/validate.py` kontrolas ĉiun dosieron en `data/packs/` kontraŭ ĝi kaj kontraŭ la reguloj, kiujn skemo ne povas esprimi: la dosiero estas nomita laŭ la id de la pakaĵo, id-oj kaj demandoj estas unikaj ene de pakaĵo, `syllabus_ref` ekzistas en la instruplano, figuroj uzas nur la permesitajn elementojn kaj la ekzamenaj reguloj kongruas kun la pakaĵo.
- `src/engine.mjs` estas la motoro (sen ekrano, sen reto): validigo, la kvinkesta plano, la vicoj de demandoj, ekzamenoj elektitaj el greno (seed), taksado kaj la progresdosieroj. `scripts/validate.py` kaj `scripts/import_csv.mjs` aplikas la samajn regulojn; la testoj komparas la realigojn per la samaj kazoj.
- `src/ui.js`, `src/i18n.mjs` kaj `src/app.css` estas la interfaco; `scripts/build.mjs` konstruas la solan `index.html` el `src/` kaj enigas la pakaĵojn de `data/packs/` (ĉiujn krom `example.json`); `node scripts/build.mjs --check` malsukcesas kiam la paĝo estas malaktuala.
- La retumilo konservas tri enskribojn (enportitaj pakaĵoj, progreso, ekzameno survoje); ĉiu estas kontrolata denove kiam la paĝo ŝargiĝas, tiel ke difektita aŭ malamika konservita stato estas ignorata, ne fidata. Nenio estas sendata ien ajn.
- Testoj: `npm test` (motoro, paritato de la validigilo, CSV-enporto, tekstoj de la interfaco, datumoj, dokumentaro, konstruo) kaj retumilaj testoj en la hub (ok lingvoj, alirebleco, malamika konservita stato, enporto, tempomezurado de ekzameno). Evoluigo postulas Node.js 24 aŭ pli novan kaj Python 3 kun `jsonschema`; la paĝo mem bezonas nur retumilon, kiu konas ES2017.
- `manifest.webmanifest`, `sw.js` kaj la piktogramoj estas produktataj de `node scripts/build.mjs` per la komuna ilaro (`pwa` en `src/app.json`); `--check` kontrolas ankaŭ ilin, kaj `npm test` kontrolas, ke la manifesto, la versio de la service worker kaj la CSP kongruas kun la paĝo.

## Honestaj limoj

- La enigita pakaĵo estas malgranda aro de ekzercaj demandoj verkitaj kun AI-asistanto kaj kontrolitaj per kalkulo aŭ per lernolibraj faktoj. Ĝi ne estas oficiala demandobanko kaj neniu ekzamenanto reviziis ĝin.
- Neniu landa pakaĵo estas inkluzivita: la publikaj demandobankoj de Hungario, Italio, Germanio kaj aliaj ne povis esti elŝutitaj kaj kontrolitaj ĉi tie, do ili estas taskoj por kontribuantoj. Komparu ĉiun pakaĵon kun la oficiala banko antaŭ ol fidi ĝin.
- La ekzamenaj reguloj (nombro de demandoj, tempo, sukcesa poentaro) de realaj landoj ne estas enigitaj. Pakaĵo povas deklari ilin kune kun ilia fonto; sen tio la simulilo uzas ekzercajn defaŭltojn, kaj trapasi ĉi tie pruvas nenion pri reala ekzameno.
- La ripetoskemo estas simpla kvinkesta skemo kun fiksaj intervaloj, ne agordita algoritmo. Progreso restas en ĉi tiu retumilo; forviŝo de la retejaj datumoj ĝin forigas, krom se vi elŝutis savkopion.
- La mapado de la instruplano estas tiel bona kiel la pakaĵo: la paĝo kontrolas, ke «syllabus_ref» ekzistas en la pakaĵo, sed ne povas scii, ĉu la mapado estas ĝusta. La instruplano CEPT HAREC ne estas inkluzivita.
- La tradukoj de la interfaco estis verkitaj maŝine kaj ne estis reviziitaj de denaskaj parolantoj; demandoj estas montrataj en la lingvo de la pakaĵo.

## Kontribui en 5 minutoj

1. Fork-u (disbranĉigu) ĉi tiun deponejon (repository).
2. Kopiu `data/packs/example.json` al `data/packs/<your-pack-id>.json` (la dosiernomo estas la id de la pakaĵo) kaj plenigu ĝin, aŭ konvertu kalkultabelon en pakaĵon per `node scripts/import_csv.mjs` (vidu `docs/contributor-guide.md`).
3. Rulu `python3 scripts/validate.py` kaj `npm test`, poste `node scripts/build.mjs`, por ke la pakaĵo estu en `index.html`.
4. Malfermu pull request — datumaj kontribuoj ne postulas programadon.
5. Neniu programado necesas: unue provu la pakaĵon en la paĝo (langeto “Packs”, butono “Import”), poste sendu la dosieron en issue aŭ pull request; prizorganto aldonas ĝin al `data/packs/`.

## Bonaj unuaj taskoj

Vidu `ISSUES_GOOD_FIRST.md` por pretaj taskoj.

## Licenco

Kodo: MIT. Kontribuitaj datumoj: indiku ilian fonton; ili estas publikigitaj sub la sama licenco, krom se la dosiero diras alie.

## Subteno

Se ĉi tiu projekto utilas al vi, vi povas [aĉeti al mi kafon](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuantoj

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Aldonu vin per `@all-contributors please add @you for data` en via pull request.
