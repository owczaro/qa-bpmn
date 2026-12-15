# Przypadki testowe: rejestracja użytkownika

## Zasady wspólne

- Środowisko: lokalna Camunda 8.10.13 z wdrożonym procesem `Process_UserRegistration`.
- Każdy przypadek wykonuje się na nowej instancji.
- Oczekiwane wyniki odnoszą się do identyfikatorów BPMN z `process.bpmn`.
- W modelu wszystkie zadania są typu `User Task`. Nie ma formularza startowego ani formularzy zadań.
- Tester QA uruchamia instancję, obserwuje jej przebieg i ocenia wynik. W Tasklist ta sama osoba wykonuje `User Task` w roli uczestnika procesu: dodaje wskazaną zmienną i kończy zadanie. W ten sposób test steruje przebiegiem modelu, który nie zawiera automatycznych usług walidacji ani sprawdzania bazy.
- Dane profilu (imię, nazwisko, e-mail, hasło) opisują wariant biznesowy. Aktualny BPMN ich nie odczytuje, a Tasklist nie przekazuje ich przy starcie bez formularza. Zmienne `dataValid` i `emailAvailable` są danymi sterującymi routingiem. Pole „Kontekst biznesowy” wskazuje wymaganie, z którego wynika wariant, ale nie deklaruje jego funkcjonalnego pokrycia. Rzeczywiste pokrycie opisuje `test-design.md`.
- Zmienne sterujące mają typ Boolean i przyjmują wartość `true` albo `false` (bez cudzysłowów).

## TC-01 - poprawna ścieżka rejestracji

**Scenariusz:** TS-01
**Priorytet:** Wysoki
**Kontekst biznesowy:** BR-03, BR-06.

**Weryfikowany przepływ BPMN:** R1 - obie bramki wybierają przepływ pozytywny.
**Cel testu:** przejście przez obie bramki po pozytywnych wynikach i zakończenie procesu po ukończeniu zadania potwierdzenia.

### Warunki wstępne

1. Proces `Process_UserRegistration` jest wdrożony.
2. Tester może rozpocząć instancję oraz przeglądać ją w Operate.
3. Tasklist pozwala zakończyć zadania użytkownika przez osobę prowadzącą test w roli symulowanego wykonawcy.

### Dane scenariusza - kontekst biznesowy (nieprzekazywane do BPMN)

| Pole | Wartość przykładowa | Zastosowanie |
|---|---|---|
| Imię | `Jan` | Kontekst poprawnego zgłoszenia; BPMN nie odczytuje tej wartości. |
| Nazwisko | `Kowalski` | Kontekst poprawnego zgłoszenia; BPMN nie odczytuje tej wartości. |
| E-mail | `jan.kowalski@example.test` | Kontekst poprawnego zgłoszenia; BPMN nie odczytuje tej wartości. |
| Hasło | `Test-Password-123!` | Kontekst poprawnego zgłoszenia; BPMN nie odczytuje tej wartości. |

### Zmienne sterujące procesem

| Zmienna | Wartość JSON | Miejsce przekazania | Znaczenie |
|---|---|---|---|
| `dataValid` | `true` | Przy kończeniu `Task_ValidateData` | Warunek `Gateway_DataValid` zostaje spełniony. |
| `emailAvailable` | `true` | Przy kończeniu `Task_CheckEmail` | Warunek `Gateway_EmailAvailable` zostaje spełniony. |

### Kroki i oczekiwane rezultaty

| Krok | Wykonawca | Czynność | Oczekiwany rezultat |
|---|---|---|---|
| 1 | Tester QA | W Tasklist otwórz Processes i uruchom `Process_UserRegistration`. Nie podawaj zmiennych startowych - proces nie ma formularza startowego. | Powstaje nowa instancja. Aktywuje się `Task_ValidateData`. |
| 2 | Tester w roli uczestnika procesu | W `Task_ValidateData` dodaj `dataValid=true` jako Boolean i zakończ zadanie. | `Gateway_DataValid` wybiera `Flow_DataValid`. Aktywuje się `Task_CheckEmail`. |
| 3 | Tester w roli uczestnika procesu | W `Task_CheckEmail` dodaj `emailAvailable=true` jako Boolean i zakończ zadanie. | `Gateway_EmailAvailable` wybiera `Flow_EmailAvailable`. Aktywuje się `Task_SendConfirmation`. |
| 4 | Tester w roli uczestnika procesu | Zakończ `Task_SendConfirmation`. | Instancja dochodzi do `EndEvent_ConfirmationSent`. Nie jest to dowód wysłania wiadomości. |
| 5 | Tester QA | Otwórz instancję w Operate i porównaj diagram oraz Instance History z oczekiwaną ścieżką. | Historia pokazuje kolejno `Task_ValidateData`, `Task_CheckEmail`, `Task_SendConfirmation` i `EndEvent_ConfirmationSent`. Nie pozostaje aktywne zadanie. |

**Oczekiwane zakończenie:** `EndEvent_ConfirmationSent`.

## TC-02 - brak wymaganego nazwiska

**Scenariusz:** TS-02
**Priorytet:** Wysoki
**Kontekst biznesowy:** BR-01.

**Weryfikowany przepływ BPMN:** R3 - domyślna ścieżka po `dataValid=false`.
**Cel testu:** sprawdzenie, czy negatywny wynik pierwszej kontroli kieruje instancję do ścieżki błędnych danych i pomija kontrolę e-maila.

### Warunki wstępne

Warunki wspólne z początku dokumentu.

### Dane scenariusza - kontekst biznesowy (nieprzekazywane do BPMN)

| Pole | Wartość przykładowa | Zastosowanie |
|---|---|---|
| Imię | `Anna` | Kontekst zgłoszenia. |
| Nazwisko | brak | Wariant biznesowy z nieuzupełnionym polem. |
| E-mail | `anna.nowak@example.test` | Kontekst zgłoszenia; BPMN nie sprawdza formatu ani dostępności. |
| Hasło | `Test-Password-123!` | Kontekst zgłoszenia. |

### Zmienne sterujące procesem

| Zmienna | Wartość JSON | Miejsce przekazania | Znaczenie |
|---|---|---|---|
| `dataValid` | `false` | Przy kończeniu `Task_ValidateData` | Warunek przepływu pozytywnego nie jest spełniony; bramka wybiera przepływ domyślny. |
| `emailAvailable` | nieustawiana | - | Druga bramka nie jest osiągana, więc ta zmienna nie jest potrzebna. |

### Kroki i oczekiwane rezultaty

| Krok | Wykonawca | Czynność | Oczekiwany rezultat |
|---|---|---|---|
| 1 | Tester QA | W Tasklist uruchom nową instancję `Process_UserRegistration` bez zmiennych startowych. | Aktywuje się `Task_ValidateData`. |
| 2 | Tester w roli uczestnika procesu | W `Task_ValidateData` dodaj `dataValid=false` jako Boolean i zakończ zadanie. | `Gateway_DataValid` wybiera `Flow_DataInvalid`. Aktywuje się `Task_ShowDataErrors`. |
| 3 | Tester QA | W Tasklist/Operate sprawdź aktywne zadania i historię przed zakończeniem komunikatu. | `Task_CheckEmail` i `Gateway_EmailAvailable` nie zostały aktywowane. |
| 4 | Tester w roli uczestnika procesu | Zakończ `Task_ShowDataErrors`. | Instancja dochodzi do `EndEvent_InvalidData`. |

**Oczekiwane zakończenie:** `EndEvent_InvalidData`.

**Ograniczenie:** przypadek nie sprawdza, czy proces wykrywa brak nazwiska. Osoba symulująca wykonawcę zadania przekazuje `dataValid=false`; model nie zawiera walidatora.

## TC-03 - niepoprawny format adresu e-mail

**Scenariusz:** TS-03
**Priorytet:** Wysoki
**Kontekst biznesowy:** BR-02.

**Weryfikowany przepływ BPMN:** R3 - domyślna ścieżka po `dataValid=false`.
**Cel testu:** sprawdzenie ścieżki procesu dla scenariusza biznesowego z niepoprawnym adresem e-mail.

### Warunki wstępne

Warunki wspólne z początku dokumentu.

### Dane scenariusza - kontekst biznesowy (nieprzekazywane do BPMN)

| Pole | Wartość przykładowa | Zastosowanie |
|---|---|---|
| Imię | `Piotr` | Kontekst zgłoszenia. |
| Nazwisko | `Nowak` | Kontekst zgłoszenia. |
| E-mail | `test` | Wariant biznesowy z adresem o niepoprawnym formacie. |
| Hasło | `Test-Password-123!` | Kontekst zgłoszenia. |

### Zmienne sterujące procesem

| Zmienna | Wartość JSON | Miejsce przekazania | Znaczenie |
|---|---|---|---|
| `dataValid` | `false` | Przy kończeniu `Task_ValidateData` | Warunek przepływu pozytywnego nie jest spełniony; bramka wybiera przepływ domyślny. |
| `emailAvailable` | nieustawiana | - | Druga bramka nie jest osiągana. |

### Kroki i oczekiwane rezultaty

| Krok | Wykonawca | Czynność | Oczekiwany rezultat |
|---|---|---|---|
| 1 | Tester QA | W Tasklist uruchom nową instancję `Process_UserRegistration` bez zmiennych startowych. | Aktywuje się `Task_ValidateData`. |
| 2 | Tester w roli uczestnika procesu | W `Task_ValidateData` dodaj `dataValid=false` jako Boolean i zakończ zadanie. | `Gateway_DataValid` wybiera `Flow_DataInvalid`. Aktywuje się `Task_ShowDataErrors`. |
| 3 | Tester QA | W Tasklist/Operate sprawdź aktywne zadania i historię. | `Task_CheckEmail` i `Gateway_EmailAvailable` nie zostały aktywowane. |
| 4 | Tester w roli uczestnika procesu | Zakończ `Task_ShowDataErrors`. | Instancja dochodzi do `EndEvent_InvalidData`. |

**Oczekiwane zakończenie:** `EndEvent_InvalidData`.

**Ograniczenie:** TC-03 ma inny kontekst biznesowy niż TC-02, ale sprawdza tę samą decyzję `dataValid=false`. Nie testuje walidacji formatu e-mail.

## TC-04 - zajęty adres e-mail

**Scenariusz:** TS-04
**Priorytet:** Wysoki
**Kontekst biznesowy:** BR-04, BR-05.

**Weryfikowany przepływ BPMN:** R2 - domyślna ścieżka drugiej bramki po `emailAvailable=false`.
**Cel testu:** sprawdzenie, czy po pozytywnym przejściu pierwszej bramki wartość `emailAvailable=false` prowadzi do ścieżki zajętego adresu.

### Warunki wstępne

Warunki wspólne z początku dokumentu.

### Dane scenariusza - kontekst biznesowy (nieprzekazywane do BPMN)

| Pole | Wartość przykładowa | Zastosowanie |
|---|---|---|
| Imię | `Maria` | Kontekst zgłoszenia. |
| Nazwisko | `Zielińska` | Kontekst zgłoszenia. |
| E-mail | `maria.zielinska@example.test` | Adres uznany w tym wariancie za zajęty. BPMN sam tego nie sprawdza. |
| Hasło | `Test-Password-123!` | Kontekst zgłoszenia. |

### Zmienne sterujące procesem

| Zmienna | Wartość JSON | Miejsce przekazania | Znaczenie |
|---|---|---|---|
| `dataValid` | `true` | Przy kończeniu `Task_ValidateData` | Pozwala przejść do drugiej bramki. |
| `emailAvailable` | `false` | Przy kończeniu `Task_CheckEmail` | Warunek przepływu pozytywnego drugiej bramki nie jest spełniony. |

### Kroki i oczekiwane rezultaty

| Krok | Wykonawca | Czynność | Oczekiwany rezultat |
|---|---|---|---|
| 1 | Tester QA | W Tasklist uruchom nową instancję `Process_UserRegistration` bez zmiennych startowych. | Aktywuje się `Task_ValidateData`. |
| 2 | Tester w roli uczestnika procesu | W `Task_ValidateData` dodaj `dataValid=true` jako Boolean i zakończ zadanie. | `Gateway_DataValid` wybiera `Flow_DataValid`. Aktywuje się `Task_CheckEmail`. |
| 3 | Tester w roli uczestnika procesu | W `Task_CheckEmail` dodaj `emailAvailable=false` jako Boolean i zakończ zadanie. | `Gateway_EmailAvailable` wybiera `Flow_EmailTaken`. Aktywuje się `Task_ShowEmailTaken`. |
| 4 | Tester QA | Sprawdź aktywne zadania i historię instancji. | `Task_SendConfirmation` nie został aktywowany. |
| 5 | Tester w roli uczestnika procesu | Zakończ `Task_ShowEmailTaken`. | Instancja dochodzi do `EndEvent_EmailTaken`. |

**Oczekiwane zakończenie:** `EndEvent_EmailTaken`.

**Ograniczenie:** model nie odpytuje bazy i nie wykrywa duplikatu. Przypadek sprawdza reakcję procesu na przekazaną wartość `emailAvailable=false`.

## TC-05 - negatywny wynik pierwszej kontroli blokuje drugą bramkę

**Scenariusz:** TS-05
**Priorytet:** Wysoki
**Kontekst biznesowy:** BR-01, BR-05.

**Weryfikowany przepływ BPMN:** R3 - pierwsza bramka kieruje instancję do ścieżki błędnych danych, a druga pozostaje nieosiągnięta.
**Cel testu:** sprawdzenie, czy negatywny wynik pierwszej bramki kończy ścieżkę przed kontrolą dostępności e-maila, nawet gdy zmienna `emailAvailable=false` jest już ustawiona w zakresie procesu.

### Warunki wstępne

Warunki wspólne z początku dokumentu.

### Dane scenariusza - kontekst biznesowy (nieprzekazywane do BPMN)

| Pole | Wartość przykładowa | Zastosowanie |
|---|---|---|
| Imię | `Tomasz` | Kontekst zgłoszenia. |
| Nazwisko | brak | Wariant z brakującym polem. |
| E-mail | `zajety.adres@example.test` | Kontekst adresu uznawanego za zajęty; BPMN nie sprawdza tego stanu. |
| Hasło | `Test-Password-123!` | Kontekst zgłoszenia. |

### Zmienne sterujące procesem

| Zmienna | Wartość JSON | Miejsce przekazania | Znaczenie |
|---|---|---|---|
| `dataValid` | `false` | Przy kończeniu `Task_ValidateData` | Powoduje wybór przepływu domyślnego pierwszej bramki. |
| `emailAvailable` | `false` | Również przy kończeniu `Task_ValidateData` | Zmienna zostaje ustawiona przed drugą bramką. Druga bramka nie powinna zostać osiągnięta ani ocenić tej wartości. |

### Kroki i oczekiwane rezultaty

| Krok | Wykonawca | Czynność | Oczekiwany rezultat |
|---|---|---|---|
| 1 | Tester QA | W Tasklist uruchom nową instancję `Process_UserRegistration` bez zmiennych startowych. | Aktywuje się `Task_ValidateData`. |
| 2 | Tester w roli uczestnika procesu | W `Task_ValidateData` dodaj dwie zmienne typu Boolean: `dataValid=false` oraz `emailAvailable=false`. Następnie zakończ zadanie. | `Gateway_DataValid` wybiera `Flow_DataInvalid`. Aktywuje się `Task_ShowDataErrors`. |
| 3 | Tester QA | W Tasklist/Operate sprawdź przebieg instancji przed zakończeniem zadania komunikacyjnego. | `Task_CheckEmail` i `Gateway_EmailAvailable` nie zostały aktywowane. Wartość `emailAvailable=false` nie zmieniła decyzji pierwszej bramki. |
| 4 | Tester w roli uczestnika procesu | Zakończ `Task_ShowDataErrors`. | Instancja dochodzi do `EndEvent_InvalidData`. |

**Oczekiwane zakończenie:** `EndEvent_InvalidData`.

**Ograniczenie:** TC-05 sprawdza kolejność bramek i brak wejścia do drugiej kontroli. Nie sprawdza rzeczywistej dostępności adresu i nie daje pokrycia BR-05.
