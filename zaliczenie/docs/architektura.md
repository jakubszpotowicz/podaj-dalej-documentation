# Architektura w skrócie

Podaj Dalej jest webową aplikacją typu modularny monolit z osobnymi kontenerami frontendu i backendu. Przeglądarka komunikuje się z API przez REST, a z hubem SignalR przez WebSocket. API jest jedynym komponentem, który komunikuje się z bazą danych, magazynem obiektowym i dostawcą poczty.

## Komponenty

```mermaid
flowchart LR
    subgraph Browser["Przeglądarka"]
        SPA["React + TypeScript + Vite\nLeaflet, klient SignalR"]
    end
    subgraph Compose["Docker Compose"]
        WEB["web\nNginx / SPA"]
        subgraph API["api · ASP.NET Core / .NET 10"]
            REST["REST API /api/v1\nIdentity, JWT, EF Core"]
            HUB["SignalR Hub /hubs/app\nczat i powiadomienia"]
            BG["BackgroundService\nprzypomnienia o zwrocie"]
            LOG["Serilog"]
            DOC["OpenAPI 3.1 + Scalar"]
        end
        DB[("PostgreSQL + PostGIS\npg_trgm, dane, rozmowy, logi Warning+")]
        S3[("RustFS\nObject storage, API S3") ]
        MAIL["Mailpit\nSMTP lokalnie/testowo"]
    end
    EXTMAIL["Opcjonalny dostawca e-mail\nnp. Resend w środowisku publicznym"]
    STDOUT["stdout / logi kontenera"]
    GOOGLE["Google OAuth / OIDC"]
    OSM["OpenStreetMap / Nominatim"]

    WEB --> SPA
    SPA -- "REST / HTTPS" --> REST
    SPA <-- "WebSocket" --> HUB
    REST -- "EF Core" --> DB
    HUB -- "wiadomości i członkostwo rozmowy" --> DB
    BG --> DB
    REST -- "S3 API" --> S3
    SPA -- "krótkotrwałe podpisane URL-e" --> S3
    REST -- "IEmailSender / SMTP" --> MAIL
    BG -- "IEmailSender / SMTP" --> MAIL
    REST -. "IEmailSender / API" .-> EXTMAIL
    BG -. "IEmailSender / API" .-> EXTMAIL
    LOG -- "Information+" --> STDOUT
    LOG -- "Warning+" --> DB
    SPA -- "OIDC redirect" --> GOOGLE
    REST -- "code exchange" --> GOOGLE
    SPA -- "map tiles" --> OSM
    REST -- "geocoding" --> OSM
```

### Zasady przepływu danych

- PostgreSQL przechowuje dane użytkowników, oferty, propozycje, transakcje, rozmowy, wiadomości, powiadomienia, dziennik audytu i ograniczony zbiór logów technicznych.
- RustFS przechowuje pliki zdjęć. W bazie przechowywane są ich klucze i metadane, nie pliki binarne. Dostęp do magazynu jest ukryty za interfejsem `IPhotoStorage`.
- Mailpit przechwytuje SMTP w środowisku lokalnym i testowym. Zewnętrzny provider jest opcjonalną implementacją `IEmailSender` aktywowaną konfiguracją środowiskową.
- Serilog wysyła logi Information i wyższe do stdout; Warning, Error i Fatal dodatkowo zapisuje w PostgreSQL. Dziennik audytu jest osobnym mechanizmem.
- Nie umieszczamy sekretów, tokenów, haseł ani linków aktywacyjnych w repozytorium lub logach.

## Czat i cykl życia rozmowy

Rozmowę może rozpocząć zalogowany użytkownik z poziomu szczegółów oferty, jeszcze przed złożeniem propozycji. W wersji MVP jedna rozmowa jest przypisana do pary uczestników i konkretnej oferty. Tylko właściciel oferty i zainteresowany użytkownik mogą pobierać historię i wysyłać wiadomości; uprawnienia są sprawdzane zarówno w REST API, jak i w hubie SignalR.

Po zaakceptowaniu propozycji dotyczącej oferty system wiąże istniejącą rozmowę z transakcją. Jeśli rozmowa nie istniała, system tworzy ją automatycznie. Nie tworzy się drugiego wątku dla tej samej pary i oferty. Wiadomości są trwale zapisywane w PostgreSQL, a SignalR odpowiada za dostarczenie ich w czasie rzeczywistym. Historię pobiera się stronicowo przez REST API.

```mermaid
flowchart TD
    A[Użytkownik otwiera szczegóły oferty] --> B{Czy jest zalogowany?}
    B -- nie --> C[Wyświetl logowanie]
    B -- tak --> D[Rozpocznij lub otwórz rozmowę z właścicielem]
    D --> E[Wiadomości przez SignalR, zapis w PostgreSQL]
    E --> F{Czy złożono propozycję?}
    F -- nie --> E
    F -- tak --> G[Propozycja oczekuje na decyzję]
    G --> H{Decyzja właściciela}
    H -- odrzucenie --> I[Rozmowa pozostaje powiązana z ofertą]
    H -- akceptacja --> J[Powiąż istniejącą rozmowę z transakcją]
    J --> K[Kontynuuj tę samą rozmowę]
```

## Cykl życia propozycji i transakcji

```mermaid
stateDiagram-v2
    [*] --> Oczekujaca: propozycja wysłana
    Oczekujaca --> Zaakceptowana: akceptacja
    Oczekujaca --> Odrzucona: odrzucenie / wycofanie
    Zaakceptowana --> Zakonczona: oddanie/wymiana po potwierdzeniach obu stron
    Zaakceptowana --> Wypozyczona: przekazanie (wypożyczenie)
    Zaakceptowana --> Anulowana: anulowanie
    Wypozyczona --> Zakonczona: zwrot potwierdzony przez obie strony
    Wypozyczona --> PoTerminie: minął termin zwrotu
    PoTerminie --> Zakonczona: zwrot po terminie
    Zakonczona --> [*]: oceny przez 14 dni
    Odrzucona --> [*]
    Anulowana --> [*]
```

Oddanie i wymiana kończą się po potwierdzeniu przekazania; wypożyczenie dopiero po potwierdzeniu zwrotu. Terminy i przypomnienia obsługuje `BackgroundService` zgodnie z ADR-011.

## Logi i audyt

Logi techniczne i audyt mają różne zastosowania. Serilog zapisuje wszystkie logi Information i wyższe do konsoli; Warning, Error i Fatal dodatkowo do PostgreSQL z retencją 30 dni. Działania administratora są zapisywane w osobnym dzienniku audytu, który nie jest zastępowany logami technicznymi.

## Usługi uruchamiane lokalnie

Docker Compose uruchamia: `api`, `web`, `postgres` z PostGIS, `rustfs` i `mailpit`. W środowisku lokalnym nie jest wymagana domena ani zewnętrzny serwer e-mail. Zewnętrzny dostawca może być włączony przez konfigurację `IEmailSender` w środowisku publicznym.

Szczegóły decyzji technicznych znajdują się w [rejestrze ADR](adr/README.md).
