# Kwestie wymagające uzgodnienia

Poniższe kwestie nie są rozstrzygnięte w dostępnych wymaganiach i modelu. Mają wpływ na doprecyzowanie kryteriów akceptacji lub zakres przyszłych testów.

1. **Docelowy sposób realizacji procesu:** Czy zadania `Task_ValidateData`, `Task_CheckEmail` i `Task_SendConfirmation` mają być wykonywane ręcznie, czy w docelowym rozwiązaniu powinny odpowiadać im działania automatyczne? Wymagania opisują walidację, sprawdzanie bazy i wysyłkę wiadomości, natomiast obecny BPMN modeluje te czynności jako `User Task`.
2. **Dane wejściowe procesu:** Przez jaki interfejs dane formularza mają trafiać do procesu i które pola mają być zapisane jako zmienne procesu? Obecny model nie zawiera formularza ani mapowania danych profilu.
3. **Normalizacja pól:** Czy przed walidacją system usuwa spacje z początku i końca wprowadzonych wartości?
4. **Porównywanie adresów:** Czy wielkość liter w adresie e-mail ma znaczenie przy sprawdzaniu, czy konto o takim adresie już istnieje?
5. **Akceptowany format adresu:** Jakie reguły składni adresu e-mail mają być uznawane za poprawne?
6. **Ponowienie rejestracji:** Po odrzuceniu danych lub zajętego adresu użytkownik rozpoczyna nową instancję procesu, czy może poprawić dane i kontynuować dotychczasową?
7. **Potwierdzenie e-mail:** Jaki stan oznacza skuteczne wysłanie wiadomości: przyjęcie do kolejki, przyjęcie przez serwer pocztowy czy dostarczenie do skrzynki?
