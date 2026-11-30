# Sudoku fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.3.4 · **Ostatnia aktualizacja:** 2026-11-22

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Atlas odmian sudoku z generatorem i solverem działającymi lokalnie — w jednym pliku HTML.

**Licencja:** [MIT](LICENSE) · **Na żywo:** <https://chiuta.github.io/Sudoku-fara-frontiere/> · **Ilustrowany przewodnik (jedna strona):** <https://chiuta.github.io/Sudoku-fara-frontiere/docs/GHID.en.html>

![Kilka odmian po użyciu „Krok po kroku”](docs/screenshot.png)

**Nowość w 2.2.0:** osobny tryb *Dzienna łamigłówka 9×9 (z wyborem trudności)*: klasyczna łamigłówka 9×9, taka sama dla wszystkich w danym dniu, z trudnością (łatwa/średnia/trudna lub poziomy technik t1–t4) wybieraną przez gracza; własna seria. Dotychczasowa *Łamigłówka dnia* pozostaje bez zmian (te same kody co wcześniej).

**Nowość w 2.1.0:** arkusz do druku (przycisk Drukuj drukuje teraz czystą stronę z tytułem, rozmiarem, trudnością, kodem i regułami oraz łamigłówkę z samymi podanymi wskazówkami; nowy przycisk „Drukuj z rozwiązaniem” dodaje rozwiązanie na drugiej stronie). Generator z jednoznacznymi rozwiązaniami i wyjaśnieniami technik krok po kroku (2.0.0) oraz tryb „Łamigłówka dnia” (deterministyczny na podstawie daty) były już dostępne. Zob. `CHANGELOG.md`.

## Czym to jest

Interaktywny atlas 136 pozycji (≈130 z odrębnymi regułami: wiersze Basement, Zero Sudoku i Lexicographic są logicznie prawie identyczne z innymi odmianami i zaznaczono to w ich kartach) (klasyczne, ze specjalnymi regionami, topologiami i skokami „fairy”, regułami globalnymi, wskazówkami na liniach, wskazówkami na krawędziach, wskazówkami w komórkach lub wskazówkami siatki, siatki złożone, sześciany i hipersześciany, kwadraty grecko-łacińskie i bliscy krewni), plus 7 trybów gry. Każda odmiana ma kartę z regułami i można w nią grać lokalnie: łamigłówki są generowane w przeglądarce z **udowodnionym jednoznacznym rozwiązaniem** przez solver z propagacją. Reguły można też łączyć w „Własną kombinację”.

## Instrukcja użytkownika

### Szybki start

1. Otwórz `index.html` w przeglądarce (działa offline, bez instalacji).
2. W **Atlasie** wybierasz odmianę (wyszukiwanie, kategorie, „Odmiana dnia”, „Zaskocz mnie”); każda odmiana ma kartę z regułami.
3. W **Grze** wybierasz odmianę, rozmiar, trudność i tryb, po czym naciskasz **Nowa gra**. Łamigłówka jest generowana w przeglądarce, z jednoznacznym rozwiązaniem.

<p align="center"><img src="docs/screens/ui_atlas.en.webp" width="760" alt="Atlas odmian"><br><sub>Atlas: wyszukiwanie, filtry kategorii i karty z dostępnymi rozmiarami.</sub></p>

### Ekran gry

<p align="center"><img src="docs/screens/ui_play.en.webp" width="760" alt="Ekran gry"><br><sub>Plansza, pasek stanu (odmiana · rozmiar · wskazówki · trudność · rozgałęzienia wymagane przez solver · czas), panel „Nowa gra” z kodem do udostępniania, klawiatura numeryczna i akcje.</sub></p>

- **Cyfry:** zaznaczasz komórkę (lub kilka, z Shift/przeciąganiem) i naciskasz cyfrę na klawiaturze lub na klawiaturze ekranowej. Wykorzystane cyfry są wyszarzone.
- **Klawiatura:** strzałki = przesuwanie zaznaczenia, cyfry/litery = wpisywanie, `Backspace`/`Delete`/`0` = kasowanie, `N` = notatki, `Ctrl+Z` / `Ctrl+Y` = cofnij / ponów.
- **Notatki:** przycisk „Notatki” (lub `N`) przełącza na małych kandydatów w komórce; „Auto-notatki” obliczają ich na podstawie widocznych reguł.
- **Kontrole:** można zaznaczyć „Pokaż konflikty”, „Podświetl tę samą cyfrę”, „Podświetl powiązane komórki” i „Czyść notatki automatycznie”; „Sprawdź” oznacza błędne cyfry.
- **Podpowiedź** wypełnia komórkę (logiką na kandydatach; jeśli nie ma bezpośredniego kroku, cyfra pochodzi z rozwiązania). **Pokaż rozwiązanie** wypełnia wszystko.
- **Kod:** kod obok „Nowa gra” odtwarza tę samą łamigłówkę w tej samej wersji aplikacji; wklejasz go w „Otwórz”.

<p align="center"><img src="docs/screens/ui_notes.en.webp" width="760" alt="Notatki"><br><sub>Notatki: mali kandydaci w komórce.</sub></p>

### Krok po kroku i ▶ Auto

**Krok po kroku** wstawia cyfrę i pokazuje dlaczego: komórki, które ją uzasadniają, są zabarwione (na żółto), nowa komórka jest zielona, a pod planszą pojawia się wyjaśnienie. **▶ Auto** wykonuje kroki samo, co 1,6 s. Możliwe powody: jedyna cyfra pozostała w komórce; jedyna komórka w wierszu/kolumnie/regionie, w której może stać cyfra; wniosek wynikający z reguł odmiany; lub, gdy nie ma bezpośredniego wniosku, cyfra z rozwiązania (wskazana wprost). Jeśli masz błędną cyfrę, pierwszy krok ją poprawia. Każdy krok można cofnąć; w Hardcore i Memory jest wyłączony.

<p align="center"><img src="docs/screens/ui_step.en.webp" width="760" alt="Krok po kroku"><br><sub>Po trzech krokach: ostatnia cyfra (zielona) i komórki, które ją uzasadniają (żółte), z wyjaśnieniem pod planszą.</sub></p>

### Tryby gry

Wybiera się je w „Nowa gra → Tryb gry”; kod otrzymuje sufiks `@mode` (wyjątki: „Łamigłówka dnia” i Marathon nie mają sufiksu; kod Marathonu otwiera zwykłą łamigłówkę).

- **Orb:** widoczne są tylko komórki oddalone od zaznaczenia o co najwyżej 2 kroki.
- **Memory:** wskazówki są widoczne przez kilka sekund, potem ukrywane; przycisk zerknięcia kosztuje 30 s. Brak wskazówek, sprawdzania, auto-notatek, „Krok po kroku” i podświetlania konfliktów.
- **Marathon:** 5 łamigłówek z rzędu (łatwa, łatwa, średnia, średnia, trudna) z czasem łącznym.
- **Duel:** przeciwnik-timer wypełnia co kilka sekund jedną komórkę, ze znanego rozwiązania (bez logiki); jeśli skończy pierwszy, przegrywasz.
- **Hardcore:** 3 życia, każda błędna cyfra kosztuje jedno; bez podpowiedzi, sprawdzania i auto-notatek.
- **Łamigłówka dnia:** ta sama łamigłówka dla wszystkich w danym dniu (data UTC), z serią kolejnych dni przechowywaną lokalnie.
- **Dźwięk:** każda cyfra ma nutę; ukończony wiersz, kolumna lub blok odgrywa arpeggio.

<p align="center"><img src="docs/screens/ui_mode_orb.en.webp" width="760" alt="Tryb Orb"><br><sub>Tryb Orb: widoczne jest tylko sąsiedztwo zaznaczenia.</sub></p>

### Sześciany i hipersześciany

Warstwy są wyświetlane jako mozaika przekrojów. Dla sześcianów 3D pojawia się też „widok 3D”: przeciągasz myszą, aby obracać sześcian, a suwak ukrywa przednie warstwy. Hipersześciany 4D/5D pozostają tylko w warstwach.

<p align="center"><img src="docs/screens/ui_3d.en.webp" width="760" alt="Widok 3D"><br><sub>Sześcian łaciński 3D 4×4×4 w obracanym widoku 3D.</sub></p>

### Klasyczny solver 9×9

Wklejasz łamigłówkę (81 znaków: 1–9, puste pola jako 0 lub `.`), opcjonalnie zaznaczasz dodatkowe reguły (przekątne, okna hiper, anty-skoczek itd.) i naciskasz **Rozwiąż**: aplikacja informuje, czy rozwiązanie jest jednoznaczne, wielokrotne, czy nie istnieje. „Zagraj tę łamigłówkę” przenosi ją na planszę gry.

<p align="center"><img src="docs/screens/ui_solver.en.webp" width="760" alt="Solver"><br><sub>Solver z przykładową łamigłówką: „Rozwiązanie jednoznaczne”.</sub></p>

### Telefon i ciemny motyw

Interfejs dostosowuje się do wąskich ekranów; motyw jasny/ciemny/automatyczny (przycisk 🌓), większy tekst (przycisk A), język RO/EN (przycisk RO).

<p align="center"><img src="docs/screens/ui_mobile.en.webp" width="260" alt="Telefon, motyw jasny"> &nbsp; <img src="docs/screens/ui_dark.en.webp" width="260" alt="Telefon, motyw ciemny"></p>

### Własna kombinacja

W Atlasie „Własna kombinacja” (lub odmiana „Własna kombinacja” w „Nowa gra”) pozwala zaznaczyć dowolny zgodny zestaw reguł siatki i wskazówek (np. Killer + przekątne, termometry + strzałki).

### Galeria interfejsu (wszystkie typy ekranów)

**Atlas**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_filter.en.webp" width="330" alt="Filtrowanie według kategorii"><br><sub>Filtrowanie według kategorii</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_search.en.webp" width="330" alt="Wyszukiwanie po nazwie"><br><sub>Wyszukiwanie po nazwie</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_lexicon.en.webp" width="330" alt="Leksykon"><br><sub>Leksykon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_en.webp" width="330" alt="Atlas po angielsku"><br><sub>Atlas po angielsku</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_dark.en.webp" width="330" alt="Atlas, motyw ciemny"><br><sub>Atlas, motyw ciemny</sub></td></tr></table>

**Tryby gry**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_show.en.webp" width="330" alt="Memory: wskazówki są widoczne"><br><sub>Memory: wskazówki są widoczne</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_hidden.en.webp" width="330" alt="Memory: wskazówki zostały ukryte"><br><sub>Memory: wskazówki zostały ukryte</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_marathon.en.webp" width="330" alt="Marathon"><br><sub>Marathon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_duel.en.webp" width="330" alt="Duel (przeciwnik wypełnia komórki)"><br><sub>Duel (przeciwnik wypełnia komórki)</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_hardcore.en.webp" width="330" alt="Hardcore: błąd kosztuje życie"><br><sub>Hardcore: błąd kosztuje życie</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_daily.en.webp" width="330" alt="Łamigłówka dnia"><br><sub>Łamigłówka dnia</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_sound.en.webp" width="330" alt="Dźwięk"><br><sub>Dźwięk</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_orb.en.webp" width="330" alt="Orb"><br><sub>Orb</sub></td></tr></table>

**Gra i narzędzia**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_autoplay.en.webp" width="330" alt="▶ Auto w działaniu"><br><sub>▶ Auto w działaniu</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solved.en.webp" width="330" alt="Łamigłówka rozwiązana"><br><sub>Łamigłówka rozwiązana</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_custom.en.webp" width="330" alt="Własna kombinacja (lista reguł)"><br><sub>Własna kombinacja (lista reguł)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_3d_rotated.en.webp" width="330" alt="Obrócony widok 3D"><br><sub>Obrócony widok 3D</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_print.webp" width="330" alt="Podgląd wydruku"><br><sub>Podgląd wydruku</sub></td></tr></table>

**Solver i „O aplikacji”**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_solver_multi.en.webp" width="330" alt="Solver: pusta siatka (wiele rozwiązań)"><br><sub>Solver: pusta siatka (wiele rozwiązań)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solver_none.en.webp" width="330" alt="Solver: brak rozwiązania"><br><sub>Solver: brak rozwiązania</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_about.en.webp" width="330" alt="Strona „O aplikacji”"><br><sub>Strona „O aplikacji”</sub></td></tr></table>

## Katalog odmian (136)

Każda odmiana ma poniżej: reguły z karty, zrzut ekranu z prawdziwą łamigłówką wygenerowaną przez aplikację (domyślny rozmiar odmiany (9×9 tam, gdzie istnieje, w przeciwnym razie np. 5×5 lub 4×4); poziom „średni”), drugi zrzut po 4 krokach „Krok po kroku”, rzeczywiste wyjaśnienie ostatniego kroku oraz kod, którym odtworzysz dokładnie tę samą łamigłówkę. Pod każdą odmianą „Pełna galeria” (rozwijana) zawiera inne typy zrzutów: kartę w Atlasie i kartę odmiany, wszystkie rozmiary, łatwy/średni/trudny, auto-notatki, sprawdzanie z jedną błędną cyfrą, pełne rozwiązanie, ciemny motyw, telefon, interfejs po angielsku i panel reguł. Zrzuty ekranu znajdują się w `docs/screens/`. Zrzuty są wykonywane automatycznie od wersji 1.4.0, w jasnym motywie.

**Pełny katalog:** [docs/catalog/en/README.md](docs/catalog/en/README.md)

| Kategoria | Odmiany |
|---|---|
| **Rozmiar i symbole** | [Klasyczne](docs/catalog/en/01-marime-si-simboluri.md#clasic) · [Wordoku](docs/catalog/en/01-marime-si-simboluri.md#wordoku) · [Kwadrat łaciński](docs/catalog/en/01-marime-si-simboluri.md#latin) · [Zero Sudoku](docs/catalog/en/01-marime-si-simboluri.md#zero) |
| **Regiony i grupy** | [Sudoku X](docs/catalog/en/02-regiuni-si-grupuri.md#diag) · [Hyper (Windoku)](docs/catalog/en/02-regiuni-si-grupuri.md#hyper) · [Jigsaw (nieregularne)](docs/catalog/en/02-regiuni-si-grupuri.md#jigsaw) · [Grupy rozłączne](docs/catalog/en/02-regiuni-si-grupuri.md#dg) · [Punkty środkowe](docs/catalog/en/02-regiuni-si-grupuri.md#center) · [Girandola](docs/catalog/en/02-regiuni-si-grupuri.md#girandola) · [Rozproszona dziewiątka](docs/catalog/en/02-regiuni-si-grupuri.md#sparse9) · [Gwiazdka](docs/catalog/en/02-regiuni-si-grupuri.md#asterisk) · [Pojedyncza przekątna](docs/catalog/en/02-regiuni-si-grupuri.md#diag1) · [Klon](docs/catalog/en/02-regiuni-si-grupuri.md#clone) · [Pandiagonalne](docs/catalog/en/02-regiuni-si-grupuri.md#pandiag) |
| **Sąsiedzi** | [Anty-skoczek](docs/catalog/en/03-vecini.md#antiknight) · [Anty-król](docs/catalog/en/03-vecini.md#antiking) · [Nienastępujące](docs/catalog/en/03-vecini.md#nonconsec) · [Miracle](docs/catalog/en/03-vecini.md#miracle) |
| **Parzystość, kropki, znaki** | [Parzyste–nieparzyste](docs/catalog/en/04-paritate-puncte-semne.md#evenodd) · [Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropki) · [Kolejne](docs/catalog/en/04-paritate-puncte-semne.md#consec) · [XV](docs/catalog/en/04-paritate-puncte-semne.md#xv) · [Większe niż](docs/catalog/en/04-paritate-puncte-semne.md#greater) · [Battenburg](docs/catalog/en/04-paritate-puncte-semne.md#batt) · [Czwórki](docs/catalog/en/04-paritate-puncte-semne.md#quad) · [Tylko oznaczone parzyste](docs/catalog/en/04-paritate-puncte-semne.md#evenonly) · [Tylko oznaczone nieparzyste](docs/catalog/en/04-paritate-puncte-semne.md#oddonly) · [Forteca](docs/catalog/en/04-paritate-puncte-semne.md#fortress) · [Min / Max](docs/catalog/en/04-paritate-puncte-semne.md#minmax) · [Indeksowanie](docs/catalog/en/04-paritate-puncte-semne.md#indexing) · [Stosunek ×3](docs/catalog/en/04-paritate-puncte-semne.md#ratio) · [Różnica](docs/catalog/en/04-paritate-puncte-semne.md#diff) · [Kropki tylko oznaczone](docs/catalog/en/04-paritate-puncte-semne.md#kropkipos) · [XV tylko oznaczone](docs/catalog/en/04-paritate-puncte-semne.md#xvpos) · [Kolejne tylko oznaczone](docs/catalog/en/04-paritate-puncte-semne.md#consecpos) · [Bez wskazówek](docs/catalog/en/04-paritate-puncte-semne.md#clueless) |
| **Sumy** | [Killer](docs/catalog/en/05-sume.md#killer) · [Little Killer](docs/catalog/en/05-sume.md#littlekiller) · [Little Unique Killer](docs/catalog/en/05-sume.md#luk) |
| **Wskazówki na krawędzi** | [Sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandwich) · [X-Sums](docs/catalog/en/06-indicii-pe-margine.md#xsum) · [Rama (pierwsze trzy)](docs/catalog/en/06-indicii-pe-margine.md#frame) · [Drapacze chmur](docs/catalog/en/06-indicii-pe-margine.md#skyscraper) · [Rossini](docs/catalog/en/06-indicii-pe-margine.md#rossini) · [Outside](docs/catalog/en/06-indicii-pe-margine.md#outside) · [Radar](docs/catalog/en/06-indicii-pe-margine.md#radar) · [Sandwich liczący](docs/catalog/en/06-indicii-pe-margine.md#sandnum) · [Sandwich parzystości](docs/catalog/en/06-indicii-pe-margine.md#sandpar) · [Podwójny sandwich](docs/catalog/en/06-indicii-pe-margine.md#sand2) · [Basement](docs/catalog/en/06-indicii-pe-margine.md#subsol) · [Iloczyn na krawędzi](docs/catalog/en/06-indicii-pe-margine.md#prodmargin) · [Różnica na krawędzi](docs/catalog/en/06-indicii-pe-margine.md#diffmargin) · [Wznoszenia](docs/catalog/en/06-indicii-pe-margine.md#ascents) · [Inwersje](docs/catalog/en/06-indicii-pe-margine.md#inversions) · [Cykle](docs/catalog/en/06-indicii-pe-margine.md#cycles) · [Punkty stałe](docs/catalog/en/06-indicii-pe-margine.md#fixedpts) · [Suma naprzemienna](docs/catalog/en/06-indicii-pe-margine.md#altsum) · [Przekątne X-sums](docs/catalog/en/06-indicii-pe-margine.md#dxsum) |
| **Linie** | [Termometry](docs/catalog/en/07-linii.md#thermo) · [Strzałki](docs/catalog/en/07-linii.md#arrow) · [Renban](docs/catalog/en/07-linii.md#renban) · [Niemieckie szepty](docs/catalog/en/07-linii.md#whisper) · [Palindrom](docs/catalog/en/07-linii.md#palindrome) · [Linie pomiędzy](docs/catalog/en/07-linii.md#between) · [Linie entropiczne](docs/catalog/en/07-linii.md#entropic) · [Linie modularne](docs/catalog/en/07-linii.md#modular) · [Holenderskie szepty](docs/catalog/en/07-linii.md#dutch) · [Nabner](docs/catalog/en/07-linii.md#nabner) · [Wolny termometr](docs/catalog/en/07-linii.md#slowthermo) · [Linia parzystości](docs/catalog/en/07-linii.md#parityline) · [Linia tej samej parzystości](docs/catalog/en/07-linii.md#sameparity) · [Lockout](docs/catalog/en/07-linii.md#lockout) · [Podwójna strzałka](docs/catalog/en/07-linii.md#doublearrow) · [Zipper](docs/catalog/en/07-linii.md#zipper) · [Linie sumy regionu](docs/catalog/en/07-linii.md#regionsum) · [Strzałka ze średnią](docs/catalog/en/07-linii.md#avgarrow) · [Strzałka z iloczynem](docs/catalog/en/07-linii.md#prodarrow) · [Strzałka-pigułka](docs/catalog/en/07-linii.md#pillarrow) · [Mgła wojny](docs/catalog/en/07-linii.md#fog) · [Legato](docs/catalog/en/07-linii.md#legato) · [Linia konsonansowa](docs/catalog/en/07-linii.md#consonant) · [Linia o stałym kroku](docs/catalog/en/07-linii.md#fixstep) · [Linia komplementarna](docs/catalog/en/07-linii.md#compline) · [Zygzak](docs/catalog/en/07-linii.md#zigzag) · [Linia Fibonacciego](docs/catalog/en/07-linii.md#fibonacci) · [Stopnie](docs/catalog/en/07-linii.md#steps) · [Ciąg arytmetyczny](docs/catalog/en/07-linii.md#progression) · [Linia echa](docs/catalog/en/07-linii.md#echo) · [Linia podzielna](docs/catalog/en/07-linii.md#divisible) · [Linia liczb pierwszych](docs/catalog/en/07-linii.md#primeline) |
| **Siatki złożone** | [Samurai](docs/catalog/en/08-grile-compuse.md#samurai) · [Twodoku](docs/catalog/en/08-grile-compuse.md#twodoku) · [Gattai-3](docs/catalog/en/08-grile-compuse.md#gattai3) · [Sohei (pierścień czterech)](docs/catalog/en/08-grile-compuse.md#sohei) · [Kazaguruma (wiatrak)](docs/catalog/en/08-grile-compuse.md#kazaguruma) · [Tripledoku (V)](docs/catalog/en/08-grile-compuse.md#tripledoku) · [Krzyż](docs/catalog/en/08-grile-compuse.md#cross) |
| **Bliscy krewni** | [Futoshiki](docs/catalog/en/09-rude-apropiate.md#futoshiki) · [KenKen (Calcudoku)](docs/catalog/en/09-rude-apropiate.md#kenken) · [Strimko](docs/catalog/en/09-rude-apropiate.md#strimko) |
| **Topologie i ruchy „fairy”** | [Anty-alfil](docs/catalog/en/10-topologii-si-mutari-fairy.md#antibishop) · [Anty-wielbłąd](docs/catalog/en/10-topologii-si-mutari-fairy.md#anticamel) · [Anty-zebra](docs/catalog/en/10-topologii-si-mutari-fairy.md#antizebra) · [Anty-król na torusie](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusking) · [Anty-skoczek na torusie](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusknight) · [Anty-król na walcu](docs/catalog/en/10-topologii-si-mutari-fairy.md#cylking) · [Anty-król na wstędze Möbiusa](docs/catalog/en/10-topologii-si-mutari-fairy.md#mobiusking) · [Anty-król na butelce Kleina](docs/catalog/en/10-topologii-si-mutari-fairy.md#kleinking) · [Anty-król na płaszczyźnie rzutowej](docs/catalog/en/10-topologii-si-mutari-fairy.md#projking) |
| **Reguły globalne** | [Symetria komplementarna](docs/catalog/en/11-reguli-globale.md#symcomp) · [Symetryczna parzystość](docs/catalog/en/11-reguli-globale.md#symparity) · [Środek ciężkości](docs/catalog/en/11-reguli-globale.md#cgrav) · [Wiersze leksykograficzne](docs/catalog/en/11-reguli-globale.md#lexrows) · [Stykające się ekstrema](docs/catalog/en/11-reguli-globale.md#extremes) · [Zrównoważone bloki](docs/catalog/en/11-reguli-globale.md#boxbalance) · [Samotna 5](docs/catalog/en/11-reguli-globale.md#lonely5) · [Brak samotnych komórek](docs/catalog/en/11-reguli-globale.md#nolonely) · [Brak ciągów arytmetycznych](docs/catalog/en/11-reguli-globale.md#noprog) · [Półmagiczne bloki](docs/catalog/en/11-reguli-globale.md#semimagic) |
| **Wskazówki w komórkach** | [Relief](docs/catalog/en/12-indicii-in-celule.md#relief) · [Odd-sweeper](docs/catalog/en/12-indicii-in-celule.md#oddsweeper) · [Kompas](docs/catalog/en/12-indicii-in-celule.md#compass) · [Suma czwórki](docs/catalog/en/12-indicii-in-celule.md#quadsum) · [Kamień 2×2](docs/catalog/en/12-indicii-in-celule.md#stone) · [Domino](docs/catalog/en/12-indicii-in-celule.md#domino) · [Pigułka z kwadratem doskonałym](docs/catalog/en/12-indicii-in-celule.md#pillsq) · [Klatka liczb pierwszych](docs/catalog/en/12-indicii-in-celule.md#primecage) · [Klatka zrównoważona](docs/catalog/en/12-indicii-in-celule.md#balcage) · [Podwajacze](docs/catalog/en/12-indicii-in-celule.md#doubler) · [Klon lustrzany](docs/catalog/en/12-indicii-in-celule.md#clonemir) |
| **Wyższe wymiary** | [Sześcian łaciński 3D](docs/catalog/en/13-dimensiuni-superioare.md#cube3) · [Sześcian z blokami 2×2](docs/catalog/en/13-dimensiuni-superioare.md#cubebox) · [Hipersześcian 4D](docs/catalog/en/13-dimensiuni-superioare.md#hyper4) · [Hipersześcian 5D](docs/catalog/en/13-dimensiuni-superioare.md#hyper5) · [Grecko-łacińskie (kwadraty ortogonalne)](docs/catalog/en/13-dimensiuni-superioare.md#greco) |

Każda kategoria ma własną stronę w [`docs/catalog/`](docs/catalog/README.md) (zrzuty ekranu i pełne galerie).

## Funkcje

- **Odmiany od wersji 1.0 (38):** klasyczne (4×4, 6×6, 8×8, 9×9, 12×12, 16×16, 25×25), wordoku, kwadrat łaciński, Sudoku X, Hyper (Windoku), Jigsaw, grupy rozłączne, punkty środkowe, anty-skoczek, anty-król, nienastępujące, Miracle, parzyste–nieparzyste, Kropki, kolejne, XV, porównania, Battenburg, czwórki, Killer, Little Killer, Sandwich, X-Sums, Frame, drapacze chmur, termometry, strzałki, Renban, niemieckie szepty, palindrom, linie pomiędzy, linie entropiczne, linie modularne, Samurai, Twodoku, Gattai-3, Futoshiki, KenKen.
- **Dodane w wersji 1.1 (24):** Girandola (poprawiona w 1.4), Asterisk, pojedyncza przekątna, holenderskie szepty, Nabner, wolny termometr, linia parzystości (naprzemienna), linia tej samej parzystości, tylko oznaczone parzyste, tylko oznaczone nieparzyste, Little Unique Killer, Forteca, Min/Max, Lockout, podwójna strzałka, Zipper, Rossini, Outside, Klon, linie sumy regionu, strzałka ze średnią, strzałka z iloczynem, strzałka-pigułka, Strimko.
- **Dodane w wersji 1.2 (poziom 3, 3):** Indeksowanie (pierwsza cyfra w wierszu wskazuje kolumnę jedynki), Stosunek ×3 (kółka dla par 3:1), Mgła wojny (wskazówki pojawiają się w miarę rozwiązywania; łamigłówka jest zbudowana tak, aby prosta propagacja mogła iść dalej tylko z tym, co widoczne).
- **Dodane w wersji 1.3 (70):**
  - *Topologie i skoki „fairy” (9):* Anty-alfil, Anty-wielbłąd, Anty-zebra, Anty-król na torusie, Anty-skoczek na torusie, anty-król na walcu, na wstędze Möbiusa, na butelce Kleina i na płaszczyźnie rzutowej.
  - *Reguły globalne (12):* Pandiagonalne, Zero Sudoku, Symetria komplementarna, Symetryczna parzystość, Środek ciężkości, Wiersze leksykograficzne, Stykające się ekstrema, Zrównoważone bloki, Samotna 5, Brak samotnych komórek, Brak ciągów arytmetycznych, Półmagiczne bloki.
  - *Wskazówki na krawędzi (13):* Radar, Sandwich liczący, Sandwich parzystości, Podwójny sandwich, Basement, Iloczyn na krawędzi, Różnica na krawędzi, Wznoszenia, Inwersje, Cykle, Punkty stałe, Suma naprzemienna, Przekątne X-sums.
  - *Wskazówki w komórkach i klatki (11):* Relief, Odd-sweeper, Kompas, Suma czwórki, Kamień 2×2, Domino, Pigułka z kwadratem doskonałym, Klatka liczb pierwszych, Klatka zrównoważona, Podwajacze, Klon lustrzany.
  - *Kropki (5):* Różnica, Kropki / XV / Kolejne tylko oznaczone, Bez wskazówek (tylko kropki Kropki).
  - *Linie (11):* Legato, Linia konsonansowa, Linia o stałym kroku, Linia komplementarna, Zygzak, Linia Fibonacciego, Stopnie, Ciąg arytmetyczny, Linia echa, Linia podzielna, Linia liczb pierwszych.
  - *Siatki złożone (4):* Sohei, Kazaguruma, Krzyż, Tripledoku (V).
  - *Wyższe wymiary (5):* Sześcian łaciński 3D, Sześcian z blokami 2×2, Hipersześcian 4D, Hipersześcian 5D, Grecko-łacińskie.
- **Tryby gry (7):** Orb, Memory, Marathon, Duel, Hardcore, Łamigłówka dnia, Dźwięk. Wybiera się je w „Nowa gra”; kod do udostępniania otrzymuje sufiks `@mode` (nie dla Łamigłówki dnia i Marathonu).
- **Własna kombinacja:** dowolny zgodny zestaw reguł siatki + wskazówek (np. Killer + przekątne, termometry + strzałki).
- **Gra:** zaznaczanie wielokrotne, notatki, cofnij/ponów, podpowiedź (logika na kandydatach), auto-notatki, sprawdzanie, podświetlone konflikty, stoper, autozapis, drukowanie.
- **Kod do udostępniania:** `variant-size-difficulty-seed` odtwarza tę samą łamigłówkę w tej samej wersji.
- **Klasyczny solver 9×9** z opcjonalnymi dodatkowymi regułami; informuje, czy rozwiązanie jest jednoznaczne, wielokrotne, czy nie istnieje.
- **Atlas:** wyszukiwanie, kategorie, „Odmiana dnia”, „Zaskocz mnie”, leksykon, eksport CSV, cytowanie BibTeX.
- Motyw jasny/ciemny/automatyczny, większy tekst, interfejs w 8 językach (RO, EN, FR, IT, ES, PT, DE, HU).
- **Łamigłówka dnia** używa daty UTC; seria kolejnych dni jest przechowywana lokalnie (`sudoku-fara-frontiere.daily`).

## Jak generuje

Silnik wybiera rozwiązaną siatkę zgodną z regułami, wyprowadza z niej wskazówki (klatki, termometry, kropki...), a następnie usuwa podane cyfry jedna po drugiej, tylko dopóki solver dowodzi, że rozwiązanie pozostaje jednoznaczne. Generowanie odbywa się w Web Workerze utworzonym z tego samego pliku (bez sieci); jeśli Worker jest niedostępny, działa w głównym wątku.

## Ograniczenia

- „Krok po kroku” wstawia cyfrę i podświetla dlaczego (jedyna cyfra pozostała w komórce; jedyna możliwa komórka w wierszu/kolumnie/regionie; wniosek wynikający z reguł odmiany; lub, gdy nie ma bezpośredniego wniosku, cyfra z rozwiązania, oznaczona jako taka). „▶ Auto” wykonuje kroki samo, co 1,6 s. Wyłączone w Hardcore i Memory; każdy krok można cofnąć.
- Trudność łatwa/średnia/trudna to tylko liczba pozostawionych wskazówek. Łamigłówka pokazuje też miarę wysiłku solvera (0 = rozwiązana samą propagacją; w przeciwnym razie liczba rozgałęzień), która nie jest oceną technik ludzkich. Jeśli generowanie trwa dłużej niż 12 s, trudność jest automatycznie obniżana (ale nie dla „Łamigłówki dnia” ani udostępnionych kodów).
- Testowano w Chromium (także otwartym jako file://). Firefoksa i Safari/iOS nie dało się przetestować w środowisku deweloperskim; jeśli Worker z Blobu jest zablokowany, aplikacja przełącza się na generowanie w głównym wątku (interfejs zablokowany podczas generowania).
- Dostępność: klawiatura (strzałki, cyfry, N, Ctrl+Z) i głosowe ogłoszenie zaznaczonej komórki; plansza jest SVG i nie jest kompletnym narzędziem dla czytników ekranu.
- Zapisany stan ma numer wersji; nieznany format jest odkładany na bok (`sudoku-fara-frontiere.game_bad`), nie usuwany.
- „Trudna” usuwa tyle cyfr, ile się da; w odmianach z wieloma wskazówkami w siatce może pozostać bardzo mało podanych cyfr.
- Siatki złożone mają tylko reguły klasyczne; bardzo mocno obciążone kombinacje mogą trwać dłużej lub zakończyć się niepowodzeniem (aplikacja o tym informuje).
- 16×16 i 25×25 używają symboli 1–9 oraz liter (odpowiednio A–G i A–P).
- **Geometrie wybrane przeze mnie** (źródła się różnią): Sohei, Kazaguruma, Krzyż, Tripledoku (V); definicja Domina; sklejanie krawędzi dla wstęgi Möbiusa, butelki Kleina i płaszczyzny rzutowej; „Stykające się ekstrema” z sąsiadami włącznie z przekątnymi (przy samych sąsiadach ortogonalnych siatki 9×9 nie istnieją); Półmagiczne bloki dla wierszy i kolumn (w pełni magiczne bloki, z przekątnymi, są niemożliwe).
- **Hipersześciany i sześciany:** są wyświetlane w warstwach (mozaika przekrojów), a te 3D także w obracanym widoku 3D; dla sześcianów 3D jest też obracany „widok 3D” (przeciągasz myszą, suwak ukrywa przednie warstwy); hipersześciany 4D/5D pozostają tylko w warstwach. Ponieważ są bardzo sztywne, na „Trudna” zostaje tylko kilka podanych cyfr (dla 5D tylko kilka z 243 komórek). Grecko-łacińskie: rozmiary 3, 4, 5, 7 (6 jest niemożliwy; 8 i 9 pominięto ze względu na szybkość).
- **Anty-wazir** nie istnieje: zakaz tej samej cyfry w komórkach sąsiadujących ortogonalnie jest już regułą każdego sudoku. „Anty-goniec” oznacza skok o 2×2, a nie ślizgającego się gońca. Pozycje „Strings complementary/equal” z listy roboczej nie są odrębnymi odmianami: pomysł pokrywają Linia komplementarna i Echo.
- **Odmiany logicznie bliskie lub identyczne (zaznaczone w kartach):** Zero Sudoku (tylko inne symbole w porównaniu z Klasycznym), Wiersze leksykograficzne (sprowadza się do „pierwsza kolumna to 1…N”), Basement (Drapacze chmur z odwróconymi cyframi).
- **Duel:** przeciwnik to timer, który wypełnia komórki ze znanego rozwiązania, a nie solver z logiką.
- Reguły podążają za zwyczajowymi konwencjami; karty mówią, który wariant konwencji wybrano. Dla kilku nowych odmian źródła się różnią i ustaliłem jawną konwencję: Girandola (od 1.4: rogi, środek oraz r2c5, r5c2, r5c8, r8c5, według Regexp::Sudoku; stary układ to teraz „Rozproszona dziewiątka”), „linia parzystości” (naprzemienna, z osobnym wariantem „tej samej parzystości”), Rossini (strzałka wskazuje największą z pierwszych trzech cyfr), Outside (cyfry z krawędzi występują wśród pierwszych trzech komórek), Zipper (wszystkie symetryczne pary sumują się do środka), Linie sumy regionu (suma w każdym przebytym bloku jest taka sama), Forteca (liczą się tylko nieoznaczeni sąsiedzi).

## Prywatność i sieć

- **Pamięć lokalna:** `localStorage`, klucze `sudoku-fara-frontiere.lang`, `sudoku-fara-frontiere.theme`, `sudoku-fara-frontiere.size`, `sudoku-fara-frontiere.game`, `sudoku-fara-frontiere.daily` (język, motyw, rozmiar tekstu, bieżąca gra, seria Łamigłówki dnia) oraz `sudoku-fara-frontiere.game_bad` (zapisany stan w nieznanym formacie, zachowany).
- **Sieć:** własny kod aplikacji nie zawiera `fetch`, `XMLHttpRequest`, CDN ani zasobów zewnętrznych, a CSP (`connect-src 'none'`) blokuje połączenia; przy ładowaniu nic nie jest wysyłane. Plik zawiera też wspólny zestaw „fără frontiere” (okno Przejrzystość, przyciski udostępniania, opcjonalna synchronizacja między urządzeniami). Jedyne jego adresy URL to przestrzenie nazw SVG/XHTML (nie generują żądań) oraz zwykłe linki — przyciski udostępniania (WhatsApp, Telegram, Facebook, X, LinkedIn), `chiuta.ro` i link wsparcia — które otwierają się tylko po kliknięciu. Synchronizacja między urządzeniami używa WebRTC z ręcznym parowaniem (kod lub QR), bez serwera, i uruchamia się tylko na Twoje działanie.

## Struktura repozytorium

```
index.html          aplicația (generat; se deschide direct în browser)
engine.js           motorul: solver, generator, variantele
src/                interfața (template.html, style.css, data.js, app.js)
build.py            asamblează index.html din src/ + engine.js
test.js             suita de teste (node test.js)
docs/               capturi (docs/screens), catalogul pe categorii (docs/catalog), GHID.html + GHID.<lang>.html (ghid ilustrat; se văd pe Pages)
CHANGELOG.md        istoric versiuni
CONTRIBUTING.md     cum contribui
LICENSE             MIT
```

Publikowanie na GitHub Pages: Settings → Pages → Branch `main`, folder `/ (root)`; `index.html` znajduje się w katalogu głównym i używa tylko ścieżek względnych, więc działa także pod `https://<user>.github.io/<repository>/`. Zob. [`CHANGELOG.md`](CHANGELOG.md) i [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md).

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; nie potrzebuje internetu.

## Testy

Uruchamiają się też automatycznie na GitHubie (Actions, `.github/workflows/ci.yml`): powtarzalna kompilacja, `node test.js` oraz sprawdzenie, że `index.html` nie ma zasobów zewnętrznych.

`engine.js` to silnik (to samo źródło jest zawarte w `index.html`). Zestaw `test.js` uruchamia się przez Node:

```
node test.js            # toate variantele și mărimile
node test.js killer     # o singură variantă
```

Dla każdej odmiany i rozmiaru, na poziomie łatwym i trudnym, sprawdza: rozwiązanie respektuje reguły, łamigłówka ma jednoznaczne rozwiązanie (liczone tym samym solverem co generator, z dużym budżetem; wyliczenia 4×4 i walidator semantyki są napisane osobno), rozwiązanie przetrwa propagację z losowych podzbiorów wskazówek (*soundness*). Ponadto dla 4×4 liczba rozwiązań bez wskazówek jest porównywana z wyczerpującym wyliczeniem (np. 288 dla klasycznego) oraz weryfikuje się kilka własnych kombinacji. Od wersji 1.1 każda łamigłówka jest też weryfikowana walidatorem semantyki reguł napisanym osobno od silnika, bezpośrednio z tekstu kart (sprawdza na przykład Zipper, Lockout, strzałki ze średnią/iloczynem/pigułki, Klon, łańcuchy Strimko). Od wersji 1.3 niezależny walidator obejmuje także topologie, skoki „fairy”, reguły globalne, wskazówki na krawędziach, wskazówki w komórkach, klatki, linie i kropki (wzory napisane osobno od silnika), a dla sześcianów, hipersześcianów i kwadratów grecko-łacińskich liczba rozwiązań bez wskazówek jest porównywana z osobnym wyliczeniem DFS (np. 21888 dla sześcianu 4×4×4 z blokami 2×2, 72 i 6912 dla grecko-łacińskich 3 i 4). Ostatnie uruchomienie: 3167 kontroli, wszystkie zaliczone; niezależny walidator obejmuje teraz także typy z 1.0–1.2, a test mutacyjny (16 506 przemianowań cyfr) pokazuje pełną zgodność silnika z walidatorem; 660 łamigłówek 4×4 potwierdzono jako jednoznaczne osobnym wyliczeniem; dodatkowy test obciążeniowy na 12 ziarnach na odmianę (5652 łamigłówki, zero błędów); ponadto test obciążeniowy z 5 łamigłówkami na każdą odmianę, rozmiar minimalny i maksymalny, bez żadnego błędu (najwolniejsze generowanie, na „Trudna” w niektórych odmianach z regułami globalnymi, trwało około 21 s). Ograniczenie: weryfikacja krzyżowa przez wyczerpujące wyliczenie istnieje tylko dla odmian, które mają rozmiar 4×4 (oraz dla małych sześcianów/grecko-łacińskich, jak wyżej).

Od 2.3.3 `test.js` porównuje też liczbę rozwiązań z niezależnym solverem (klasyczne 4×4, 6×6 i 9×9, z usuniętymi wskazówkami i z parami sprzecznymi; bez różnic) oraz podaje silnikowi wrogie dane wejściowe — cyfry spoza zakresu lub ułamkowe (np. 33, które 32-bitowe przesunięcie w JavaScripcie po cichu odczytałoby jako 2), tablice o złej długości, źle sformułowane specyfikacje (modyfikatory, wskazówki, typ siatki, pola liczbowe): wszystkie są odrzucane z jasnym komunikatem, nigdy nieobsłużonym wyjątkiem.

## Czego nie zaimplementowano z poziomu 3

Nie uwzględniono: Chaos Construction, Deconstruction, hybryd z innymi łamigłówkami (Loop, Snake, Yin-Yang, Nurikabe, Sudoku Mine), nakładających się siatek Flower/Butterfly (Sohei i Kazaguruma istnieją od 1.3, z geometrią wybraną przeze mnie), komórek modyfikujących, Schrödingera, „liar”, Vudoku, Capsule, Deficit. Niektóre zmieniają tryb gry lub wymagają solverów z innym rodzajem logiki; w przypadku innych znalezione źródła nie ustalają reguł ani geometrii, a ich wymyślanie oznaczałoby przedstawianie jako znanej odmiany czegoś, czym nie jest.

## Status

Stabilna, wersja 2.3.3 (2026-11-18). 136 odmian; generator z jednoznacznym rozwiązaniem zweryfikowanym przez solver; wyjaśnienia technika po technice dla klasycznego sudoku; tryb łamigłówki dnia; arkusz do druku z opcjonalną stroną z rozwiązaniem. Ujednolicony lokalny tryb wieloosobowy dla wszystkich gier jest planowany, nie zaimplementowany. Zmiany: `CHANGELOG.md`.

## Offline

Jeden plik, `index.html` (zbudowany ze `src/` i `engine.js` poleceniem `python3 build.py`): bez CDN, bez zewnętrznych czcionek ani skryptów, bez śledzenia, bez kont. Ścisłe CSP (`default-src 'none'`, `connect-src 'none'`) blokuje połączenia sieciowe; service worker buforuje aplikację na potrzeby startu offline. Drukowanie korzysta z własnego okna dialogowego drukowania przeglądarki.

## Licencja

**MIT** — zob. [`LICENSE`](LICENSE). Dotyczy całego repozytorium: kodu (`engine.js`, `src/`, `build.py`, `test.js`, `index.html`), tekstów (README, karty) i zrzutów ekranu w `docs/screens/`. Wolno używać, kopiować, modyfikować, publikować i sprzedawać, pod warunkiem zachowania informacji o prawach autorskich i tekstu licencji. Program jest dostarczany „w stanie, w jakim jest”, bez gwarancji.

Uwagi:
- Aplikacja nie zawiera zewnętrznych bibliotek ani zasobów, więc nie ma licencji osób trzecich do przestrzegania.
- Nazwy i reguły odmian sudoku (Killer, Kropki, Sandwich itd.) oznaczają publicznie znane typy łamigłówek; teksty kart napisano na potrzeby tej aplikacji. Nazwy pozostają nazwami autorów i społeczności, które je stworzyły.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: <alexio@trom.tf>.

## Podsumowanie

Atlas 136 pozycji sudoku (≈130 z odrębnymi regułami; Basement, Zero i Lexicographic rows są niemal duplikatami innych odmian i mówią o tym w swoich kartach) (plus 7 trybów gry: Orb, Memory, Marathon, Duel, Hardcore, Łamigłówka dnia, Dźwięk) z lokalnym generatorem i solverem, w jednym pliku HTML. Łamigłówki są generowane w przeglądarce z udowodnionym jednoznacznym rozwiązaniem (podane cyfry są usuwane tylko dopóki solver z propagacją potwierdza jednoznaczność). Zawiera mikser własnych reguł, notatki/cofnij/podpowiedzi, kody do udostępniania, klasyczny solver 9×9, eksport CSV i cytowanie BibTeX. Brak żądań sieciowych; stan jest przechowywany w `localStorage` (`sff_*`). Trudność (łatwa/średnia/trudna) to tylko liczba pozostawionych podanych cyfr; każda łamigłówka pokazuje też zmierzoną wartość: ile rozgałęzień potrzebuje solver z propagacją (0 = rozwiązuje się samą propagacją). To wysiłek solvera, a nie ocena techniki ludzkiej. Uruchom `node test.js`, aby wykonać zestaw testów silnika. Licencja: MIT (zob. `LICENSE`), obejmuje kod, teksty i zrzuty ekranu.

To README zawiera przewodnik użytkownika ze zrzutami ekranu interfejsu oraz katalog z dwoma prawdziwymi zrzutami ekranu, regułami i powtarzalnym kodem dla każdej ze 136 odmian (`screens/`).

## Uwagi v1.4

- **Girandola** została poprawiona według opisu w Regexp::Sudoku (rogi, środek, r2c5, r5c2, r5c8, r8c5). Stary układ (rogi, środki krawędzi, środek) pozostaje jako „Rozproszona dziewiątka” (`sparse9`). Kody `girandola-…` wygenerowane przed 1.4 dają teraz inną łamigłówkę.
- Naprawiono w 1.4 na podstawie zrzutów ekranu: etykietę zakładki „Gra” (zduplikowany klucz tekstu), listy pozostawione na starych wartościach po „Otwórz” z kodem oraz komunikat „Błędne komórki” pozostawiony po cofnięciu.
- Kontrole 1.4: walidator napisany na ślepo z tekstu kart (zaliczyło 135/135 istniejących wówczas odmian; „Rozproszona dziewiątka” została dodana później i ma walidator w `test.js`), porównanie z opublikowanymi źródłami dla 56 odmian (karty Regionsum, Rossini i Little Unique Killer otrzymały doprecyzowania), jednorazowe uruchomienie 1818 łamigłówek na wszystkich odmianach i rozmiarach ≤12 bez błędów (skrypt nie jest częścią repozytorium), „Krok po kroku” przetestowany na wszystkich 136 odmianach.
- Wciąż niepotwierdzone przez źródła: układ Sohei, Kazaguruma, Krzyż, Tripledoku V; traktowanie powtórzonych cyfr w Czwórkach i Podwajaczach; łączność po przekątnej w Strimko.
