# Մասնակցություն — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · **Հայերեն** · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Տարբերակ. 0.2.1 · Վերջին թարմացում. 2026-11-20

1. Fork արեք այս պահոցը։
2. Պատճենեք `data/packs/example.json`-ը `data/packs/<your-pack-id>.json`-ի մեջ (ֆայլի անունը փաթեթի id-ն է) և լրացրեք այն, կամ աղյուսակը փաթեթի վերածեք `node scripts/import_csv.mjs`-ով (տես `docs/contributor-guide.md`)։
3. Գործարկեք `python3 scripts/validate.py` և `npm test`, ապա `node scripts/build.mjs`, որպեսզի փաթեթը լինի `index.html`-ում։
4. Բացեք pull request. տվյալների ներդրումները ծրագրավորում չեն պահանջում։
5. Ծրագրավորում պետք չէ. նախ փորձեք փաթեթը էջում («Փաթեթներ» ներդիր, «Ներմուծել» կոճակ), ապա ուղարկեք ֆայլը issue-ով կամ pull request-ով. պահպանողը այն ավելացնում է `data/packs/`-ում։

## Կանոններ

- Մեկ փաթեթ = մեկ ֆայլ՝ անվանված փաթեթի id-ով։
- Միշտ նշեք աղբյուր։
- Ներդրեք միայն այն նյութը, որը կարող եք օրինական կերպով կիսել (առանց պատճենված հեղինակային իրավունքով պաշտպանված տեքստի)։
- Եղեք բարի. տես Վարքագծի կանոնագիրքը։

## Հարցերի փաթեթի ավելացում

1. Սկզբում ընտրեք աղբյուրը։ Երկրի փաթեթը պետք է գա այդ երկրի հանրային հարցաբանկից (կամ մեկ այլ աղբյուրից, որը կարող եք օրինական կերպով կիսել). գրեք հրատարակությունը, ամսաթիվը և վեբ հասցեն։ Մի պատճենեք գրքից, դասընթացից կամ կայքից, եթե նրա արտոնագիրը դա չի թույլատրում. եթե չեք կարող պատճենել, գրեք սկզբնական հարցեր և ասեք դա `source`-ում։
2. Պատճենեք `data/packs/example.json`-ը `data/packs/<your-pack-id>.json`-ի մեջ։ Ֆայլի անունը փաթեթի id-ն է. փոքրատառեր, թվեր և գծիկներ, օրինակ՝ `hu-ham-a`։ Լրացրեք վերնագիրը. `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, և `exam` կանոնները միայն երբ պաշտոնական կանոնները հրապարակված են (իրենց աղբյուրով)։
3. Ավելացրեք հարցերը. ձեռքով ֆայլում, կամ CSV-ով պահված աղյուսակից `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …`-ով (սյունակներ և ընտրանքներ՝ `docs/contributor-guide.md`)։ Պահպանեք պաշտոնական համարակալումը `id`-ում և `source`-ում։
4. Ստուգեք փաթեթը պաշտոնական բանկի դեմ (`docs/verify-against-official-bank.md`). յուրաքանչյուր հարցի տեքստը, յուրաքանչյուր պատասխանը և յուրաքանչյուր ճիշտ պատասխանը. խնդրեք երկրորդ մարդուն ստուգել ընտրանքը և pull request-ում գրեք, թե ով ինչ և ինչպես է ստուգել։
5. Գործարկեք `python3 scripts/validate.py`, ապա `node scripts/build.mjs` (այն փաթեթը դնում է `index.html`-ի մեջ) և `npm test`։ Կարող եք նաև փորձել փաթեթը նախքան ուղարկելը. բացեք `index.html`, «Փաթեթներ» ներդիր, «Ներմուծել» կոճակ։
6. Բացեք pull request կամ issue և ասեք, թե որ հրատարակությունն եք օգտագործել և ինչ պայմաններով կարող եք այն կիսել։ Նշված աղբյուր չունեցող փաթեթը չի միավորվում։
