# Co to jest programowanie funkcyjne?
Programowanie funkcyjne zakłada konstruowanie programów wykorzystując jedynie _pure functions_. Innymi słowy program nie ma _side effects_. Side effects to na przykład:
- modyfikacja zmiennej
- ustawienie pola w obiekcie
- rzucenie wyjątku
- odczyt lub zapis do pliku

Programowanie funkcyjne zakłada, że każdy fragment kodu jest funkcją tzn. zamienia wejście w wyjście i dla danych argumentów zwraca zawsze ten sam wynik, bez side effects.

## Referential transparency
_Referential transparency_ mówi, że każde wyrażenie możemy zastąpić jego wynikiem i nie zmieni to znaczenia programu. Przykładowo, `2 + 3` można zawsze zastąpić przez `5`. Ta zamienność nazywa się _substitution model_.

# Funkcje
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

_Variadic function_ - funkcja, która przyjmuje nieokreśloną ilość argumentów.

```scala
def apply[A](as: A*): List[A]
```

# Functional data structure
_Functional data structure_ jest strukturą danych, która z założenia jest immutable. Przykładowo `List` jest taką strukturą, dodanie elementu tworzy nowy obiekt, zamiast modyfikować poprzedni. Struktury te często są definiowane z pomocą _data constructors_.

```scala
sealed trait Tree[+A]
case class Leaf[A](value: A) extends Tree[A]
case class Branch[A](left: Tree[A], right: Tree[A]) extends Tree[A]
```

Functional data structure można przekazywać pomiędzy wieloma klasami, metodami itp. bez kopiowania, ponieważ jest pewność, że struktura nie ulegnie zmianie (immutability).

## Data sharing
Immutable data structure wykorzystuje mechanizm _data sharing_, który oznacza wspóldzielenie elementów immutable pomiędzy strukturami.

```scala
val list23 = List(2, 3)
val list123 = 1 :: list23 // list123 jest nowym obiektem, ale nie kopiuje list23 tylko go współdzieli
```

Functional data structures są _persistent_ tzn. operacje na strukturze nie modyfikują istniejących już referencji do struktury. Pozwala to na np. bezpieczne operacje współbieżne.

## Algebraic data type
_Algebraic data type_ to typ danych w pełni zdefiniowany przez jeden lub więcej data constructors. Przykładem mogą być `Option (Some, None)` i `Either (Left, Right)`.

# Strict vs non-strict
Jeśli argument jest _strict_ to jego wartość ewaluowana jest od razu. Dla non-strict funkcja może zdecydować, że argumentu nie trzeba ewaluować, optymalizując wywołanie. Przykładem non-strict jest operator `&&` - w wyrażeniu `a && b` `b` będzie ewaluowane tylko wtedy, gdy `a` jest `true`. Argumenty strict i non-strict można też zawrzeć bezpośrednio w kodzie metody.

```scala
def maybeTwice(b: Boolean, i: => Int) = 
    if (b) i+i else 0
```

W powyższym przykładzie `b` jest strict, a `i` non-strict. Koncepcja non-strict pozwala tworzyć takie koncepcje jak np. nieskończone strumienie.

Często w przypadku non-strict wartości warto cache'ować dla poprawienia wydajności. Technika ta nazywa się `memoization`.

```scala
def maybeTwice2(b: Boolean, i: => Int) = {
    lazy val j = i
    if (b) j+j else 0
  }
```

## Separation of concerns
_Separation of concerns_ oznacza rozdział opisu obliczeń od ich wykonywania. To pozwala na zdefiniowanie "większego" wyrażenia niż potrzebujemy.

```scala
val ones: LazyList[Int] = 1 #:: ones // 1, 1, 1, ...
```

# Funkcyjny stan
Programowanie funkcyjne zakłada, że wywoływanie metod na obiekcie nie zmienia jego stanu. Co za tym idzie standardowe rozwiązania takie jak `scala.util.Random` nie są funkcyjne, bo opierają się na wewnętrznym stanie obiektu - każde wywołanie np. `nextInt` zwraca inny wynik. W podejściu funkcyjnym rozwiązane jest to poprzez zwrócenie dwóch elementów - wartości i nowego stanu. Funkcje tego typu nazywa się _state actions_ lub _state transitions_.

```scala
trait Random{
  def nextInt: (Int, Random)
}
```

# Wzorce programowania funkcyjnego

Wzorce w programowaniu funkcyjnym są zdefiniowane w pełni przez ich algebrę. Algebra to operacje, które dany wzorzec wspiera oraz prawa, które spełnia. Wzorce te nazywa się _purely algebraic_. Poniższe definicje są zgodne z [Cats](https://typelevel.org/cats/).

Każdy z wzorców jest jedynie algebrą. Przykładowo na pytanie "czym jest monoid?" można odpowiedzieć jedynie tyle, że jest zbiorem operacji i praw, które go definiują.

## Monoid

```scala
trait Monoid[A] extends Semigroup[A] {
  def empty: A
}
```

### Prawa

Operacja z elementem neutralnym:
```
combine(x, empty) = combine(empty, x) = x
```

_Associativity_:
```
combine(x, combine(y, z)) = combine(combine(x, y), z)
```

### Przykład

```scala
val intAdditionMonoid: Monoid[Int] = new Monoid[Int] {
  def empty: Int = 0
  def combine(x: Int, y: Int): Int = x + y
}
```

## Functor

```scala
trait Functor[F[_]] {
  def map[A, B](fa: F[A])(f: A => B): F[B]
}
```

### Prawa

_Composition_:
```
fa.map(f).map(g) = fa.map(f.andThen(g))
```

_Identity_:
```
fa.map(x => x) = fa
```

### Przykład

```scala
val functorForOption: Functor[Option] = new Functor[Option] {
  def map[A, B](fa: Option[A])(f: A => B): Option[B] = fa match {
    case None    => None
    case Some(a) => Some(f(a))
  }
}
```

## Applicative

```scala
trait Applicative[F[_]] extends Functor[F] {
  def ap[A, B](ff: F[A => B])(fa: F[A]): F[B]

  def pure[A](a: A): F[A]

  override def map[A, B](fa: F[A])(f: A => B): F[B] = ap(pure(f))(fa)
}
```

### Prawa

> Poniższe prawa wykorzystują metodę `product`.
> 
> ```scala
> def product[A, B](fa: F[A], fb: F[B]): F[(A, B)] = ap(map(fb)(b => (a: A) => (a, b))(fa)
> ```
> 
> Zakładają również, że `~` oznacza równość "przybliżoną", np. `(a, (b, c)) ~ ((a, b), c)`, `(a, ()) ~ a`.

Associativity:

```
fa.product(fb).product(fc) ~ fa.product(fb.product(fc))
```

Identity:

```
pure(()).product(fa) ~ fa.product(pure(())) ~ fa
```

### Przykład

```scala
val applicativeForOption: Applicative[Option] = new Applicative[Option] {
  def ap[A, B](ff: Option[A => B])(fa: Option[A]): Option[B] = (ff, fa) match {
    case (Some(f), Some(a)) => Some(f(a))
    case _ => None
  }
  
  def pure[A](a: A): Option[A] = Some(a)
}
```

## Monad

```scala
trait Monad[F[_]] extends Applicative[F] {
  def flatMap[A, B](fa: F[A])(f: A => F[B]): F[B]
}
```

### Prawa

Associativity:
```
x.flatMap(f).flatMap(g) = x.flatMap(a => f(a).flatMap(g))
```

Identity:
```
flatMap(x)(pure) = x
flatMap(pure(y))(f) = f(y)
```

### Przykład 

```scala
val optionMonad = new Monad[Option] {
    def flatMap[A, B](fa: Option[A])(f: A => Option[B]): Option[B] = fa.flatMap(f)

    def pure[A](a: A): Option[A] = Some(a)
}
```

# I/O effects

I/O w programowaniu funkcyjnym realizuje się za pomocą _effects_. Effect to kod, który nie ma side effects, ale opisuje jak taki side effect wykonać.

```scala
sealed trait IO[A] {
  def run: A
}
object ReadLine extends IO[String] { 
  def run: String = readLine
}
case class PrintLine(msg: String) extends IO[Unit] {
  def run: Unit = println(msg)
}
```

W powyższym przykładzie `IO` to effect. `run` to _interpreter_, który wywołuje side effect, w tym przypadku odczyt/zapis do konsoli. Bez wywołania `run` kod z użyciem IO jest w pełni pure.

Zawsze jest możliwe, aby z funkcji impure wydzielić "rdzeń", który jest pure oraz dwie funkcje impure - jedną dostarczającą wejście rdzenia i drugą, która robi coś z wyjściem rdzenia.

# Variance

![](https://i.stack.imgur.com/W879X.png)

## Covariance

Dla klasy `List[+T]`, uczynienie `T` kowariantnym oznacza, że dla dwóch typów `A` i `B`, gdzie `B` jest podtypem `A`, `List[B]` jest podtypem `List[A]`.

### Przykład

```scala
trait Animal {
  def name: String
}
case class Cat(name: String) extends Animal
case class Dog(name: String) extends Animal
```

```scala
def printAnimalNames(animals: List[Animal]): Unit =
  animals.foreach {
    animal => println(animal.name)
  }

val cats: List[Cat] = List(Cat("Whiskers"), Cat("Tom"))
val dogs: List[Dog] = List(Dog("Fido"), Dog("Rex"))

// prints: Whiskers, Tom
printAnimalNames(cats)

// prints: Fido, Rex
printAnimalNames(dogs)
```

Funkcja `printAnimalNames` przyjmująca argument typu `List[Animal]` może przyjąć na wejście `List[Cat]` jak i `List[Dog]`, ponieważ są one podtypami `List[Animal]`. `List` jest w tym momencie typem, który produkuje obiekty (producerem).

## Contravariance

Dla klasy `Printer[-A]`, uczynienie A kontrawariantnym oznacza, że dla dwóch typów `A` i `B`, gdzie `B` jest podtypem `A`, `Printer[B]` jest podtypem `Printer[A]`.

### Przykład

```scala
trait Printer[-A] {
  def print(value: A): Unit
}
object AnimalPrinter extends Printer[Animal] {
  def print(animal: Animal): Unit =
    println("The animal's name is: " + animal.name)
}
object CatPrinter extends Printer[Cat] {
  def print(cat: Cat): Unit =
    println("The cat's name is: " + cat.name)
}
```

```scala
def printMyCat(printer: Printer[Cat], cat: Cat): Unit =
  printer.print(cat)

// prints: The cat's name is: Boots
printMyCat(CatPrinter, Cat("Boots"))

// prints: The animal's name is: Boots
printMyCat(AnimalPrinter, Cat("Boots"))
```

Skoro `Printer[Animal]` wie jak wypisać dowolny `Animal`, na pewno wie też jak wypisać `Cat`. Funkcja `printMyCat` przyjmująca argument typu `Printer[Cat]` może przyjąć na wejście `Printer[Animal]`, ponieważ jest on podtypem `Printer[Cat]`. `Printer` jest w tym momencie typem, który konsumuje obiekty (consumer).

## Invariance

Dla klasy `Container[A]`, uczynienie A inwariantnym oznacza, że `Container[A]` nigdy nie jest nadtypem ani podtypem `Container[B]`, niezależnie od relacji między `A` i `B`.