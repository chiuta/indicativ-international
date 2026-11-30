# INDICATIV International

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Wersja: 0.2.1 · Ostatnia aktualizacja: 22 listopada 2026

🌐 https://indicativ-international.chiuta.ro

> Banki pytań egzaminacyjnych dla krótkofalowców z każdego kraju, w jednym wspólnym formacie.

Bez handlu: bez śledzenia, bez reklam, bez kont, działa offline.

## Stan

Alfa, nadaje się do użytku: pojedynczy plik `index.html` to trener i symulator egzaminu z pytań na licencję krótkofalarską. Ćwiczy według harmonogramu powtórek z pięcioma przegródkami, przeprowadza próbne egzaminy na czas z progiem zaliczenia i importuje pakiety pytań w jednym wspólnym formacie JSON. Wbudowany pakiet zawiera 50 oryginalnych pytań ćwiczeniowych napisanych na potrzeby tego projektu; nie jest to oficjalny bank pytań i nie dołączono jeszcze żadnego pakietu krajowego. Wszystko zostaje w Twojej przeglądarce, bez kont, śledzenia i żądań sieciowych.

## Co robi

- „Trening”: wybierz pakiet, dział i pytania do ćwiczenia (te do powtórki i nowe, dowolne pytanie lub Twoje słabe strony); każda odpowiedź jest od razu sprawdzana i wyjaśniana, wraz ze źródłem. Poprawne odpowiedzi wracają po 1, 3, 7, 14 i 30 dniach; błędne wracają dziś i jeszcze raz na końcu sesji. Klawisze 1–6 lub A–F wybierają odpowiedź, Enter przechodzi dalej.
- „Egzamin”: test na czas, losowany z pakietu, z odliczaniem, mapą pytań, „Oznacz do przejrzenia” i progiem zaliczenia; nic nie jest oceniane, dopóki nie skończysz (lub nie upłynie czas). Wynik pokazuje punkty według działów i pytania, na które odpowiedziano błędnie; to samo ziarno powtarza egzamin; rozpoczęty egzamin jest kontynuowany po ponownym wczytaniu. Zasady (pytania, minuty, próg zaliczenia, kara za błędne odpowiedzi) pochodzą z pakietu wraz ze źródłem; bez nich strona używa domyślnych ustawień ćwiczeniowych (20 pytań, 30 minut, 75 %).
- „Pakiety”: wbudowany pakiet ćwiczeniowy oraz pakiety importowane przez wklejenie JSON lub wybranie pliku (najwyżej 8 naraz), każdy ze swoim źródłem, licencją i zasadami egzaminu; postęp według działów; pobranie pakietu, wyzerowanie jego postępu lub usunięcie; kopia zapasowa postępu do pliku i wczytanie jej na innym urządzeniu. Pakiet z problemami jest wypisywany wiersz po wierszu i można zaimportować tylko jego prawidłowe pytania.
- Format: wzory w pytaniach zapisane jako `f_{o}` lub `10^{-6}`; małe rysunki jako ograniczony SVG z alternatywą tekstową; opcjonalny program nauczania z `syllabus_ref` przy każdym pytaniu; jeden plik JSON na pakiet w `data/packs/`, opisany przez `schema.json` i `docs/pack-format.md`.
- Narzędzia dla współtwórców: `scripts/validate.py` sprawdza pakiety tymi samymi regułami co strona; `scripts/import_csv.mjs` zamienia arkusz zapisany jako CSV na pakiet i wskazuje wiersz każdego problemu; `scripts/pack_report.mjs` podsumowuje pakiet, by porównać go z oficjalnym bankiem. Interfejs jest w ośmiu językach i można go obsługiwać klawiaturą oraz czytnikiem ekranu.
- Można go zainstalować jako aplikację i po pierwszej wizycie jest dostępny offline, gdy jest serwowany przez HTTPS (service worker przechowuje stronę; nic więcej nie jest zapisywane ani wysyłane). Otwarty z pobranego pliku działa tak samo, bez instalacji.

## Jak to działa

- `schema.json` opisuje pakiet; `scripts/validate.py` sprawdza każdy plik w `data/packs/` względem niego oraz względem reguł, których schemat nie potrafi wyrazić: plik nosi nazwę zgodną z identyfikatorem pakietu, identyfikatory i pytania są unikalne w obrębie pakietu, `syllabus_ref` istnieje w programie nauczania, rysunki używają tylko dozwolonych elementów, a zasady egzaminu pasują do pakietu.
- `src/engine.mjs` to silnik (bez ekranu, bez sieci): walidacja, harmonogram z pięcioma przegródkami, kolejki pytań, egzaminy losowane z ziarna, ocenianie i pliki postępu. `scripts/validate.py` i `scripts/import_csv.mjs` stosują te same reguły; testy porównują implementacje na tych samych przypadkach.
- `src/ui.js`, `src/i18n.mjs` i `src/app.css` to interfejs; `scripts/build.mjs` buduje pojedynczy `index.html` z `src/` i osadza pakiety z `data/packs/` (wszystkie oprócz `example.json`); `node scripts/build.mjs --check` kończy się błędem, gdy strona jest nieaktualna.
- Przeglądarka przechowuje trzy wpisy (zaimportowane pakiety, postęp, egzamin w toku); każdy jest sprawdzany ponownie przy wczytywaniu strony, więc uszkodzony lub wrogi zapisany stan jest ignorowany, a nie darzony zaufaniem. Nic nie jest nigdzie wysyłane.
- Testy: `npm test` (silnik, zgodność walidatorów, import CSV, teksty interfejsu, dane, dokumentacja, budowanie) oraz testy przeglądarkowe w hubie (osiem języków, dostępność, wrogi zapisany stan, import, pomiar czasu egzaminu). Rozwój wymaga Node.js 24 lub nowszego i Pythona 3 z `jsonschema`; sama strona potrzebuje tylko przeglądarki znającej ES2017.
- `manifest.webmanifest`, `sw.js` i ikony są tworzone przez `node scripts/build.mjs` za pomocą wspólnego zestawu (`pwa` w `src/app.json`); `--check` również je weryfikuje, a `npm test` sprawdza, czy manifest, wersja service workera i CSP zgadzają się ze stroną.

## Szczere ograniczenia

- Wbudowany pakiet to mały zestaw pytań ćwiczeniowych napisanych z pomocą asystenta AI i sprawdzonych obliczeniami lub faktami z podręczników. Nie jest to oficjalny bank pytań i żaden egzaminator go nie przejrzał.
- Nie dołączono żadnego pakietu krajowego: publicznych banków pytań Węgier, Włoch, Niemiec i innych nie udało się tutaj pobrać i sprawdzić, więc są zadaniami dla współtwórców. Porównaj każdy pakiet z oficjalnym bankiem, zanim mu zaufasz.
- Zasady egzaminu (liczba pytań, czas, próg zaliczenia) prawdziwych krajów nie są wbudowane. Pakiet może je zadeklarować wraz ze źródłem; bez tego symulator używa domyślnych ustawień ćwiczeniowych, a zaliczenie tutaj niczego nie dowodzi w sprawie prawdziwego egzaminu.
- Schemat powtórek to prosty schemat z pięcioma przegródkami i stałymi odstępami, a nie dostrojony algorytm. Postęp zostaje w tej przeglądarce; wyczyszczenie danych witryny go usuwa, chyba że pobrano kopię zapasową.
- Mapowanie na program nauczania jest tak dobre, jak pakiet: strona sprawdza, czy «syllabus_ref» istnieje w pakiecie, ale nie potrafi ocenić, czy mapowanie jest trafne. Program CEPT HAREC nie jest dołączony.
- Tłumaczenia interfejsu zostały napisane maszynowo i nie przejrzeli ich native speakerzy; pytania są wyświetlane w języku pakietu.

## Wesprzyj projekt w 5 minut

1. Zrób fork tego repozytorium.
2. Skopiuj `data/packs/example.json` do `data/packs/<your-pack-id>.json` (nazwa pliku to identyfikator pakietu) i wypełnij go albo zamień arkusz w pakiet za pomocą `node scripts/import_csv.mjs` (zob. `docs/contributor-guide.md`).
3. Uruchom `python3 scripts/validate.py` i `npm test`, a potem `node scripts/build.mjs`, aby pakiet znalazł się w `index.html`.
4. Otwórz pull request — wkład w postaci danych nie wymaga programowania.
5. Programowanie nie jest potrzebne: najpierw wypróbuj pakiet na stronie (karta „Pakiety”, przycisk „Importuj”), a potem wyślij plik w zgłoszeniu (issue) lub pull requeście; opiekun dodaje go do `data/packs/`.

## Dobre pierwsze zadania

Gotowe zadania znajdziesz w `ISSUES_GOOD_FIRST.md`.

## Licencja

Kod: MIT. Dane wniesione przez współtwórców: podaj ich źródło; są wydawane na tej samej licencji, chyba że plik stanowi inaczej.

## Wsparcie

Jeśli ten projekt jest przydatny, możesz [postawić mi kawę](https://buymeacoffee.com/echo.of.the.strings).

## Współtwórcy

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Dodaj siebie za pomocą `@all-contributors please add @you for data` w swoim pull requeście.
