# Kontribut — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · **Shqip** · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versioni: 0.2.1 · Përditësuar së fundi: 2026-11-20

1. Bëni fork të këtij depoje.
2. Kopjoni `data/packs/example.json` te `data/packs/<your-pack-id>.json` (emri i skedarit është identifikuesi i paketës) dhe plotësojeni, ose ktheni një fletë llogaritjeje në paketë me `node scripts/import_csv.mjs` (shih `docs/contributor-guide.md`).
3. Ekzekutoni `python3 scripts/validate.py` dhe `npm test`, pastaj `node scripts/build.mjs` që paketa të jetë në `index.html`.
4. Hapni një pull request — kontributet e të dhënave nuk kërkojnë programim.
5. Nuk nevojitet programim: provojeni paketën së pari në faqe (skeda “Paketa”, butoni “Importo”), pastaj dërgoni skedarin në një issue ose pull request; një mirëmbajtës e shton te `data/packs/`.

## Rregullat

- Një paketë = një skedar, me emrin e identifikuesit të paketës.
- Citoni gjithmonë një burim.
- Kontribuoni vetëm material që mund ta ndani ligjërisht (pa tekst të kopjuar me të drejta autori).
- Jini të sjellshëm: shihni Kodin e Sjelljes.

## Shtimi i një pakete pyetjesh

1. Zgjidhni burimin së pari. Një paketë vendi duhet të vijë nga banka publike e pyetjeve e atij vendi (ose nga një burim tjetër që mund ta ndani ligjërisht): shënoni botimin, datën dhe adresën web. Mos kopjoni nga një libër, kurs ose faqe web nëse licenca e saj nuk e lejon; nëse nuk mund të kopjoni, shkruani pyetje origjinale dhe thoni këtë te `source`.
2. Kopjoni `data/packs/example.json` te `data/packs/<your-pack-id>.json`. Emri i skedarit është identifikuesi i paketës: shkronja të vogla, shifra dhe vija ndarëse, për shembull `hu-ham-a`. Plotësoni kokën: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, dhe rregullat `exam` vetëm kur rregullat zyrtare janë të publikuara (me burimin e tyre).
3. Shtoni pyetjet: me dorë në skedar, ose nga një fletë llogaritjeje e ruajtur si CSV me `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (kolonat dhe opsionet: `docs/contributor-guide.md`). Mbani numërimin zyrtar te `id` dhe `source`.
4. Kontrolloni paketën kundrejt bankës zyrtare (`docs/verify-against-official-bank.md`): çdo tekst pyetjeje, çdo përgjigje dhe çdo përgjigje të saktë; kërkoni që një person i dytë të kontrollojë një mostër, dhe shkruani te pull request kush kontrolloi çfarë dhe si.
5. Ekzekutoni `python3 scripts/validate.py`, pastaj `node scripts/build.mjs` (e vendos paketën në `index.html`) dhe `npm test`. Mund ta provoni paketën edhe para se ta dërgoni: hapni `index.html`, skedën “Paketa”, butonin “Importo”.
6. Hapni një pull request ose issue dhe thoni cilin botim keni përdorur dhe me çfarë kushtesh mund ta ndani. Një paketë pa burim të deklaruar nuk bashkohet.
