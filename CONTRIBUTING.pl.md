# Współtworzenie — INDICATIV International

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · **Polski** · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Wersja: 0.2.1 · Ostatnia aktualizacja: 2026-11-20

1. Zrób fork tego repozytorium.
2. Skopiuj `data/packs/example.json` do `data/packs/<your-pack-id>.json` (nazwa pliku to identyfikator paczki) i wypełnij go albo zamień arkusz w paczkę za pomocą `node scripts/import_csv.mjs` (zob. `docs/contributor-guide.md`).
3. Uruchom `python3 scripts/validate.py` i `npm test`, a następnie `node scripts/build.mjs`, aby paczka znalazła się w `index.html`.
4. Otwórz pull request — wkład w dane nie wymaga programowania.
5. Programowanie nie jest potrzebne: najpierw wypróbuj paczkę na stronie (karta „Paczki", przycisk „Importuj"), a potem wyślij plik w zgłoszeniu lub pull requeście; opiekun doda go do `data/packs/`.

## Zasady

- Jedna paczka = jeden plik, nazwany od identyfikatora paczki.
- Zawsze podawaj źródło.
- Wnoś tylko materiał, którym wolno Ci legalnie się dzielić (żadnego kopiowanego tekstu chronionego prawem autorskim).
- Bądź uprzejmy: zob. Kodeks postępowania.

## Dodawanie paczki pytań

1. Najpierw wybierz źródło. Paczka krajowa musi pochodzić z publicznego banku pytań tego kraju (lub z innego źródła, którym wolno Ci legalnie się dzielić): zapisz wydanie, datę i adres WWW. Nie kopiuj z książki, kursu ani strony WWW, chyba że pozwala na to jej licencja; jeśli nie możesz kopiować, napisz oryginalne pytania i powiedz o tym w `source`.
2. Skopiuj `data/packs/example.json` do `data/packs/<your-pack-id>.json`. Nazwa pliku to identyfikator paczki: małe litery, cyfry i łączniki, na przykład `hu-ham-a`. Wypełnij nagłówek: `country`, `licence_class`, `lang`, `source`, `source_url`, `license`, oraz reguły `exam` tylko wtedy, gdy oficjalne reguły są opublikowane (ze źródłem).
3. Dodaj pytania: ręcznie w pliku lub z arkusza zapisanego jako CSV za pomocą `node scripts/import_csv.mjs questions.csv --id <pack-id> --title … --country … --class … --lang … --source … --license …` (kolumny i opcje: `docs/contributor-guide.md`). Zachowaj oficjalną numerację w `id` i `source`.
4. Sprawdź paczkę względem oficjalnego banku (`docs/verify-against-official-bank.md`): każdy tekst pytania, każdą odpowiedź i każdą poprawną odpowiedź; poproś drugą osobę o sprawdzenie próbki i napisz w pull requeście, kto co i jak sprawdził.
5. Uruchom `python3 scripts/validate.py`, następnie `node scripts/build.mjs` (umieszcza paczkę w `index.html`) i `npm test`. Możesz też wypróbować paczkę przed wysłaniem: otwórz `index.html`, karta „Paczki", przycisk „Importuj".
6. Otwórz pull request lub zgłoszenie i napisz, z którego wydania korzystałeś i na jakich warunkach wolno Ci się nim dzielić. Paczka bez podanego źródła nie zostanie włączona.
