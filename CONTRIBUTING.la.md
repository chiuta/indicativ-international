# Contribuere — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · **Latina**

Versio: 0.2.1 · Ultima renovatio: 2026-11-20

1. Hoc repositorium fork.
2. `data/packs/example.json` in `data/packs/<your-pack-id>.json` copia (nomen fasciculi est id fasciculi) et imple, vel tabulam calculi in fasciculum verte cum `node scripts/import_csv.mjs` (vide `docs/contributor-guide.md`).
3. `python3 scripts/validate.py` et `npm test` curre, deinde `node scripts/build.mjs` ut fasciculus in `index.html` sit.
4. Pull request aperi — contributiones datorum nullam programmationem requirunt.
5. Nulla programmatio necessaria: fasciculum primum in pagina tenta (tabula “Packs”, pulsator “Import”), deinde fasciculum in issue vel pull request mitte; curator eum ad `data/packs/` addit.

## Regulae

- Unus fasciculus = unus fasciculus, nomine sui id appellatus.
- Semper fontem cita.
- Solum materiam confer quam licite communicare potes (nullus textus sub iure auctoris copiatus).
- Benignus esto: vide Codicem Conduct.

## Fasciculum quaestionum addere

1. Fontem primum elige. Fasciculus nationis ex indice quaestionum publico illius nationis venire debet (vel ex alio fonte quem licite communicare potes): editionem, diem et inscriptionem interretialem nota. Ne copies ex libro, cursu vel situ interretiali nisi licentia eius permittit; si copiare non potes, quaestiones originales scribe et in `source` dic.
2. `data/packs/example.json` in `data/packs/<your-pack-id>.json` copia. Nomen fasciculi est id fasciculi: litterae minusculae, numeri et hyphenes, exempli gratia `hu-ham-a`. Caput imple: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, et regulas `exam` solum cum regulae officiales publicatae sunt (cum fonte earum).
3. Quaestiones adde: manu in fasciculo, vel ex tabula calculi ut CSV servata cum `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (columnae et optiones: `docs/contributor-guide.md`). Numerationem officialem in `id` et `source` serva.
4. Fasciculum contra indicem officialem inspice (`docs/verify-against-official-bank.md`): omnem textum quaestionis, omne responsum et omne responsum rectum; fac ut secunda persona exemplum inspiciat, et in pull request scribe quis quid et quomodo inspexerit.
5. `python3 scripts/validate.py` curre, deinde `node scripts/build.mjs` (fasciculum in `index.html` ponit) et `npm test`. Etiam fasciculum ante missionem tentare potes: `index.html` aperi, tabula “Packs”, pulsator “Import”.
6. Pull request vel issue aperi et dic quam editionem usus sis et quibus condicionibus eam communicare liceat. Fasciculus sine fonte declarato non confunditur.
