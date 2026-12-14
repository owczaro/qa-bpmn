# Analiza procesu rejestracji użytkownika

## Przebieg

1. Użytkownik przesyła formularz. Instancja rozpoczyna się w `StartEvent_RegistrationSubmitted`.
2. `Task_ValidateData` opisuje etap kontroli wymaganych pól i formatu adresu e-mail.
3. `Gateway_DataValid` odczytuje zmienną `dataValid`:
   - `true` kieruje proces do `Task_CheckEmail`;
   - gdy warunek nie jest spełniony, bramka wybiera przepływ domyślny `Flow_DataInvalid`. Dalej instancja przechodzi przez `Task_ShowDataErrors` i kończy się w `EndEvent_InvalidData`.
4. `Task_CheckEmail` opisuje etap sprawdzania dostępności adresu.
5. `Gateway_EmailAvailable` odczytuje `emailAvailable`:
   - `true` prowadzi do `Task_SendConfirmation`, a po zakończeniu tego zadania do `EndEvent_ConfirmationSent`;
   - gdy warunek nie jest spełniony, przepływ domyślny prowadzi do `Task_ShowEmailTaken` i `EndEvent_EmailTaken`.

## Warunki bramek

| Bramka | Warunek przepływu pozytywnego | Przepływ domyślny |
|---|---|---|
| `Gateway_DataValid` | `dataValid = true` | `Flow_DataInvalid` |
| `Gateway_EmailAvailable` | `emailAvailable = true` | `Flow_EmailTaken` |

## Zdarzenia końcowe

| Zdarzenie | Znaczenie |
|---|---|
| `EndEvent_InvalidData` | Zgłoszenie zakończyło się odrzuceniem danych. |
| `EndEvent_EmailTaken` | Zgłoszenie zakończyło się z powodu zajętego adresu e-mail. |
| `EndEvent_ConfirmationSent` | Proces zakończył się po ukończeniu `Task_SendConfirmation`. |

## Zadania użytkownika

Każda czynność w modelu jest zadaniem użytkownika. Po jego aktywacji instancja czeka na zakończenie zadania. Tester kończący `Task_ValidateData` przekazuje `dataValid`. Przy zakończeniu `Task_CheckEmail` przekazuje `emailAvailable`. Bramka używa tych wartości do wyboru dalszej ścieżki.

`Task_SendConfirmation` jest zadaniem użytkownika. Nazwa wskazuje czynność biznesową, lecz model nie wywołuje serwera pocztowego. Ukończenie zadania nie potwierdza dostarczenia wiadomości.

## Zgodność z wymaganiami

- Model prowadzi do trzech wyników: odrzucenia z powodu danych, odrzucenia z powodu zajętego adresu albo zakończenia ścieżki pozytywnej.
- Proces sprawdza dostępność adresu dopiero po przejściu przez `Gateway_DataValid`.
- `dataValid` zawiera łączny wynik kontroli wymaganych pól i formatu adresu. Model nie wskazuje, która kontrola spowodowała wynik negatywny.
- Tester przekazuje `emailAvailable` do procesu. Model nie odpytuje bazy i nie sprawdza unikalności adresu.
- W modelu nie ma formularza, walidatora, repozytorium kont ani usługi pocztowej. Są to elementy poza zakresem tego projektu.
- Po wejściu do `Task_SendConfirmation` instancja nadal oczekuje na zakończenie zadania. Dopiero wtedy osiąga `EndEvent_ConfirmationSent`.

## Zakres możliwych testów

Można sprawdzić wybór ścieżki po przekazaniu wartości decyzyjnych, kolejność zadań i osiągnięcie odpowiedniego zdarzenia końcowego. Obecny model nie pozwala sprawdzić, czy system sam wykrywa brak nazwiska, błędny format adresu lub duplikat w bazie. Nie obejmuje też wysyłania wiadomości. Takie testy będą wymagały implementacji tych mechanizmów i rozbudowy procesu.
