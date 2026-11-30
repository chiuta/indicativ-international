# INDICATIV International

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versia: 0.2.1 · Ultimo nevipe: 2026-11-22

🌐 https://indicativ-international.chiuta.ro

> Bankuri e pučhimasqe pala e egzamenura e radioamaturenqe, pala sa e thema, ande jekh sikavipe sama.

Trade-free: bi dikhlipe pala tute, bi reklame, bi konturi, kerel buti bi internetoski.

## Than

Alfa, sar te xasnaves late: jekh `index.html` si sikljaripen thaj simulatori e egzamenosqo pala e pučhimata e licenčake e radioamaturenqe. Sikljol le pe jekh plan e palpale-sikljovipaske e pandž sandukurenqo, kerel egzamenura pe vrema le pragosa e daravipaske thaj ana pachets e pučhimatenqe ande jekh sama JSON sikavipe. O pachet so si ande leste si 50 pučhimata e sikljovipaske so ine ramome mamuj kaja butji; naj oficialo banka e pučhimatenqi, thaj ni jekh pachet e themesqo naj kana-akana ande leste. Sa ačhol ande ćiro browseri, bi konturi, bi dikhlipe thaj bi rodimata ande mreža.

## So kerel

- “Sikljov”: lel jekh pachet, jekh tema thaj save pučhimata te sikljos (kaj avilo o vrema thaj e nevo, vaj savo-ni-savo pučhimo, vaj e xarne than); sakone pendžarimos dikhlolpe tela-jekh vaxt thaj sikavelpe lesko isvoro. E sime pendžarimata boldenpe palpale palo 1, 3, 7, 14 thaj 30 džives; e na-sime boldenpe adaleske thaj ek var ande agor e sesijakiri. E klavišura 1–6 vaj A–F lena jekh pendžarimos, o Enter džal majdur.
- “Egzamen”: jekh test pe vrema, ličardo pe sluča andar o pachet, e sa-andar-pale-ginipaske, jekh karta e pučhimatenqi, “Maren sar te dikhel pale” thaj jekh prago e daravipaske; ništo na dolpe nota the na agorisardan (vaj the na našel o vrema). O rezultato sikavel e nota pala e temi thaj e pučhimata save sas na-sime; o isto semeno boldel jekh egzamen; jekh egzamen so ankistardan džal majdur pale o nevo-lipe. E zakonura (pučhimata, minute, prago e daravipaske, ćhindipen pala e na-sime pendžarimata) avenpe andar o pachet kaj lenqo isvoro; bi lende, e štarpen xasnavel e sikljovipaske sama (20 pučhimata, 30 minute, 75 %).
- “Pachets”: o pachet e sikljovipaske so si andre thaj e pachets so anes, anglo-čipin JSON vaj lindo file (maj but 8 jekhvar), sakone kaj lesko isvoro, licenča thaj egzamenoske zakonura; progreso pala e temi; ičhaven jekh pachet, ankalen lesko progreso pale vaj čhinen les; rezerva e ćire progresoski ande jekh file thaj ičhaven la pe aver mašina. Jekh pachet e problemenqe si listime rindo pe rindo, thaj šaj anes ča lesqe sime pučhimata.
- Sikavipe: e formule ande pučhimata ramome sar `f_{o}` vaj `10^{-6}`; cikne ćirdimata sar SVG e ćhindimasa e ramome alternativasa; jekh programa kaj kamel e `syllabus_ref` pe sakone pučhimo; jekh JSON file pala sakone pachet ande `data/packs/`, sikado katar `schema.json` thaj `docs/pack-format.md`.
- Instrumentura pala e kontribuitora: `scripts/validate.py` dikhel e pachets e isi zakonurenca sar e sa-čhib; `scripts/import_csv.mjs` bolavel jekh tabela ramome sar CSV ande jekh pachet thaj phenel o rindo sakone problemako; `scripts/pack_report.mjs` kerel jekh xarno-sikavipe e pachetesqo te dikhes les e oficiale banka. O interfejso si ande oxto čhiba thaj šaj xasnavel pe klavijatura thaj e ekranoski čitačosa.
- Šaj instalisarel sar aplikacia thaj si ande akana bi internetoski palo ađukaripen o dujto, kana si dino pe HTTPS (jekh service worker ačhavel e sa-čhib; ništo aver naj ačhado vaj bičhado). Kana si phravdo andar jekh ičhado file, kerel buti isto, bi instalaciaki.

## Sar kerel buti

- `schema.json` sikavel jekh pachet; `scripts/validate.py` dikhel sakone file ande `data/packs/` pala lesko thaj pala e zakonura save jekh schema na šaj te phenel: o file si anglo-anav pala o id e pachetesko, e id thaj e pučhimata si jekhe ande jekh pachet, `syllabus_ref` isi ande programa, e ćirdimata xasnaven ča e fedo-dine elementura thaj e egzamenoske zakonura phiravenpe e pachetesa.
- `src/engine.mjs` si o motori (bi ekrano, bi mreža): pendžaripen, o plan e pandž sandukurenqo, e rindura e pučhimatenqe, e egzamenura ličarde andar o semeno, e notura thaj e progresoske file. `scripts/validate.py` thaj `scripts/import_csv.mjs` xasnaven e isti zakonura; e testa lena pale e kerdimata pe e isti sluči.
- `src/ui.js`, `src/i18n.mjs` thaj `src/app.css` si o interfejso; `scripts/build.mjs` kerel o jekh `index.html` andar `src/` thaj ačhavel andre e pachets andar `data/packs/` (sa avri `example.json`); `node scripts/build.mjs --check` na kerel buti kana e sa-čhib naj nevi.
- O browseri ačhavel trin ramomata (anle pachets, progreso, jekh egzamen so džal); sakone dikhelpe pale kana ičharelpe e sa-čhib, ako jekh xasardo vaj bilačho ačhado than si na-dikhlo, na pačale. Ništo na bičhalelpe khanci.
- E testa: `npm test` (motori, e validatorenqo jekhipen, importo CSV, e ramomata e interfejsoske, e datura, e dokumentacia, o build) thaj e testa ande browseri ande hub (oxto čhiba, e šajimata, bilačho ačhado than, importo, vrema e egzamenosko). Pala o dežvoltipe kampel Node.js 24 vaj maj nevo thaj Python 3 e `jsonschema`; e sa-čhib korkori kamel ča jekh browseri so pendžarel ES2017.
- `manifest.webmanifest`, `sw.js` thaj e ikonura si kerde katar `node scripts/build.mjs` prekal o jekhutno kit (`pwa` ande `src/app.json`); `--check` dikhel the len, thaj `npm test` dikhel kaj o manifesto, e versia e service worker thaj o CSP phiravenpe e sa-čhibasa.

## Čačipnaske granici

- O pachet so si andre si jekh cikno ćhuvipen e pučhimatenqo e sikljovipaske ramome jekhe AI-ja ažutoritorosa thaj dikhle e kalkulacia vaj e čačimata andar e sikljariba. Naj oficialo banka e pučhimatenqi thaj ni jekh egzaminatori na dikhlas les.
- Ni jekh pachet e themesqo naj andre: e publika bankuri e pučhimatenqe andar e Ungaria, e Italia, e Germania thaj aver na šaj ine ičhade thaj dikhle adaj, ta si butja pala e kontribuitora. Sikav sakone pachet e oficiale bankasa angla te pačas les.
- E zakonura e egzamenosqe (o ginipen e pučhimatenqo, o vrema, o prago e daravipaske) e čače themenqe naj ande leste. Jekh pachet šaj te phenel len kaj lengo isvoro; bi kodo, o simulatori xasnavel e sikljovipaske sama, thaj te daras adaj ništo na sikavel pala jekh čačo egzamen.
- O plan e palpale-sikljovipaske si jekh sasto plan e pandž sandukurenqo e fiksirime vaxtenca, na jekh algoritmo ćerdo. O progreso ačhol ande kava browseri; te čhines e datura e sajtoske, lel les avri, te na ičhadan jekh rezerva.
- O phiravipen e programasa si ajso lačho sar o pachet: e sa-čhib dikhel kaj `syllabus_ref` isi ando pachet, ali na šaj te phenel te si o phiravipen čačo. E programa CEPT HAREC naj andre.
- E bolimata e interfejsosqe sas ramome e mašinasa thaj na dikhle katar e manuša so vorbin e čhib sar dej-čhib; e pučhimata sikavenpe ande e čhib e pachetesqi.

## Kontribuisar ande 5 minute

1. Kere fork kale repozitoriesqo.
2. Kopiisar `data/packs/example.json` ande `data/packs/<your-pack-id>.json` (o anav e file si o id e pachetesko) thaj ispunisar les, vaj bolav jekh tabela ande jekh pachet e `node scripts/import_csv.mjs` (dikh `docs/contributor-guide.md`).
3. Phir `python3 scripts/validate.py` thaj `npm test`, pala adava `node scripts/build.mjs` te avel o pachet ande `index.html`.
4. Phrav jekh pull request — e kontribucie e daturenqe na kamen programisaripen.
5. Na kamel programisaripen: probal anglal o pachet pe e sa-čhib (tab “Pachets”, buton “Import”), pala adava bičhal o file ande jekh issue vaj pull request; jekh maintainer ačhavel les ande `data/packs/`.

## Lače angluno butja

Dikh `ISSUES_GOOD_FIRST.md` pala butja so si gata.

## Licenča

Kodo: MIT. E datura so si dine: phen lengo isvoro; si ičhade tela e isti licenča, te na phenel o file aver.

## Ažutor

Te si kado proekto xasnavno, šaj [kines mange jekh kafe](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuitora

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Ćhuv tut e `@all-contributors please add @you for data` ande ćiro pull request.
