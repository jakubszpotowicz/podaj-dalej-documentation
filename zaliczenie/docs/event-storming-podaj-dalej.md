# Event Storming — Podaj Dalej

> Wersja zsynchronizowana z decyzjami zespołu z 21.12.2026: RustFS, rozmowa 1:1 przed propozycją i jej powiązanie z transakcją po akceptacji, e-mail wymagany w zachowaniu aplikacji (Mailpit lokalnie).

> **Status dokumentu:** wersja robocza do wspólnego warsztatu i zatwierdzenia przez zespół.  
> **Projekt:** Podaj Dalej — platforma do wymiany, oddawania i wypożyczania przedmiotów między użytkownikami.  
> **Zespół:** Jakub Szpotowicz, Michał Olszowy, Nikola Pisarska.  
> **Data warsztatu:** [uzupełnić po spotkaniu]  
> **Uczestnicy:** [potwierdzić obecność]

## 1. Cel warsztatu

Celem Event Stormingu jest wspólne przedstawienie procesów biznesowych platformy Podaj Dalej, uporządkowanie zdarzeń w kolejności ich występowania oraz wskazanie komend, agregatów, polityk, widoków i kwestii wymagających decyzji zespołu.

Model obejmuje główne procesy wynikające z tematu projektu: zakładanie konta, wystawianie i wyszukiwanie ofert, składanie i obsługę propozycji, realizację oddania/wymiany/wypożyczenia, komunikację, zwroty, oceny, historię, statystyki i moderację.

**Ważne:** dokument jest materiałem przygotowawczym. Zespół powinien przejść przez karteczki wspólnie, poprawić kolejność i nazewnictwo, rozstrzygnąć pytania otwarte oraz dopiero wtedy zatwierdzić model jako wynik warsztatu. Nie należy wpisywać daty ani stwierdzać, że warsztat się odbył, przed jego przeprowadzeniem.

## 2. Legenda karteczek

Kolory odpowiadają szablonowi Event Storming udostępnionemu przez prowadzącego:

| Kolor | Typ | Zasada zapisu | Przykład |
|---|---|---|---|
| Pomarańczowy | **Zdarzenie (Event)** | Czas przeszły — coś, co już się wydarzyło | „Oferta została opublikowana” |
| Niebieski | **Komenda (Command)** | Tryb rozkazujący — polecenie wykonania działania | „Opublikuj ofertę” |
| Żółty | **Agregat (Aggregate)** | Obiekt/grupa obiektów, których stan jest zmieniany | „Oferta przedmiotu” |
| Fioletowy | **Polityka (Policy)** | Reguła „jeśli X, to wykonaj Y” | „Jeśli propozycja została zaakceptowana, powiąż istniejącą rozmowę z transakcją” |
| Zielony | **Widok (View)** | Informacja prezentowana użytkownikowi | „Lista otrzymanych propozycji” |
| Różowy | **Pytanie/problem (Question)** | Kwestia do rozstrzygnięcia | „Czy akceptacja blokuje ofertę?” |
| Czerwony | **System zewnętrzny (External system)** | Zewnętrzna usługa lub integracja | „Google OAuth” |

Na tablicy zdarzenia należy układać chronologicznie od lewej do prawej. Komenda poprzedza zdarzenie, które ma wywołać. Polityka łączy zdarzenie z kolejną komendą wykonywaną automatycznie.

## 3. Uczestnicy i systemy zewnętrzne

### Aktorzy

- **Użytkownik** — zakłada konto, wystawia oferty, wyszukuje przedmioty, składa propozycje, prowadzi rozmowy i ocenia drugą stronę.
- **Właściciel przedmiotu** — użytkownik, który opublikował ofertę i rozpatruje otrzymane propozycje.
- **Osoba zainteresowana** — użytkownik składający propozycję odbioru, wymiany lub wypożyczenia.
- **Administrator** — zarządza użytkownikami, kategoriami i zgłoszeniami oraz może ukrywać niewłaściwe oferty i przeglądać logi.
- **System** — wykonuje reguły automatyczne, udostępnia czat i generuje przypomnienia.

Jedna osoba może występować w różnych rolach zależnie od konkretnej oferty i transakcji.

### Systemy zewnętrzne / integracje

- **Google OAuth / dostawca tożsamości** — zewnętrzne uwierzytelnianie użytkownika.
- **RustFS / object storage zgodny z S3** — wybrany magazyn plików zdjęć; aplikacja zapisuje w bazie odnośniki/klucze do plików, a nie same pliki binarne.
- **OpenStreetMap / dostawca mapy** — prezentacja mapy i danych mapowych. Usługa geokodowania, jeżeli będzie potrzebna do zamiany adresu na współrzędne, wymaga osobnego wyboru.
- **Mailpit / dostawca poczty** — Mailpit przechwytuje e-maile w środowisku lokalnym i testowym. W środowisku publicznym można skonfigurować zewnętrznego dostawcę przez `IEmailSender` (np. Resend). Powiadomienia e-mail są wymagane przez FR-52.

PostgreSQL, ASP.NET Core i SignalR są elementami planowanej architektury aplikacji, a nie aktorami biznesowymi.

## 4. Główny przebieg procesu — od konta do zakończonej transakcji

### A. Rejestracja, aktywacja i logowanie

**Aktor:** gość / użytkownik  
**Agregat:** Konto użytkownika

| Kolejność | Karteczka | Typ | Treść |
|---:|---|---|---|
| 1 | Niebieska | Komenda | Zarejestruj konto za pomocą adresu e-mail i hasła |
| 2 | Żółta | Agregat | Konto użytkownika |
| 3 | Pomarańczowa | Zdarzenie | Konto użytkownika zostało utworzone jako niepotwierdzone |
| 4 | Fioletowa | Polityka | Po utworzeniu konta wyślij wiadomość aktywacyjną |
| 5 | Czerwona | System zewnętrzny | Mailpit przechwytuje wiadomość aktywacyjną (lokalnie/testowo) |
| 6 | Niebieska | Komenda | Potwierdź adres e-mail za pomocą jednorazowego linku |
| 7 | Pomarańczowa | Zdarzenie | Adres e-mail został potwierdzony |
| 8 | Niebieska | Komenda | Zaloguj się za pomocą adresu e-mail i hasła |
| 9 | Niebieska | Komenda | Zaloguj się przez Google |
| 10 | Czerwona | System zewnętrzny | Google OAuth potwierdził tożsamość |
| 11 | Pomarańczowa | Zdarzenie | Użytkownik został uwierzytelniony |
| 12 | Zielona | Widok | Profil / panel użytkownika |
| 13 | Niebieska | Komenda | Poproś o reset hasła |
| 14 | Fioletowa | Polityka | Wygeneruj jednorazowy link resetujący i wyślij e-mail |
| 15 | Pomarańczowa | Zdarzenie | Wiadomość resetująca została wysłana |
| 16 | Niebieska | Komenda | Ustaw nowe hasło za pomocą ważnego linku |
| 17 | Pomarańczowa | Zdarzenie | Hasło użytkownika zostało zmienione |

**Powiązania z wymaganiami:** FR-01, FR-02, FR-03 i FR-52. W lokalnym środowisku wiadomości sprawdzamy w Mailpit; nie wymaga to domeny ani wysyłki do prawdziwej skrzynki. Linki aktywacyjne i resetujące muszą być jednorazowe i ograniczone czasowo.

### B. Wystawienie przedmiotu

**Aktor:** właściciel przedmiotu  
**Agregat:** Oferta przedmiotu

| Kolejność | Karteczka | Typ | Treść |
|---:|---|---|---|
| 1 | Niebieska | Komenda | Rozpocznij wystawianie przedmiotu |
| 2 | Niebieska | Komenda | Uzupełnij nazwę, opis, kategorię i stan przedmiotu |
| 3 | Niebieska | Komenda | Określ lokalizację przedmiotu |
| 4 | Niebieska | Komenda | Dodaj zdjęcia przedmiotu |
| 5 | Czerwona | System zewnętrzny | Zapisz zdjęcia w RustFS (API zgodne z S3) |
| 6 | Pomarańczowa | Zdarzenie | Zdjęcia przedmiotu zostały zapisane |
| 7 | Niebieska | Komenda | Wybierz sposób udostępnienia: oddam za darmo, wymienię lub wypożyczę |
| 8 | Niebieska | Komenda | Określ oczekiwania dotyczące wymiany albo dostępne terminy wypożyczenia |
| 9 | Żółta | Agregat | Oferta przedmiotu |
| 10 | Pomarańczowa | Zdarzenie | Oferta przedmiotu została utworzona/opublikowana |
| 11 | Zielona | Widok | Szczegóły opublikowanej oferty |
| 12 | Zielona | Widok | Oferta widoczna na liście przedmiotów |

**Dane oferty wymagane w projekcie:** nazwa, opis, kategoria, zdjęcia, lokalizacja, stan i sposób udostępnienia. Dla wymiany właściciel określa, czego oczekuje w zamian. Dla wypożyczenia określa dostępne terminy.

**Przyjęte założenie:** poprawnie zapisana oferta otrzymuje status aktywna i jest widoczna w katalogu. Administrator może ją później ukryć zgodnie z regułami moderacji.

### C. Wyszukiwanie i przeglądanie ofert

**Aktor:** osoba zainteresowana  
**Widoki:** lista ofert, szczegóły oferty, mapa/wyniki w pobliżu

| Kolejność | Karteczka | Typ | Treść |
|---:|---|---|---|
| 1 | Niebieska | Komenda | Wyszukaj przedmioty po nazwie |
| 2 | Niebieska | Komenda | Filtruj przedmioty według kategorii |
| 3 | Niebieska | Komenda | Filtruj przedmioty według sposobu udostępnienia |
| 4 | Niebieska | Komenda | Wybierz lokalizację i maksymalną odległość |
| 5 | Zielona | Widok | Lista przedmiotów spełniających kryteria |
| 6 | Zielona | Widok | Wyniki wyszukiwania na mapie / odległość od lokalizacji |
| 7 | Niebieska | Komenda | Otwórz szczegóły wybranego przedmiotu |
| 8 | Zielona | Widok | Szczegóły oferty, właściciel, lokalizacja i sposób udostępnienia |

Wyszukiwanie jest przede wszystkim operacją odczytu, dlatego nie wymaga sztucznego tworzenia zdarzenia domenowego za każdym razem, gdy użytkownik wyświetli wyniki.

### C2. Rozpoczęcie rozmowy przed złożeniem propozycji

**Aktorzy:** zalogowany użytkownik zainteresowany ofertą i jej właściciel  
**Agregat:** Rozmowa

| ID z FigJam / backlogu | Karteczka | Typ | Treść |
|---|---|---|---|
| C25 | Niebieska | Komenda | Rozpocznij rozmowę z właścicielem z poziomu szczegółów oferty |
| C26 | Pomarańczowa | Zdarzenie | Rozmowa została rozpoczęta między zainteresowanym a właścicielem oferty |
| — | Żółta | Agregat | Rozmowa przypisana do oferty i dwóch uczestników |
| — | Niebieska | Komenda | Wyślij wiadomość w rozmowie |
| — | Pomarańczowa | Zdarzenie | Wiadomość została wysłana i zapisana |
| — | Zielona | Widok | Okno rozmowy i historia wiadomości |

Rozmowę może rozpocząć wyłącznie zalogowany użytkownik. W wersji MVP jedna rozmowa jest identyfikowana przez ofertę oraz parę uczestników (właściciel + zainteresowany). Trzeci użytkownik nie może odczytywać ani wysyłać wiadomości w tym wątku. Wiadomości są zapisywane w PostgreSQL, a SignalR odpowiada za dostarczenie ich w czasie rzeczywistym.

**Powiązania:** FR-40, FR-41, NFR-06, NFR-08, NFR-14, ADR-008.

### D. Złożenie propozycji

**Aktor:** osoba zainteresowana  
**Agregat:** Propozycja

| Kolejność | Karteczka | Typ | Treść |
|---:|---|---|---|
| 1 | Niebieska | Komenda | Wyślij propozycję odbioru przedmiotu |
| 2 | Niebieska | Komenda | Wyślij propozycję wymiany i opisz oferowany przedmiot |
| 3 | Niebieska | Komenda | Wyślij propozycję wypożyczenia i wskaż okres |
| 4 | Żółta | Agregat | Propozycja transakcji |
| 5 | Pomarańczowa | Zdarzenie | Propozycja została wysłana do właściciela |
| 6 | Zielona | Widok | Potwierdzenie wysłania propozycji |
| 7 | Zielona | Widok | Lista wysłanych propozycji |
| 8 | Zielona | Widok | Lista propozycji otrzymanych przez właściciela |

**Ustalone w wymaganiach:** propozycja wymiany wskazuje jedną z własnych opublikowanych ofert zainteresowanego albo zawiera opis tekstowy przedmiotu i wiadomość (FR-31). Zainteresowany może wycofać propozycję do czasu decyzji właściciela (FR-33). Nie są to już otwarte pytania warsztatowe.

### E. Rozpatrzenie propozycji przez właściciela

**Aktor:** właściciel przedmiotu  
**Agregat:** Propozycja transakcji, Rozmowa

| Kolejność | Karteczka | Typ | Treść |
|---:|---|---|---|
| 1 | Zielona | Widok | Szczegóły otrzymanej propozycji i wcześniejsza rozmowa (jeśli istnieje) |
| 2 | Niebieska | Komenda | Zaakceptuj propozycję |
| 3 | Żółta | Agregat | Propozycja transakcji |
| 4 | Pomarańczowa | Zdarzenie | Propozycja została zaakceptowana |
| 5 | Fioletowa | Polityka P01 | Po akceptacji powiąż istniejącą rozmowę z transakcją; jeśli jej nie ma, utwórz ją |
| 6 | Niebieska | Komenda C68 | Powiąż rozmowę z zaakceptowaną transakcją lub utwórz rozmowę, jeśli nie istnieje |
| 7 | Pomarańczowa | Zdarzenie | Rozmowa została powiązana z transakcją |
| 8 | Niebieska | Komenda | Odrzuć propozycję |
| 9 | Pomarańczowa | Zdarzenie | Propozycja została odrzucona |
| 10 | Zielona | Widok | Aktualny status propozycji i rozmowy |

Akceptacja i odrzucenie są alternatywnymi ścieżkami — jedna propozycja nie może zostać jednocześnie zaakceptowana i odrzucona. Akceptacja nie tworzy drugiego czatu, jeśli rozmowa dla tej oferty i pary użytkowników już istnieje. Rozmowa może być używana przed złożeniem propozycji; po akceptacji zmienia się jej kontekst przez powiązanie z transakcją.

**Reguły transakcji:** po zaakceptowaniu propozycji system rezerwuje ofertę albo termin zgodnie z typem transakcji oraz automatycznie odrzuca pozostałe oczekujące propozycje do tej samej oferty zgodnie z FR-34.

### E2. Komunikacja w wewnętrznym czacie

**Aktorzy:** właściciel oferty i zainteresowany użytkownik  
**Agregat:** Rozmowa

| Kolejność | Karteczka | Typ | Treść |
|---:|---|---|---|
| 1 | Pomarańczowa | Zdarzenie | Rozmowa została rozpoczęta przed propozycją albo utworzona przy akceptacji propozycji |
| 2 | Zielona | Widok | Okno rozmowy powiązanej z ofertą; po akceptacji także z transakcją |
| 3 | Niebieska | Komenda | Wyślij wiadomość w rozmowie |
| 4 | Żółta | Agregat | Rozmowa |
| 5 | Pomarańczowa | Zdarzenie | Wiadomość została wysłana i trwale zapisana |
| 6 | Zielona | Widok | Nowa wiadomość widoczna drugiemu uczestnikowi |
| 7 | Niebieska | Komenda | Odczytaj stronicowaną historię wiadomości |
| 8 | Zielona | Widok | Historia rozmowy |
| 9 | Niebieska | Komenda | Oznacz wiadomość jako przeczytaną |
| 10 | Zielona | Widok | Licznik nieprzeczytanych / znacznik przeczytania |

Rozmowę można rozpocząć przed złożeniem propozycji. Po akceptacji propozycji istniejąca rozmowa jest powiązana z transakcją, a ta sama historia wiadomości pozostaje dostępna; nie tworzy się drugiego wątku. SignalR/WebSocket obsługuje nowe wiadomości, status „pisze…” i online; REST API udostępnia dane rozmowy i stronicowaną historię. Dostęp jest każdorazowo sprawdzany po identyfikatorze rozmowy i uczestnictwie użytkownika.

**Zakres MVP:** rozmowy 1:1, tekstowe wiadomości, stronicowana historia, dostarczanie w czasie rzeczywistym. Rozmowy grupowe i załączniki pozostają poza zakresem. Status „pisze…” i online jest Could Have zgodnie z FR-43.

## 5. Trzy warianty realizacji transakcji

Po zaakceptowaniu propozycji proces rozgałęzia się w zależności od sposobu udostępnienia przedmiotu.

### F. Oddanie przedmiotu za darmo / odbiór

**Agregat:** Transakcja

| Kolejność | Karteczka | Typ | Treść |
|---:|---|---|---|
| 1 | Zielona | Widok | Uzgodnione szczegóły odbioru w rozmowie |
| 2 | Niebieska | Komenda | Uzgodnij termin i sposób odbioru |
| 3 | Pomarańczowa | Zdarzenie | Termin odbioru został uzgodniony |
| 4 | Niebieska | Komenda | Potwierdź przekazanie przedmiotu |
| 5 | Żółta | Agregat | Transakcja — oddanie za darmo |
| 6 | Pomarańczowa | Zdarzenie | Przedmiot został przekazany odbiorcy |
| 7 | Fioletowa | Polityka | Po potwierdzeniu przekazania zamknij ofertę jako niedostępną |
| 8 | Niebieska | Komenda | Zakończ transakcję |
| 9 | Pomarańczowa | Zdarzenie | Transakcja oddania przedmiotu została zakończona |
| 10 | Zielona | Widok | Zakończona transakcja w historii obu użytkowników |

**Ustalone w wymaganiach:** przekazanie/odbiór potwierdzają obie strony (FR-36). Transakcja kończy się dopiero po obu potwierdzeniach. Jeżeli odbiór nie dojdzie do skutku przed przekazaniem, każda ze stron może anulować transakcję zgodnie z FR-37, a oferta wraca do statusu aktywna. Jeżeli jedna strona nie potwierdzi zdarzenia mimo deklarowanego przekazania, transakcja pozostaje w toku; w MVP nie ma automatycznego rozstrzygania sporu.

### G. Wymiana przedmiotów

**Agregat:** Transakcja — wymiana

| Kolejność | Karteczka | Typ | Treść |
|---:|---|---|---|
| 1 | Zielona | Widok | Oczekiwania właściciela dotyczące przedmiotu w zamian |
| 2 | Niebieska | Komenda | Przedstaw propozycję wymiany |
| 3 | Pomarańczowa | Zdarzenie | Propozycja wymiany została zaakceptowana |
| 4 | Niebieska | Komenda | Uzgodnij szczegóły wymiany w rozmowie |
| 5 | Pomarańczowa | Zdarzenie | Szczegóły wymiany zostały uzgodnione |
| 6 | Niebieska | Komenda | Potwierdź przekazanie przedmiotów przez obie strony |
| 7 | Żółta | Agregat | Transakcja — wymiana |
| 8 | Pomarańczowa | Zdarzenie | Pierwszy przedmiot został przekazany |
| 9 | Pomarańczowa | Zdarzenie | Drugi przedmiot został przekazany |
| 10 | Fioletowa | Polityka | Jeśli obie strony potwierdziły przekazanie, zakończ wymianę |
| 11 | Niebieska | Komenda | Zakończ transakcję wymiany |
| 12 | Pomarańczowa | Zdarzenie | Wymiana została zakończona |
| 13 | Zielona | Widok | Zakończona wymiana w historii obu użytkowników |

**Ustalone w wymaganiach:** każda strona osobno potwierdza przekazanie swojego przedmiotu, a wymiana kończy się dopiero po obu potwierdzeniach (FR-36; US-039). Przy braku jednego potwierdzenia transakcja pozostaje w toku; w MVP system nie prowadzi automatycznego postępowania spornego. Strona może zgłosić naruszenie zgodnie z FR-18.

### H. Wypożyczenie i zwrot

**Agregaty:** Transakcja / Wypożyczenie

| Kolejność | Karteczka | Typ | Treść |
|---:|---|---|---|
| 1 | Zielona | Widok | Kalendarz dostępnych terminów wypożyczenia |
| 2 | Niebieska | Komenda | Wybierz dostępny okres wypożyczenia |
| 3 | Pomarańczowa | Zdarzenie | Propozycja wypożyczenia z terminem została wysłana |
| 4 | Pomarańczowa | Zdarzenie | Propozycja wypożyczenia została zaakceptowana |
| 5 | Fioletowa | Polityka | Po zaakceptowaniu wypożyczenia zarezerwuj uzgodniony okres, o ile nadal jest dostępny |
| 6 | Niebieska | Komenda | Zarezerwuj termin wypożyczenia |
| 7 | Pomarańczowa | Zdarzenie | Termin wypożyczenia został zarezerwowany |
| 8 | Niebieska | Komenda | Potwierdź przekazanie wypożyczanego przedmiotu |
| 9 | Pomarańczowa | Zdarzenie | Wypożyczenie zostało rozpoczęte |
| 10 | Żółta | Agregat | Wypożyczenie |
| 11 | Zielona | Widok | Lista aktualnych wypożyczeń wraz z planowaną datą zwrotu |
| 12 | Fioletowa | Polityka | Gdy zbliża się planowana data zwrotu, wygeneruj przypomnienie |
| 13 | Niebieska | Komenda | Wyślij przypomnienie o zbliżającym się zwrocie |
| 14 | Pomarańczowa | Zdarzenie | Przypomnienie o zwrocie zostało wysłane |
| 15 | Niebieska | Komenda | Potwierdź zwrot przedmiotu |
| 16 | Pomarańczowa | Zdarzenie | Przedmiot został zwrócony właścicielowi |
| 17 | Niebieska | Komenda | Zakończ wypożyczenie |
| 18 | Pomarańczowa | Zdarzenie | Wypożyczenie zostało zakończone |
| 19 | Zielona | Widok | Zakończone wypożyczenie w historii użytkowników |

**Ważne:** termin zwrotu jest wymagany. Zgodnie z FR-50 i FR-51 przypomnienia są generowane 2 dni i 1 dzień przed terminem, w dniu zwrotu oraz codziennie po przekroczeniu terminu. Zgodnie z FR-52 powiadomienia trafiają do aplikacji i e-mailem; lokalnie wiadomości e-mail są przechwytywane przez Mailpit.

### I. Oceny po zakończeniu transakcji

**Aktorzy:** obie strony transakcji  
**Agregat:** Ocena

| Kolejność | Karteczka | Typ | Treść |
|---:|---|---|---|
| 1 | Pomarańczowa | Zdarzenie | Transakcja została zakończona |
| 2 | Fioletowa | Polityka | Po zakończeniu transakcji udostępnij obu stronom możliwość wystawienia oceny |
| 3 | Niebieska | Komenda | Wystaw ocenę drugiemu uczestnikowi transakcji |
| 4 | Żółta | Agregat | Ocena |
| 5 | Pomarańczowa | Zdarzenie | Ocena została wystawiona |
| 6 | Zielona | Widok | Ocena widoczna w profilu użytkownika |

Temat wymaga, aby obie strony mogły wystawić sobie ocenę po zakończeniu transakcji. Szczegółowa skala, komentarze, możliwość edycji i termin na wystawienie oceny wymagają decyzji zespołu.

## 6. Historia, statystyki i widoki użytkownika

Te elementy są przede wszystkim widokami opartymi na zapisanych danych i zdarzeniach transakcyjnych.

| Karteczka | Typ | Treść |
|---|---|---|
| Zielona | Widok | Historia oddanych przedmiotów użytkownika |
| Zielona | Widok | Historia zakończonych wymian |
| Zielona | Widok | Historia zakończonych wypożyczeń |
| Zielona | Widok | Liczba przedmiotów oddanych za darmo |
| Zielona | Widok | Liczba zakończonych wymian |
| Zielona | Widok | Liczba zakończonych wypożyczeń |
| Zielona | Widok | Najpopularniejsze kategorie przedmiotów |
| Zielona | Widok | Statystyki aktywności platformy |

**Ważna kwestia dotycząca statystyki „liczba przedmiotów oddanych zamiast wyrzuconych”:** system nie może samodzielnie zweryfikować, czy dany przedmiot rzeczywiście zostałby wyrzucony. Zespół powinien ustalić, czy będzie to liczba przedmiotów oddanych za darmo, czy wartość deklarowana przez użytkownika. Nie należy przedstawiać tej metryki jako obiektywnie zmierzonej liczby unikniętych odpadów bez metody pomiaru.

## 7. Obsługa administracyjna i zgłoszenia naruszeń

**Aktor:** administrator  
**Agregaty:** Użytkownik, Kategoria, Zgłoszenie, Oferta

### J. Zgłoszenie i rozpatrzenie naruszenia

| Kolejność | Karteczka | Typ | Treść |
|---:|---|---|---|
| 1 | Niebieska | Komenda | Zgłoś ofertę lub użytkownika |
| 2 | Żółta | Agregat | Zgłoszenie naruszenia |
| 3 | Pomarańczowa | Zdarzenie | Zgłoszenie zostało utworzone |
| 4 | Zielona | Widok | Lista zgłoszeń oczekujących na rozpatrzenie |
| 5 | Niebieska | Komenda | Otwórz zgłoszenie do rozpatrzenia |
| 6 | Niebieska | Komenda | Oznacz zgłoszenie jako rozpatrzone |
| 7 | Pomarańczowa | Zdarzenie | Zgłoszenie zostało rozpatrzone |
| 8 | Niebieska | Komenda | Ukryj niewłaściwą ofertę |
| 9 | Żółta | Agregat | Oferta przedmiotu |
| 10 | Pomarańczowa | Zdarzenie | Oferta została ukryta przez administratora |
| 11 | Fioletowa | Polityka | Po ukryciu oferty wyłącz ją z publicznych wyników wyszukiwania |
| 12 | Zielona | Widok | Zaktualizowany status oferty i zgłoszenia |

### K. Zarządzanie użytkownikami i kategoriami

| Karteczka | Typ | Treść |
|---|---|---|
| Niebieska | Komenda | Wyświetl listę użytkowników |
| Zielona | Widok | Lista użytkowników |
| Niebieska | Komenda | Zmień status lub uprawnienia użytkownika |
| Żółta | Agregat | Konto użytkownika |
| Pomarańczowa | Zdarzenie | Dane lub uprawnienia użytkownika zostały zmienione |
| Niebieska | Komenda | Dodaj kategorię |
| Niebieska | Komenda | Edytuj kategorię |
| Niebieska | Komenda | Usuń lub dezaktywuj kategorię |
| Żółta | Agregat | Kategoria |
| Pomarańczowa | Zdarzenie | Kategoria została dodana / zmieniona / dezaktywowana |
| Zielona | Widok | Lista kategorii w panelu administracyjnym |

**Ustalone w wymaganiach (FR-91):** kategorii używanej przez istniejące oferty nie usuwa się fizycznie; administrator może ją dezaktywować. Oferty historyczne zachowują przypisanie do kategorii.

### L. Logi aplikacji

| Karteczka | Typ | Treść |
|---|---|---|
| Fioletowa | Polityka | Przy istotnej operacji administracyjnej zapisz wpis audytowy |
| Niebieska | Komenda | Zapisz zdarzenie w logu/audycie |
| Pomarańczowa | Zdarzenie | Operacja administracyjna została zarejestrowana |
| Zielona | Widok | Logi aplikacji dostępne dla administratora |

Zakres logowanych zdarzeń, okres przechowywania i poziomy dostępu należy uzgodnić. Nie należy umieszczać w logach haseł, tokenów ani innych sekretów.

## 8. Zbiorcza lista zdarzeń (Events)

Poniższa lista służy jako spis pomarańczowych karteczek. Podczas warsztatu można usunąć duplikaty albo połączyć zdarzenia, jeżeli zespół uzna je za ten sam fakt biznesowy.

1. Konto użytkownika zostało utworzone.
2. Użytkownik został uwierzytelniony.
3. Użytkownik został uwierzytelniony przez dostawcę zewnętrznego.
4. Zdjęcia przedmiotu zostały zapisane.
5. Oferta przedmiotu została utworzona/opublikowana.
6. Propozycja odbioru została wysłana.
7. Propozycja wymiany została wysłana.
8. Propozycja wypożyczenia została wysłana.
9. Propozycja została zaakceptowana.
10. Propozycja została odrzucona.
11. Rozmowa została rozpoczęta między zainteresowanym a właścicielem oferty.
12. Rozmowa została powiązana z zaakceptowaną transakcją (lub utworzona, jeśli wcześniej nie istniała).
13. Wiadomość została wysłana i zapisana.
13. Termin odbioru został uzgodniony.
14. Przedmiot został przekazany odbiorcy.
15. Transakcja oddania przedmiotu została zakończona.
16. Szczegóły wymiany zostały uzgodnione.
17. Pierwszy przedmiot został przekazany.
18. Drugi przedmiot został przekazany.
19. Wymiana została zakończona.
20. Termin wypożyczenia został zarezerwowany.
21. Wypożyczenie zostało rozpoczęte.
22. Przypomnienie o zwrocie zostało wysłane.
23. Przedmiot został zwrócony właścicielowi.
24. Wypożyczenie zostało zakończone.
25. Transakcja została zakończona.
26. Ocena została wystawiona.
27. Zgłoszenie zostało utworzone.
28. Zgłoszenie zostało rozpatrzone.
29. Oferta została ukryta przez administratora.
30. Ograniczenie składania propozycji wypożyczenia zostało nałożone lub zdjęte.
31. Wiadomość aktywacyjna, resetująca lub powiadomienie e-mail zostało wysłane.
32. Dane lub uprawnienia użytkownika zostały zmienione.
31. Kategoria została dodana.
32. Kategoria została zmieniona.
33. Kategoria została dezaktywowana.
34. Operacja administracyjna została zarejestrowana.

## 9. Zbiorcza lista komend (Commands)

1. Zarejestruj konto za pomocą adresu e-mail.
2. Zaloguj się za pomocą adresu e-mail i hasła.
3. Zaloguj się przez Google.
4. Rozpocznij wystawianie przedmiotu.
5. Uzupełnij dane przedmiotu.
6. Określ lokalizację przedmiotu.
7. Dodaj zdjęcia przedmiotu.
8. Wybierz sposób udostępnienia.
9. Określ oczekiwania dotyczące wymiany.
10. Określ dostępne terminy wypożyczenia.
11. Wyszukaj przedmioty po nazwie.
12. Filtruj przedmioty według kategorii.
13. Filtruj przedmioty według sposobu udostępnienia.
14. Wybierz lokalizację i maksymalną odległość.
15. Otwórz szczegóły przedmiotu.
16. Wyślij propozycję odbioru.
17. Wyślij propozycję wymiany.
18. Wyślij propozycję wypożyczenia.
19. Zaakceptuj propozycję.
20. Odrzuć propozycję.
21. Rozpocznij rozmowę z właścicielem oferty.
22. Wyślij wiadomość.
23. Powiąż istniejącą rozmowę z zaakceptowaną transakcją lub utwórz ją, jeśli nie istnieje.
24. Uzgodnij termin i sposób odbioru.
25. Potwierdź przekazanie przedmiotu.
26. Przedstaw propozycję wymiany.
27. Uzgodnij szczegóły wymiany.
28. Potwierdź przekazanie przedmiotów przez obie strony.
29. Zakończ transakcję.
30. Wybierz dostępny okres wypożyczenia.
31. Zarezerwuj termin wypożyczenia.
32. Potwierdź przekazanie wypożyczanego przedmiotu.
33. Wyślij przypomnienie o zbliżającym się zwrocie.
34. Potwierdź zwrot przedmiotu.
35. Zakończ wypożyczenie.
36. Wystaw ocenę drugiemu uczestnikowi transakcji.
37. Zgłoś ofertę lub użytkownika.
38. Otwórz zgłoszenie do rozpatrzenia.
39. Oznacz zgłoszenie jako rozpatrzone.
40. Ukryj niewłaściwą ofertę.
41. Wyświetl listę użytkowników.
42. Zmień status lub uprawnienia użytkownika.
43. Dodaj kategorię.
44. Edytuj kategorię.
45. Usuń lub dezaktywuj kategorię.
46. Zapisz zdarzenie w logu/audycie.


## 10. Zbiorcza lista agregatów (Aggregates)

- **Konto użytkownika** — dane konta, dane profilu i uprawnienia.
- **Oferta przedmiotu** — dane przedmiotu, właściciel, zdjęcia, lokalizacja, stan, sposób udostępnienia i status oferty.
- **Propozycja transakcji** — inicjator, właściciel, oferta, typ propozycji, proponowany termin i status.
- **Transakcja** — strony, typ transakcji, status, uzgodnienia i daty.
- **Wypożyczenie** — termin rozpoczęcia, planowany termin zwrotu, faktyczny zwrot i status.
- **Rozmowa** — identyfikator oferty, dwóch uczestników (właściciel i zainteresowany), wiadomości oraz opcjonalne powiązanie z zaakceptowaną transakcją. Rozmowa może powstać przed złożeniem propozycji.
- **Ocena** — autor, odbiorca, transakcja, wartość i ewentualny komentarz.
- **Zgłoszenie naruszenia** — zgłaszający, obiekt zgłoszenia, powód i status rozpatrzenia.
- **Kategoria** — nazwa i status kategorii.

To propozycja modelu domenowego do walidacji. Agregat w Event Stormingu oznacza granicę spójności biznesowej, nie tylko tabelę w bazie danych. Zespół może zdecydować, że np. Wypożyczenie będzie częścią agregatu Transakcja, a nie osobnym agregatem.

## 11. Zbiorcza lista polityk (Policies)

1. Jeśli użytkownik rozpocznie kontakt z właścicielem oferty, utwórz lub otwórz jedną rozmowę dla tej oferty i pary uczestników.
2. Jeśli propozycja została zaakceptowana, powiąż istniejącą rozmowę z transakcją; jeśli nie istnieje, utwórz ją.
3. Jeśli propozycja wypożyczenia została zaakceptowana, sprawdź dostępność wskazanego terminu.
4. Jeśli termin jest nadal dostępny, zarezerwuj go dla zaakceptowanego wypożyczenia.
5. Jeśli termin nie jest dostępny, nie finalizuj rezerwacji i poinformuj użytkowników o konflikcie.
6. Jeśli przedmiot został przekazany w ramach oddania za darmo, oznacz ofertę jako niedostępną.
7. Jeśli obie strony potwierdziły przekazanie przedmiotów w ramach wymiany, zakończ transakcję.
8. Jeśli zbliża się planowany termin zwrotu, wygeneruj i wyślij przypomnienie.
9. Jeśli przedmiot został zwrócony, zakończ wypożyczenie.
10. Jeśli transakcja została zakończona, udostępnij obu stronom możliwość wystawienia oceny.
11. Jeśli oferta została ukryta przez administratora, wyłącz ją z publicznych wyników wyszukiwania.
12. Jeśli zgłoszenie zostało utworzone, udostępnij je administratorowi do rozpatrzenia.
13. Jeśli administrator wykonał istotną operację, zapisz ją w logu/audycie.

Polityki 2–8 zawierają proponowane zachowania, które należy zatwierdzić w zespole — nie wszystkie wynikają wprost z opisu tematu.


## 12. Zbiorcza lista widoków (Views)

- Formularz rejestracji i logowania.
- Profil / panel użytkownika.
- Formularz wystawiania przedmiotu.
- Lista opublikowanych ofert.
- Szczegóły oferty.
- Wyniki wyszukiwania i mapa.
- Lista wysłanych propozycji.
- Lista otrzymanych propozycji.
- Szczegóły propozycji i jej status.
- Kalendarz dostępności przedmiotu.
- Widok rozmowy i wiadomości.
- Szczegóły aktywnej transakcji.
- Lista aktualnych wypożyczeń i planowanych zwrotów.
- Historia oddanych przedmiotów, wymian i wypożyczeń.
- Formularz wystawienia oceny.
- Profil i oceny użytkownika.
- Statystyki platformy.
- Panel administratora.
- Lista zgłoszeń i szczegóły zgłoszenia.
- Lista użytkowników i kategorii.
- Widok logów aplikacji.

## 13. Pytania i ryzyka do rozstrzygnięcia podczas warsztatu

Część pytań z warsztatu została już rozstrzygnięta w aktualnych wymaganiach FR i backlogu. Poniżej oznaczono te ustalenia, aby nie traktować ich ponownie jako blokad. Pozostałe punkty są pytaniami do refinementu lub ryzykami poza zakresem MVP.

### Krytyczne dla spójności transakcji

1. **Rozstrzygnięte:** obie strony potwierdzają przekazanie/odbiór (FR-36).
2. **Rozstrzygnięte:** tak, obie strony potwierdzają przekazanie swojego przedmiotu (FR-36, US-039).
3. **Reguła MVP:** transakcja pozostaje w toku, bez automatycznego zamknięcia; spór nie jest automatycznie rozstrzygany przez system.
4. **Rozstrzygnięte:** właściciel akceptuje jedną propozycję; akceptacja rezerwuje ofertę (FR-34).
5. **Rozstrzygnięte:** pozostałe oczekujące propozycje do tej oferty są automatycznie odrzucane (FR-34).
6. **Rozstrzygnięte:** tak, do czasu decyzji właściciela (FR-33).
7. Czy po zaakceptowaniu propozycji można anulować transakcję? Kto i na jakich zasadach?

### Wymiana

8. **Rozstrzygnięte:** może wskazać własną opublikowaną ofertę albo podać opis tekstowy i wiadomość (FR-31).
9. Czy wymiana jest zawsze wzajemna i obejmuje dokładnie dwa przedmioty?
10. **Rozstrzygnięte:** tak, każda strona osobno potwierdza przekazanie swojego przedmiotu (FR-36, US-039).

### Wypożyczenia

11. Czy dostępność określa się jako zakres dat, konkretne przedziały godzinowe, czy oba warianty?
12. Czy system ma ograniczać maksymalną długość wypożyczenia?
13. **Rozstrzygnięte:** termin jest rezerwowany po akceptacji propozycji, z ponownym sprawdzeniem dostępności (FR-35, ADR-007).
14. Ile przypomnień o zwrocie ma być wysyłanych i z jakim wyprzedzeniem?
15. Co dzieje się po przekroczeniu terminu zwrotu?
16. **Rozstrzygnięte:** zwrot potwierdzają obie strony; transakcja kończy się po wymaganych potwierdzeniach (FR-36).

### Konto, oferty i prywatność

17. Czy rozmowy pozostają dostępne jako archiwum po zakończeniu transakcji?
18. Czy użytkownik może edytować lub usunąć ofertę, gdy istnieją aktywne propozycje albo transakcja?
19. Czy dokładna lokalizacja jest publiczna, czy użytkownicy widzą jedynie przybliżoną lokalizację?
20. Czy użytkownik może zmienić lokalizację wyszukiwania bez podawania lokalizacji urządzenia?

### Oceny, statystyki i moderacja

21. Jaka jest skala ocen i czy komentarz jest obowiązkowy?
22. Czy można wystawić tylko jedną ocenę na uczestnika danej transakcji?
23. Jak liczyć „przedmioty oddane zamiast wyrzuconych” — jako liczbę ofert oddanych bezpłatnie czy deklarację użytkownika?
24. Jakie statusy może mieć zgłoszenie i kto może je zamknąć?
25. Czy administrator może blokować użytkowników, czy tylko zmieniać ich status i moderować oferty?
26. Jak długo przechowywane są logi i które działania muszą być rejestrowane?

## 14. Decyzje przyjęte przez zespół

Poniższe decyzje są podstawą aktualnej wersji wymagań, backlogu i architektury:

- Czat 1:1 może rozpocząć się przed złożeniem propozycji; wymaga zalogowania. Dostęp ma tylko właściciel oferty i zainteresowany użytkownik.
- Po akceptacji propozycji istniejąca rozmowa zostaje powiązana z transakcją; jeśli nie istniała, system tworzy ją automatycznie. Nie tworzy się drugiej rozmowy dla tej samej pary i oferty.
- Rozmowy grupowe i załączniki w czacie są poza zakresem MVP.
- RustFS jest wybranym magazynem obiektowym zgodnym z S3; US-006 weryfikuje używane operacje jako test implementacyjny.
- Mailpit jest używany lokalnie i w testach. Rzeczywista wysyłka przez zewnętrznego dostawcę jest opcjonalna i wymaga decyzji wdrożeniowej oraz domeny.
- E-mail jest wymaganym kanałem powiadomień zgodnie z FR-52.
- Serilog zapisuje Information i wyższe do konsoli, a Warning, Error i Fatal dodatkowo do PostgreSQL z retencją 30 dni. Dziennik audytu jest osobny.
- Po przekroczeniu terminu zwrotu system blokuje nowe propozycje wypożyczenia użytkownika z zaległymi zwrotami; administrator może uchylić ograniczenie z uzasadnieniem (FR-53, FR-54).
- Wypożyczenie sprawdza dostępność ponownie przy akceptacji/rezerwacji, aby uniknąć konfliktu terminów.
- Przypomnienia o zwrocie są wysyłane 2 dni i 1 dzień przed terminem, w dniu zwrotu oraz codziennie po terminie.

## 15. Schemat głównego przepływu

```mermaid
flowchart TD
    A[Użytkownik zakłada i aktywuje konto] --> B[Publikuje ofertę]
    B --> C[Oferta widoczna w katalogu]
    C --> D[Inny użytkownik wyszukuje ofertę]
    D --> E[Otwiera szczegóły i rozpoczyna rozmowę z właścicielem]
    E --> F[Rozmowa 1:1, wiadomości zapisane i dostarczane przez SignalR]
    F --> G[Zainteresowany składa propozycję]
    G --> H{Decyzja właściciela}
    H -->|Odrzucenie| I[Propozycja odrzucona; rozmowa pozostaje przy ofercie]
    H -->|Akceptacja| J[Powiąż tę samą rozmowę z transakcją]
    J --> K{Sposób udostępnienia}
    K -->|Oddanie| L[Uzgodnienie odbioru]
    K -->|Wymiana| M[Uzgodnienie wymiany]
    K -->|Wypożyczenie| N[Rezerwacja terminu]
    L --> O[Potwierdzenie przekazania]
    M --> P[Potwierdzenie przekazania obu przedmiotów]
    N --> Q[Przypomnienia o zwrocie]
    Q --> R[Potwierdzenie zwrotu]
    O --> S[Transakcja zakończona]
    P --> S
    R --> S
    S --> T[Oceny obu stron]
```

## 16. Co należy umieścić na tablicy FigJam/Miro

Zalecany układ tablicy od lewej do prawej:

1. **Konta i tożsamość** — rejestracja, logowanie e-mail, Google OAuth.
2. **Wystawienie oferty** — dane przedmiotu, zdjęcia, lokalizacja i sposób udostępnienia.
3. **Wyszukiwanie** — nazwa, kategoria, sposób udostępnienia, odległość.
4. **Propozycje** — odbiór, wymiana, wypożyczenie, akceptacja/odrzucenie.
5. **Rozmowa przed propozycją i uzgodnienia** — rozpoczęcie rozmowy z poziomu oferty, wiadomości, a po akceptacji powiązanie tej samej rozmowy z transakcją.
6. **Trzy ścieżki transakcji** — oddanie za darmo, wymiana, wypożyczenie.
7. **Zakończenie i oceny** — potwierdzenia, zamknięcie transakcji, oceny.
8. **Przekrój administracyjny** — zgłoszenia, moderacja, użytkownicy, kategorie, logi.
9. **Widoki i pytania** — zielone widoki oraz różowe pytania umieszczone przy odpowiednich fragmentach procesu.

Warto użyć osobnych poziomych pasów dla: zdarzeń, komend, agregatów, polityk, widoków, aktorów/systemów zewnętrznych i pytań. Dzięki temu relacje będą czytelne.

## 17. Rezultat i kryteria zakończenia warsztatu

Warsztat można uznać za udokumentowany, gdy:

- wszystkie główne procesy projektu są przedstawione na wspólnej tablicy;
- zdarzenia są zapisane w czasie przeszłym i ułożone chronologicznie;
- komendy są powiązane ze zdarzeniami, które powodują;
- zidentyfikowano główne agregaty i polityki;
- widoki oraz systemy zewnętrzne (RustFS jako object storage, Google OAuth, OSM, Mailpit/ewentualny provider e-mail) są oznaczone;
- pytania i niepewności zostały zapisane, a najważniejsze decyzje mają właściciela lub termin rozstrzygnięcia;
- tablica została wyeksportowana do PNG/PDF;
- dokument zawiera datę, uczestników, podsumowanie i link do tablicy źródłowej;
- zespół wykorzysta wynik do opracowania historyjek użytkownika i backlogu.

## 18. Materiały źródłowe

- Szablon Event Storming prowadzącego: https://github.com/collegiumwitelona/INF-s5-WDZPD-wprowadzenie-do-zarzadzania-projektami-deweloperskimi-template/blob/main/lab/templates/03-event-storming-template.md
- Repozytorium materiałów WDZPD: https://github.com/collegiumwitelona/INF-s5-WDZPD-wprowadzenie-do-zarzadzania-projektami-deweloperskimi-template
- Wymagania funkcjonalne platformy „Podaj Dalej”: temat projektu przekazany przez zespół w ramach PPSI2.
