# Wymagania i reguły biznesowe: rejestracja użytkownika

## Cel procesu

Użytkownik zakłada konto w portalu internetowym. Formularz zawiera imię, nazwisko, adres e-mail i hasło. Proces ma sprawdzić, czy użytkownik uzupełnił wymagane pola, czy adres ma poprawny format i czy inne konto nie korzysta już z tego adresu. Dla poprawnego zgłoszenia obsługa wysyła wiadomość potwierdzającą.

## Przebieg biznesowy

1. Użytkownik przesyła formularz rejestracyjny.
2. System sprawdza wymagane pola i format adresu e-mail.
3. Gdy brakuje danych lub adres ma niepoprawny format, system odrzuca rejestrację i informuje użytkownika o błędach.
4. Po pozytywnej weryfikacji system sprawdza, czy adres e-mail jest wolny.
5. Jeśli adres należy już do innego konta, system odrzuca rejestrację.
6. Jeśli adres jest wolny, obsługa wysyła wiadomość potwierdzającą.

## Wyniki procesu

- Odrzucenie zgłoszenia z powodu niepoprawnych danych.
- Odrzucenie zgłoszenia z powodu zajętego adresu e-mail.
- Zakończenie ścieżki pozytywnej po wykonaniu czynności potwierdzenia.

## Reguły biznesowe

| ID | Reguła |
|---|---|
| BR-01 | Imię, nazwisko, adres e-mail i hasło są wymagane. |
| BR-02 | Adres e-mail musi mieć poprawny format. |
| BR-03 | Rejestracja przechodzi dalej tylko wtedy, gdy wszystkie wymagane pola są uzupełnione, a adres e-mail ma poprawny format. |
| BR-04 | System nie pozwala przypisać jednego adresu e-mail do więcej niż jednego konta. |
| BR-05 | Zajęty adres e-mail powoduje odrzucenie rejestracji. |
| BR-06 | Po poprawnej weryfikacji danych i potwierdzeniu, że adres jest wolny, obsługa wysyła wiadomość potwierdzającą. |
| BR-07 | Proces nie kończy się sukcesem, jeśli nie powiodła się weryfikacja danych albo dostępności adresu e-mail. |

## Poza zakresem

Opis nie określa zasad oceny siły hasła, potwierdzania adresu przez odnośnik, logowania ani odzyskiwania hasła. Nie obejmuje też ochrony przed botami, bezpieczeństwa, wydajności i odporności infrastruktury.

## Wymagania a model BPMN

Reguły opisują oczekiwane zachowanie biznesowe. W modelu BPMN wyniki kontroli trafiają do zmiennych `dataValid` i `emailAvailable`. Proces nie sprawdza samodzielnie pól formularza, nie odczytuje bazy kont i nie wysyła wiadomości. Analiza tych różnic znajduje się w [`process-analysis.md`](process-analysis.md).
