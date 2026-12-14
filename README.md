# Testowanie procesów biznesowych: BPMN i Camunda 8

To repozytorium dokumentuje praktyczne testowanie procesu rejestracji użytkownika. Projekt obejmuje analizę wymagań, model BPMN 2.0, projektowanie przypadków testowych oraz przygotowanie do wykonania ich w Camunda 8. Kolejne etapy rozszerzą ten sam proces o testy REST API w Postmanie i automatyzację Camunda Process Test/JUnit.

## Status projektu

| Projekt | Status | Zrobione | Przygotowane do QA | W trakcie |
|---|---|---|---|---|
| Rejestracja użytkownika | Gotowe do pierwszego wykonania | Model BPMN 2.0, wymagania BR-01–BR-07, analiza procesu, projekt technik testowych oraz pięć szczegółowych przypadków TC-01–TC-05. | Ścieżki, warunki bramek i oczekiwane zakończenia są opisane. Model i przypadki są przygotowane do wykonania w Camunda 8. | Pierwsze uruchomienie lokalnego środowiska oraz ręczne wykonanie TC-01, TC-04 i TC-05. Rejestr wyników powstanie po wykonaniu testów. |

## Projekt: rejestracja użytkownika

- [Opis projektu](01-user-registration-qa/README.md)
- [Podgląd procesu](01-user-registration-qa/process-overview.svg)
- [Model BPMN](01-user-registration-qa/process.bpmn)
- [Wymagania i reguły biznesowe](01-user-registration-qa/requirements.md)
- [Analiza procesu](01-user-registration-qa/process-analysis.md)
- [Projekt testów](01-user-registration-qa/test-design.md)
- [Przypadki testowe](01-user-registration-qa/test-cases.md)
- [Pytania do właściciela produktu](01-user-registration-qa/open-questions.md)

## Zakres modelu

Model zawiera dwie bramki XOR i trzy zdarzenia końcowe. Bramki korzystają ze zmiennych `dataValid` i `emailAvailable`, przekazywanych podczas kończenia odpowiednich zadań użytkownika. Model nie zawiera formularza, kodu walidującego pola, bazy kont ani usługi pocztowej. Przypadki sprawdzają więc wybór ścieżek i zakończenie instancji na podstawie przekazanych wyników kontroli; nie potwierdzają działania walidatora, sprawdzania unikalności adresu ani wysłania wiadomości.

Testy manualne nie zostały jeszcze wykonane. Wyniki zostaną dodane po uruchomieniu przypadków w działającym środowisku Camunda 8 i sprawdzeniu historii instancji w Operate.
