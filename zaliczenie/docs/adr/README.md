# Rejestr decyzji architektonicznych (ADR)

Zaakceptowanych decyzji nie przepisujemy wstecznie. Jeżeli decyzja zostaje zmieniona, tworzymy nowy ADR, a poprzedni oznaczamy jako zastąpiony.

| ADR | Tytuł | Status |
| --- | --- | --- |
| [001](001-architektura-systemu.md) | Użycie modularnego monolitu z oddzielną aplikacją SPA | Zaakceptowana |
| [002](002-backend-aspnet-core.md) | ASP.NET Core Web API jako backend | Zaakceptowana |
| [003](003-frontend-react.md) | React + TypeScript + Vite jako frontend | Zaakceptowana |
| [004](004-baza-danych-postgresql-postgis.md) | PostgreSQL z PostGIS jako baza danych | Zaakceptowana |
| [005](005-wyszukiwanie-tekstowe.md) | Wyszukiwanie tekstowe przez pg_trgm i unaccent | Zaakceptowana |
| [006](006-uwierzytelnianie.md) | Uwierzytelnianie przez Identity, JWT i Google OAuth | Zaakceptowana |
| [007](007-ochrona-przed-podwojna-rezerwacja.md) | Ochrona przed podwójną rezerwacją na poziomie bazy | Zaakceptowana |
| [008](008-czat-signalr.md) | SignalR do czatu i powiadomień | Zaakceptowana |
| [009](009-zdjecia-minio.md) | Przechowywanie zdjęć w MinIO Community Edition | Zastąpiona przez ADR-016 |
| [010](010-mapa-leaflet-osm.md) | Leaflet i OpenStreetMap jako mapa | Zaakceptowana |
| [011](011-przypomnienia-background-service.md) | Przypomnienia jako BackgroundService | Zaakceptowana |
| [012](012-logi-serilog.md) | Logi aplikacji w PostgreSQL przez Serilog | Zastąpiona przez ADR-017 |
| [013](013-dokumentacja-openapi.md) | Generowanie dokumentacji OpenAPI z kodu | Zaakceptowana |
| [014](014-strategia-testow.md) | Testy na prawdziwej bazie w kontenerach | Zaakceptowana |
| [015](015-srodowisko-docker-compose.md) | Uruchamianie środowiska przez Docker Compose | Zaakceptowana |
| [016](016-przechowywanie-plikow-obiektowych.md) | Przechowywanie zdjęć i plików obiektowych w RustFS | Zaakceptowana |
| [017](017-rejestrowanie-logow-aplikacji.md) | Rejestrowanie i udostępnianie logów aplikacji | Zaakceptowana |
| [018](018-dostarczanie-wiadomosci-email.md) | Mailpit lokalnie i opcjonalny dostawca zewnętrzny | Zaakceptowana |

## Zasady wdrożenia i weryfikacji

- ADR-016 wybiera RustFS. US-006 pozostaje testem implementacyjnym wybranego podzbioru API S3; pozytywny wynik jest warunkiem ukończenia integracji zdjęć. ADR-009 jest już historycznie zastąpiony.
- ADR-017 wybiera zapis Information+ do konsoli oraz Warning+ dodatkowo do PostgreSQL. US-028 weryfikuje sink, retencję 30 dni i działanie konsoli przy niedostępnej bazie.
- ADR-018 wybiera Mailpit dla lokalnego środowiska i testów; zewnętrzny provider (np. Resend) jest opcjonalny dla publicznej wysyłki. ADR-018 uzupełnia ADR-015.
- ADR-008 pozostaje bez zmian technologicznych. Zmiana wymagań dotyczących momentu rozpoczęcia czatu nie zmienia wyboru SignalR; zasady dostępu opisuje NFR-06.
- ADR-014 zachowuje strategię testów; historyczna wzmianka o MinIO w opisie opcji jest aktualizowana wdrożeniowo przez ADR-016 — testowany magazyn to RustFS.
- ADR-015 nadal wybiera Docker Compose; aktualna lista usług zawiera RustFS zamiast MinIO oraz Mailpit jako lokalny SMTP.
