# INDICATIV International

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Sürüm: 0.2.1 · Soñki yañartma: 2026-11-22

🌐 https://indicativ-international.chiuta.ro

> Er memleket içün amatör radio imtahan sual bankaları, bir ortaq formatta.

Trade-free: közetüv yoq, reklama yoq, hesap yoq, oflayn çalışa.

## Vaziyet

Alfa, qullanuvğa yaraqlı: yalıñız `index.html` amatör radio ruhsat sualleri içün bir tecribe aleti ve imtahan simulyatoridir. Beş qutulı bir tekrarlav cedveli ile çalışa, keçme baliyle vaqıtlı tecribe imtahanları yürgize ve bir ortaq JSON formatındaki sual paketlerini içeri ala. İçindeki paket bu proyekt içün yazılğan 50 asıl tecribe sualini ihtiva ete; resmiy sual bankası degil, ve daa er bir memleket paketi qoşulmağan. Er şey brauzeriñizde qala, hesapsız, közetüvsiz ve ağ talapsız.

## Ne yapa

- “Çalış”: bir paket, bir mevzu ve qaysı sualler ile çalışacağıñıznı sayñız (vaqtı kelgenler ve yañılar, er angi sual yaki zayıf yerleriñiz); er cevap derhal teşkerile ve menbası ile añlatıla. Doğru cevaplar 1, 3, 7, 14 ve 30 künden soñ qayta kele; yañlışlar bugün ve seans soñunda bir daa qayta kele. 1–6 yaki A–F tuşları cevapnı saylay, Enter devam ete.
- “İmtahan”: paketten tesadüfiy çekilgen, keri sayımlı, sual haritalı, “Közden keçirmek içün işaretle” ve keçme balli vaqıtlı bir sınav; siz tamamlağanıñızğa qadar (yaki vaqıt bitkenge qadar) hiç bir şey baalanmay. Netice mevzular boyunça balnı ve yañlış cevap bergen suallerni köstere; aynı tohum imtahannı tekrarlay; başlağan imtahan yañıdan yüklengennen soñ devam ete. Qaideler (sualler, daqiqa, keçme bal, yañlış cevaplar içün ceza) paketten menbası ile bile kele; olarsız saife tecribe kerekli qıymetlerini qullana (20 sual, 30 daqiqa, 75 %).
- “Paketler”: ičindeki tecribe paketi ve JSON yapıştırıp yaki dosye saylap içeri alğan paketleriñiz (bir kerede eñ çoq 8), er biri menbası, lisenziyası ve imtahan qaideleri ile; mevzular boyunça ilerleme; paketni endirmek, ilerlemesini sıfırlamaq yaki çıqarmaq; ilerlemeñizni dosyege yedeklemek ve başqa aygıtta yüklemek. Meselesi olğan paket satır-satır tizile, ve yalıñız doğru suallerini içeri ala bilesiñiz.
- Format: sualllerdeki formulalar `f_{o}` yaki `10^{-6}` kibi yazıla; kiçik resimler metin alternativli sıñırlı SVG olaraq; er suale `syllabus_ref` ile ihtiyariy bir müfredat; `data/packs/` içinde paket başına bir JSON dosyesi, `schema.json` ve `docs/pack-format.md` ile tasvirlengen.
- Qatılıcılar içün aletler: `scripts/validate.py` paketlerni saife ile aynı qaideler ile teşkere; `scripts/import_csv.mjs` CSV olaraq saqlanğan cedvelni pakete çevire ve er meselenıñ satırını köstere; `scripts/pack_report.mjs` paketni resmiy banka ile tenkeşterüv içün hulasa ete. Interfeys sekiz tilde ve klaviatura ile ekran oqucı ile qullanılabile.
- Tatbiq olaraq quruluşı mümkün ve HTTPS orqalı berilgende ilk ziyaretten soñ oflayn mevcut (service worker saifeni saqlay; başqa hiç bir şey saqlanmay yaki yiberilmey). Endirilgen dosyeden açılğanda quruluşsız aynı şekilde çalışa.

## Nasıl çalışa

- `schema.json` bir paketni tasvirley; `scripts/validate.py` `data/packs/` içindeki er dosyeni onıñ ile ve şema ifade ete bilmegen qaideler ile teşkere: dosye paket kimligi ile adlandırılğan, kimlikler ve sualler paket içinde biriktir, `syllabus_ref` müfredatta bar, şekiller yalıñız izin berilgen unsurlarnı qullana ve imtahan qaideleri pakete uyğun.
- `src/engine.mjs` motordır (ekransız, ağsız): teşkerüv, beş qutulı cedvel, sual sıraları, tohumdan çekilgen imtahanlar, baalav ve ilerleme dosyeleri. `scripts/validate.py` ve `scripts/import_csv.mjs` aynı qaidelerni qullana; testler tatbiqatnı aynı alâtlarda tenkeşteré.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` interfeystir; `scripts/build.mjs` yalıñız `index.html`ni `src/`den cıya ve `data/packs/` paketlerini (`example.json`dan bashqa hepsini) içine köme; `node scripts/build.mjs --check` saife eskirgende hata bere.
- Brauzer üç kayıt saqlay (içeri alınğan paketler, ilerleme, devam etken imtahan); er biri saife yüklengende yañıdan teşkerile, boyle zarar körgen yaki zararlı saqlanğan alet inançsız, e'tibarsız qaldırıla. Er hangi yerge hiç bir şey yibermilmey.
- Testler: `npm test` (motor, teşkerüvçi muvafıqlığı, CSV içeri alma, interfeys metinleri, malümatlar, hüjjetler, cıyuv) ve hub-daki brauzer testleri (sekiz til, qullanıla bilüv, zararlı saqlanğan alet, içeri alma, imtahan vaqıtı). Inkişaf içün Node.js 24 yaki yañısı ve `jsonschema` ile Python 3 kerek; saifenıñ özüne yalıñız ES2017 bilgen brauzer kerek.
- `manifest.webmanifest`, `sw.js` ve işaretçikler `node scripts/build.mjs` tarafından ortaq tabım (`src/app.json` içinde `pwa`) vastasınen yaratıla; `--check` olarnı da teşkere, ve `npm test` manifest, service worker sürümi ve CSP saifege uyğunlığını teşkere.

## Doğru sıñırlar

- İçindeki paket bir yapay zeka yardımcısı ile yazılğan ve esaplav yaki derslik malümatları ile teşkerilgen kiçik tecribe sualler toplamıdır. Resmiy sual bankası degil ve er hangi imtahancı onı közden keçirmegen.
- Er hangi bir memleket paketi qoşulmağan: Macaristan, İtalya, Almaniya ve başqalarınıñ ammaviy sual bankaları bu yerde endirilip teşkerilip olmadı, bunıñ içün olar qatılıcılar içün vazifelerdir. Er paketke ışanmazdan evel onı resmiy banka ile tenkeşteriñiz.
- Aqiqiy memleketlerniñ imtahan qaideleri (sual sayısı, vaqıt, keçme bal) içine qoşulmağan. Paket olarnı menbası ile bile bildire bile; olarsız simulyator tecribe kerekli qıymetlerini qullana, ve bu yerde keçmek aqiqiy imtahan aqqında hiç bir şey isbat etmey.
- Tekrarlav sxeması saqlı aralıqlı oñay beş qutulı sxemadır, sazlanğan algoritm degil. İlerleme bu brauzerde qala; saytnıñ malümatlarını temizlemek, eger yedek endirmegen olsañız, onı sile.
- Müfredat eşleştirmesi paket qadar yahşıdır: saife «syllabus_ref»nıñ pakette bar olğanını teşkere, amma eşleştirmeniñ doğrulığını ayta bilmey. CEPT HAREC müfredatı qoşulmağan.
- Interfeys tercimeleri maşina ile yazılğan ve ana tilinde laf etkenler tarafından közden keçirilmegen; sualler paketniñ tilinde kösterile.

## 5 daqiqada qatılıñız

1. Bu repozitoriyni fork etiñiz.
2. `data/packs/example.json` dosyesini `data/packs/<your-pack-id>.json` olaraq kopiyalañız (dosye adı paket kimligidir) ve toldurıñız, yaki cedvelni `node scripts/import_csv.mjs` ile pakete çeviriñiz (bakıñız `docs/contributor-guide.md`).
3. `python3 scripts/validate.py` ve `npm test`ni, soñra paket `index.html` içinde olsun dep `node scripts/build.mjs`ni çalıştırıñız.
4. Bir pull request açıñız — malümat qatqıları programlavnı talap etmey.
5. Programlav kerek degil: evel paketni saifede sınañız (“Paketler” sekmesi, “İçeri al” butonu), soñra dosyeni issue yaki pull request içinde yiberiñiz; bir saqlayıcı onı `data/packs/` içine qoşa.

## Yahşı ilk vazifeler

Azır vazifeler içün `ISSUES_GOOD_FIRST.md`ge bakıñız.

## Lisenziya

Kod: MIT. Qoşulğan malümatlar: menbasını kösteriñiz; dosye başqa türlü aytmasa, aynı lisenziya altında yayımlana.

## Destek

Bu proyekt faydalı olsa, [maña bir qave aldırabilesiñiz](https://buymeacoffee.com/echo.of.the.strings).

## Qatılıcılar

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pull request'iñizde `@all-contributors please add @you for data` yazıp özüñizni qoşuñız.
