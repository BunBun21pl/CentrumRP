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

## PKW
- **Obwieszczenia** – archiwum wyborów parlamentarnych, prezydenckich (I i II tura), samorządowych i referendów. Publikuje Prezydent; każdy może je czytać i pobrać jako PNG. Z wyników wyborów parlamentarnych Prezydent może jednym kliknięciem utworzyć nową kadencję z klubami.
- **Kalkulator wyborczy** – poparcie komitetów → mandaty w okręgach. Progi (partie / koalicje / mniejszości), wspólne listy z rozbiciem mandatów na partie, metody d'Hondta, Sainte-Laguë, zmodyfikowana Sainte-Laguë i Hare-Niemeyera, lista krajowa, profil regionalny (siła komitetu w okręgach), koalicje (większość, 3/5, 2/3), liczba głosów brakujących do kolejnego mandatu, eksport PNG i zamiana wyniku w obwieszczenie.
- **Okręgi wyborcze** – mapy okręgów dla różnych ordynacji (wzory 1991, 1993–1997, 2001, 2011–2023 i generator). Wzory 1991 i 1993 dzielą mandaty po równo – uzupełnij siedziby i liczby mandatów.

## Struktura danych (Firestore)
- `users/{uid}` – nick, postac, role
- `terms` – kadencje (liczba posłów/senatorów, `offices`: prezydent, marszałkowie, wicemarszałkowie, premier, rząd)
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
