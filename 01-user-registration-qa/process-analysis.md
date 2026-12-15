# Analiza procesu rejestracji użytkownika

## Przebieg zapisany w BPMN

1. Instancja rozpoczyna się w `StartEvent_RegistrationSubmitted`.
2. Aktywuje się `Task_ValidateData`.
3. Po zakończeniu zadania `Gateway_DataValid` odczytuje zmienną `dataValid`:
   - `true` wybiera `Flow_DataValid` i prowadzi do `Task_CheckEmail`;
   - `false` uruchamia przepływ domyślny `Flow_DataInvalid`, a następnie `Task_ShowDataErrors` i `EndEvent_InvalidData`.
4. Po zakończeniu `Task_CheckEmail` bramka `Gateway_EmailAvailable` odczytuje `emailAvailable`:
   - `true` wybiera `Flow_EmailAvailable` i prowadzi do `Task_SendConfirmation`, po którym instancja osiąga `EndEvent_ConfirmationSent`;
   - `false` uruchamia przepływ domyślny `Flow_EmailTaken`, prowadzący do `Task_ShowEmailTaken` i `EndEvent_EmailTaken`.

## Warunki bramek

| Bramka | Warunek przepływu warunkowego | Przepływ domyślny |
|---|---|---|
| `Gateway_DataValid` | `dataValid = true` | `Flow_DataInvalid` |
| `Gateway_EmailAvailable` | `emailAvailable = true` | `Flow_EmailTaken` |

Oba przepływy negatywne są ustawione w BPMN jako domyślne. Brak spełnienia warunku pozytywnego kieruje instancję na odpowiednią ścieżkę odrzucenia.

## Zadania i zmienne procesu

Wszystkie zadania w modelu są typu `User Task`.

| Element BPMN | Znaczenie | Dane przekazywane w teście |
|---|---|---|
| `Task_ValidateData` | Kontrola wymaganych pól i formatu danych | `dataValid` przy kończeniu zadania. |
| `Task_CheckEmail` | Sprawdzenie dostępności adresu | `emailAvailable` przy kończeniu zadania. |
| `Task_SendConfirmation` | Czynność potwierdzenia rejestracji | Brak zmiennej sterującej; zakończenie zadania prowadzi do zdarzenia końcowego. |
| `Task_ShowDataErrors` | Przekazanie informacji o błędach danych | Brak zmiennej sterującej. |
| `Task_ShowEmailTaken` | Przekazanie informacji o zajętym adresie | Brak zmiennej sterującej. |

`dataValid` i `emailAvailable` są zmiennymi typu Boolean. W TC-05 `emailAvailable=false` jest przekazywane przy kończeniu `Task_ValidateData`, przed osiągnięciem drugiej bramki. Przypadek sprawdza, czy negatywna decyzja pierwszej bramki kończy ścieżkę bez aktywowania kontroli dostępności adresu.

## Zdarzenia końcowe

| Zdarzenie | Znaczenie w modelu |
|---|---|
| `EndEvent_InvalidData` | Zakończenie ścieżki odrzucenia danych. |
| `EndEvent_EmailTaken` | Zakończenie ścieżki zajętego adresu. |
| `EndEvent_ConfirmationSent` | Zakończenie procesu po ukończeniu `Task_SendConfirmation`; nie stanowi potwierdzenia dostarczenia wiadomości. |

## Rozbieżności względem wymagań i wpływ na testy

| Obszar | Wymagania biznesowe | Obecny model BPMN | Wpływ na zakres testów |
|---|---|---|---|
| Walidacja danych (BR-01–BR-03) | System sprawdza wymagane pola i format adresu. | `Task_ValidateData` jest zadaniem użytkownika; uczestnik przekazuje `dataValid`. | Można sprawdzić routing po wartości `dataValid`, ale nie działanie walidatora. |
| Dostępność adresu (BR-04–BR-05) | System sprawdza, czy adres jest przypisany do innego konta. | `Task_CheckEmail` jest zadaniem użytkownika; uczestnik przekazuje `emailAvailable`. | Można sprawdzić routing po wartości `emailAvailable`, ale nie zapytanie do bazy ani wykrywanie duplikatu. |
| Potwierdzenie rejestracji (BR-06) | Obsługa wysyła wiadomość potwierdzającą. | `Task_SendConfirmation` jest zadaniem użytkownika; model nie wywołuje usługi pocztowej. | Można sprawdzić zakończenie zadania i procesu, ale nie wysłanie ani dostarczenie wiadomości. |
| Dane formularza | Proces rozpoczyna się po przesłaniu formularza z danymi użytkownika. | Model nie zawiera formularza startowego, formularzy zadań ani mapowania danych profilu. | Dane profilu w przypadkach testowych są kontekstem biznesowym; routing jest sterowany zmiennymi Boolean. |

Testy wykonane na obecnym modelu potwierdzają przebieg instancji i wybór ścieżek. Nie potwierdzają realizacji walidacji, sprawdzania bazy ani wysyłki wiadomości.
