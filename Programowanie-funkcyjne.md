# Co to jest programowanie funkcyjne?
Programowanie funkcyjne zakłada konstruowanie programów wykorzystując jedynie _pure functions_. Innymi słowy program nie ma _side effects_. Side effects to na przykład:
- modyfikacja zmiennej
- ustawienie pola w obiekcie
- rzucenie wyjątku
- odczyt lub zapis do pliku

Programowanie funkcyjne zakłada, że każdy fragment kodu jest funkcją tzn. zamienia wejście w wyjście i dla danych argumentów zwraca zawsze ten sam wynik, bez side effects.

## Referential transparency
_Referential transparency_ mówi, że każde wyrażenie możemy zastąpić jego wynikiem i nie zmieni to znaczenia programu. Przykładowo, `2 + 3` można zawsze zastąpić przez `5`. Ta zamienność nazywa się _substitution model_.

## Funkcje
_Higher-order functions_ - funkcje, które przyjmują/zwracają inne funkcje.

_Monomorphic functions_ - funkcje, które operują tylko na jednym typie danych np. List[String].

_Polymorphic functions_ - funkcje, które operują na wielu typach danych np. List[T]. Nazywa się je również _generic functions_.

_Partial application_ - zaaplikowanie tylko części argumentów funkcji. Najczęściej spotykane przy funkcjach curried.

```scala
def wrap(prefix: String, html: String, suffix: String) = {
    prefix + html + suffix
}

val wrapWithDiv = wrap("<div>", _: String, "</div>") // Partial application
```

_Function composition_ - rezultat jednej funkcji jest aplikowany do drugiej funkcji.

```scala
def compose[A,B,C](f: A => B, g: B => C): A => C = 
    f.andThen(g)
```