# Rejestracja użytkownika

## Przedmiot testów

Przedmiotem testów jest proces `Process_UserRegistration` wdrożony w Camunda 8.10.13. Model zawiera pięć zadań typu `User Task`, dwie bramki XOR i trzy zdarzenia końcowe.

## Zakres weryfikacji

Wykonano pięć przypadków testowych TC-01–TC-05. Sprawdzono obie gałęzie każdej bramki, kolejność zadań, pominięcie drugiej bramki po negatywnym wyniku pierwszej kontroli oraz osiągnięcie oczekiwanych zdarzeń końcowych. Przebieg instancji zweryfikowano w Tasklist i Operate.

**Wynik:** 5/5 przypadków zakończonych wynikiem Pass. Szczegóły znajdują się w [`test-results.md`](test-results.md).

## Ograniczenia modelu

`dataValid` i `emailAvailable` są przekazywane przez osobę kończącą odpowiednie zadania użytkownika. BPMN nie zawiera formularza startowego ani formularzy zadań, automatycznej walidacji danych, odczytu bazy kont ani usługi pocztowej. Testy potwierdzają zatem wybór ścieżek procesu po otrzymaniu tych wartości. Nie potwierdzają działania walidatora, wykrywania duplikatów ani wysyłki wiadomości.

## Artefakty projektu

- [`process.bpmn`](process.bpmn) - model procesu.
- [`process-overview.svg`](process-overview.svg) - podgląd przebiegu procesu.
- [`requirements.md`](requirements.md) - wymagania i reguły biznesowe.
- [`process-analysis.md`](process-analysis.md) - analiza przebiegu, warunków bramek i rozbieżności względem wymagań.
- [`test-design.md`](test-design.md) - zakres, model decyzji, ryzyka i pokrycie wymagań.
- [`test-cases.md`](test-cases.md) - przypadki TC-01–TC-05.
- [`test-results.md`](test-results.md) - wyniki wykonania.
- [`open-questions.md`](open-questions.md) - kwestie nierozstrzygnięte w dostępnych wymaganiach i modelu.
