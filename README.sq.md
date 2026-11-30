# INDICATIV International

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versioni: 0.2.1 · Përditësimi i fundit: 22 nëntor 2026

🌐 https://indicativ-international.chiuta.ro

> Banka pyetjesh për provimet e radioamatorëve për çdo shtet, në një format të përbashkët.

Pa tregti: pa gjurmim, pa reklama, pa llogari, punon pa internet.

## Gjendja

Alfa, e përdorshme: skedari i vetëm `index.html` është stërvitës dhe simulator provimi për pyetjet e licencës së radioamatorit. Stërvit me një orar përsëritjeje me pesë kuti, zhvillon provime provë me kohë dhe me notë kalimi, dhe importon paketa pyetjesh në një format të përbashkët JSON. Paketa e integruar përmban 50 pyetje origjinale stërvitjeje, shkruar për këtë projekt; nuk është bankë zyrtare pyetjesh dhe ende nuk përfshihet asnjë paketë shteti. Gjithçka mbetet në shfletuesin tuaj, pa llogari, pa gjurmim dhe pa kërkesa rrjeti.

## Çfarë bën

- „Stërvitje“: zgjidhni një paketë, një lëndë dhe cilat pyetje të stërvitni (ato që duhen përsëritur dhe të reja, çdo pyetje, ose pikat tuaja të dobëta); çdo përgjigje kontrollohet menjëherë dhe shpjegohet, me burimin e saj. Përgjigjet e sakta kthehen pas 1, 3, 7, 14 dhe 30 ditësh; të gabuarat kthehen sot dhe edhe një herë në fund të seancës. Tastet 1–6 ose A–F zgjedhin një përgjigje, Enter vazhdon.
- „Provim“: një test me kohë, i nxjerrë rastësisht nga paketa, me numërim mbrapsht, hartë pyetjesh, „Shëno për rishikim“ dhe notë kalimi; asgjë nuk vlerësohet derisa të mbaroni (ose të mbarojë koha). Rezultati tregon pikët sipas lëndës dhe pyetjet që keni gabuar; i njëjti farë (seed) e përsërit një provim; një provim që keni nisur vazhdon pas ringarkimit. Rregullat (pyetjet, minutat, nota e kalimit, penalizimi për përgjigjet e gabuara) vijnë nga paketa së bashku me burimin e tyre; pa to faqja përdor vlera të parazgjedhura stërvitjeje (20 pyetje, 30 minuta, 75 %).
- „Paketa“: paketa e integruar e stërvitjes dhe paketat që importoni duke ngjitur JSON ose duke zgjedhur një skedar (më së shumti 8 njëherësh), secila me burimin, licencën dhe rregullat e provimit; përparimi sipas lëndës; shkarkimi i një pakete, rivendosja e përparimit të saj ose heqja; kopje rezervë e përparimit në një skedar dhe ngarkimi i saj në një pajisje tjetër. Një paketë me probleme listohet rresht pas rreshti dhe mund të importoni vetëm pyetjet e saj të vlefshme.
- Formati: formula në pyetje të shkruara si `f_{o}` ose `10^{-6}`; vizatime të vogla si SVG i kufizuar me alternativë teksti; program mësimor opsional me `syllabus_ref` në çdo pyetje; një skedar JSON për paketë në `data/packs/`, i përshkruar nga `schema.json` dhe `docs/pack-format.md`.
- Mjete për kontribuesit: `scripts/validate.py` kontrollon paketat me të njëjtat rregulla si faqja; `scripts/import_csv.mjs` e kthen një fletë llogaritjeje të ruajtur si CSV në paketë dhe tregon rreshtin e çdo problemi; `scripts/pack_report.mjs` përmbledh një paketë për ta krahasuar me bankën zyrtare. Ndërfaqja është në tetë gjuhë dhe mund të përdoret me tastierë dhe me lexues ekrani.
- Mund të instalohet si aplikacion dhe është i disponueshëm pa internet pas vizitës së parë kur shërbehet përmes HTTPS (një service worker e ruan faqen; asgjë tjetër nuk ruhet e nuk dërgohet). I hapur nga një skedar i shkarkuar, punon njësoj, pa instalim.

## Si funksionon

- `schema.json` përshkruan një paketë; `scripts/validate.py` kontrollon çdo skedar në `data/packs/` ndaj saj dhe ndaj rregullave që një skemë nuk mund t'i shprehë: skedari emërtohet sipas identifikuesit të paketës, identifikuesit dhe pyetjet janë unikë brenda një pakete, `syllabus_ref` ekziston në programin mësimor, figurat përdorin vetëm elementet e lejuara dhe rregullat e provimit i përshtaten paketës.
- `src/engine.mjs` është motori (pa ekran, pa rrjet): validimi, orari me pesë kuti, radhët e pyetjeve, provimet e nxjerra nga një farë, vlerësimi dhe skedarët e përparimit. `scripts/validate.py` dhe `scripts/import_csv.mjs` zbatojnë të njëjtat rregulla; testet krahasojnë zbatimet në të njëjtat raste.
- `src/ui.js`, `src/i18n.mjs` dhe `src/app.css` janë ndërfaqja; `scripts/build.mjs` ndërton `index.html` të vetëm nga `src/` dhe ngulit paketat e `data/packs/` (të gjitha përveç `example.json`); `node scripts/build.mjs --check` dështon kur faqja është e vjetruar.
- Shfletuesi ruan tri zëra (paketat e importuara, përparimin, një provim në vazhdim); secili kontrollohet sërish kur ngarkohet faqja, kështu që një gjendje e ruajtur e dëmtuar ose armiqësore injorohet, nuk i besohet. Asgjë nuk dërgohet askund.
- Testet: `npm test` (motori, barazia e validuesve, importi CSV, tekstet e ndërfaqes, të dhënat, dokumentacioni, ndërtimi) dhe teste shfletuesi në qendër (tetë gjuhë, aksesueshmëria, gjendje e ruajtur armiqësore, importi, koha e provimit). Zhvillimi kërkon Node.js 24 ose më të ri dhe Python 3 me `jsonschema`; vetë faqja kërkon vetëm një shfletues që njeh ES2017.
- `manifest.webmanifest`, `sw.js` dhe ikonat prodhohen nga `node scripts/build.mjs` përmes kompletit të përbashkët (`pwa` në `src/app.json`); `--check` i verifikon gjithashtu, dhe `npm test` kontrollon që manifesti, versioni i service worker-it dhe CSP të përputhen me faqen.

## Kufizime të ndershme

- Paketa e integruar është një grup i vogël pyetjesh stërvitjeje, shkruar me një asistent AI dhe kontrolluar me llogaritje ose me fakte nga tekstet shkollore. Nuk është bankë zyrtare pyetjesh dhe asnjë provimdhënës nuk e ka shqyrtuar.
- Nuk përfshihet asnjë paketë shteti: bankat publike të pyetjeve të Hungarisë, Italisë, Gjermanisë dhe të tjerave nuk mund të shkarkoheshin dhe të kontrolloheshin këtu, prandaj janë detyra për kontribuesit. Krahasojeni çdo paketë me bankën zyrtare para se t'i besoni.
- Rregullat e provimit (numri i pyetjeve, koha, nota e kalimit) të shteteve reale nuk janë të integruara. Një paketë mund t'i deklarojë së bashku me burimin e tyre; pa këtë simulatori përdor vlera të parazgjedhura stërvitjeje, dhe kalimi këtu nuk provon asgjë për një provim real.
- Skema e përsëritjes është një skemë e thjeshtë me pesë kuti dhe intervale të fiksuara, jo një algoritëm i përshtatur. Përparimi mbetet në këtë shfletues; pastrimi i të dhënave të faqes e fshin, përveç nëse keni shkarkuar një kopje rezervë.
- Lidhja me programin mësimor është aq e mirë sa paketa: faqja kontrollon që «syllabus_ref» ekziston në paketë, por nuk mund të thotë nëse lidhja është e drejtë. Programi mësimor CEPT HAREC nuk përfshihet.
- Përkthimet e ndërfaqes u shkruan nga makina dhe nuk janë shqyrtuar nga folës nativë; pyetjet shfaqen në gjuhën e paketës.

## Kontribuoni për 5 minuta

1. Bëni fork këtë depo.
2. Kopjoni `data/packs/example.json` te `data/packs/<your-pack-id>.json` (emri i skedarit është identifikuesi i paketës) dhe plotësojeni, ose ktheni një fletë llogaritjeje në paketë me `node scripts/import_csv.mjs` (shihni `docs/contributor-guide.md`).
3. Ekzekutoni `python3 scripts/validate.py` dhe `npm test`, pastaj `node scripts/build.mjs` që paketa të jetë në `index.html`.
4. Hapni një pull request — kontributet me të dhëna nuk kërkojnë programim.
5. Nuk nevojitet programim: provojeni fillimisht paketën në faqe (skeda „Paketa“, butoni „Importo“), pastaj dërgojeni skedarin në një issue ose pull request; një mirëmbajtës e shton te `data/packs/`.

## Detyra të mira për fillim

Shihni `ISSUES_GOOD_FIRST.md` për detyra të gatshme.

## Licenca

Kodi: MIT. Të dhënat e kontribuara: tregoni burimin e tyre; lëshohen nën të njëjtën licencë, përveç nëse skedari thotë ndryshe.

## Mbështetje

Nëse ky projekt është i dobishëm, mund të [më blini një kafe](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuesit

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Shtoni veten me `@all-contributors please add @you for data` në pull request-in tuaj.
