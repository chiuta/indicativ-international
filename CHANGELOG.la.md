# Acta mutationum

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · **Latina**

Forma: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: cum navigatrum repositorium impedit vel non habet (`localStorage`/`sessionStorage` errorem iaciunt vel desunt), pagina nunc cum repositorio temporario in memoria incipit pro eo quod sisteretur; data post paginam clausam non servantur.
- fff-kit 1.8.1: ductus qui parva instrumenta regendi ad 44 px amplificat nunc etiam latitudinem corporis paginae et parentis metitur, ita ut series pulsatorum e screen excurrere iam non possit (grex intactus relinquitur cum amplificatio eum nimis latum faceret).

## [0.2.0] - 2026-11-17

### Added
- Motor in `src/engine.mjs`: validatio fasciculorum et figurarum, horarium repetitionis quinque capsularum, ordines quaestionum, examina ex semine ducta, aestimatio et fasciculi progressus.
- Pagina: tabulae “Train”, “Exam”, “Packs” et “Guide” in octo linguis; compendia tabulati, nuntiationes pro lectoribus screen, horologium examinis quod renovationem paginae superat; importatio, depositio, reset et remotio fasciculorum; salvum progressus.
- Fasciculus exercitationis insertus 50 quaestionum originalium (cum explicationibus, formulis et duabus figuris), pro hoc proiecto cum adiutore AI scriptus et per computationem inspectus; non est index quaestionum officialis.
- Forma fasciculi communis: `schema.json`, exemplar `data/packs/example.json` et `docs/pack-format.md` (Anglice et Romanice).
- `scripts/validate.py` easdem regulas ac pagina adhibet; probationes eum cum motore in iisdem casibus comparant.
- `scripts/import_csv.mjs`: tabula calculi ut CSV servata fit fasciculus, et omne problema lineam suam in fasciculo nominat.
- `scripts/pack_report.mjs`: summarium fasciculi (numeri, numeri officiales deficientes, positiones responsorum rectorum, index textualis, exemplum fortuitum) ut cum indice officiali comparetur.
- `docs/contributor-guide.md` et `docs/verify-against-official-bank.md` (Anglice et Romanice).
- Probationes: `npm test` et probationes navigatri in hub.
- `src/` et `scripts/build.mjs`: unicum `index.html` nunc ex fontibus aedificatur cum fasciculis insertis, et `--check` id verificat.
- ISSUES_GOOD_FIRST et CODE_OF_CONDUCT in omnes octo linguas translata.
- README Anglice, Romanice, Gallice, Italice, Hispanice, Lusitane, Theodisce et Hungarice: sectiones de statu et ambitu disposito (ex `ISSUES_GOOD_FIRST.md` derivatae).
- Installabile (PWA): `manifest.webmanifest`, `sw.js` et icones a kit communi generatae (`fff-kit/pwa`); pagina post primam visitationem per HTTPS offline operatur.

### Changed
- Fluxus operis in Ubuntu 26.04 cum Node.js 26 currit et etiam probationes, inspectionem aedificationis et validationem currit.
- Data nunc fasciculi sunt: `data/packs/example.json` `data/questions/example.json` reponit, et unus fasciculus est unus fasciculus nomine sui id appellatus; `scripts/validate.py`, gradus README et exemplaria congruenter mutata sunt.
- Index primarum quaestionum bonarum nunc munera reliqua tenet (fasciculi nationum, syllabus, recognitiones); exercitator, simulator examinis, figurae et inspectio `correct` quae antea enumerabat nunc exstant.

## [0.1.0] - 2026-11-13

### Added
- Schema initiale: structura, schema datorum vel primae exempla, ductus contributionis in octo linguis.
