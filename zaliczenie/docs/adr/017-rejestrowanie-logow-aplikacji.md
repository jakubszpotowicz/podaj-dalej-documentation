# ADR-017: Rejestrowanie i udostępnianie logów aplikacji

- **Status:** Zaakceptowana
- **Data:** 2026-12-21
- **Autorzy:** Michał Olszowy, Jakub Szpotowicz, Nikola Pisarska
- **Zastępuje:** ADR-012

---

## 1. Kontekst

Administrator musi móc przeglądać ostrzeżenia i błędy aplikacji z filtrowaniem po poziomie, czasie, użytkowniku i identyfikatorze żądania. Jednocześnie główna baza PostgreSQL nie powinna przechowywać wszystkich zwykłych komunikatów technicznych Information. Dziennik audytu działa niezależnie od logów technicznych.

## 2. Rozważane opcje

### Opcja 1: Wszystkie logi Information i wyższe w konsoli oraz PostgreSQL
- **Zalety:** pełniejsza historia w panelu administratora.
- **Wady:** duży wolumen zapisów do głównej bazy i większa presja na retencję.

### Opcja 2: Wszystkie logi wyłącznie w konsoli
- **Zalety:** minimalna konfiguracja i brak dodatkowych zapisów do PostgreSQL.
- **Wady:** brak wygodnego panelu administratora bez dodatkowego mechanizmu pobierania logów.

### Opcja 3: Wszystkie logi w konsoli, Warning i wyższe dodatkowo w PostgreSQL
- **Zalety:** pełniejsze logi dostępne operatorom przez `docker compose logs`; panel administratora przechowuje zdarzenia wymagające uwagi; brak dodatkowego kontenera.
- **Wady:** Information i Debug nie będą widoczne w panelu; trzeba zarządzać retencją.

## 3. Decyzja

Pozostawiamy **Serilog** i przyjmujemy następujący podział: 

- logi na poziomie Information i wyższym są kierowane do konsoli kontenera;
- logi Warning, Error i Fatal są dodatkowo zapisywane do PostgreSQL;
- retencja rekordów technicznych w PostgreSQL wynosi 30 dni;
- panel administratora przegląda wpisy Warning, Error i Fatal oraz filtruje je po poziomie, czasie, użytkowniku i identyfikatorze żądania;
- działania administracyjne są zapisywane w osobnym dzienniku audytu;
- jeżeli baza lub sink PostgreSQL jest niedostępny, logowanie do konsoli nadal działa.

Wpisy muszą zawierać identyfikator żądania/korelacji i, jeśli jest dostępny, identyfikator użytkownika. Nie wolno logować haseł, tokenów, sekretów, linków aktywacyjnych ani treści prywatnych wiadomości.

Kandydatem na sink PostgreSQL jest `Serilog.Sinks.Postgresql.Alternative`. Wersję pakietu należy przypiąć w projekcie po sprawdzeniu zgodności z używanym .NET 10 i przeprowadzeniu testu integracyjnego. Jeżeli biblioteka nie spełni wymagań retencji lub odporności, można wymienić implementację sinka bez zmiany przyjętego podziału poziomów logowania.

## 4. Uzasadnienie

Konsola kontenera zapewnia dostęp do pełniejszych logów podczas developmentu i diagnostyki. PostgreSQL przechowuje ograniczony zbiór ostrzeżeń i błędów potrzebnych w panelu administratora. Rozdzielenie dziennika audytu od logów technicznych utrzymuje odrębne cele i zasady retencji.

## 5. Konsekwencje

### Pozytywne
- [+] Mniej zapisów do PostgreSQL niż przy zapisie poziomu Information.
- [+] Panel administratora nadal pokazuje wpisy wymagające reakcji.
- [+] Brak obowiązku utrzymywania Seq, ELK lub Loki.

### Negatywne i ryzyka
- [-] Zwykłe komunikaty Information są dostępne w logach kontenera, nie w panelu administratora.
- [-] Przy awarii bazy wpisy przeznaczone do sinka PostgreSQL nie zostaną tam utrwalone; konsola pozostaje niezależnym kanałem.
- [-] Retencja 30 dni wymaga zaplanowanego zadania usuwania i testu.

## 6. Weryfikacja implementacji

US-028 powinien potwierdzić zapis Warning/Error/Fatal do PostgreSQL, zapis Information do konsoli, działanie filtrów, retencję 30 dni i ciągłość konsoli przy niedostępnej bazie. ADR-012 otrzymuje status „Zastąpiona przez ADR-017”.
