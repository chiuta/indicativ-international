# INDICATIV International

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Sürüm: 0.2.1 · Son güncelleme: 2026-11-22

🌐 https://indicativ-international.chiuta.ro

> Her ülke için amatör telsiz sınav soru bankaları, tek bir ortak biçimde.

Trade-free: izleme yok, reklam yok, hesap yok, çevrimdışı çalışır.

## Durum

Alfa, kullanılabilir: tek `index.html`, amatör telsiz lisans soruları için bir çalışma aracı ve sınav simülatörüdür. Beş kutulu bir tekrar çizelgesiyle çalıştırır, geçme notlu süreli deneme sınavları yapar ve tek bir ortak JSON biçimindeki soru paketlerini içe aktarır. Yerleşik paket, bu proje için yazılmış 50 özgün alıştırma sorusu içerir; resmî bir soru bankası değildir ve henüz hiçbir ülke paketi dahil edilmemiştir. Her şey tarayıcınızda kalır; hesap, izleme veya ağ isteği yoktur.

## Ne yapar

- “Çalış”: bir paket, bir konu ve hangi soruların çalışılacağını seçin (zamanı gelenler ve yeniler, herhangi bir soru veya zayıf noktalarınız); her yanıt hemen denetlenir ve kaynağıyla birlikte açıklanır. Doğru yanıtlar 1, 3, 7, 14 ve 30 gün sonra geri gelir; yanlışlar bugün ve oturumun sonunda bir kez daha geri gelir. 1–6 veya A–F tuşları bir yanıtı seçer, Enter devam ettirir.
- “Sınav”: paketten rastgele çekilen, geri sayımlı, soru haritalı, “İnceleme için işaretle” seçenekli ve geçme notlu süreli bir sınav; siz bitirene (veya süre dolana) kadar hiçbir şey notlandırılmaz. Sonuç, konulara göre puanı ve yanlış yaptığınız soruları gösterir; aynı tohum bir sınavı yineler; başlattığınız sınav yeniden yüklemeden sonra devam eder. Kurallar (sorular, dakika, geçme notu, yanlış yanıt cezası) kaynaklarıyla birlikte paketten gelir; bunlar yoksa sayfa alıştırma varsayılanlarını kullanır (20 soru, 30 dakika, %75).
- “Paketler”: yerleşik alıştırma paketi ve JSON yapıştırarak veya bir dosya seçerek içe aktardığınız paketler (en çok 8 tane aynı anda), her biri kaynağı, lisansı ve sınav kurallarıyla; konulara göre ilerleme; bir paketi indirme, ilerlemesini sıfırlama veya kaldırma; ilerlemenizi bir dosyaya yedekleme ve başka bir cihazda yükleme. Sorunlu bir paket satır satır listelenir ve yalnızca geçerli sorularını içe aktarabilirsiniz.
- Biçim: sorulardaki formüller `f_{o}` veya `10^{-6}` olarak yazılır; küçük çizimler metin alternatifli kısıtlı SVG olarak; her soruda `syllabus_ref` ile isteğe bağlı bir müfredat; `data/packs/` içinde paket başına bir JSON dosyası, `schema.json` ve `docs/pack-format.md` ile tanımlanır.
- Katkıda bulunanlar için araçlar: `scripts/validate.py` paketleri sayfayla aynı kurallarla denetler; `scripts/import_csv.mjs` CSV olarak kaydedilmiş bir elektronik tabloyu pakete dönüştürür ve her sorunun satırını belirtir; `scripts/pack_report.mjs` bir paketi resmî bankayla karşılaştırmak için özetler. Arayüz sekiz dildedir ve klavye ve ekran okuyucuyla kullanılabilir.
- Uygulama olarak kurulabilir ve HTTPS üzerinden sunulduğunda ilk ziyaretten sonra çevrimdışı kullanılabilir (bir service worker sayfayı saklar; başka hiçbir şey saklanmaz veya gönderilmez). İndirilmiş bir dosyadan açıldığında kurulum olmadan aynı şekilde çalışır.

## Nasıl çalışır

- `schema.json` bir paketi tanımlar; `scripts/validate.py` `data/packs/` içindeki her dosyayı onunla ve bir şemanın ifade edemediği kurallarla denetler: dosya paket kimliğiyle adlandırılmıştır, kimlikler ve sorular bir paket içinde benzersizdir, `syllabus_ref` müfredatta vardır, şekiller yalnızca izin verilen öğeleri kullanır ve sınav kuralları pakete uyar.
- `src/engine.mjs` motordur (ekran yok, ağ yok): doğrulama, beş kutulu çizelge, soru kuyrukları, tohumdan çekilen sınavlar, notlandırma ve ilerleme dosyaları. `scripts/validate.py` ve `scripts/import_csv.mjs` aynı kuralları uygular; testler uygulamaları aynı durumlar üzerinde karşılaştırır.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` arayüzdür; `scripts/build.mjs` tek `index.html` dosyasını `src/` içinden oluşturur ve `data/packs/` paketlerini (`example.json` hariç hepsini) gömer; `node scripts/build.mjs --check` sayfa güncel değilse başarısız olur.
- Tarayıcı üç kayıt tutar (içe aktarılan paketler, ilerleme, sürmekte olan sınav); her biri sayfa yüklenirken yeniden denetlenir, böylece hasarlı veya kötü niyetli bir kayıtlı durum güvenilmez, yok sayılır. Hiçbir yere hiçbir şey gönderilmez.
- Testler: `npm test` (motor, doğrulayıcı eşdeğerliği, CSV içe aktarma, arayüz metinleri, veriler, belgeler, derleme) ve hub'daki tarayıcı testleri (sekiz dil, erişilebilirlik, kötü niyetli kayıtlı durum, içe aktarma, sınav süresi) Geliştirme için Node.js 24 veya daha yenisi ve `jsonschema` ile Python 3 gerekir; sayfanın kendisi yalnızca ES2017'yi bilen bir tarayıcı gerektirir.
- `manifest.webmanifest`, `sw.js` ve simgeler `node scripts/build.mjs` tarafından ortak takım aracılığıyla üretilir (`src/app.json` içinde `pwa`); `--check` bunları da doğrular ve `npm test` manifestonun, service worker sürümünün ve CSP'nin sayfayla eşleştiğini denetler.

## Dürüst sınırlar

- Yerleşik paket, bir yapay zekâ asistanıyla yazılmış ve hesaplamayla veya ders kitabı bilgileriyle denetlenmiş küçük bir alıştırma sorusu kümesidir. Resmî bir soru bankası değildir ve hiçbir sınav görevlisi onu gözden geçirmemiştir.
- Hiçbir ülke paketi dahil değildir: Macaristan, İtalya, Almanya ve diğerlerinin kamuya açık soru bankaları burada indirilip denetlenemedi, bu yüzden bunlar katkıda bulunanlar için görevlerdir. Bir pakete güvenmeden önce her paketi resmî bankayla karşılaştırın.
- Gerçek ülkelerin sınav kuralları (soru sayısı, süre, geçme notu) yerleşik değildir. Bir paket bunları kaynaklarıyla birlikte bildirebilir; bu yoksa simülatör alıştırma varsayılanlarını kullanır ve burada geçmek gerçek bir sınav hakkında hiçbir şey kanıtlamaz.
- Tekrar düzeni, sabit aralıklı basit bir beş kutulu düzendir, ayarlanmış bir algoritma değildir. İlerleme bu tarayıcıda kalır; site verilerini temizlemek, bir yedek indirmediyseniz onu siler.
- Müfredat eşlemesi paket kadar iyidir: sayfa «syllabus_ref» değerinin pakette var olduğunu denetler ama eşlemenin doğru olup olmadığını söyleyemez. CEPT HAREC müfredatı dahil değildir.
- Arayüz çevirileri makineyle yazılmıştır ve anadili konuşanlarca gözden geçirilmemiştir; sorular paketin dilinde gösterilir.

## 5 dakikada katkıda bulunun

1. Bu depoyu fork edin.
2. `data/packs/example.json` dosyasını `data/packs/<your-pack-id>.json` olarak kopyalayın (dosya adı paket kimliğidir) ve doldurun, ya da bir elektronik tabloyu `node scripts/import_csv.mjs` ile pakete dönüştürün (bkz. `docs/contributor-guide.md`).
3. `python3 scripts/validate.py` ve `npm test` komutlarını, ardından paket `index.html` içinde olsun diye `node scripts/build.mjs` komutunu çalıştırın.
4. Bir pull request açın — veri katkıları kodlama gerektirmez.
5. Kodlama gerekmez: önce paketi sayfada deneyin (“Paketler” sekmesi, “İçe aktar” düğmesi), sonra dosyayı bir issue veya pull request içinde gönderin; bir bakımcı onu `data/packs/` içine ekler.

## İyi ilk görevler

Hazır görevler için `ISSUES_GOOD_FIRST.md` dosyasına bakın.

## Lisans

Kod: MIT. Katkı verileri: kaynağını belirtin; dosya aksini söylemedikçe aynı lisansla yayımlanır.

## Destek

Bu proje işinize yararsa [bana bir kahve ısmarlayabilirsiniz](https://buymeacoffee.com/echo.of.the.strings).

## Katkıda bulunanlar

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pull request'inizde `@all-contributors please add @you for data` yazarak kendinizi ekleyin.
