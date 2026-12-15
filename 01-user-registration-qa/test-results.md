# Wyniki testów manualnych: rejestracja użytkownika

## Środowisko

- Camunda 8.10.13 - środowisko lokalne.
- Tasklist - uruchamianie instancji i wykonywanie zadań użytkownika.
- Operate - weryfikacja przebiegu i historii instancji.

## Podsumowanie

**Wynik wykonania: 5/5 Pass.**

| ID | Werdykt | Rzeczywisty rezultat |
|---|---|---|
| TC-01 | Pass | `dataValid=true` skierowało instancję do `Task_CheckEmail`. Po przekazaniu `emailAvailable=true` proces aktywował `Task_SendConfirmation`. Po zakończeniu zadania instancja osiągnęła `EndEvent_ConfirmationSent`. |
| TC-02 | Pass | `dataValid=false` skierowało instancję przepływem domyślnym `Flow_DataInvalid` do `Task_ShowDataErrors`. Po zakończeniu zadania instancja osiągnęła `EndEvent_InvalidData`. Druga bramka nie została aktywowana. |
| TC-03 | Pass | Dla scenariusza z niepoprawnym formatem adresu e-mail przekazano `dataValid=false`. Instancja przeszła do `Task_ShowDataErrors` i zakończyła się w `EndEvent_InvalidData`. Druga bramka nie została aktywowana. |
| TC-04 | Pass | `dataValid=true` skierowało instancję do `Task_CheckEmail`. Po przekazaniu `emailAvailable=false` proces aktywował `Task_ShowEmailTaken` i osiągnął `EndEvent_EmailTaken`. `Task_SendConfirmation` nie został aktywowany. |
| TC-05 | Pass | Przy kończeniu `Task_ValidateData` przekazano `dataValid=false` i `emailAvailable=false`. Pierwsza bramka skierowała instancję do `Task_ShowDataErrors`; druga bramka nie została aktywowana. Instancja osiągnęła `EndEvent_InvalidData`. |

## Weryfikacja przebiegu i diagnostyka

Dla wykonanych przypadków porównano oczekiwane ścieżki z diagramem i historią instancji w Operate. Sprawdzono również zadania aktywne i zakończone, zmienne instancji oraz Operations Log. Jako źródła diagnostyczne przejrzano logi lokalnego kontenera i narzędzia Console oraz Network w przeglądarce. Te kontrole nie stanowią dodatkowych przypadków testowych.

## Granice wyniku

Wyniki potwierdzają wybór przepływów, kolejność zadań i osiągnięcie oczekiwanych zdarzeń końcowych dla przekazanych wartości `dataValid` i `emailAvailable`. Nie potwierdzają automatycznej walidacji formularza, wykrywania duplikatów w bazie ani wysyłki lub dostarczenia wiadomości e-mail.
