# Przypadki testowe: rejestracja użytkownika

## Warunki wspólne

- Środowisko Camunda 8 działa i zawiera wdrożony model `Process_UserRegistration`.
- Tester może uruchamiać instancje, kończyć zadania użytkownika i przeglądać historię procesu.
- Każdy przypadek należy wykonać na nowej instancji.
- Identyfikatory BPMN w oczekiwanych wynikach odpowiadają elementom z `process.bpmn`.

Wartości `dataValid` i `emailAvailable` przekazuje się przy kończeniu odpowiednich zadań. Proces nie wylicza ich na podstawie danych formularza.

---

## TC-01 - poprawna ścieżka rejestracji

**Scenariusz:** TS-01
**Priorytet:** Wysoki
**Kontekst biznesowy:** BR-01, BR-03, BR-04, BR-06, BR-07
**Weryfikowane zachowanie modelu:** przejście przez obie bramki po przekazaniu wartości `true`, aktywacja i zakończenie `Task_SendConfirmation` oraz osiągnięcie `EndEvent_ConfirmationSent`.
**Poza pokryciem:** model nie weryfikuje wymaganych pól, unikalności adresu ani wysłania wiadomości.

### Cel

Sprawdzenie obu bramek na ścieżce pozytywnej i zakończenia instancji po ukończeniu zadania potwierdzenia.

### Dane

| Zmienna | Wartość |
|---|---|
| `firstName` | `Jan` |
| `lastName` | `Kowalski` |
| `email` | `jan.kowalski@example.test` |
| `password` | `Test-Password-123!` |
| `dataValid` | `true`, przekazane przy kończeniu `Task_ValidateData` |
| `emailAvailable` | `true`, przekazane przy kończeniu `Task_CheckEmail` |

### Kroki i oczekiwane rezultaty

| Krok | Czynność | Oczekiwany rezultat |
|---|---|---|
| 1 | Uruchom `Process_UserRegistration` z wartościami `firstName`, `lastName`, `email` i `password`. | Camunda tworzy instancję i aktywuje `Task_ValidateData`. |
| 2 | Zakończ `Task_ValidateData` z `dataValid=true`. | `Gateway_DataValid` wybiera `Flow_DataValid`. Aktywuje się `Task_CheckEmail`. |
| 3 | Zakończ `Task_CheckEmail` z `emailAvailable=true`. | `Gateway_EmailAvailable` wybiera `Flow_EmailAvailable`. Aktywuje się `Task_SendConfirmation`. |
| 4 | Zakończ `Task_SendConfirmation`. | Instancja osiąga `EndEvent_ConfirmationSent`. Nie pozostają aktywne zadania. |
| 5 | Sprawdź historię instancji. | Historia pokazuje kolejno walidację danych, sprawdzenie adresu, zadanie potwierdzenia i zdarzenie końcowe. |

**Oczekiwane zakończenie:** `EndEvent_ConfirmationSent`.

**Poza zakresem:** test nie potwierdza wysłania ani dostarczenia wiadomości. Obejmuje zakończenie zadania użytkownika i dalszy przebieg procesu.

---

## TC-02 - brak wymaganego nazwiska

**Scenariusz:** TS-02
**Priorytet:** Wysoki
**Kontekst biznesowy:** BR-01
**Weryfikowane zachowanie modelu:** BR-03 i BR-07 na poziomie routingu po przekazaniu `dataValid=false`.
**Poza pokryciem:** przypadek nie sprawdza, czy brak nazwiska jest wykrywany przez walidator. Model nie zawiera takiego walidatora.

### Cel

Sprawdzenie, czy negatywny wynik kontroli danych kieruje instancję do ścieżki błędnych danych i pomija kontrolę dostępności adresu.

### Dane

| Zmienna | Wartość |
|---|---|
| `firstName` | `Anna` |
| `lastName` | brak |
| `email` | `anna.nowak@example.test` |
| `password` | `Test-Password-123!` |
| `dataValid` | `false`, przekazane przy kończeniu `Task_ValidateData` |

### Kroki i oczekiwane rezultaty

| Krok | Czynność | Oczekiwany rezultat |
|---|---|---|
| 1 | Uruchom instancję bez wartości `lastName`. | Camunda tworzy instancję i aktywuje `Task_ValidateData`. |
| 2 | Zakończ `Task_ValidateData` z `dataValid=false`. | `Gateway_DataValid` wybiera `Flow_DataInvalid`. Aktywuje się `Task_ShowDataErrors`. |
| 3 | Sprawdź aktywne zadania i historię przed zakończeniem komunikatu. | Proces pomija `Task_CheckEmail`. |
| 4 | Zakończ `Task_ShowDataErrors`. | Instancja osiąga `EndEvent_InvalidData`. |

**Oczekiwane zakończenie:** `EndEvent_InvalidData`.

**Poza zakresem:** test nie sprawdza, czy walidator sam wykrywa brak nazwiska. Weryfikuje obsługę przekazanego wyniku `dataValid=false`.

---

## TC-03 - niepoprawny format adresu e-mail

**Scenariusz:** TS-03
**Priorytet:** Wysoki
**Kontekst biznesowy:** BR-02
**Weryfikowane zachowanie modelu:** BR-03 i BR-07 na poziomie routingu po przekazaniu `dataValid=false`.
**Poza pokryciem:** przypadek nie sprawdza składni adresu e-mail ani działania walidatora formatu.

### Cel

Sprawdzenie ścieżki procesu dla zgłoszenia z adresem e-mail o niepoprawnym formacie.

### Dane

| Zmienna | Wartość |
|---|---|
| `firstName` | `Piotr` |
| `lastName` | `Nowak` |
| `email` | `test` |
| `password` | `Test-Password-123!` |
| `dataValid` | `false`, przekazane przy kończeniu `Task_ValidateData` |

### Kroki i oczekiwane rezultaty

| Krok | Czynność | Oczekiwany rezultat |
|---|---|---|
| 1 | Uruchom instancję z kompletnymi danymi poza adresem e-mail, którego wartość wynosi `test`. | Camunda tworzy instancję i aktywuje `Task_ValidateData`. |
| 2 | Zakończ `Task_ValidateData` z `dataValid=false`. | `Gateway_DataValid` wybiera `Flow_DataInvalid`. Aktywuje się `Task_ShowDataErrors`. |
| 3 | Sprawdź aktywne zadania i historię. | Proces pomija `Task_CheckEmail`. |
| 4 | Zakończ `Task_ShowDataErrors`. | Instancja osiąga `EndEvent_InvalidData`. |

**Oczekiwane zakończenie:** `EndEvent_InvalidData`.

**Poza zakresem:** test nie weryfikuje algorytmu walidacji adresu. Tester przekazuje `dataValid=false`, więc sprawdza wybór ścieżki procesu.

---

## TC-04 - zajęty adres e-mail

**Scenariusz:** TS-04
**Priorytet:** Wysoki
**Kontekst biznesowy:** BR-04 i BR-05
**Weryfikowane zachowanie modelu:** BR-05 i BR-07 na poziomie wyboru ścieżki po przekazaniu `emailAvailable=false`.
**Poza pokryciem:** przypadek nie sprawdza, czy system wykrywa duplikat w bazie; BR-04 nie jest weryfikowana przez obecny model.

### Cel

Sprawdzenie, czy po pozytywnej kontroli danych wartość `emailAvailable=false` kieruje proces do ścieżki odrzucenia zajętego adresu.

### Dane

| Zmienna | Wartość |
|---|---|
| `firstName` | `Maria` |
| `lastName` | `Zielińska` |
| `email` | `maria.zielinska@example.test` |
| `password` | `Test-Password-123!` |
| `dataValid` | `true`, przekazane przy kończeniu `Task_ValidateData` |
| `emailAvailable` | `false`, przekazane przy kończeniu `Task_CheckEmail` |

### Kroki i oczekiwane rezultaty

| Krok | Czynność | Oczekiwany rezultat |
|---|---|---|
| 1 | Uruchom instancję z kompletnymi danymi. | Camunda tworzy instancję i aktywuje `Task_ValidateData`. |
| 2 | Zakończ `Task_ValidateData` z `dataValid=true`. | Aktywuje się `Task_CheckEmail`. |
| 3 | Zakończ `Task_CheckEmail` z `emailAvailable=false`. | `Gateway_EmailAvailable` wybiera `Flow_EmailTaken`. Aktywuje się `Task_ShowEmailTaken`. |
| 4 | Sprawdź aktywne zadania i historię. | Proces pomija `Task_SendConfirmation`. |
| 5 | Zakończ `Task_ShowEmailTaken`. | Instancja osiąga `EndEvent_EmailTaken`. |

**Oczekiwane zakończenie:** `EndEvent_EmailTaken`.

**Poza zakresem:** test nie sprawdza unikalności adresu w bazie. Weryfikuje reakcję procesu na `emailAvailable=false`.

---

## TC-05 - błędne dane i zajęty adres e-mail

**Scenariusz:** TS-05
**Priorytet:** Wysoki
**Kontekst biznesowy:** BR-01
**Weryfikowane zachowanie modelu:** BR-03 i BR-07 na poziomie wyboru ścieżki po przekazaniu `dataValid=false` oraz pominięcia drugiej bramki.
**Poza pokryciem:** BR-01 nie jest weryfikowana przez walidator, a BR-05 nie jest sprawdzana, ponieważ instancja nie dociera do kontroli e-maila.

### Cel

Sprawdzenie kolejności bramek. Gdy `dataValid=false`, proces powinien zakończyć ścieżkę błędnych danych bez sprawdzania dostępności adresu.

### Dane

| Zmienna | Wartość |
|---|---|
| `firstName` | `Tomasz` |
| `lastName` | brak |
| `email` | `zajety.adres@example.test` |
| `password` | `Test-Password-123!` |
| `emailAvailable` | `false`, przekazane przy tworzeniu instancji wyłącznie po to, aby sprawdzić, że druga bramka nie zostanie osiągnięta |
| `dataValid` | `false`, przekazane przy kończeniu `Task_ValidateData` |

### Kroki i oczekiwane rezultaty

| Krok | Czynność | Oczekiwany rezultat |
|---|---|---|
| 1 | Uruchom instancję z brakującym nazwiskiem i `emailAvailable=false`. | Camunda tworzy instancję i aktywuje `Task_ValidateData`. |
| 2 | Zakończ `Task_ValidateData` z `dataValid=false`. | `Gateway_DataValid` wybiera `Flow_DataInvalid`. Aktywuje się `Task_ShowDataErrors`. |
| 3 | Sprawdź historię instancji. | Instancja nie dociera do `Task_CheckEmail` ani `Gateway_EmailAvailable`. Wartość `emailAvailable=false` nie zmieniła przebiegu. |
| 4 | Zakończ `Task_ShowDataErrors`. | Instancja osiąga `EndEvent_InvalidData`. |

**Oczekiwane zakończenie:** `EndEvent_InvalidData`.

**Poza zakresem:** test sprawdza kolejność bramek i wpływ `dataValid` na przebieg. Nie weryfikuje stanu adresu w bazie.
