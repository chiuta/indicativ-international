# İştirak — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · **Qırımtatarca** · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versiya: 0.2.1 · Soñki yañılanuv: 2026-11-20

1. Bu depositoriyni fork et.
2. `data/packs/example.json`'nı `data/packs/<your-pack-id>.json`'ğa köçür (dosye adı paket id'si) ve toldur, yaki cedvelni `node scripts/import_csv.mjs` ile pakete çevir (`docs/contributor-guide.md`'ge baq).
3. `python3 scripts/validate.py` ve `npm test` çalıştır, soñra paket `index.html` içinde olsun dep `node scripts/build.mjs` çalıştır.
4. Pull request aç — malümat iştiraki kodlamağa muhtac degil.
5. Kodlamaq kerekmey: paketni evel saifede sına (“Packs” sekmesi, “Import” töşmesi), soñra dosyeni issue yaki pull request ile yolla; saqlayıcı onı `data/packs/`'ke qoşa.

## Qaideler

- Bir paket = bir dosye, paket id'si ile adlanğan.
- Daima bir çeşme keltir.
- Yalıñız qanunen paylaşqanıñıznı iştirak ettiriñiz (köçürilgen avtor aqqı bar metin yoq).
- Meraametli ol: Code of Conduct'ke baq.

## Sual paketi qoşmaq

1. Evel çeşmeni sayla. Memleket paketi o memleketniñ kamu sual bankasından (yaki qanunen paylaşabilgen başqa çeşmeden) kelmeli: neşirni, tarihnı ve veb adresni yaz. Lisenziyası ruhsat bermese, kitaptan, kurstan yaki veb saifeden köçürme; köçürip olmasañ, özgün suallerni yaz ve bunı `source` içinde ayt.
2. `data/packs/example.json`'nı `data/packs/<your-pack-id>.json`'ğa köçür. Dosye adı paket id'sidir: kiçik arifler, sanlar ve tire, meselâ `hu-ham-a`. Başlıqnı toldur: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, ve `exam` qaidelerini yalıñız resmiy qaideler neşir etilgende (çeşmesi ile).
3. Suallerni qoş: qol ile dosyede, yaki CSV olaraq saqlanğan cedvelden `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` ile (sütunlar ve saylavlar: `docs/contributor-guide.md`). Resmiy nomerlemeni `id` ve `source` içinde saqla.
4. Paketni resmiy bankağa qarşı tekşer (`docs/verify-against-official-bank.md`): er sual metnini, er cevapnı ve er doğru cevapnı; bir nümuneni ekinci bir kes tekşersin, ve pull request içinde kimniñ neni ve nasıl tekşergenini yaz.
5. `python3 scripts/validate.py` çalıştır, soñra `node scripts/build.mjs` (paketni `index.html` içine qoya) ve `npm test`. Paketni yollamazdan evel de sınay bilesiñ: `index.html`'ni aç, “Packs” sekmesi, “Import” töşmesi.
6. Pull request yaki issue aç ve qaysı neşirni qullanğanıñıznı ve onı qaysı şartlarnen paylaşabilgeniñizni ayt. Çeşmesi bildirilmegen paket qabul etilmey.
