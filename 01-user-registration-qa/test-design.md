# Projekt testów procesu rejestracji użytkownika

## Cel

Sprawdzenie, czy instancja `Process_UserRegistration` wybiera właściwe przepływy na bramkach XOR, zachowuje kolejność zadań i kończy się w oczekiwanym zdarzeniu końcowym dla przekazanych wartości `dataValid` i `emailAvailable`.

## Zakres

Testy obejmują:

- utworzenie instancji i aktywację pierwszego zadania;
- oba wyniki `Gateway_DataValid`;
- oba wyniki `Gateway_EmailAvailable`, gdy instancja dociera do tej bramki;
- brak aktywacji drugiej bramki po negatywnym wyniku pierwszej;
- aktywację i zakończenie właściwych zadań użytkownika;
- osiągnięcie jednego z trzech zdarzeń końcowych oraz zgodność historii instancji z oczekiwanym przebiegiem.

Poza zakresem pozostają walidacja formularza, sprawdzanie formatu adresu e-mail, odczyt bazy i wykrywanie duplikatów, wysyłka wiadomości, testy bezpieczeństwa oraz wydajności. Obecny model nie zawiera mechanizmów realizujących te funkcje.

## Dane i sterowanie przebiegiem

Dane profilu (imię, nazwisko, adres e-mail i hasło) określają kontekst biznesowy scenariusza. Model nie odczytuje ich z formularza. Przebieg instancji jest sterowany dwiema zmiennymi typu Boolean:

| Zmienna | Wartość | Oczekiwane zachowanie |
|---|---|---|
| `dataValid` | `true` | `Gateway_DataValid` prowadzi do `Task_CheckEmail`. |
| `dataValid` | `false` | `Gateway_DataValid` prowadzi do `Task_ShowDataErrors`. |
| `emailAvailable` | `true` | `Gateway_EmailAvailable` prowadzi do `Task_SendConfirmation`. |
| `emailAvailable` | `false` | `Gateway_EmailAvailable` prowadzi do `Task_ShowEmailTaken`. |

## Tablica decyzyjna

`T` oznacza `true`, `F` oznacza `false`, a `-` oznacza warunek nieistotny dla danej reguły. Dla R3 druga bramka nie jest osiągana, więc `emailAvailable` nie wpływa na wynik.

| Warunek / wynik | R1 | R2 | R3 |
|---|:---:|:---:|:---:|
| `dataValid` | T | T | F |
| `emailAvailable` | T | F | - |
| `Flow_DataValid` | X | X | |
| `Flow_DataInvalid` | | | X |
| `Flow_EmailAvailable` | X | | |
| `Flow_EmailTaken` | | X | |
| Zdarzenie końcowe | `EndEvent_ConfirmationSent` | `EndEvent_EmailTaken` | `EndEvent_InvalidData` |
| Przypadki testowe | TC-01 | TC-04 | TC-02, TC-03, TC-05 |

`X` oznacza wybrany przepływ. TC-05 ustawia `emailAvailable=false` przy kończeniu pierwszego zadania, aby sprawdzić, czy wartość ta nie zmieni decyzji pierwszej bramki.

## Przejścia między stanami

| Stan początkowy | Zdarzenie lub wynik | Stan następny |
|---|---|---|
| Instancja utworzona | Start procesu | `Task_ValidateData` aktywne |
| `Task_ValidateData` aktywne | `dataValid=true` | `Task_CheckEmail` aktywne |
| `Task_ValidateData` aktywne | `dataValid=false` | `Task_ShowDataErrors` aktywne |
| `Task_CheckEmail` aktywne | `emailAvailable=true` | `Task_SendConfirmation` aktywne |
| `Task_CheckEmail` aktywne | `emailAvailable=false` | `Task_ShowEmailTaken` aktywne |
| `Task_SendConfirmation` aktywne | Zakończenie zadania | `EndEvent_ConfirmationSent` |
| `Task_ShowDataErrors` aktywne | Zakończenie zadania | `EndEvent_InvalidData` |
| `Task_ShowEmailTaken` aktywne | Zakończenie zadania | `EndEvent_EmailTaken` |

## Ryzyka testowe

| Ryzyko | Możliwy skutek | Priorytet | Przypadki |
|---|---|---|---|
| `dataValid=false` nie wybiera przepływu domyślnego | Kontrola e-maila zostaje uruchomiona mimo negatywnego wyniku pierwszej kontroli. | Wysoki | TC-02, TC-03, TC-05 |
| `emailAvailable=false` prowadzi do ścieżki pozytywnej | Zajęty adres przechodzi do zadania potwierdzenia. | Wysoki | TC-04 |
| `emailAvailable=true` nie prowadzi do zadania potwierdzenia | Pozytywna ścieżka nie jest kontynuowana. | Wysoki | TC-01 |
| Zakończenie `Task_SendConfirmation` zostaje uznane za dowód dostarczenia wiadomości | Wynik testu zostaje błędnie zinterpretowany jako potwierdzenie działania usługi pocztowej. | Wysoki | TC-01 |

## Pokrycie reguł biznesowych

| Reguła | Pokrycie w obecnym modelu | Przypadki | Ograniczenie |
|---|---|---|---|
| BR-01 | Nieobjęta funkcjonalnie | TC-02, TC-05 | Brak nazwiska jest kontekstem scenariusza; model nie sprawdza wymaganych pól. |
| BR-02 | Nieobjęta funkcjonalnie | TC-03 | Model nie sprawdza formatu adresu e-mail. |
| BR-03 | Częściowe - routing | TC-01–TC-03, TC-05 | Testy sprawdzają routing po `dataValid`, a nie wyliczenie tej wartości na podstawie pól. |
| BR-04 | Nieobjęta funkcjonalnie | TC-04 | Model nie odpytuje bazy ani nie wykrywa duplikatu. |
| BR-05 | Częściowe - routing | TC-04 | Test sprawdza przejście po `emailAvailable=false`, nie wykrywanie zajętego adresu. |
| BR-06 | Nieobjęta funkcjonalnie | TC-01 | Zakończenie `Task_SendConfirmation` nie potwierdza wysłania ani dostarczenia wiadomości. |
| BR-07 | Pokrycie przebiegu procesu | TC-01–TC-05 | Testy weryfikują ścieżki i zdarzenia końcowe po przekazaniu zmiennych sterujących. |

TC-02 i TC-03 dotyczą różnych danych biznesowych, ale sprawdzają tę samą decyzję `dataValid=false`. Nie stanowią dwóch niezależnych testów walidatora.
