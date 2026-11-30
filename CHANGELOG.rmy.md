# Changelog

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · **Romani čhib** · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Paruvdo
- fff-kit 1.8.1: kana o browseri phandel vaj na si les than te thovel (`localStorage`/`sessionStorage` den greša vaj na si), e phurd akana startinel le jekh temporaro storage ande memorie ando than te ačhel; e data na ačhen pale sar phandes e phurd.
- fff-kit 1.8.1: o ghido save bariarel e tikne kontroluri dži ke 44 px akana ćhinel ni e phariba le phurdako body thaj le dadeskoro, aleske jekh rindo butonura maj na šaj te nikjalel avri katar o ekrano (e grupa na si parudi te o bariaripe ka kerel la but phari).

## [0.2.0] - 2026-11-17

### Thodo
- E motorka ande `src/engine.mjs`: validacia le paketenge thaj le figurenge, o panč-kutije pale-sikhlaripaskoro program, e rindura le pučibengere, e egzamenura ćhide katar jekh seed, e noti thaj e progreso fișierura.
- E phurd: tab-ura “Train”, “Exam”, “Packs” thaj “Guide” ande oxto čhiba; tastaturake sig-drumura, phendipa pala screen reader-ura, jekh egzamenosko timer save ačhel palo reload; import, telejaribe, reset thaj ćhidipe avri le paketengoro; jekh backup le progresosko.
- Jekh andre-kerdo practice paketo le 50 originalne pučibenca (le eksplikaciencar, formulenca thaj duj figuri), ramome pala kado projekto le jekh AI ažutitoriha thaj dikhle le kalkulaciasa; na si jekh oficialo banka pučibengiri.
- O jekhetano formato le paketengoro: `schema.json`, o šablono `data/packs/example.json` thaj `docs/pack-format.md` (Angleziko thaj Romanes).
- `scripts/validate.py` folosinel e isti rukha sar e phurd; e testi pharaven les le motorkasa pe e isti cazuri.
- `scripts/import_csv.mjs`: jekh spreadsheet thovdo sar CSV avel jekh paketo, thaj sako problema phenel peskro rindo ando fișieri.
- `scripts/pack_report.mjs`: jekh rezumato jekhe paketoskoro (ginavipa, oficiale numera save naj, poziciile le ćaće rezpozengiri, jekh lilvaro listing, jekh random sample) te dikhelpe pala e oficialo banka.
- `docs/contributor-guide.md` thaj `docs/verify-against-official-bank.md` (Angleziko thaj Romanes).
- Testi: `npm test` thaj browser testi ando hub.
- `src/` thaj `scripts/build.mjs`: o korkoro `index.html` akana kerelpe katar e sursi le paketenca andre, thaj `--check` dikhel les.
- ISSUES_GOOD_FIRST thaj CODE_OF_CONDUCT prevodime ande sa e oxto čhiba.
- README ande Angleziko, Romanes, Fransuzeste, Italianeste, Spanioleste, Portugaleste, Nemcike thaj Ungrike: e sekcie pala status thaj pala o planuimo scop (kerde katar `ISSUES_GOOD_FIRST.md`).
- Šaj te instalinelpe (PWA): `manifest.webmanifest`, `sw.js` thaj ikoni kerde katar o shared kit (`fff-kit/pwa`); e phurd kerel buti offline palo angluno dikhiben prin HTTPS.

### Paruvdo
- O workflow ćelel pe Ubuntu 26.04 le Node.js 26 thaj ćelel ni e testi, o build check thaj e validacia.
- E data akana si pakete: `data/packs/example.json` ćhivel pale `data/questions/example.json`, thaj jekh paketo si jekh fișieri le anavesa pala lesko id; `scripts/validate.py`, e README stepi thaj e šablonura paruvde pala kodo.
- E lista le laše angluna issue-ngiri akana ačhavel e butja save ačhen (paketa le themenge, programa, review-uri); o sikhlaripe, o egzamenosko simulatori, e figuri thaj o dikhiben le `correct` save sas ande lista akana si.

## [0.1.0] - 2026-11-13

### Thodo
- Angluno skeleto: struktura, schema le datenge vaj e angluna misali, ghidura pala kontribucie ande oxto čhiba.
