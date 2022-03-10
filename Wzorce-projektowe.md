# Creational (kreacyjne)

Wzorce kreacyjne dotyczą mechanizmów tworzenia obiektów. Ich ideą jest ukrycie detali implementacyjnych i uproszczenie samego tworzenia.

## Abstract factory

Abstract factory pozwala na tworzenie fabryk powiązanych obiektów **przez dziedziczenie**.

### Przykład

https://github.com/josephguan/scala-design-patterns/tree/master/creational/abstract-factory

```scala
trait CarFactory {
  def createEngine(): Engine
  def createWheel(): Wheel
  def createBrand(): Brand
}

object AudiCarFactory extends CarFactory {
  override def createEngine(): Engine = new V6Engine()
  override def createWheel(): Wheel = new DunlopWheel()
  override def createBrand(): Brand = new AudiBrand
}

object BMWCarFactory extends CarFactory {
  override def createEngine(): Engine = new V8Engine()
  override def createWheel(): Wheel = new MichelinWheel()
  override def createBrand(): Brand = new BMWBrand
}
```

### Alternatywy w Scali

Zamiast wykorzystania hierarchii fabryk można wykorzystać funkcje tworzące dane obiekty.

## Factory method

Factory method to wzorzec, w którym definiowana jest metoda tworząca obiekt. Dopiero klasy dziedziczące są odpowiedzialne za utworzenie obiektu zgodnie z interfejsem.

### Przykład

https://github.com/josephguan/scala-design-patterns/tree/master/creational/factory-method

```scala
trait Chef {
  def makeNoodle(): Noodle

  def cook(): Unit = {
    val noodle = makeNoodle()
    println(s"The noodle is ${noodle.flavor()}. Yummy!")
  }
}

class ThaiChef extends Chef {
  override def makeNoodle(): Noodle = new PadThai()
}

class ItalianChef extends Chef {
  override def makeNoodle(): Noodle = new Spaghetti()
}
```

`Chef#makeNoodle` to factory method, klasy dziedziczące decydują o tym jaki obiekt jest tworzony.

### Alternatywy w Scali

* Przekazywanie funkcji jako argumentu metody zamiast definiowania metody.
* Przekazywanie obiektu jako argumentu konstruktora.

## Lazy initialization

Lazy initialization polega na odroczeniu tworzenia obiektu do momentu wykorzystania. Jest to przydatne, gdy koszt stworzenia obiektu jest duży, a istnieje możliwość, że nie będzie potrzebny. Najprostszym przykładem może być operator `&&` - w wyrażeniu `a && b` b zostanie wywołane tylko wtedy, gdy `a` będzie mieć wartość `true`.

Lazy initialization jest mechanizmem wbudowanym w Scalę, można go spotkać w:
* zmiennych `lazy`
* argumentach by-name np. `def foo(bar: => Int)`
* companion objectach - są one inicjalizowane dopiero po pierwszym odwołaniu

## Singleton

Singleton jest globalnym stanem, który jest dostępny z każdego miejsca. Istnieje tylko jedna instancja danej klasy. W Scali realizowany jest za pomocą companion objectu i wykorzystuje lazy initialization.

## Object pool

Pooling jest wzrocem, który zakłada stworzenie puli obiektów, które są reużywane przez czas życia aplikacji. Zazwyczaj obiekty w puli są kosztowne do stworzenia, przykładem mogą być połączenia do bazy danych.

### Przykład

```scala
var ready: List[RedisClientPoolWorker] = Nil
var active: List[RedisClientPoolWorker] = Nil
```

Najprostszym przykładem puli obiektów może być utrzymywanie list gotowych do wykorzystania obiektów i tych już wykorzystywanych. Przykład ten można rozwinąć przez np. wykorzystanie aktorów z Akka, czyniąc go równocześnie bezpiecznym dla multithreadingu.

## Builder

Ideą wzorca jest budowanie obiektu za pomocą kolejnych wywołań metod na builderze zamiast używania konstruktora. Ze względu na możliwość zdefiniowania parametrów domyślnych w Scali wzorzec ten nie ma zastosowania.

### Przykład

https://github.com/josephguan/scala-design-patterns/tree/master/creational/builder

Przykład zawiera typowo "javową" implementację wzorca.

## Prototype

Wzorzec prototype umożliwia klonowanie istniejących instancji z nieznacznie zmienionymi parametrami. W Scali nie ma większego zastosowania ze względu na automatycznie tworzoną metodę `copy` w przypadku definicji case classy.

### Przykład

https://github.com/josephguan/scala-design-patterns/tree/master/creational/prototype

Przykład zawiera typowo "javową" implementację wzorca.

# Structural (strukturalne)


# Behavioral (behawioralne)


# Functional (funkcyjne)


# Specyficzne dla Scali

