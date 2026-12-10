# Centrum RP

Serwis do politycznego RP: kadencje, skład władz, kluby, posiedzenia (kworum, głosowania), prace komisyjne i archiwum wyników.
Frontend: jeden plik `index.html` (GitHub Pages). Backend: Firebase (Authentication + Firestore).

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
5. *Ustawienia projektu* → *Twoje aplikacje* → dodaj aplikację **Web** → skopiuj obiekt `firebaseConfig` i wklej go na górze skryptu w `index.html` (zastąp wartości `TWOJ_...`).
6. Wrzuć pliki do repozytorium na GitHubie → *Settings* → *Pages* → *Deploy from branch* (`main`, folder `/`).
7. *Authentication* → *Settings* → *Authorized domains* → dodaj `twojlogin.github.io`.
8. Wejdź na stronę i załóż pierwsze konto – to będzie Prezydent.

Dopóki `firebaseConfig` zawiera `TWOJ_...`, strona działa w **trybie demo** (dane w localStorage przeglądarki, przycisk „Wczytaj przykładowe dane”, konta demo z hasłem `demo123`).

## Struktura danych (Firestore)
- `users/{uid}` – nick, postac, role
- `terms` – kadencje (liczba posłów/senatorów, `offices`: prezydent, marszałkowie, wicemarszałkowie, premier, rząd)
- `clubs` – kluby/koła (kadencja, mandaty w Sejmie/Senacie, właściciel, przewodniczący, postacie)
- `sittings` – posiedzenia (izba, status, wynik kworum)
- `votes` – głosowania: `kind: plenary` (głosy wpisywane per klub) lub `kind: committee` (imienne głosy członków komisji)
- `committees` – komisje (członkowie, przewodniczący)
- `settings/global` – motyw
- `meta/bootstrap` – kto został pierwszym Prezydentem

## Tablice wyników
Funkcje `board90(v)` i `board2000(v)` w `index.html` – każdy motyw ma własną tablicę.
