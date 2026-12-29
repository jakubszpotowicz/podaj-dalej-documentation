# Planowane wersje i przypinanie zależności

Dokument przedstawia politykę wersjonowania. Wersje należy wpisać jako **faktycznie używane** dopiero po utworzeniu projektów i sprawdzeniu manifestów/lockfile. Nie wpisujemy wersji „na oko”.

| Element | Plan bazowy | Gdzie przypiąć / zweryfikować |
|---|---|---|
| .NET SDK | .NET 10 LTS, konkretna poprawkowa wersja SDK | `global.json` |
| ASP.NET Core / EF Core | wersje zgodne z .NET 10 | `.csproj` / `Directory.Packages.props` |
| React | 19.x | `package.json` + `package-lock.json` |
| TypeScript | wersja zgodna z React i Vite | `package.json` + lockfile |
| Vite | stabilna wersja zgodna z Node LTS | `package.json` + lockfile |
| Node.js | aktywne LTS wybrane przez zespół | `.nvmrc` lub `.node-version` |
| PostgreSQL | 18.x | konkretny tag obrazu w Compose |
| PostGIS | wersja zgodna z PostgreSQL | konkretny tag obrazu PostGIS |
| RustFS | 1.0 GA, konkretny przetestowany tag/digest | `docker-compose.yml` |
| Mailpit | konkretny stabilny tag | `docker-compose.yml` |
| SignalR JS Client | zgodny z ASP.NET Core | `package.json` + lockfile |
| Serilog i sink PostgreSQL | wersje potwierdzone dla .NET 10 | `.csproj` / `Directory.Packages.props` |
| Testcontainers | stabilna wersja zgodna z .NET 10 | `.csproj` |
| Vitest / Testing Library | stabilne wersje zgodne z React | `package.json` + lockfile |

## Zasady

1. Nie używamy tagu `latest` w obrazach Docker.
2. Zależności frontendowe zapisujemy w `package-lock.json`; uruchomienia CI korzystają z `npm ci`.
3. Wersję SDK .NET przypinamy w `global.json`.
4. Sekrety i klucze API są przekazywane przez zmienne środowiskowe; repozytorium zawiera wyłącznie `.env.example`.
5. Aktualizacja poprawkowa biblioteki nie wymaga nowego ADR. Nowy ADR tworzymy, gdy aktualizacja zmienia decyzję architektoniczną, sposób integracji lub istotne założenia.
6. Po uruchomieniu projektu uzupełniamy tabelę o konkretne wersje i datę weryfikacji.
