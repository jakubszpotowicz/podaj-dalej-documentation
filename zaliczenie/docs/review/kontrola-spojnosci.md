# Kontrola spójności – pakiet dokumentacji GitHub

- Liczba pozycji backlogu: 64
- Suma estymacji: 254 SP
- Liczba FR w wymaganiach: 49
- Liczba NFR w wymaganiach: 21
- Nieznane odwołania FR/NFR w backlogu: 0

## Decyzje odzwierciedlone w dokumentach

1. RustFS jest wybranym magazynem obiektowym (ADR-016); US-006 weryfikuje używane operacje S3 przed uznaniem integracji zdjęć za ukończoną.
2. Rozmowa 1:1 może rozpocząć się przed złożeniem propozycji; po akceptacji ta sama rozmowa jest powiązywana z transakcją.
3. Mailpit jest lokalnym serwerem SMTP dla developmentu i testów; zewnętrzny provider, np. Resend, jest opcjonalny dla środowiska publicznego.
4. Serilog: Information i wyższe trafiają do konsoli; Warning, Error i Fatal dodatkowo do PostgreSQL. Dziennik audytu działa osobno.
5. Ograniczenia wypożyczeń po terminie opisują FR-53 i FR-54.

## Kontrole

- Backlog źródłowy w tym repozytorium: `backlog/backlog.csv` – 64 pozycje, 254 SP.
- Mapowanie backlogu na Event Storming: `backlog/mapowanie-backlog-event-storming.md`.
- Sprint 1: 15 historii, 72 SP; szczegóły i przypisania znajdują się w `sprinty/sprint-01.md`.
- Wszystkie odwołania FR/NFR w backlogu mają odpowiedniki w `wymagania.md`.
- Pliki jednorazowego importu do Jira są przechowywane osobno i nie należą do tego repozytorium dokumentacji.

## Punkty do ręcznego potwierdzenia przez zespół

- [ ] Zespół potwierdza statusy „Zaakceptowana” w ADR-016/017/018.
- [ ] Zespół potwierdza regułę FR-36: wymagane potwierdzenia obu stron są konieczne do zakończenia transakcji; brak potwierdzenia oznacza, że transakcja pozostaje w toku.
- [ ] Tablica FigJam została sprawdzona według `review/checklista-synchronizacji-figjam.md`; plik graficzny FigJam należy zaktualizować ręcznie.
- [ ] Termin Sprint Review i Retrospektywy 1 został potwierdzony przez wszystkich uczestników.
- [ ] Zakres wysyłki do prawdziwych skrzynek został potwierdzony z prowadzącym; lokalne/testowe działanie przez Mailpit jest opisane w ADR-018 i NFR-18.
