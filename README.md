# Testowanie procesów biznesowych w Camunda 8

Repozytorium zawiera analizę i wyniki testów manualnych procesu rejestracji użytkownika w Camunda 8.10.13. Dokumentacja obejmuje wymagania, model BPMN 2.0, analizę procesu, projekt testów, przypadki testowe oraz wyniki wykonania.

## Status projektu

| Projekt | Status | Zakres zakończony |
|---|---|---|
| Rejestracja użytkownika | Testy manualne zakończone - 5/5 Pass | Analiza wymagań i BPMN, projekt pięciu przypadków, wykonanie testów oraz weryfikacja przebiegu instancji w Tasklist i Operate. |

## Projekt: rejestracja użytkownika

- [Opis projektu](01-user-registration-qa/README.md)
- [Podgląd procesu](01-user-registration-qa/process-overview.svg)
- [Model BPMN](01-user-registration-qa/process.bpmn)
- [Wymagania i reguły biznesowe](01-user-registration-qa/requirements.md)
- [Analiza procesu](01-user-registration-qa/process-analysis.md)
- [Projekt testów](01-user-registration-qa/test-design.md)
- [Przypadki testowe](01-user-registration-qa/test-cases.md)
- [Wyniki testów](01-user-registration-qa/test-results.md)
- [Kwestie wymagające uzgodnienia](01-user-registration-qa/open-questions.md)

## Zakres weryfikacji

Testy obejmują wybór przepływów na obu bramkach XOR, kolejność zadań, pominięcie drugiej bramki po negatywnym wyniku pierwszej kontroli oraz osiągnięcie oczekiwanych zdarzeń końcowych.

Model zawiera pięć zadań typu `User Task`. Wartości `dataValid` i `emailAvailable` są przekazywane przy kończeniu odpowiednich zadań, a Camunda wykorzystuje je do wyboru przepływu. Model nie zawiera formularzy, automatycznego walidatora, dostępu do bazy kont ani integracji pocztowej. Wyniki dotyczą routingu procesu, nie działania tych mechanizmów.
