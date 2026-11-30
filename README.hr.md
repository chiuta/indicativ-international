# INDICATIV International

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzija: 0.2.1 · Zadnje ažuriranje: 22. studenoga 2026.

🌐 https://indicativ-international.chiuta.ro

> Banke pitanja za radioamaterske ispite za svaku zemlju, u jednom zajedničkom formatu.

Bez trgovine: bez praćenja, bez oglasa, bez računa, radi izvan mreže.

## Stanje

Alfa, upotrebljivo: jedna datoteka `index.html` je trener i simulator ispita za pitanja za radioamatersku dozvolu. Vježba prema rasporedu ponavljanja s pet kutija, provodi vremenski ograničene probne ispite s pragom prolaznosti i uvozi pakete pitanja u jednom zajedničkom JSON formatu. Ugrađeni paket sadrži 50 izvornih pitanja za vježbu napisanih za ovaj projekt; nije službena banka pitanja i još nije uključen nijedan paket pojedine zemlje. Sve ostaje u vašem pregledniku, bez računa, praćenja i mrežnih zahtjeva.

## Što radi

- „Vježba“: odaberite paket, područje i pitanja koja želite vježbati (ona na redu i nova, bilo koje pitanje ili vaša slaba mjesta); svaki se odgovor odmah provjerava i objašnjava, uz izvor. Točni odgovori vraćaju se nakon 1, 3, 7, 14 i 30 dana; netočni se vraćaju danas i još jednom na kraju sesije. Tipke 1–6 ili A–F biraju odgovor, Enter ide dalje.
- „Ispit“: vremenski ograničen test nasumično izvučen iz paketa, s odbrojavanjem, kartom pitanja, „Označi za pregled“ i pragom prolaznosti; ništa se ne ocjenjuje dok ne završite (ili dok vrijeme ne istekne). Rezultat prikazuje bodove po područjima i pitanja na koja ste pogriješili; isto sjeme ponavlja ispit; započeti ispit nastavlja se nakon ponovnog učitavanja. Pravila (pitanja, minute, prag prolaznosti, kazna za pogrešne odgovore) dolaze iz paketa zajedno s izvorom; bez njih stranica koristi zadane vrijednosti za vježbu (20 pitanja, 30 minuta, 75 %).
- „Paketi“: ugrađeni paket za vježbu i paketi koje uvezete lijepljenjem JSON-a ili odabirom datoteke (najviše 8 odjednom), svaki sa svojim izvorom, licencijom i pravilima ispita; napredak po područjima; preuzimanje paketa, ponovno postavljanje njegova napretka ili uklanjanje; sigurnosna kopija napretka u datoteku i učitavanje na drugom uređaju. Paket s problemima ispisuje se redak po redak i možete uvesti samo njegova ispravna pitanja.
- Format: formule u pitanjima zapisane kao `f_{o}` ili `10^{-6}`; mali crteži kao ograničeni SVG s tekstualnom alternativom; neobavezni nastavni plan sa `syllabus_ref` uz svako pitanje; jedna JSON datoteka po paketu u `data/packs/`, opisana datotekama `schema.json` i `docs/pack-format.md`.
- Alati za suradnike: `scripts/validate.py` provjerava pakete istim pravilima kao stranica; `scripts/import_csv.mjs` pretvara tablicu spremljenu kao CSV u paket i imenuje redak svakog problema; `scripts/pack_report.mjs` sažima paket radi provjere sa službenom bankom. Sučelje je na osam jezika i može se koristiti tipkovnicom i čitačem zaslona.
- Može se instalirati kao aplikacija i dostupno je izvan mreže nakon prvog posjeta kada se poslužuje preko HTTPS-a (service worker čuva stranicu; ništa se drugo ne pohranjuje niti šalje). Otvoreno iz preuzete datoteke radi jednako, bez instalacije.

## Kako radi

- `schema.json` opisuje paket; `scripts/validate.py` provjerava svaku datoteku u `data/packs/` prema njoj i prema pravilima koja shema ne može izraziti: datoteka se zove prema identifikatoru paketa, identifikatori i pitanja jedinstveni su unutar paketa, `syllabus_ref` postoji u nastavnom planu, slike koriste samo dopuštene elemente i pravila ispita odgovaraju paketu.
- `src/engine.mjs` je jezgra (bez zaslona, bez mreže): validacija, raspored s pet kutija, redovi pitanja, ispiti izvučeni iz sjemena, ocjenjivanje i datoteke napretka. `scripts/validate.py` i `scripts/import_csv.mjs` primjenjuju ista pravila; testovi uspoređuju implementacije na istim slučajevima.
- `src/ui.js`, `src/i18n.mjs` i `src/app.css` su sučelje; `scripts/build.mjs` gradi jedinstveni `index.html` iz `src/` i ugrađuje pakete iz `data/packs/` (sve osim `example.json`); `node scripts/build.mjs --check` pada kada je stranica zastarjela.
- Preglednik čuva tri stavke (uvezeni paketi, napredak, ispit u tijeku); svaka se ponovno provjerava pri učitavanju stranice, pa se oštećeno ili zlonamjerno spremljeno stanje zanemaruje, a ne smatra pouzdanim. Ništa se nikamo ne šalje.
- Testovi: `npm test` (jezgra, paritet validatora, uvoz CSV-a, tekstovi sučelja, podaci, dokumentacija, izgradnja) i testovi u pregledniku u čvorištu (osam jezika, pristupačnost, zlonamjerno spremljeno stanje, uvoz, mjerenje vremena ispita). Razvoj zahtijeva Node.js 24 ili noviji i Python 3 s `jsonschema`; sama stranica treba samo preglednik koji poznaje ES2017.
- `manifest.webmanifest`, `sw.js` i ikone proizvodi `node scripts/build.mjs` putem zajedničkog kompleta (`pwa` u `src/app.json`); `--check` ih također provjerava, a `npm test` provjerava podudaraju li se manifest, inačica service workera i CSP sa stranicom.

## Iskrena ograničenja

- Ugrađeni paket mali je skup pitanja za vježbu napisanih uz pomoć AI asistenta i provjerenih izračunom ili činjenicama iz udžbenika. Nije službena banka pitanja i nijedan ga ispitivač nije pregledao.
- Nije uključen nijedan paket zemlje: javne banke pitanja Mađarske, Italije, Njemačke i drugih nije bilo moguće ovdje preuzeti i provjeriti, pa su to zadaci za suradnike. Usporedite svaki paket sa službenom bankom prije nego mu povjerujete.
- Pravila ispita (broj pitanja, vrijeme, prag prolaznosti) stvarnih zemalja nisu ugrađena. Paket ih može navesti zajedno s izvorom; bez toga simulator koristi zadane vrijednosti za vježbu, a prolazak ovdje ne dokazuje ništa o stvarnom ispitu.
- Shema ponavljanja jednostavna je shema s pet kutija i fiksnim intervalima, a ne podešen algoritam. Napredak ostaje u ovom pregledniku; brisanje podataka web-mjesta briše ga ako niste preuzeli sigurnosnu kopiju.
- Mapiranje nastavnog plana dobro je koliko i paket: stranica provjerava postoji li «syllabus_ref» u paketu, ali ne može procijeniti je li mapiranje točno. Nastavni plan CEPT HAREC nije uključen.
- Prijevode sučelja napisao je stroj i nisu ih pregledali izvorni govornici; pitanja se prikazuju na jeziku paketa.

## Doprinesite za 5 minuta

1. Forkajte ovaj repozitorij.
2. Kopirajte `data/packs/example.json` u `data/packs/<your-pack-id>.json` (naziv datoteke je identifikator paketa) i ispunite ga, ili pretvorite tablicu u paket pomoću `node scripts/import_csv.mjs` (vidi `docs/contributor-guide.md`).
3. Pokrenite `python3 scripts/validate.py` i `npm test`, zatim `node scripts/build.mjs` kako bi paket bio u `index.html`.
4. Otvorite pull request — doprinosi podataka ne zahtijevaju programiranje.
5. Programiranje nije potrebno: najprije isprobajte paket na stranici (kartica „Paketi“, gumb „Uvezi“), zatim pošaljite datoteku u issue ili pull requestu; održavatelj je dodaje u `data/packs/`.

## Dobri prvi zadaci

Pogledajte `ISSUES_GOOD_FIRST.md` za gotove zadatke.

## Licencija

Kod: MIT. Doprinosi podataka: navedite njihov izvor; objavljuju se pod istom licencijom osim ako datoteka ne kaže drukčije.

## Podrška

Ako je ovaj projekt koristan, možete [mi kupiti kavu](https://buymeacoffee.com/echo.of.the.strings).

## Suradnici

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Dodajte se pomoću `@all-contributors please add @you for data` u svojem pull requestu.
