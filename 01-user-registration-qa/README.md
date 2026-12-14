# Rejestracja użytkownika

Projekt obejmuje analizę wymagań i testowanie przebiegu procesu rejestracji konta. Model ma trzy możliwe zakończenia: odrzucenie danych, odrzucenie zajętego adresu e-mail oraz zakończenie ścieżki pozytywnej po wykonaniu zadania potwierdzenia. Przypadki testowe są już zaprojektowane, ale nie ma jeszcze wyników z wykonania testów manualnych.

## Model procesu

![Model procesu rejestracji użytkownika](process-overview.svg)

Model znajduje się w pliku [`process.bpmn`](process.bpmn). Jego identyfikator to `Process_UserRegistration`. Proces wykorzystuje zadania użytkownika Camunda 8 i dwie bramki wykluczające XOR.

## Pliki projektu

- [`requirements.md`](requirements.md) - opis procesu, wymagania i reguły biznesowe BR-01–BR-07.
- [`process.bpmn`](process.bpmn) - model procesu BPMN 2.0.
- [`process-overview.svg`](process-overview.svg) - graficzny podgląd modelu.
- [`process-analysis.md`](process-analysis.md) - kolejność działań, warunki bramek i ograniczenia procesu.
- [`test-design.md`](test-design.md) - zakres testów, zastosowane techniki, tablice decyzyjne, model stanów, ryzyka i pokrycie wymagań.
- [`test-cases.md`](test-cases.md) - przypadki testowe TC-01–TC-05.
- [`open-questions.md`](open-questions.md) - kwestie wymagające decyzji właściciela produktu.

## Przebieg procesu

Po utworzeniu instancji aktywuje się zadanie `Task_ValidateData`. Przy jego kończeniu tester przekazuje w zmiennej `dataValid` wynik kontroli wymaganych pól i formatu adresu e-mail.

Wartość `true` kieruje instancję do zadania `Task_CheckEmail`. Wynik sprawdzenia dostępności adresu jest przekazywany w zmiennej `emailAvailable` i decyduje o dalszym przebiegu procesu.

Jeśli adres jest dostępny, proces przechodzi do `Task_SendConfirmation`. Jest to zadanie użytkownika. Po jego zakończeniu instancja osiąga zdarzenie końcowe `EndEvent_ConfirmationSent`. Model nie łączy się z serwerem pocztowym i nie sprawdza, czy wiadomość została dostarczona.

## Granice testów

- Brak nazwiska i niepoprawny format adresu e-mail prowadzą w scenariuszach do przekazania wartości `dataValid=false`. Model sam nie sprawdza tych danych.
- Wartość `emailAvailable=false` kieruje proces na ścieżkę zajętego adresu. Model nie odpytuje bazy danych ani nie sprawdza, czy adres jest unikalny.
- Zakończenie zadania `Task_SendConfirmation` zamyka proces, ale nie potwierdza wysłania ani dostarczenia wiadomości e-mail.
