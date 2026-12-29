# ADR-018: Dostarczanie wiadomości e-mail

- **Status:** Zaakceptowana
- **Data:** 2026-12-21
- **Autorzy:** Michał Olszowy, Jakub Szpotowicz, Nikola Pisarska

---

## 1. Kontekst

Aplikacja wysyła wiadomości związane z aktywacją konta, resetowaniem hasła, propozycjami, decyzjami i przypomnieniami o zwrocie. Wymaganie FR-52 obejmuje powiadomienia e-mail. Lokalny development i testy mają działać bez kupowania domeny i bez płatnej usługi zewnętrznej.

## 2. Rozważane opcje

### Opcja 1: Mailpit lokalnie i w testach
- **Zalety:** bezpłatny, lokalny, uruchamiany w Dockerze; przechwytuje SMTP i pozwala sprawdzać treść oraz linki; nie wymaga domeny.
- **Wady:** nie dostarcza wiadomości do prawdziwych skrzynek.

### Opcja 2: Zewnętrzny dostawca wiadomości transakcyjnych, np. Resend
- **Zalety:** może dostarczać wiadomości do rzeczywistych skrzynek; integracja może być realizowana przez API; nie wymaga utrzymywania własnego serwera SMTP.
- **Wady:** wysyłka z własnej domeny wymaga domeny nadawczej, dostępu do DNS, weryfikacji SPF/DKIM i zalecanej konfiguracji DMARC; darmowe limity i cenniki mogą się zmieniać.

### Opcja 3: Własny serwer SMTP
- **Zalety:** kontrola nad oprogramowaniem i konfiguracją.
- **Wady:** dodatkowa administracja, reputacja IP, dostarczalność, SPF/DKIM/DMARC i obsługa odrzuceń.

## 3. Decyzja

Rozdzielamy środowisko lokalne/testowe od ewentualnej rzeczywistej wysyłki: 

- Docker Compose i testy automatyczne korzystają z **Mailpit** jako lokalnego serwera SMTP.
- Backend udostępnia abstrakcję `IEmailSender`; logika domenowa nie zależy bezpośrednio od Mailpit ani Resend.
- Dla środowiska publicznego można skonfigurować zewnętrznego dostawcę, np. **Resend**, jako osobną implementację `IEmailSender`. To rozszerzenie nie jest wymagane do lokalnego uruchomienia projektu.
- Klucze API i dane dostępowe są przekazywane przez zmienne środowiskowe/secrets, nigdy w repozytorium.
- Jeżeli prowadzący wymaga demonstracji dostarczenia wiadomości do prawdziwej skrzynki, zespół musi skonfigurować domenę nadawczą i zewnętrzny provider przed prezentacją. Mailpit sam w sobie potwierdza generowanie wiadomości i przekazanie jej przez SMTP, ale nie potwierdza zewnętrznej dostarczalności.

## 4. Domena i DNS przy zewnętrznej wysyłce

Resend i podobni dostawcy wymagają domeny należącej do zespołu i jej weryfikacji. Zalecana jest osobna subdomena do wysyłki transakcyjnej, np. `notify.example.pl`, z nadawcą `no-reply@notify.example.pl`. Sam adres Gmail/Outlook nie jest domeną nadawczą, którą można zweryfikować jako własną.

Dostawca wygeneruje rekordy DNS. Zwykle obejmują DKIM, SPF/Return-Path oraz zalecany DMARC. Należy używać wartości wygenerowanych w panelu dostawcy i nie tworzyć drugiego rekordu SPF dla tej samej nazwy hosta, jeśli domena ma już SPF. Domena nadawcza nie tworzy automatycznie skrzynki odbiorczej; do przyjmowania odpowiedzi potrzebny jest działający adres `Reply-To`.

Koszt domeny i jej odnowienia jest niezależny od bezpłatnego planu dostawcy. Aktualne limity i warunki Resend należy sprawdzić w dniu konfiguracji, ponieważ mogą się zmieniać.

## 5. Uzasadnienie

Mailpit pozwala lokalnie zweryfikować aktywację konta, reset hasła i powiadomienia bez domeny oraz bez wysyłania testów do prawdziwych użytkowników. Abstrakcja `IEmailSender` umożliwia późniejsze włączenie zewnętrznej wysyłki bez zmian w logice biznesowej.

## 6. Konsekwencje

### Pozytywne
- [+] Lokalny development i testy nie wymagają domeny ani płatnego konta.
- [+] Wiadomości można obejrzeć w interfejsie Mailpit.
- [+] Zewnętrzny provider może zostać dodany przez konfigurację środowiska.

### Negatywne i ryzyka
- [-] Mailpit nie wysyła prawdziwych e-maili poza środowisko lokalne/testowe.
- [-] Zewnętrzna wysyłka wymaga domeny, konfiguracji DNS i ochrony klucza API.
- [-] Darmowe plany i limity zewnętrznych dostawców mogą się zmieniać.

## 7. Kryterium weryfikacji

Testy powinny potwierdzić, że `IEmailSender` wysyła wiadomość aktywacyjną i resetującą do Mailpit, linki działają i wygasają zgodnie z wymaganiami, a wiadomości nie trafiają do logów. Ewentualny provider publiczny jest osobnym testem wdrożeniowym. ADR-018 uzupełnia ADR-015 i nie zastępuje decyzji o Docker Compose.
