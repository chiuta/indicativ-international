# INDICATIV International

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

Versio: 0.2.1 · Ultima renovatio: 2026-11-22

🌐 https://indicativ-international.chiuta.ro

> Quaestionum thesauri ad examen radioamatorum pro omni terra, in una forma communi.

Trade-free (sine mercatura): sine vestigatione, sine publicitate, sine rationibus, etiam sine retiaculo operatur.

## Status

Alpha, utilis: unicum fasciculum `index.html` est exercitator et simulator examinis ad quaestiones licentiae radioamatorum. Exercet per ordinem repetitionis quinque arcarum, examina tempore definita cum nota transeundi agit, et fasciculos quaestionum in una forma JSON communi importat. Fasciculus inclusus quinquaginta quaestiones exercitationis originales continet, ad hoc propositum scriptas; non est thesaurus quaestionum officialis, nec ullus fasciculus nationalis adhuc inclusus est. Omnia in navigatro tuo manent, sine rationibus, sine vestigatione, sine petitionibus retialibus.

## Quid faciat

- “Train” (Exercere): fasciculum, materiam et quaestiones exercendas elige (debitas et novas, quamlibet quaestionem, vel tua infirma); omne responsum statim examinatur et explicatur, cum suo fonte. Responsa recta post 1, 3, 7, 14 et 30 dies redeunt; erronea hodie redeunt et iterum in fine sessionis. Claves 1–6 vel A–F responsum eligunt, Enter progreditur.
- “Exam” (Examen): probatio tempore definita, e fasciculo casu extracta, cum numeratione retrograda, tabula quaestionum, “Mark for review” (Nota ad recognoscendum) et nota transeundi; nihil aestimatur donec finias (vel tempus exeat). Eventus puncta per materiam et quaestiones erratas ostendit; idem semen (seed) examen repetit; examen inchoatum post renovationem paginae continuatur. Regulae (quaestiones, minuta, nota transeundi, poena pro erroribus) a fasciculo cum suo fonte veniunt; sine eis pagina praecepta exercitationis adhibet (20 quaestiones, 30 minuta, 75 %).
- “Packs” (Fasciculi): fasciculus exercitationis inclusus et fasciculi quos importas JSON inserendo vel fasciculum eligendo (non plus quam 8 simul), quisque cum suo fonte, licentia et regulis examinis; progressus per materiam; fasciculum deferre, progressum eius restituere vel eum removere; progressum tuum in fasciculum conservare et in alio instrumento onerare. Fasciculus cum vitiis versu per versum enumeratur, et solas eius quaestiones validas importare potes.
- Forma: formulae in quaestionibus scriptae ut `f_{o}` vel `10^{-6}`; parvae imagines ut SVG restrictum cum alternativa textuali; syllabus optativus cum `syllabus_ref` in qualibet quaestione; unus fasciculus JSON per fasciculum quaestionum in `data/packs/`, per `schema.json` et `docs/pack-format.md` descriptus.
- Instrumenta pro contribuentibus: `scripts/validate.py` fasciculos eisdem regulis ac pagina examinat; `scripts/import_csv.mjs` tabulam calculatoriam ut CSV servatam in fasciculum vertit et versum cuiusque vitii nominat; `scripts/pack_report.mjs` fasciculum summatim exponit ut cum thesauro officiali comparetur. Interfacies octo linguis praebetur et per tabulam clavium et lectorem scaenae adhiberi potest.
- Ut applicatio installari potest et post primam visitationem sine retiaculo praesto est cum per HTTPS praebetur (service worker paginam servat; nihil aliud conditur vel mittitur). Ex fasciculo delato aperta eodem modo operatur, sine installatione.

## Quomodo operetur

- `schema.json` fasciculum describit; `scripts/validate.py` omnem fasciculum in `data/packs/` ad eum examinat et ad regulas quas schema exprimere non potest: fasciculus ex id fasciculi nominatur, id et quaestiones intra fasciculum singulares sunt, `syllabus_ref` in syllabo exstat, figurae solis elementis permissis utuntur, et regulae examinis fasciculo congruunt.
- `src/engine.mjs` est motor (sine scaena, sine retiaculo): validatio, ordo quinque arcarum, series quaestionum, examina e semine extracta, aestimatio et fasciculi progressus. `scripts/validate.py` et `scripts/import_csv.mjs` easdem regulas applicant; probationes exsecutiones in iisdem casibus comparant.
- `src/ui.js`, `src/i18n.mjs` et `src/app.css` sunt interfacies; `scripts/build.mjs` unicum `index.html` ex `src/` aedificat et fasciculos ex `data/packs/` inserit (omnes praeter `example.json`); `node scripts/build.mjs --check` deficit cum pagina obsoleta est.
- Navigator tria elementa servat (fasciculi importati, progressus, examen in cursu); quodque iterum examinatur cum pagina oneratur, ita ut status servatus laesus vel hostilis neglegatur, non credatur. Nihil usquam mittitur.
- Probationes: `npm test` (motor, paritas validatoris, importatio CSV, textus interfaciei, data, documentatio, aedificatio) et probationes navigatri in hub (octo linguae, accessibilitas, status servatus hostilis, importatio, mensura temporis examinis). Evolutio Node.js 24 vel recentius et Python 3 cum `jsonschema` requirit; ipsa pagina tantum navigatrum requirit quod ES2017 novit.
- `manifest.webmanifest`, `sw.js` et icones per `node scripts/build.mjs` per instrumentarium commune producuntur (`pwa` in `src/app.json`); `--check` ea quoque examinat, et `npm test` examinat ut manifestum, versio service worker et CSP cum pagina congruant.

## Fines sinceri

- Fasciculus inclusus est parva collectio quaestionum exercitationis cum adiutore AI scriptarum et calculo vel factis ex libris scholasticis examinatarum. Non est thesaurus quaestionum officialis, nec ullus examinator eum recognovit.
- Nullus fasciculus nationalis inclusus est: thesauri quaestionum publici Hungariae, Italiae, Germaniae aliarumque hic deferri et examinari non potuerunt, itaque munera sunt contribuentibus. Omnem fasciculum cum thesauro officiali compara antequam ei credas.
- Regulae examinis (numerus quaestionum, tempus, nota transeundi) terrarum verarum non sunt inclusae. Fasciculus eas cum suo fonte declarare potest; sine hoc simulator praecepta exercitationis adhibet, et hic transire nihil de examine vero probat.
- Schema repetitionis est simplex schema quinque arcarum cum intervallis fixis, non algorithmus perpolitus. Progressus in hoc navigatro manet; data situs delere eum delet, nisi exemplar subsidiarium detulisti.
- Mappatio syllabi tam bona est quam fasciculus: pagina examinat ut «syllabus_ref» in fasciculo exstet, sed scire non potest utrum mappatio recta sit. Syllabus CEPT HAREC non est inclusus.
- Interfaciei translationes machina scriptae sunt nec a native loquentibus recognitae; quaestiones lingua fasciculi ostenduntur.

## Contribue in 5 minutis

1. Hoc repositorium (repository) fork-a (bifurca).
2. Exscribe `data/packs/example.json` in `data/packs/<your-pack-id>.json` (nomen fasciculi est id fasciculi) et imple, vel tabulam calculatoriam in fasciculum verte per `node scripts/import_csv.mjs` (vide `docs/contributor-guide.md`).
3. Exsequere `python3 scripts/validate.py` et `npm test`, deinde `node scripts/build.mjs` ut fasciculus in `index.html` sit.
4. Aperi pull request — contributiones datorum programmationem non requirunt.
5. Programmatio non requiritur: fasciculum primum in pagina proba (tabula “Packs”, pressorio “Import”), deinde fasciculum in issue vel pull request mitte; curator eum in `data/packs/` addit.

## Primae quaestiones bonae

Vide `ISSUES_GOOD_FIRST.md` pro muneribus paratis.

## Licentia

Codex: MIT. Data contributa: fontem indica; sub eadem licentia eduntur nisi fasciculus aliter dicit.

## Auxilium

Si hoc propositum tibi utile est, potes [mihi capulum emere](https://buymeacoffee.com/echo.of.the.strings).

## Contribuentes

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Te ipsum adde per `@all-contributors please add @you for data` in tuo pull request.
