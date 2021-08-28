# Co to jest programowanie funkcyjne?
Programowanie funkcyjne zakłada konstruowanie programów wykorzystując jedynie _pure functions_. Innymi słowy program nie ma _side effects_. Side effects to na przykład:
- modyfikacja zmiennej
- ustawienie pola w obiekcie
- rzucenie wyjątku
- odczyt lub zapis do pliku

Programowanie funkcyjne zakłada, że każdy fragment kodu jest funkcją tzn. zamienia wejście w wyjście i dla danych argumentów zwraca zawsze ten sam wynik, bez side effects.

## Referential transparency
Referential transparency mówi, że każde wyrażenie możemy zastąpić jego wynikiem i nie zmieni to znaczenia programu. Przykładowo, `2 + 3` można zawsze zastąpić przez `5`. Ta zamienność nazywa się _substitution model_.