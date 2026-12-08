# Propozycje na Projekt JA (TWD)

Robocza lista propozycji projektowych pod 4-osobowy zespół i miesięczny okres zbierania danych (~30 dni).

---

## Propozycja 1: Eksperyment — Monitorowanie snu i kofeiny vs realny refleks (w ms)

### Cel i główna teza
Zbadanie pełnej pętli **sen ↔ kofeina ↔ sprawność poznawcza (czas reakcji w ms)** u 4 osób przez 30 dni — sprawdzenie, na ile nasze subiektywne poczucie wyspania pokrywa się z twardym czasem reakcji, jak narasta dług snu oraz jak kofeina wpływa zarówno na chwilowy refleks, jak i na sen kolejnej nocy.

### Co i jak zbieramy (30 dni)
- **Monitorowanie snu (codziennie rano):**
  - dokładna godzina zaśnięcia i pobudki, całkowita długość snu, regularność snu oraz skumulowany dług snu (*sleep debt*),
  - liczba wybudzeń w nocy i czas potrzebny na rozbudzenie,
  - *(opcjonalnie, ze smartwatcha/opaski lub aplikacji typu Sleep Cycle / Apple Health / Google Fit)* fazy snu (Deep, REM, Light) i tętno spoczynkowe w nocy,
  - subiektywna ocena jakości snu i wyspania rano (skala 1–5).
- **Kofeina (na bieżąco przy każdym napoju):**
  - rodzaj napoju (espresso, przelew, energetyk, matcha, yerba itp.), przybliżona dawka kofeiny w mg oraz dokładna godzina spożycia (pozwala też wyliczyć odstęp od ostatniej kofeiny do zaśnięcia).
- **Test refleksu (2–3 razy dziennie, ok. 20 sekund):**
  - prosta własna mikro-stronka/skrypt lub Human Benchmark: 5 prób w jednej sesji → zapisujemy medianę i średnią czasu reakcji (ms), odchylenie standardowe (stabilność uwagi) oraz liczbę falstartów,
  - szybki tag kontekstu i subiektywnego zmęczenia w skali 1–5 w momencie testu.

### Skala danych po miesiącu
- ~120 nocy pełnego monitoringu snu (4 osoby × 30 dni),
- ~330 sesji pomiarowych (>1600 pojedynczych prób refleksu w ms),
- kompletny log spożytej kofeiny z dokładnymi znacznikami czasu.

### Proponowane wizualizacje i efekt WOW
1. **Subiektywne wyspanie vs obiektywny refleks (ms):** konfrontacja naszego odczucia („wyspałem się” vs „jestem nieprzytomny”) z realnym czasem reakcji i liczbą falstartów.
2. **Architektura i dług snu (*Sleep Debt*) vs sprawność:** jak 2–3 krótsze lub nieregularne noce z rzędu kumulują spadek refleksu (np. wykres osi snu / Gantt dobowy zestawiony z trendem ms i fazami snu).
3. **Krzywa działania i „zjazdu” po kofeinie + pętla zwrotna:** o ile milisekund kofeina poprawia refleks po 30–90 minutach, kiedy następuje zjazd i jak późna dawka kofeiny skraca lub spłyca sen następnej nocy.
4. **Porównanie 4 osób (chronotypy):** kto w zespole jest „skowronkiem”, kto „sową” oraz o której godzinie u każdej osoby przypada szczyt i dołek refleksu.
5. **Efekt WOW na prezentację:** wbudowany w dashboard **interaktywny mini-test refleksu na żywo** — widz podczas prezentacji może kliknąć test i od razu zobaczyć, do której osoby i pory dnia z zespołu pasuje jego wynik.

### Przykładowy schemat danych
- `sen.csv`: `osoba`, `data`, `godzina_zasniecia`, `godzina_pobudki`, `dlugosc_min`, `wybudzenia`, `deep_min`, `rem_min`, `light_min`, `tetno_spoczynkowe`, `jakosc_1_5`
- `kofeina.csv`: `osoba`, `timestamp`, `napoj`, `kofeina_mg`
- `refleks.csv`: `osoba`, `timestamp`, `mediana_ms`, `srednia_ms`, `std_ms`, `falstarty`, `zmeczenie_1_5`, `kontekst`


---

## Propozycja 2: „Wyścig na uczelnię” — anatomia dojazdów i czasu straconego

### Cel i główna teza
Porównanie realnych codziennych dojazdów 4 osób z różnych części miasta przez 30 dni — ile czasu faktycznie pochłania droga „drzwi-drzwi” względem obietnicy rozkładu, co robimy w trakcie przejazdów i jak wypadają różne środki transportu pod kątem czasu, komfortu i niezawodności.

### Co i jak zbieramy (30 dni)
- **Ślad GPS i czas przejazdu:** Start/Stop w aplikacji GPS (np. OwnTracks, Strava, Google Timeline) dla każdej podróży po mieście (trasa, dystans, czas wyjścia z domu, czas wejścia na uczelnię/cel).
- **Szybki tag po przejeździe (10 sekund):**
  - środek transportu (metro, autobus, tramwaj, SKM/KM, pieszo, rower, auto/Uber),
  - czas planowany wg rozkładu (np. Jakdojade) vs realny, czas czekania na przystanku i przesiadek oraz opóźnienie względem rozkładu,
  - czy było miejsce siedzące, poziom zatłoczenia (skala 1–5) i pogoda,
  - główna aktywność w trakcie podróży (muzyka/podcast, nauka, scrollowanie, czytanie, rozmowa, sen).

### Skala danych po miesiącu
- ~240–330 podróży (4 osoby × ~2–3 przejazdy dziennie) z pełnymi śladami GPS i precyzyjnymi czasami.

### Proponowane wizualizacje i efekt WOW
1. **Animowana mapa „wyścigu na 8:15”:** równoległa animacja porannych tras 4 osób z różnych dzielnic zmierzających na uczelnię (Leaflet / deck.gl / Plotly) z podglądem prędkości i przystanków.
2. **„Obietnica rozkładu vs rzeczywistość drzwi-drzwi”:** rozkład opóźnień, czasu czekania na przystankach i różnicy między deklarowanym czasem z aplikacji a faktycznym czasem podróży (np. wykres dumbbell / violin / rozkład opóźnień wg linii i pory dnia).
3. **Ile dni w skali roku „przejeżdżamy” i co wtedy robimy:** podsumowanie skumulowanego czasu w transporcie w przeliczeniu na semestr/rok + diagram Sankeya (*osoba → środek transportu → co robię w trakcie*).
4. **Komfort i niezawodność tras:** szansa na miejsce siedzące i średnie zatłoczenie w zależności od godziny i środka transportu + opcjonalny wskaźnik kosztu / śladu węglowego.

### Przykładowy schemat danych
- `przejazdy.csv`: `id_przejazdu`, `osoba`, `data`, `start_ts`, `koniec_ts`, `cel`, `srodek_transportu`, `czas_planowany_min`, `czas_realny_min`, `czas_czekania_min`, `opoznienie_min`, `dystans_km`, `miejsce_siedzace`, `zatloczenie_1_5`, `aktywnosc`, `pogoda`
- `trasy_gps/*.gpx` (lub `punkty_gps.csv`: `id_przejazdu`, `timestamp`, `lat`, `lon`, `predkosc_kmh`)

---

## Propozycja 3: Klasyczna analiza historii słuchania ze Spotify (opcja bezpieczna / z twistem)

### Cel i główna teza
Klasyczny, sprawdzony temat („bezpieczna opcja” z ogromną ilością gotowych danych historycznych bez konieczności ręcznego logowania) — analiza nawyków słuchania muzyki 4 członków zespołu na przestrzeni ostatnich miesięcy i lat, porównanie gustów oraz wyróżnienie się formą (kontekst pogody/sesji lub grywalizacja).

### Co i jak zbieramy
- **Eksport Extended Streaming History ze Spotify:** pliki JSON z pełną historią odtworzeń każdej osoby (timestamp, czas słuchania w ms, tytuł utworu, artysta, album, czy utwór pominięto, przyczyna rozpoczęcia/zakończenia, platforma/kraj).
- **Opcjonalne wzbogacenie danych:** metadane utworów i artystów (gatunki, popularność, rok wydania, okładki) oraz zewnętrzny kontekst (np. historia pogody lub kalendarz sesji egzaminacyjnej).

### Skala danych
- Kilkanaście–kilkadziesiąt tysięcy odtworzeń na osobę — bogaty zbiór dostępny bez ręcznego zbierania *(uwaga praktyczna: na paczkę Extended Streaming History ze Spotify czeka się nawet do 30 dni, więc warto wysłać wniosek od razu!)*.

### Proponowane wizualizacje i jak wycisnąć efekt WOW mimo „oklepanego” tematu
1. **Rytm dobowy i sezonowość (Heatmapa + oś czasu):** kiedy słuchamy najwięcej (godzina × dzień tygodnia) oraz jak zmienia się aktywność podczas sesji, wakacji i w ciągu roku akademickiego.
2. **Anatomia nawyków i „najgorszych grzechów” muzycznych:** wskaźnik pomijania (*skip rate*), rekordowe zapętlenia jednego utworu pod rząd, „szybkie odrzucenia” (<10 s) i ewolucja TOP artystów w czasie (np. *bar chart race* / *streamgraph*).
3. **Mapa podobieństwa zespołu (Wspólny mianownik):** porównanie gustów 4 osób — wspólne utwory i artyści (diagram Venna / sieć powiązań), różnorodność muzyczna, „indeks mainstreamu vs niszy”.
4. **Efekt WOW na prezentację:** interaktywna mini-gra **„Kto z nas tego słucha?”** (zgadywanie członka zespołu na podstawie wylosowanego utworu i pory dnia) lub nałożenie na dane kontekstu pogody i pór roku.

### Przykładowy schemat danych
- `spotify_history.csv` (po przetworzeniu JSON-ów): `osoba`, `ts`, `ms_played`, `track_name`, `artist_name`, `album_name`, `reason_start`, `reason_end`, `shuffle`, `skipped`, `platform`

---

## Propozycja 4: 30-dniowa krzywa uczenia się — GeoGuessr (alternatywa: kostka Rubika)

### Cel i główna teza
Prześledzenie realnej **krzywej uczenia się** 4 osób przez 30 dni w codziennym wyzwaniu GeoGuessr — jak szybko rośnie trafność rozpoznawania krajów i spada błąd w kilometrach, jakie regiony najczęściej mylimy oraz czy dłuższy czas namysłu faktycznie poprawia wynik. *(Alternatywny wariant bez mapy: 30 dni układania kostki Rubika z eksportem czasów z `csTimer` — setki ułożeń, rekordy PB, średnie Ao5/Ao12 i krzywe progresu 4 osób.)*

### Co i jak zbieramy (30 dni)
- **Codzienna gra porównawcza:** każdego dnia każda osoba rozgrywa 1 grę (5 rund, np. Daily Challenge lub ten sam seed / mapa świata, aby zachować 100% porównywalność wyników w zespole).
- **Dane z każdej rundy:**
  - prawdziwe współrzędne i kraj oraz współrzędne i kraj naszego strzału,
  - błąd w kilometrach, liczba punktów (0–5000) oraz czas namysłu w sekundach,
  - tryb gry (*Moving / No Move / NMPZ*) oraz główna wskazówka, którą się kierowaliśmy (*znaki/język, krajobraz, samochody/drogi, słońce, strzał w ciemno*).

### Skala danych po miesiącu
- ~600 rund (4 osoby × 30 dni × 5 rund) z dokładnymi parami współrzędnych GPS na całym świecie *(lub ~1200+ ułożeń w wariancie z kostką Rubika)*.

### Proponowane wizualizacje i efekt WOW
1. **Mapa świata z wektorami błędów:** interaktywna mapa (Leaflet / deck.gl / Plotly) pokazująca łuki od naszego strzału do prawdziwej lokalizacji — z filtrowaniem po osobie, tygodniu nauki i kontynencie.
2. **Macierz pomyłek krajów i „najczęstsze fałszywe tropy”:** heatmapa lub diagram przepływów (*chord diagram* / Sankey) pokazujący, jakie kraje mylimy ze sobą najczęściej (np. Polska ↔ Litwa, Brazylia ↔ Australia, Japonia ↔ Tajwan).
3. **Krzywa uczenia się dzień po dniu (4 osoby):** porównanie trendu punktów i mediany błędu (km) od dnia 1 do dnia 30 — kto robi największy progres, a kto startował z najwyższego pułapu.
4. **Czas namysłu vs celność i skuteczność wskazówek:** czy zastanawianie się ponad minutę pomaga, czy psuje wynik oraz które wskazówki (język, architektura, krajobraz) dają najwyższą skuteczność.
5. **Efekt WOW na prezentację:** **1 runda GeoGuessr na żywo z salą** — publiczność głosuje na kraj/miejsce, a dashboard od razu porównuje wynik sali ze średnią zespołu na danej mapie.

### Przykładowy schemat danych
- `geoguessr_rundy.csv`: `id_gry`, `nr_rundy`, `osoba`, `data`, `tryb`, `true_country`, `true_lat`, `true_lon`, `guess_country`, `guess_lat`, `guess_lon`, `blad_km`, `punkty`, `czas_s`, `wskazowka`
- *(wariant kostka Rubika)* `cstimer_solves.csv`: `osoba`, `nr_ulozenia`, `timestamp`, `czas_s`, `kara`, `scramble`, `ao5`, `ao12`
