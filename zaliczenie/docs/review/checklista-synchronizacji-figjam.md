# Checklista synchronizacji tablicy FigJam z wymaganiami i backlogiem

Dokument Markdown Event Stormingu został zsynchronizowany z aktualnym wymaganiem czatu przed propozycją. Samą tablicę FigJam trzeba sprawdzić ręcznie — nie została zmodyfikowana w tym pakiecie.

## Rozmowa przed propozycją

- [ ] C25 przedstawia komendę rozpoczęcia rozmowy z poziomu szczegółów oferty.
- [ ] C26 przedstawia zdarzenie rozpoczęcia rozmowy między zainteresowanym a właścicielem.
- [ ] Rozmowa ma dwóch uczestników i identyfikator oferty.
- [ ] Wiadomości mogą być wysyłane i odbierane przed złożeniem propozycji.
- [ ] Po akceptacji propozycji nie powstaje drugi czat.
- [ ] C68 i P01 opisują powiązanie istniejącej rozmowy z transakcją albo utworzenie rozmowy, jeśli wcześniej nie istniała.

## E-mail i konto

- [ ] Rejestracja obejmuje potwierdzenie adresu e-mail.
- [ ] Reset hasła jest pokazany jako osobny proces.
- [ ] Powiadomienia e-mail są wymagane; Mailpit jest narzędziem lokalnym/testowym.

## Wypożyczenia i ograniczenia

- [ ] Przypomnienia: 2 dni przed, 1 dzień przed, w dniu zwrotu i codziennie po terminie.
- [ ] Po terminie nowe propozycje wypożyczenia są blokowane do czasu potwierdzenia zwrotu.
- [ ] Administrator może uchylić ograniczenie; czynność jest audytowana.

## Zdjęcia i logi – notatki techniczne

- [ ] RustFS zastępuje MinIO w notatkach technicznych/architektonicznych; biznesowym zdarzeniem pozostaje zapisanie zdjęcia w magazynie obiektowym.
- [ ] Logi techniczne są odseparowane od dziennika audytu. Nie trzeba rysować w Event Stormingu szczegółów sinka Serilog.


## Przekazanie, wymiana i zwrot

- [ ] Dla oddania za darmo obie strony potwierdzają przekazanie/odbiór (FR-36).
- [ ] Dla wymiany każda strona osobno potwierdza przekazanie swojego przedmiotu; wymiana kończy się po obu potwierdzeniach (FR-36, US-039).
- [ ] Dla wypożyczenia obie strony potwierdzają wydanie/odbiór i zwrot (FR-36).
- [ ] Brak potwierdzenia jednej ze stron nie zamyka transakcji automatycznie; pozostaje ona w toku.
- [ ] Jeżeli przed przekazaniem transakcja zostaje anulowana, oferta wraca do statusu aktywna (FR-37).

## Kategorie

- [ ] Kategorii używanej przez istniejące oferty nie usuwa się fizycznie; można ją dezaktywować (FR-91).
