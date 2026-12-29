# Plan Sprintu nr 1

- **Data:** 2026-12-22
- **Okres trwania:** 2026-12-22 – 2027-01-03 (termin roboczy; główny cel realizacji do 2026-12-31, 2027-01-02/03 jako bufor integracyjny i przegląd)
- **Uczestnicy:** Michał Olszowy, Jakub Szpotowicz, Nikola Pisarska

---

## 1. Cel Sprintu (Sprint Goal)

> Użytkownik może założyć konto, zalogować się, wystawić ofertę ze zdjęciami i znaleźć ją na liście ofert.

### Ramy czasowe i dostępność

- Główne dni pracy: 22–23 oraz 28–31 grudnia 2026 r.
- 24–27 grudnia i 1 stycznia: przerwa świąteczna / weekend.
- 2–3 stycznia 2027 r.: bufor na integrację, poprawki, Sprint Review i Retrospektywę 1 — tylko w zakresie uzgodnionym przez zespół.
- Proponowany Sprint Review i Retrospektywa 1: 3 stycznia 2027 r.; jeżeli termin weekendowy nie pasuje wszystkim, spotkanie odbędzie się 4 stycznia przed planowaniem następnego sprintu.
- Nie planujemy jeszcze Sprintu 2 ani 3. Ich zakres i długość ustalimy po przeglądzie rzeczywistego postępu i retrospektywie.

---

## 2. Wybrane Historyjki Użytkownika (Backlog Sprintu)

Źródło: `backlog.csv`. Numery historyjek, opisy i estymacje są z niego skopiowane 1:1.

---

### Historyjka 1: US-001 - Rejestracja z potwierdzeniem e-mail

- **Opis:** Jako gość, chcę zarejestrować konto e-mailem i potwierdzić je linkiem aktywacyjnym, aby korzystać z platformy.
- **Osoba:** Michał Olszowy
- **Priorytet:** Wysoki
- **Estymacja:** 5 Story Points
- **Event Storming:** C01, C02, C03
- **Wymagania / ADR:** FR-01, NFR-04, ADR-006, ADR-018
- **Kryteria akceptacji:**
  - [ ] Hasło ma minimum 8 znaków.
  - [ ] Po rejestracji w Mailpicie pojawia się mail z linkiem aktywacyjnym (przez `IEmailSender`).
  - [ ] Konto bez potwierdzonego adresu nie może się zalogować.

---

### Historyjka 2: US-002 - Logowanie i sesja

- **Opis:** Jako użytkownik, chcę logować się i wylogowywać, a sesja ma się sama odświeżać, aby nie logować się co chwilę.
- **Osoba:** Michał Olszowy
- **Priorytet:** Wysoki
- **Estymacja:** 8 Story Points
- **Event Storming:** C04, C09
- **Wymagania / ADR:** FR-03, NFR-04, NFR-05, ADR-006
- **Kryteria akceptacji:**
  - [ ] Logowanie zwraca JWT ważny 15 minut.
  - [ ] Token odświeżania jest w ciasteczku `HttpOnly`, `Secure`, `SameSite=Strict` i zmienia się przy odświeżeniu.
  - [ ] Po 5 nieudanych próbach konto blokuje się na 15 minut.
  - [ ] Wylogowanie unieważnia token odświeżania.

---

### Historyjka 3: US-004 - Reset hasła

- **Opis:** Jako użytkownik, chcę zresetować hasło przez e-mail, aby odzyskać dostęp do konta.
- **Osoba:** Michał Olszowy
- **Priorytet:** Wysoki
- **Estymacja:** 3 Story Points
- **Event Storming:** C06, C07, C08
- **Wymagania / ADR:** FR-03, ADR-018
- **Kryteria akceptacji:**
  - [ ] Po podaniu e-maila przychodzi mail z jednorazowym linkiem.
  - [ ] Link działa raz i wygasa po określonym czasie.

---

### Historyjka 4: US-006 - Test koncepcji RustFS

- **Opis:** Jako zespół, chcemy sprawdzić RustFS testem koncepcji (bucket, upload JPEG/PNG/WebP, podpisany URL, usuwanie, trwały wolumen, ukryte oferty, CI), aby potwierdzić poprawność używanych operacji S3 w wybranym RustFS.
- **Osoba:** Michał Olszowy
- **Priorytet:** Wysoki
- **Estymacja:** 3 Story Points
- **Event Storming:** —
- **Wymagania / ADR:** ADR-016, NFR-11
- **Kryteria akceptacji:**
  - [ ] Działa utworzenie bucketu, upload JPEG, PNG i WebP, podpisany URL i usuwanie.
  - [ ] Pliki zostają po restarcie kontenera.
  - [ ] Wynik testu jest opisany w PR; po pozytywnym teście integracja zdjęć może zostać uznana za gotową zgodnie z zaakceptowanym ADR-016.

---

### Historyjka 5: US-007 - Zdjęcia oferty

- **Opis:** Jako właściciel, chcę dodać do oferty od 1 do 8 zdjęć, aby inni widzieli przedmiot; zdjęcia trafiają do magazynu S3 za interfejsem IPhotoStorage.
- **Osoba:** Michał Olszowy
- **Priorytet:** Wysoki
- **Estymacja:** 5 Story Points
- **Event Storming:** C11
- **Wymagania / ADR:** FR-10, NFR-07, NFR-11, ADR-016
- **Kryteria akceptacji:**
  - [ ] Przyjmowane są tylko JPEG, PNG i WebP do 10 MB, od 1 do 8 zdjęć; typ sprawdzany po zawartości pliku.
  - [ ] EXIF jest usuwany, a serwer tworzy miniaturę 400 px.
  - [ ] Przeglądarka dostaje krótkotrwałe podpisane URL-e.

---

### Historyjka 6: US-025 - Środowisko, schemat bazy i migracje

- **Opis:** Jako zespół, chcemy uruchamiać całość jednym docker compose up (api, web, postgres z PostGIS, rustfs, mailpit) ze schematem, migracjami, seedem i kontem administratora.
- **Osoba:** Jakub Szpotowicz
- **Priorytet:** Wysoki
- **Estymacja:** 8 Story Points
- **Event Storming:** A01–A12
- **Wymagania / ADR:** NFR-01, NFR-16, NFR-18, NFR-21, ADR-001, ADR-004, ADR-007, ADR-015
- **Kryteria akceptacji:**
  - [ ] Projekt startuje jednym `docker compose up` (api, web, postgres z PostGIS, rustfs, mailpit).
  - [ ] Migracje tworzą tabele kont (Identity), ofert, kategorii i zdjęć.
  - [ ] Przy pierwszym starcie tworzą się przykładowe dane i konto administratora.
  - [ ] Obrazy mają konkretne tagi, nie `latest`.

---

### Historyjka 7: US-027 - Wspólne zasady API

- **Opis:** Jako zespół, chcemy wspólnych zasad API: prefiks /api/v1, błędy ProblemDetails, OpenAPI ze Scalar, CORS tylko dla frontu, rate limiting, czasy w UTC.
- **Osoba:** Jakub Szpotowicz
- **Priorytet:** Wysoki
- **Estymacja:** 3 Story Points
- **Event Storming:** —
- **Wymagania / ADR:** NFR-02, NFR-03, NFR-07, NFR-08, NFR-13, ADR-013
- **Kryteria akceptacji:**
  - [ ] Wszystkie endpointy są pod `/api/v1`, a błędy mają format ProblemDetails.
  - [ ] Specyfikacja jest pod `/openapi/v1.json` i w Scalar.
  - [ ] CORS przepuszcza tylko adres frontendu, a logowanie i rejestracja mają rate limiting.

---

### Historyjka 8: US-028 - Konfiguracja logów

- **Opis:** Jako zespół, chcemy logów Serilog: Information do konsoli, Warning i wyższe do PostgreSQL z retencją 30 dni, identyfikator żądania, bez sekretów, endpoint /health.
- **Osoba:** Jakub Szpotowicz
- **Priorytet:** Wysoki
- **Estymacja:** 3 Story Points
- **Event Storming:** —
- **Wymagania / ADR:** NFR-15, ADR-017
- **Kryteria akceptacji:**
  - [ ] Information idzie do konsoli, Warning, Error i Fatal także do PostgreSQL.
  - [ ] Każdy wpis ma identyfikator żądania i, jeśli jest, użytkownika.
  - [ ] W logach nie ma haseł, tokenów ani linków aktywacyjnych.
  - [ ] Wpisy starsze niż 30 dni są usuwane; `/health` odpowiada.

---

### Historyjka 9: US-029 - Publikacja oferty

- **Opis:** Jako właściciel, chcę opublikować ofertę z nazwą, opisem, kategorią, stanem, lokalizacją i jednym sposobem udostępnienia (z oczekiwaniami przy wymianie i terminami przy wypożyczeniu).
- **Osoba:** Jakub Szpotowicz
- **Priorytet:** Wysoki
- **Estymacja:** 5 Story Points
- **Event Storming:** C12
- **Wymagania / ADR:** FR-10, FR-11, FR-13, FR-14, FR-15, FR-17, NFR-07
- **Kryteria akceptacji:**
  - [ ] Oferta bez wymaganych pól jest odrzucana z czytelnym błędem.
  - [ ] Oferta ma dokładnie jeden sposób udostępnienia i stan ze słownika.
  - [ ] Nowa oferta ma status „aktywna”.

---

### Historyjka 10: US-032 - Kategorie

- **Opis:** Jako administrator, chcę dodawać, zmieniać i dezaktywować kategorie w drzewie, bez usuwania używanych.
- **Osoba:** Jakub Szpotowicz
- **Priorytet:** Wysoki
- **Estymacja:** 3 Story Points
- **Event Storming:** C64, C65, C66
- **Wymagania / ADR:** FR-91, FR-95
- **Kryteria akceptacji:**
  - [ ] Kategorie tworzą drzewo.
  - [ ] Używanej kategorii nie da się usunąć, tylko dezaktywować.

---

### Historyjka 11: US-033 - Wyszukiwanie i filtry

- **Opis:** Jako gość, chcę wyszukiwać oferty po nazwie (bez względu na wielkość liter i polskie znaki), filtrować je i przeglądać stronami od najnowszych.
- **Osoba:** Jakub Szpotowicz
- **Priorytet:** Wysoki
- **Estymacja:** 5 Story Points
- **Event Storming:** V04
- **Wymagania / ADR:** FR-20, FR-21, FR-23, ADR-005
- **Kryteria akceptacji:**
  - [ ] Wyszukiwanie ignoruje wielkość liter i polskie znaki.
  - [ ] Działają filtry: kategoria, sposób udostępnienia, stan.
  - [ ] Wyniki mają `page`, `pageSize` i `totalCount`.

---

### Historyjka 12: US-048 - Szkielet frontendu

- **Opis:** Jako zespół, chcemy szkieletu frontendu: React + TypeScript + Vite, routing, klient API, obsługa sesji z odświeżaniem tokenu, ESLint i Prettier.
- **Osoba:** Nikola Pisarska
- **Priorytet:** Wysoki
- **Estymacja:** 3 Story Points
- **Event Storming:** —
- **Wymagania / ADR:** NFR-01, NFR-05, NFR-16, ADR-003
- **Kryteria akceptacji:**
  - [ ] Aplikacja startuje w kontenerze `web`.
  - [ ] Sesja odświeża się sama po wygaśnięciu tokenu.
  - [ ] Repozytorium ma `.nvmrc` i `package-lock.json`.

---

### Historyjka 13: US-049 - Formularze konta

- **Opis:** Jako gość, chcę formularze rejestracji, logowania i resetu hasła oraz przycisk „Zaloguj przez Google”.
- **Osoba:** Nikola Pisarska
- **Priorytet:** Wysoki
- **Estymacja:** 5 Story Points
- **Event Storming:** V01
- **Wymagania / ADR:** FR-01, FR-02, FR-03
- **Kryteria akceptacji:**
  - [ ] Formularze pokazują błędy walidacji przy polach.
  - [ ] Rejestracja, logowanie i reset hasła działają z API.
  - [ ] Przycisk Google jest widoczny (logowanie Google w kolejnym sprincie).

---

### Historyjka 14: US-051 - Formularz oferty

- **Opis:** Jako właściciel, chcę formularz wystawiania i edycji oferty ze zdjęciami, pinezką lub adresem, sposobem udostępnienia i terminami.
- **Osoba:** Nikola Pisarska
- **Priorytet:** Wysoki
- **Estymacja:** 8 Story Points
- **Event Storming:** V03
- **Wymagania / ADR:** FR-10–FR-16
- **Kryteria akceptacji:**
  - [ ] Zdjęcia można dodać i usunąć przed zapisem, z podglądem.
  - [ ] Lokalizację wskazuje się pinezką na mapie.
  - [ ] Ten sam formularz służy do edycji.

---

### Historyjka 15: US-052 - Lista ofert

- **Opis:** Jako gość, chcę listę ofert z wyszukiwarką, filtrami, sortowaniem i paginacją.
- **Osoba:** Nikola Pisarska
- **Priorytet:** Wysoki
- **Estymacja:** 5 Story Points
- **Event Storming:** V04
- **Wymagania / ADR:** FR-20, FR-21, FR-23, FR-24
- **Kryteria akceptacji:**
  - [ ] Lista pokazuje miniaturę, nazwę, kategorię i sposób udostępnienia.
  - [ ] Zmiana filtra odświeża wyniki bez przeładowania strony.

---

### Podsumowanie

| Osoba | Historyjki | Story Points |
| --- | --- | --- |
| Michał Olszowy | US-001, US-002, US-004, US-006, US-007 | 24 |
| Jakub Szpotowicz | US-025, US-027, US-028, US-029, US-032, US-033 | 27 |
| Nikola Pisarska | US-048, US-049, US-051, US-052 | 21 |

- **Łączna suma Story Points:** 72
- **Pojemność zespołu:** pierwszy sprint, brak historycznej prędkości.

---

## 3. Podział na zadania

### Michał Olszowy

- [ ] `IEmailSender` z implementacją SMTP do Mailpita
- [ ] Konfiguracja ASP.NET Core Identity (hasło min. 8 znaków, blokada po 5 próbach)
- [ ] Endpointy: rejestracja, potwierdzenie e-maila, logowanie, odświeżenie, wylogowanie, reset hasła
- [ ] Wydawanie JWT i rotacja tokenu odświeżania
- [ ] Test koncepcji RustFS według listy z ADR-016
- [ ] `IPhotoStorage` z klientem S3: upload, walidacja, EXIF, miniatura, podpisane URL-e
- [ ] Testy jednostkowe walidacji zdjęć i wydawania tokenów

### Jakub Szpotowicz

- [ ] Docker Compose z konkretnymi tagami obrazów i `global.json`
- [ ] Encje, migracje i seed: konta, oferty, kategorie, zdjęcia
- [ ] Wspólne ustawienia API: `/api/v1`, ProblemDetails, OpenAPI + Scalar, CORS, rate limiting
- [ ] Serilog: konsola, sink PostgreSQL dla Warning i wyższych, retencja, `/health`
- [ ] Endpointy: publikacja oferty, kategorie, wyszukiwanie
- [ ] Testy integracyjne endpointów ofert (Testcontainers)

### Nikola Pisarska

- [ ] Szkielet React + TypeScript + Vite, routing, klient API, ESLint i Prettier
- [ ] Obsługa sesji z odświeżaniem tokenu
- [ ] Formularze: rejestracja, logowanie, reset hasła
- [ ] Formularz oferty ze zdjęciami i mapą (Leaflet)
- [ ] Lista ofert z filtrami i paginacją
- [ ] Testy komponentów formularzy (Vitest + Testing Library)

---

## 4. Poza zakresem Sprintu 1 / zależności na kolejny sprint

- US-008 (GitHub Actions CI) pozostaje w Product Backlogu i musi zostać zaplanowane najpóźniej na kolejny sprint; testy z tego sprintu uruchamiamy lokalnie i w środowisku kontenerowym.
- US-003 (rzeczywiste logowanie Google) nie jest w tym sprincie realizowane; przycisk na formularzu może być widoczny jako nieaktywny lub oznaczony jako funkcja planowana. Nie oznaczamy integracji Google jako ukończonej.
- US-006 (PoC RustFS) jest warunkiem zakończenia integracji zdjęć z US-007. Jeżeli PoC nie przejdzie, nie obchodzimy problemu ani nie wracamy automatycznie do MinIO; zgłaszamy bloker i aktualizujemy decyzję.
- 72 SP to estymacja wybranego zakresu, a nie potwierdzona prędkość zespołu. Po pierwszym sprincie porównujemy plan z rzeczywistym wykonaniem i na tej podstawie planujemy następny.

## 5. Definicja Ukończenia (Definition of Done)

Historyjka jest uznana za "ukończoną", gdy spełnia następujące kryteria:
- [ ] Kod został napisany i działa zgodnie z kryteriami akceptacji.
- [ ] Testy jednostkowe i integracyjne odpowiednie dla historyjki zostały napisane i przechodzą pomyślnie.
- [ ] Testy komponentów frontendu przechodzą; wynik jest odnotowany w Pull Request.
- [ ] Kod został sprawdzony i zatwierdzony w procesie Code Review.
- [ ] Funkcjonalność działa po `docker compose up`.
- [ ] Endpointy są opisane w OpenAPI.
- [ ] Nowe zależności mają przypięte wersje i są wpisane do `wersje-technologii.md`.
- [ ] W logach i w repozytorium nie ma haseł, tokenów ani sekretów.
- [ ] Dokumentacja została zaktualizowana (jeśli to konieczne).
