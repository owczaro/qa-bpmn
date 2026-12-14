# Projekt testów procesu rejestracji użytkownika

## Cel testów

Testy sprawdzają reakcję instancji na przekazane wyniki kontroli danych i dostępności adresu e-mail. Obejmują wybór ścieżek na bramkach XOR, kolejność zadań i osiągane zdarzenia końcowe.

## Podstawa projektu

- `requirements.md` - opis procesu i reguły biznesowe BR-01–BR-07.
- `process.bpmn` - elementy procesu i warunki bramek.
- `process-analysis.md` - ścieżki procesu, zdarzenia końcowe i ograniczenia modelu.
- `open-questions.md` - kwestie, których nie rozstrzygają wymagania.

## Zakres

Testy obejmują:

- utworzenie instancji procesu;
- zakończenie `Task_ValidateData` i wybór ścieżki przez `Gateway_DataValid`;
- uruchomienie `Task_CheckEmail` po pozytywnym wyniku kontroli danych;
- zakończenie `Task_CheckEmail` i wybór ścieżki przez `Gateway_EmailAvailable`;
- zakończenie zadań przekazujących użytkownikowi wynik kontroli;
- osiągnięcie jednego z trzech zdarzeń końcowych;
- kolejność elementów widoczną w historii instancji.

Poza zakresem są: walidacja pól formularza, sprawdzanie formatu adresu e-mail, odczyt bazy danych i kontrola unikalności adresu, wysyłka wiadomości, ocena siły hasła, testy interfejsu, bezpieczeństwa i wydajności. Model nie zawiera tych mechanizmów.

## Techniki projektowania testów

### Klasy równoważności

W tym projekcie klasy równoważności dotyczą wyników decyzji przekazywanych do procesu przez testera. Nie dzielą danych formularza na poprawne i niepoprawne, ponieważ BPMN nie sprawdza wartości pól.

| Zmienna | Wartość | Zachowanie procesu |
|---|---|---|
| `dataValid` | `true` | Przejście do `Task_CheckEmail`. |
| `dataValid` | `false` | Przejście do `Task_ShowDataErrors`. |
| `emailAvailable` | `true` | Po pozytywnej kontroli danych przejście do `Task_SendConfirmation`. |
| `emailAvailable` | `false` | Po pozytywnej kontroli danych przejście do `Task_ShowEmailTaken`. |

W TC-02 i TC-03 użyto odpowiednio danych z brakującym nazwiskiem i adresem `test`. W obu przypadkach tester przekazuje `dataValid=false` przy kończeniu zadania. Proces nie wyznacza tej wartości na podstawie wprowadzonych danych.

### Analiza wartości brzegowych

Model nie zawiera wymagań liczbowych ani przedziałów, dla których można wyznaczyć wartości tuż poniżej, na granicy i tuż powyżej progu. Zmienne `dataValid` i `emailAvailable` są typu logicznego, więc ich oba możliwe wyniki uwzględniają tablice decyzyjne. W wymaganiach nie określono limitów długości pól ani dodatkowych reguł formatu, dlatego nie są one częścią tych testów.

### Tablice decyzyjne

#### `Gateway_DataValid`

| Reguła | `dataValid` | Oczekiwana ścieżka |
|---|---|---|
| D1 | `true` | `Task_CheckEmail` |
| D2 | Warunek `dataValid = true` nie jest spełniony | `Task_ShowDataErrors` → `EndEvent_InvalidData` |

#### `Gateway_EmailAvailable`

Do tej bramki instancja dociera po przejściu przez `Gateway_DataValid` z wynikiem `true`.

| Reguła | `emailAvailable` | Oczekiwana ścieżka |
|---|---|---|
| E1 | `true` | `Task_SendConfirmation` → `EndEvent_ConfirmationSent` |
| E2 | Warunek `emailAvailable = true` nie jest spełniony | `Task_ShowEmailTaken` → `EndEvent_EmailTaken` |

#### Łączna tabela decyzji

| Reguła | `dataValid` | `emailAvailable` | Oczekiwane zakończenie |
|---|---|---|---|
| P1 | `true` | `true` | `EndEvent_ConfirmationSent` |
| P2 | `true` | `false` | `EndEvent_EmailTaken` |
| P3 | `false` | Nie jest oceniane | `EndEvent_InvalidData` |

W przypadku P3 proces kończy ścieżkę na pierwszej bramce. Instancja nie dociera do `Gateway_EmailAvailable`, więc wartość `emailAvailable` nie ma wpływu na wynik. Ten wariant sprawdza TC-05.

### Testowanie przejść między stanami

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

### Analiza ryzyka

| Ryzyko | Możliwy skutek | Priorytet | Przypadki |
|---|---|---|---|
| Proces przechodzi do kontroli e-maila mimo negatywnego wyniku kontroli danych | Zadania są wykonywane w niewłaściwej kolejności | Wysoki | TC-02, TC-03, TC-05 |
| Zajęty adres prowadzi do ścieżki pozytywnej | Proces zwraca błędny wynik | Wysoki | TC-04 |
| Dostępny adres nie prowadzi do zadania potwierdzenia | Poprawna ścieżka nie jest kontynuowana | Wysoki | TC-01 |
| Zadanie przekazujące wynik kontroli nie prowadzi do właściwego zdarzenia końcowego | Instancja kończy się w niewłaściwym stanie | Średni | TC-02, TC-03, TC-04 |
| Zakończenie `Task_SendConfirmation` zostaje uznane za dowód wysłania wiadomości | Raport przypisuje modelowi działanie, którego ten nie wykonuje | Wysoki | TC-01 |

### Testowanie eksploracyjne

**Cel sesji:** sprawdzić, czy instancja zachowuje właściwą kolejność zadań, wybiera odpowiednie przepływy i kończy się zgodnie z przekazanymi wartościami zmiennych.

**Zakres:** dwie bramki XOR, pięć zadań użytkownika, trzy zdarzenia końcowe i historia instancji w Operate.

**Proponowany czas:** 20 minut po wykonaniu TC-01, TC-04 i TC-05.

**Obszary do sprawdzenia:**

- kolejność aktywacji i kończenia zadań;
- brak aktywacji `Task_CheckEmail` po przekazaniu `dataValid=false`;
- brak aktywacji `Task_SendConfirmation` po przekazaniu `emailAvailable=false`;
- stan instancji przed zakończeniem i po zakończeniu każdego zadania użytkownika;
- wartości zmiennych widoczne w historii instancji;
- zachowanie po pominięciu zmiennej wejściowej lub przekazaniu wartości, która nie spełnia warunku bramki. W takim przypadku zapisz wynik obserwacji, zamiast zakładać z góry, jak proces powinien zareagować.

**Zapis sesji:** przy każdej obserwacji zanotuj użyte dane, identyfikator elementu BPMN, stan instancji i ewentualną różnicę względem oczekiwanego przebiegu. Nie zgłaszaj uproszczenia modelu jako defektu, jeśli wymagania nie określają zachowania, którego brakuje.

**Warunek zakończenia:** wszystkie trzy ścieżki końcowe zostały sprawdzone, a dodatkowe obserwacje mają opisany kontekst i wpływ na dalsze testy.

## Pokrycie reguł biznesowych

Tabela pokazuje, które reguły można sprawdzić w obecnym modelu. Ponieważ wartości `dataValid` i `emailAvailable` są przekazywane ręcznie, testy nie potwierdzają działania mechanizmów, które powinny je wyznaczać.

| Reguła | Status w obecnym modelu | Przypadki | Zakres i ograniczenie |
|---|---|---|---|
| BR-01 | Nieobjęta | TC-02, TC-05 - dane z brakującym nazwiskiem | Wartość `dataValid=false` jest ustawiana ręcznie. Model nie sprawdza wymaganych pól. |
| BR-02 | Nieobjęta | TC-03 - adres `test` | Model nie sprawdza formatu adresu. Tester przekazuje `dataValid=false`. |
| BR-03 | Częściowo objęta - routing | TC-01, TC-02, TC-03, TC-05 | Testowany jest wybór ścieżki na podstawie ręcznie przekazanego `dataValid`, a nie walidacja pól. |
| BR-04 | Nieobjęta | TC-04 - zajęty adres jako dane wejściowe | `emailAvailable=false` przekazuje tester. Model nie odpytuje bazy i nie wykrywa duplikatu. |
| BR-05 | Częściowo objęta - routing | TC-04 | Testowane jest przejście do ścieżki zajętego adresu po przekazaniu `emailAvailable=false`. Samo wykrywanie zajętego adresu pozostaje poza zakresem. |
| BR-06 | Nieobjęta funkcjonalnie | TC-01 | Testowane jest zakończenie `Task_SendConfirmation` i procesu. Model nie wysyła wiadomości ani nie potwierdza jej dostarczenia. |
| BR-07 | Objęta na poziomie przebiegu procesu | TC-01, TC-02, TC-03, TC-04, TC-05 | Testowane są przejścia między ścieżkami i odpowiednie zdarzenia końcowe po przekazaniu wyników kontroli. |

## Kryteria zakończenia

Pierwsze wykonanie manualne obejmuje TC-01, TC-04 i TC-05. Reprezentują one wszystkie trzy możliwe zakończenia procesu. TC-02 i TC-03 pozostają zaprojektowane ze statusem `Not run`. Oba przypadki prowadzą do tej samej ścieżki `dataValid=false`, a obecny model nie wykonuje walidacji, która pozwoliłaby sprawdzić różnicę między przyczynami odrzucenia. Wróć do nich po dodaniu rzeczywistego mechanizmu walidacji.

Dla każdego wykonanego przypadku zapisz datę, wersję środowiska, status i dowód z historii instancji w Operate. Różnice względem oczekiwanego przebiegu opisz jako defekty lub ograniczenia modelu. Dokumentacja przypadków przedstawia plan testów; wyniki zostaną uzupełnione po ich wykonaniu.
