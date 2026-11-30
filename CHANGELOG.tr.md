# Değişiklik günlüğü

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · **Türkçe** · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Biçim: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Değişti
- fff-kit 1.8.1: tarayıcı depolamayı engellediğinde ya da depolama bulunmadığında (`localStorage`/`sessionStorage` hata verir ya da yoktur), sayfa artık durmak yerine geçici bellek içi depolamayla başlar; sayfa kapatıldıktan sonra veriler saklanmaz.
- fff-kit 1.8.1: küçük denetimleri 44 px'e büyüten kılavuz artık sayfa gövdesinin ve üst öğenin genişliğini de ölçer; böylece bir düğme sırası ekranın dışına taşamaz (büyütme grubu çok genişletecekse grup olduğu gibi bırakılır).

## [0.2.0] - 2026-11-17

### Eklendi
- `src/engine.mjs` içindeki motor: paketlerin ve şekillerin doğrulanması, beş kutulu tekrar çizelgesi, soru kuyrukları, bir tohumdan çekilen sınavlar, puanlama ve ilerleme dosyaları.
- Sayfa: sekiz dilde “Train”, “Exam”, “Packs” ve “Guide” sekmeleri; klavye kısayolları, ekran okuyucular için duyurular, yeniden yüklemeden sağ çıkan bir sınav sayacı; paketlerin içe aktarılması, indirilmesi, sıfırlanması ve kaldırılması; ilerlemenin yedeği.
- Bu proje için bir yapay zekâ yardımcısıyla yazılmış ve hesaplamayla denetlenmiş, 50 özgün sorudan (açıklamalar, formüller ve iki şekille) oluşan yerleşik bir alıştırma paketi; resmî bir soru bankası değildir.
- Ortak paket biçimi: `schema.json`, `data/packs/example.json` şablonu ve `docs/pack-format.md` (İngilizce ve Rumence).
- `scripts/validate.py` sayfayla aynı kuralları uygular; testler onu aynı durumlarda motorla karşılaştırır.
- `scripts/import_csv.mjs`: CSV olarak kaydedilmiş bir elektronik tablo bir paket olur ve her sorun dosyadaki satırını belirtir.
- `scripts/pack_report.mjs`: bir paketin özeti (sayımlar, eksik resmî numaralar, doğru yanıtların konumları, bir metin dökümü, rastgele bir örnek); resmî bankayla karşılaştırmak için.
- `docs/contributor-guide.md` ve `docs/verify-against-official-bank.md` (İngilizce ve Rumence).
- Testler: `npm test` ve merkezde tarayıcı testleri.
- `src/` ve `scripts/build.mjs`: tek `index.html` artık paketler gömülü olarak kaynaklardan derlenir ve `--check` bunu doğrular.
- ISSUES_GOOD_FIRST ve CODE_OF_CONDUCT sekiz dilin hepsine çevrildi.
- İngilizce, Rumence, Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca README: durum ve planlanan kapsam bölümleri (`ISSUES_GOOD_FIRST.md` dosyasından türetildi).
- Kurulabilir (PWA): `manifest.webmanifest`, `sw.js` ve paylaşılan kit (`fff-kit/pwa`) tarafından üretilen simgeler; sayfa HTTPS üzerinden ilk ziyaretten sonra çevrimdışı çalışır.

### Değişti
- İş akışı Node.js 26 ile Ubuntu 26.04 üzerinde çalışır ve ayrıca testleri, derleme denetimini ve doğrulamayı çalıştırır.
- Veriler artık paketlerdir: `data/packs/example.json`, `data/questions/example.json` dosyasının yerini alır ve bir paket kimliğinin adını taşıyan tek bir dosyadır; `scripts/validate.py`, README adımları ve şablonlar buna göre değişti.
- İlk katkı için uygun sorunlar listesi artık kalan görevleri içerir (ülke paketleri, müfredat, incelemeler); eskiden listelediği çalıştırıcı, sınav simülatörü, şekiller ve `correct` denetimi artık mevcuttur.

## [0.1.0] - 2026-11-13

### Eklendi
- İlk iskelet: yapı, veri şeması ya da ilk örnekler, sekiz dilde katkı rehberleri.
