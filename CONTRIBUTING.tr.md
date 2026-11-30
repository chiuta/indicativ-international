# Katkıda bulunma — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · **Türkçe** · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Sürüm: 0.2.1 · Son güncelleme: 2026-11-20

1. Bu depoyu çatallayın (fork).
2. `data/packs/example.json` dosyasını `data/packs/<your-pack-id>.json` olarak kopyalayın (dosya adı paket kimliğidir) ve doldurun ya da bir elektronik tabloyu `node scripts/import_csv.mjs` ile bir pakete dönüştürün (bkz. `docs/contributor-guide.md`).
3. `python3 scripts/validate.py` ve `npm test` çalıştırın, sonra paketin `index.html` içinde olması için `node scripts/build.mjs` çalıştırın.
4. Bir çekme isteği (pull request) açın — veri katkıları kodlama gerektirmez.
5. Kodlama gerekmez: önce paketi sayfada deneyin (“Packs” sekmesi, “Import” düğmesi), sonra dosyayı bir sorun (issue) ya da çekme isteği içinde gönderin; bir bakımcı onu `data/packs/` içine ekler.

## Kurallar

- Bir paket = bir dosya, paket kimliğinin adını taşır.
- Her zaman bir kaynak belirtin.
- Yalnızca yasal olarak paylaşabileceğiniz malzemeyi katkı olarak verin (telif hakkı korumalı metin kopyalamayın).
- Nazik olun: Davranış Kuralları'na bakın.

## Soru paketi ekleme

1. Önce kaynağı seçin. Bir ülke paketi o ülkenin kamuya açık soru bankasından (ya da yasal olarak paylaşabileceğiniz başka bir kaynaktan) gelmelidir: baskıyı, tarihi ve web adresini not edin. Lisansı izin vermedikçe bir kitaptan, bir kurstan ya da bir web sitesinden kopyalamayın; kopyalayamıyorsanız özgün sorular yazın ve bunu `source` içinde belirtin.
2. `data/packs/example.json` dosyasını `data/packs/<your-pack-id>.json` olarak kopyalayın. Dosya adı paket kimliğidir: küçük harfler, rakamlar ve tireler, örneğin `hu-ham-a`. Başlığı doldurun: `country`, `licence_class`, `lang`, `source`, `source_url`, `license` ve `exam` kurallarını yalnızca resmî kurallar yayımlanmışsa (kaynağıyla birlikte).
3. Soruları ekleyin: dosyada elle ya da CSV olarak kaydedilmiş bir elektronik tablodan `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` ile (sütunlar ve seçenekler: `docs/contributor-guide.md`). Resmî numaralandırmayı `id` ve `source` içinde koruyun.
4. Paketi resmî bankayla karşılaştırarak denetleyin (`docs/verify-against-official-bank.md`): her soru metnini, her yanıtı ve her doğru yanıtı; ikinci bir kişiye bir örneği denetlettirin ve çekme isteğinde kimin neyi nasıl denetlediğini yazın.
5. `python3 scripts/validate.py`, sonra `node scripts/build.mjs` (paketi `index.html` içine koyar) ve `npm test` çalıştırın. Paketi göndermeden önce de deneyebilirsiniz: `index.html` dosyasını açın, “Packs” sekmesi, “Import” düğmesi.
6. Bir çekme isteği ya da sorun açın ve hangi baskıyı kullandığınızı ve hangi koşullarla paylaşabileceğinizi söyleyin. Kaynağı belirtilmemiş bir paket birleştirilmez.
