# Centrum RP

Serwis do politycznego RP: kadencje, skład władz, kluby, posiedzenia (kworum, głosowania), prace komisyjne i archiwum wyników.
Frontend: `index.html` + `firebase-config.js` (GitHub Pages). Backend: Firebase (Authentication + Firestore).

## Pliki
| Plik | Co zawiera |
|---|---|
| `index.html` | cała aplikacja – przy aktualizacjach podmieniasz tylko ten plik |
| `firebase-config.js` | Twoje dane Firebase – wklejasz raz i **nie nadpisujesz** przy aktualizacjach |
| `firestore.rules` | reguły bezpieczeństwa bazy (wgrać ponownie, jeśli się zmienią) |

## Role
| Rola | Uprawnienia |
|---|---|
| **Prezydent** (administrator) | wszystko: tworzy kadencje, nadaje role, wybiera motyw ('90 / 2000), zarządza posiedzeniami, głosowaniami, komisjami i wszystkimi klubami |
| **Marszałek** | posiedzenia, kworum, głosowania, komisje, skład władz, wszystkie kluby |
| **Poseł** | tworzy kluby / koła i zarządza tylko tymi, które sam utworzył; głosuje w komisjach, do których należy |
| **Obywatel** | przegląda wszystko (wyniki głosowań, skład władz, kluby) |

Pierwsze konto założone w serwisie automatycznie dostaje rolę **Prezydent**. Kolejne konta to Obywatele – role nadaje Prezydent w zakładce *Administracja*.

## Uruchomienie
1. **Firebase Console** → *Dodaj projekt*.
2. *Authentication* → *Sign-in method* → włącz **E-mail/hasło**.
3. *Firestore Database* → *Utwórz bazę danych* (tryb produkcyjny).
4. *Firestore* → *Reguły* → wklej zawartość `firestore.rules` → *Opublikuj*.
5. *Ustawienia projektu* → *Twoje aplikacje* → dodaj aplikację **Web** → skopiuj wartości `firebaseConfig` do pliku `firebase-config.js` (zastąp `TWOJ_...`). Klucz `apiKey` aplikacji webowej Firebase nie jest tajny – dostęp chronią reguły z `firestore.rules`.
6. Wrzuć pliki do repozytorium na GitHubie → *Settings* → *Pages* → *Deploy from branch* (`main`, folder `/`).
7. *Authentication* → *Settings* → *Authorized domains* → dodaj `twojlogin.github.io`.
8. Wejdź na stronę i załóż pierwsze konto – to będzie Prezydent.

Dopóki `firebase-config.js` zawiera `TWOJ_...`, strona działa w **trybie demo** (dane w localStorage przeglądarki, przycisk „Wczytaj przykładowe dane”, konta demo z hasłem `demo123`).

## Scenariusz posiedzenia (Marszałek i Prezydent)
W widoku posiedzenia przycisk „📜 Scenariusz dla marszałka” otwiera edytor tekstu, który marszałek odczytuje na sali. Scenariusz składa się z elementów: otwarcie (lub wznowienie obrad), porządek dzienny, kworum, punkty porządku (I, II, III czytanie, projekt uchwały, informacja, wybór, pytania), głosowanie, przerwa, oświadczenia, zamknięcie i własny tekst. Program sam wstawia formuły („Otwieram…”, „Przystępujemy do rozpatrzenia punktu…”, „Kto z pań i panów posłów jest za…”), numerację punktów, wynik kworum i wyniki zamkniętych głosowań. Procedura uproszczona: pierwsze czytanie kończy się od razu głosowaniem nad całością projektu, chyba że zgłoszono wniosek o skierowanie projektu do komisji (wtedy najpierw głosowanie nad wnioskiem); trzecie czytanie służy do ponownego uchwalenia ustawy odrzuconej przez Senat (głosowanie nad odrzuceniem uchwały Senatu – 2/3 według noweli kwietniowej, bezwzględna większość po Małej Konstytucji). Do projektów (pierwsze czytanie, sprawozdanie komisji, projekt uchwały) można dodać poprawki – treść, wnioskodawcę, rekomendację i uwagę; są głosowane po kolei przed całością projektu, a przycisk „Utwórz głosowania dla poprawek” zakłada dla nich głosowania na posiedzeniu. Głosowania odbywają się w blokach głosowań – jeden blok na wszystko albo kilka bloków z wybranymi punktami; punkt może też mieć głosowanie od razu po rozpatrzeniu. Scenariusz zapisuje się przy posiedzeniu; można go wydrukować (🖨 Drukuj – zwykła lub duża czcionka, także jako PDF), można go skopiować (także z formatowaniem Discorda), pobrać jako .txt i czytać na pełnym ekranie.

## Data w grze
Prezydent ustawia „datę w grze” (nagłówek strony albo Administracja). Ta data podpowiada się we wszystkich formularzach – strona nigdy nie wstawia prawdziwej dzisiejszej daty. Głosowania mają własną datę w grze (domyślnie data posiedzenia), a kluczowe zmiany (rząd, prezydent, nazwa klubu, rozwiązanie klubu, wnioski) wymagają podania daty.

## Kluby: kilku zarządców, przyjmowanie niezrzeszonych, mówcy
- Klubem może zarządzać kilku graczy (np. klub koalicyjny z kilkoma frakcjami): główny zarządca + współzarządcy, ustawiani w „Zarządzaj”.
- Zarządca klubu składa wniosek „➕ Przyjmij niezrzeszonych” (izba, liczba, postacie, data w grze). Wniosek akceptuje lub odrzuca Prezydent w Administracji; po akceptacji rośnie liczba mandatów klubu, a postacie trafiają do składu.
- W widoku posiedzenia jest „Porządek dzienny i mówcy klubów”: zarządcy klubów zgłaszają mówców do punktów (forma wystąpienia, czas). Zgłoszeni mówcy trafiają automatycznie do scenariusza Marszałka (kluby od największego). Porządek dzienny pojawia się po zapisaniu scenariusza posiedzenia.

## Dziennik Ustaw i Monitor Polski
Zakładka „Dz.U. i M.P.” – rejestr ogłoszonych aktów. Prezydent i Marszałek dodają pozycje: rodzaj aktu, organ, data aktu i ogłoszenia, przedmiot oraz link do tekstu w Google Docs. Tytuł składa się sam („Ustawa z dnia 8 marca 1990 r. o …”), a numeracja jest automatyczna w formacie „Dz.U. z 1990 r. Nr 16, poz. 95” / „M.P. z 1990 r. Nr 5, poz. 12”: pozycje rosną kolejno w danym roku i dzienniku, a nowy numer dziennika zaczyna się przy nowej dacie ogłoszenia (można to poprawić ręcznie). Ustawy i rozporządzenia domyślnie trafiają do Dziennika Ustaw, a uchwały, zarządzenia, postanowienia i obwieszczenia – do Monitora Polskiego. Przy przyjętym głosowaniu jest przycisk „Opublikuj w Dz.U. / M.P.”, a karta głosowania pokazuje potem jego publikator. Okno nowej pozycji podsuwa wzór dokumentu (linki w stałej `WZORY` w index.html). Wymaga wgrania zaktualizowanych `firestore.rules` (kolekcja `journal`).

## Historia urzędów i klubów
- **Prezydent RP** – urząd niezależny od parlamentu: historia prezydentów jest wspólna dla wszystkich kadencji (`settings/presidency`) i sama przechodzi na każdą nową kadencję. W Centrum panel „Prezydent Rzeczypospolitej Polskiej”: „Nowy Prezydent RP” kończy urzędowanie poprzednika (z datą i powodem) i zapisuje go w historii; „Edytuj historię” pozwala poprawić daty. Stare zapisy z kadencji są przenoszone automatycznie.
- **Głosowania nad kandydaturami** – przy tworzeniu głosowania wybierz rodzaj „Nad kandydaturami” i wpisz kandydatów (z klubem zgłaszającym). Głosy klubów wpisuje się osobno na każdego kandydata, plus wstrzymujący się i karty nieważne (przyciski „Cały klub na…”). Można ustawić **liczbę miejsc do obsadzenia** (np. 3) – wtedy każdy głosuje na nie więcej niż tylu kandydatów, w formularzu dochodzi kolumna „Głosowało (karty ważne)”, a wybrani zostają kandydaci z największą liczbą głosów, którzy osiągnęli wymaganą większość (remis na ostatnim miejscu = miejsce nieobsadzone). Przy jednym miejscu wygrywa kandydat, który osiągnął wymaganą większość (bezwzględna, ustawowa, 3/5, 2/3; „zwykła” = względna, czyli najwięcej głosów; remis = brak wyboru). Motyw '90: protokół z głosowania przy użyciu imiennych kart wyborczych (wzór karty, liczba kart ważnych i nieważnych, głosy na kandydatów, rozkład według klubów, podpisy); motyw 2000: tablica z urządzenia do głosowania z kafelkami kandydatów. Scenariusz Marszałka ma osobne formuły (rozdanie i zebranie kart albo głosowanie przyciskiem przy nazwisku).
- **Komisje Zgromadzenia Narodowego** – przy tworzeniu komisji wybierz izbę „Zgromadzenie Narodowe”: dla każdego klubu wpisujesz osobno liczbę posłów i senatorów (albo „Rozdziel N posłów i M senatorów” proporcjonalnie do siły klubów w każdej izbie). Skład pokazuje kolumny Posłów / Senatorów / Razem; głosowania komisji działają jak w zwykłych komisjach.
- **Prezydium Sejmu i Senatu** – panel w Centrum: Marszałek, wicemarszałkowie i Marszałek Senior każdej izby. „Zmiana w Prezydium” wybiera nowego marszałka / wicemarszałka / seniora, odwołuje lub zastępuje dotychczasowego (data w grze i powód) i zapisuje go wśród byłych członków Prezydium. Wybór Marszałka automatycznie kończy funkcję seniora. „Edytuj historię” (także przycisk „Prezydium” w zakładce Kadencje) służy do poprawek.
- **Kluby** – zmiana nazwy, skrótu lub barw zapisuje poprzednią wersję w historii klubu (z datą w grze). Rozwiązany klub trafia do archiwum zamiast znikać (można go przywrócić albo usunąć na stałe).
- **Głosowania i kworum** zapisują skład klubów z chwili głosowania (nazwy, barwy, liczba miejsc), więc późniejsza zmiana nazwy czy rozwiązanie klubu nie zmienia starych wyników. Dla głosowań sprzed tej wersji jest przycisk w Administracji: „Utrwal skład klubów w dotychczasowych głosowaniach” – kliknij go przed pierwszą zmianą nazwy klubu.
- Byli prezydenci, premierzy i ministrowie są pokazywani z nazwą klubu, jaką klub miał w czasie ich urzędowania.

## Komisje
Skład komisji podaje się według klubów (ilu członków z każdego klubu, plus niezrzeszeni) – można go też rozdzielić automatycznie proporcjonalnie do siły klubów w izbie. W głosowaniu komisji prowadzący wpisuje, ilu członków każdego klubu było za, przeciw i wstrzymało się – tak jak na posiedzeniu Sejmu. Kworum komisji: 1/3 członków. Głosowania prowadzą Prezydent, Marszałek i (opcjonalnie) wskazany gracz-przewodniczący.

## PKW
- **Obwieszczenia** – archiwum wyborów parlamentarnych, prezydenckich (I i II tura), samorządowych i referendów. Publikuje Prezydent; każdy może je czytać i pobrać jako PNG. Z wyników wyborów parlamentarnych Prezydent może jednym kliknięciem utworzyć nową kadencję z klubami.
- **Kalkulator wyborczy** – poparcie komitetów → mandaty w okręgach. Progi (partie / koalicje / mniejszości), wspólne listy z rozbiciem mandatów na partie, metody d'Hondta, Sainte-Laguë, zmodyfikowana Sainte-Laguë i Hare-Niemeyera, lista krajowa, profil regionalny (siła komitetu w okręgach), koalicje (większość, 3/5, 2/3), liczba głosów brakujących do kolejnego mandatu, eksport PNG i zamiana wyniku w obwieszczenie.
- **Kalkulator Senatu** – dwie ordynacje: 1989 (49 województw, 47 × 2 + warszawskie i katowickie × 3 senatorów, głosowanie większościowe z opcją II tury przy braku >50%) oraz 100 okręgów jednomandatowych (JOW). Poparcie w okręgu wynika z porównania poglądów komitetu z profilem wyborców okręgu na czterech osiach: gospodarka, światopogląd, stosunek do PRL, wieś–miasto. Są pakty (wspólni kandydaci), ręczne korekty w okręgach, mapa kafelkowa, najbardziej wyrównane okręgi, koalicje i eksport PNG. Profile województw są przybliżone – zduplikuj mapę i popraw je w edytorze okręgów.
- **Okręgi wyborcze** – mapy okręgów dla różnych ordynacji (wzory 1991, 1993–1997, 2001, 2011–2023 i generator). Wzory 1991 i 1993 dzielą mandaty po równo – uzupełnij siedziby i liczby mandatów.

## Wieczór wyborczy
Zakładka dla Prezydenta (reżyserka) i dla wszystkich widzów, gdy wieczór trwa. Wyniki końcowe pochodzą z kalkulatorów Sejmu i Senatu Prezydenta. Etapy: głosowanie trwa → exit poll (losowe odchylenie ok. ±2–3 pp) → late poll (ok. ±1 pp) → liczenie głosów (ręczne albo automatyczne, z tempem) → wyniki oficjalne. Prezydent ustawia godzinę na ekranie, ogłasza wyniki w okręgach, zmienia zwycięzcę w okręgu/województwie, dodaje komunikaty na pasek i może opublikować obwieszczenie PKW. Motyw '90 to plansza telewizyjna w stylu tamtych lat, motyw 2000 – nowoczesna grafika z półkolami, mapą okręgów i paskiem „PILNE”. Wieczór może też dotyczyć **wyborów prezydenckich** (I albo II tura): Prezydent wpisuje kandydatów z wynikiem końcowym i poglądami, a symulator rozkłada poparcie na 49 województw według ich profili (jak w kalkulatorze Senatu). Transmisja pokazuje słupki z linią 50%, prognozę („wygrywa w I turze” / „II tura: A i B”), województwa z prowadzącym kandydatem, a na koniec ogłoszenie wybranego prezydenta i obwieszczenie PKW. Każdy widz może oglądać transmisję na pełnym ekranie (przycisk „⛶ Oglądaj na pełnym ekranie”) – ekran aktualizuje się na żywo i nie wychodzi z trybu pełnoekranowego przy zmianach; tam, gdzie przeglądarka nie obsługuje pełnego ekranu (np. iPhone), transmisja zajmuje całe okno. Stan transmisji jest w `settings/night`.

## Struktura danych (Firestore)
- `users/{uid}` – nick, postac, role
- `terms` – kadencje (liczba posłów/senatorów, `presidium`: historia Prezydium, `offices`: bieżący skład, `governments`: rządy); `settings/presidency` – historia Prezydentów RP
- `clubs` – kluby/koła (kadencja, mandaty w Sejmie/Senacie, właściciel, przewodniczący, postacie)
- `sittings` – posiedzenia (izba, status, wynik kworum)
- `votes` – głosowania: `kind: plenary` (głosy wpisywane per klub) lub `kind: committee` (imienne głosy członków komisji)
- `committees` – komisje (członkowie, przewodniczący)
- `elections` – obwieszczenia PKW
- `districtMaps` – mapy okręgów wyborczych
- `settings/global` – motyw
- `meta/bootstrap` – kto został pierwszym Prezydentem

## Tablice wyników
Funkcje `board90(v)` i `board2000(v)` w `index.html` – każdy motyw ma własną tablicę.
