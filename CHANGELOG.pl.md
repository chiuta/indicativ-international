# Dziennik zmian

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · **Polski** · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Zmieniono
- fff-kit 1.8.1: gdy przeglądarka blokuje pamięć lub jej nie ma (`localStorage`/`sessionStorage` zgłaszają błąd lub nie istnieją), strona startuje teraz z tymczasową pamięcią w RAM zamiast się zatrzymać; dane nie są zachowywane po zamknięciu strony.
- fff-kit 1.8.1: przewodnik powiększający małe kontrolki do 44 px mierzy teraz także szerokość treści strony i elementu nadrzędnego, więc rząd przycisków nie może już wyjść poza ekran (grupa pozostaje nietknięta, gdy powiększenie uczyniłoby ją zbyt szeroką).

## [0.2.0] - 2026-11-17

### Dodano
- Silnik w `src/engine.mjs`: walidacja paczek i rysunków, pięciopudełkowy harmonogram powtórek, kolejki pytań, egzaminy losowane z ziarna, ocenianie i pliki postępów.
- Strona: karty „Ćwicz", „Egzamin", „Paczki" i „Przewodnik" w ośmiu językach; skróty klawiszowe, komunikaty dla czytników ekranu, zegar egzaminu, który przetrwa przeładowanie; import, pobieranie, resetowanie i usuwanie paczek; kopia zapasowa postępów.
- Wbudowana paczka ćwiczeń z 50 oryginalnych pytań (z wyjaśnieniami, wzorami i dwoma rysunkami), napisana na potrzeby tego projektu z asystentem AI i sprawdzona obliczeniami; nie jest oficjalnym bankiem pytań.
- Wspólny format paczek: `schema.json`, szablon `data/packs/example.json` i `docs/pack-format.md` (angielski i rumuński).
- `scripts/validate.py` stosuje te same reguły co strona; testy porównują go z silnikiem na tych samych przypadkach.
- `scripts/import_csv.mjs`: arkusz zapisany jako CSV staje się paczką, a każdy problem wskazuje swój wiersz w pliku.
- `scripts/pack_report.mjs`: podsumowanie paczki (liczby, brakujące numery oficjalne, położenia poprawnych odpowiedzi, wykaz tekstowy, losowa próbka) do sprawdzenia jej względem oficjalnego banku.
- `docs/contributor-guide.md` i `docs/verify-against-official-bank.md` (angielski i rumuński).
- Testy: `npm test` i testy przeglądarkowe w hubie.
- `src/` i `scripts/build.mjs`: pojedynczy `index.html` jest teraz budowany ze źródeł z osadzonymi paczkami, a `--check` go weryfikuje.
- ISSUES_GOOD_FIRST i CODE_OF_CONDUCT przetłumaczone na wszystkie osiem języków.
- README po angielsku, rumuńsku, francusku, włosku, hiszpańsku, portugalsku, niemiecku i węgiersku: sekcje stanu i planowanego zakresu (wywiedzione z `ISSUES_GOOD_FIRST.md`).
- Możliwość instalacji (PWA): `manifest.webmanifest`, `sw.js` i ikony wygenerowane przez wspólny zestaw (`fff-kit/pwa`); strona działa offline po pierwszej wizycie przez HTTPS.

### Zmieniono
- Workflow działa na Ubuntu 26.04 z Node.js 26 i uruchamia także testy, sprawdzenie budowy i walidację.
- Dane są teraz paczkami: `data/packs/example.json` zastępuje `data/questions/example.json`, a jedna paczka to jeden plik nazwany od jej identyfikatora; odpowiednio zmieniły się `scripts/validate.py`, kroki w README i szablony.
- Lista dobrych pierwszych zadań zawiera teraz zadania, które zostały (paczki krajowe, program nauczania, przeglądy); trener, symulator egzaminu, rysunki i sprawdzanie `correct`, które wcześniej wymieniała, już istnieją.

## [0.1.0] - 2026-11-13

### Dodano
- Początkowy szkielet: struktura, schemat danych lub pierwsze przykłady, przewodniki dla współtwórców w ośmiu językach.
