# Deñişiklikler jurnalı

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · **Qırımtatarca** · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Biçim: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: brauzer saqlavnı bloklağanda yaki saqlav olmağanda (`localStorage`/`sessionStorage` hata ata yaki yoq), saife endi toqtamaq yerine vaqtlıq hafıza içi saqlav ile başlay; malümat saife qapatılğanda saqlanmay.
- fff-kit 1.8.1: kiçik idare elementlerini 44 px'ge büyütken qılavuz endi saife bedeniniñ ve ata elementniñ kenişligini de ölçey, şuña köre töşmeler sırası ekrandan çıqa almay (büyütüv grupnı pek keñ yapacaq olsa, grupa tiyilmey).

## [0.2.0] - 2026-11-17

### Added
- `src/engine.mjs` içinde motor: paketlerniñ ve şekillerniñ doğrulaması, beş qutulı tekrarlav cedveli, sual sıraları, tohumdan çekilgen imtihanlar, baalav ve ilerlev dosyeleri.
- Saife: sekiz tilde “Train”, “Exam”, “Packs” ve “Guide” sekmeleri; klaviatura qısqa yolları, ekran oquvcılar içün bildirüvler, saifeni tekrar yüklegenge dayanğan imtihan sayğıcı; paketlerni ithal, yüklev, keri qoyuv ve çıqarmaq; ilerlevniñ yedek nusxası.
- 50 özgün suallik ic qurulğan talim paketi (añlatmaları, formulaları ve eki şekili ile), bu proyekt içün suni aqıl yardımcısı ile yazılğan ve esaplav ile tekşerilgen; o resmiy sual bankası degil.
- Ortaq paket formatı: `schema.json`, `data/packs/example.json` şablonı ve `docs/pack-format.md` (ingilizce ve romence).
- `scripts/validate.py` saife ile aynı qaidelerni qullana; sınavlar onı motor ile aynı vaqıalarda qıyaslay.
- `scripts/import_csv.mjs`: CSV olaraq saqlanğan cedvel pakete aylana ve er problema dosyedeki öz satırını ayta.
- `scripts/pack_report.mjs`: paketniñ qısqa mündericesi (sanlar, yoq resmiy nomeralar, doğru cevaplarnıñ mevqeleri, metin cedveli, tesadüfiy nümune) onı resmiy bankağa qarşı tekşermek içün.
- `docs/contributor-guide.md` ve `docs/verify-against-official-bank.md` (ingilizce ve romence).
- Sınavlar: `npm test` ve hub'daki brauzer sınavları.
- `src/` ve `scripts/build.mjs`: yalğız `index.html` endi çeşmelerden, paketler ic qoyulıp qurula, ve `--check` onı tekşere.
- ISSUES_GOOD_FIRST ve CODE_OF_CONDUCT sekiz tilge tercime etildi.
- İngiliz, romen, fransız, italyan, ispan, portugal, alman ve macar tillerinde README: hal ve planlaştırılğan çevre bölükleri (`ISSUES_GOOD_FIRST.md`'den alınğan).
- Quralabile (PWA): `manifest.webmanifest`, `sw.js` ve ortaq qıt (`fff-kit/pwa`) tarafından yaratılğan işaretler; saife HTTPS üzerinden ilk ziyaretten soñra ofline çalışa.

### Changed
- Workflow Ubuntu 26.04'te Node.js 26 ile çalışa ve sınavlarnı, qurma tekşerüvini ve doğrulamanı da çalıştıra.
- Malümat endi paketler: `data/packs/example.json` `data/questions/example.json`'nı almaştıra, ve bir paket öz id'si ile adlanğan bir dosye; `scripts/validate.py`, README adımları ve şablonlar şuña köre deñişti.
- Yahşı ilk issue'ler cedveli endi qalğan vazifelerni (memleket paketleri, ders programı, tekşerüvler) tuta; evelce sanalağan talim yaptırğıç, imtihan taqlitçisi, şekiller ve `correct` tekşerüvi endi bar.

## [0.1.0] - 2026-11-13

### Added
- İptidaiy iskelet: qurulış, malümat şeması yaki ilk nümuneler, sekiz tilde iştirak qılavuzları.
