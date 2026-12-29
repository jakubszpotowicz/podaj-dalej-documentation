# ADR-016: Przechowywanie zdjęć i plików obiektowych

- **Status:** Zaakceptowana
- **Data:** 2026-12-21
- **Autorzy:** Michał Olszowy, Jakub Szpotowicz, Nikola Pisarska
- **Zastępuje:** ADR-009

---

## 1. Kontekst

Zdjęcia przedmiotów muszą być przechowywane w osobnym magazynie obiektowym zgodnym z S3, uruchamianym lokalnie bez płatnego konta chmurowego. Aplikacja musi umożliwiać przesyłanie, pobieranie i usuwanie plików, a dostęp do zdjęć ofert ukrytych lub niedostępnych nie może być dalej udostępniany przez API. MinIO Community Edition nie jest dalej utrzymywane, dlatego zespół wybiera alternatywę.

## 2. Rozważane opcje

### Opcja 1: RustFS
- **Zalety:** otwarta licencja Apache 2.0; zgodność z S3; działa lokalnie i może być uruchomiony w Docker Compose; obsługuje podstawowe operacje wymagane przez projekt.
- **Wady:** młodszy projekt; zgodność trzeba sprawdzić dla dokładnie używanych operacji; pojedynczy wolumen nie zapewnia redundancji ani kopii zapasowej.

### Opcja 2: SeaweedFS
- **Zalety:** otwarta licencja, interfejs S3, możliwość lokalnego wdrożenia.
- **Wady:** większa złożoność operacyjna niż wymaga projekt.

### Opcja 3: Chmurowy magazyn S3 / Azure Blob
- **Zalety:** zarządzana usługa zewnętrzna.
- **Wady:** zależność od konta, Internetu i możliwych kosztów; mniej powtarzalne uruchomienie lokalne.

## 3. Decyzja

Wybieramy **RustFS jako lokalny magazyn obiektowy zgodny z S3**, uruchamiany jako osobna usługa w Docker Compose. Backend korzysta z klienta S3 przez interfejs `IPhotoStorage`; logika domenowa nie zależy bezpośrednio od RustFS.

Upload przechodzi przez API, które waliduje typ i rozmiar, usuwa metadane EXIF zawierające lokalizację i generuje miniatury. Przeglądarka otrzymuje krótkotrwałe podpisane URL-e. API nie wydaje nowych URL-i dla ofert ukrytych, usuniętych ani niedostępnych dla danego użytkownika. Już wydany URL pozostaje ważny do upływu terminu, dlatego jego czas życia musi być krótki.

Konfiguracja endpointu, bucketu, regionu i poświadczeń odbywa się przez zmienne środowiskowe. W Docker Compose przypinamy konkretny, przetestowany tag obrazu; nie używamy `latest`.

**Test US-006 jest bramką implementacyjną:** przed uznaniem integracji zdjęć za ukończoną należy potwierdzić tworzenie bucketu, upload JPEG/PNG/WebP, podpisany GET, usuwanie obiektu, trwałość danych po restarcie i blokadę wydawania nowych URL-i dla ukrytych ofert. Jeśli test ujawni brak wymaganej funkcji, zespół wraca do decyzji przez nowy ADR.

## 4. Uzasadnienie

RustFS zapewnia lokalne przechowywanie plików przez interfejs S3 i pozwala uruchomić cały projekt bez zewnętrznego płatnego magazynu. Warstwa `IPhotoStorage` ogranicza zależność od dostawcy. Test koncepcji nie służy już do wyboru między MinIO a RustFS, lecz do weryfikacji konkretnych operacji używanych przez aplikację.

## 5. Konsekwencje

### Pozytywne
- [+] Zastąpienie nieutrzymywanej edycji MinIO rozwiązaniem open source.
- [+] Przechowywanie plików poza bazą i kontenerem API.
- [+] Możliwość podmiany magazynu bez zmiany logiki domenowej.

### Negatywne i ryzyka
- [-] RustFS jest młodszym projektem; wymagany jest PoC i przypięcie wersji obrazu.
- [-] Pojedynczy wolumen wymaga osobnej kopii zapasowej.
- [-] Podpisane URL-e nie są natychmiast odwoływane; ryzyko ogranicza ich krótki czas ważności i brak wydawania kolejnych URL-i.

## 6. Weryfikacja implementacji

Wyniki PoC z US-006 należy zapisać w opisie Pull Request i odnotować w dokumentacji technicznej. Nie zmienia to statusu decyzji; niepowodzenie testu wymaga ponownego rozpatrzenia rozwiązania i, jeśli zmienia wybór technologii, nowego ADR.
