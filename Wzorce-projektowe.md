# Creational (kreacyjne)

Wzorce kreacyjne dotyczą mechanizmów tworzenia obiektów. Ich ideą jest ukrycie detali implementacyjnych i uproszczenie samego tworzenia.

## Abstract factory

Abstract factory pozwala na tworzenie fabryk powiązanych obiektów **przez dziedziczenie**.

### Przykład

https://github.com/josephguan/scala-design-patterns/tree/master/creational/abstract-factory

```scala
trait CarFactory {
  def createEngine: Engine
  def createWheel: Wheel
  def createBrand: Brand
}

object AudiCarFactory extends CarFactory {
  override def createEngine: Engine = new V6Engine()
  override def createWheel: Wheel = new DunlopWheel()
  override def createBrand: Brand = new AudiBrand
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
  def makeNoodle: Noodle // Factory method

  def cook: Unit = {
    val noodle = makeNoodle
    println(s"The noodle is ${noodle.flavor}. Yummy!")
  }
}

class ThaiChef extends Chef {
  override def makeNoodle: Noodle = new PadThai()
}

class ItalianChef extends Chef {
  override def makeNoodle: Noodle = new Spaghetti()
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

Wzorce strukturalne skupiają się na kompozycji obiektów i klas. Pozwalają one na dodawanie nowych funkcjonalności i rozszerzenie struktury obiektów. Mogą wykorzystywać zarówno dziedziczenie, jak i kompozycję.

## Adapter

Adapter jest wrapperem klasy bądź kilku klas. Pozwala na przekształcenie niekompatybilnego interfejsu, na przykład importowanego z zewnętrznej biblioteki, na zdefiniowany przez developera. W Scali może być zrealizowany poprzez niejawną konwersję za pomocą implicitów.

### Przykład

https://github.com/josephguan/scala-design-patterns/tree/master/structural/adapter

```scala
trait Weapon {
  def fire: String
}

class AK47 extends Weapon {
  override def fire: String = 
    "fire with AK47"
}

class Knife {
  def stab: String = 
    "stab with knife"
}

// Adapter
implicit class Knife2WeaponAdapter(knife: Knife) extends Weapon {
  override def fire: String = knife.stab
}
```

Adapter `Knife2WeaponAdapter` sam rozszerza `Weapon` wykorzystując do implementacji interfejsu obiekt `Knife`, który nie jest kompatybilny z interfejsem `Weapon`.

## Decorator

Decorator służy do dodawania dodatkowych funkcjonalności do już istniejących klas bez wykorzystania dziedziczenia. Decoratory można stackować, nakładając efektywnie wiele dodatkowych funkcjonalności do jednej klasy. W Scali może być zrealizowany poprzez stackable traits.

### Przykład

https://github.com/josephguan/scala-design-patterns/tree/master/structural/decorator

```scala
trait Coffee {
  def getCost: Int
  def getDescription: String
}

class SimpleCoffee extends Coffee {
  override def getCost: Int = 10
  override def getDescription: String = "Simple coffee "
}

// Decorator
trait MilkAdded {
  this: Coffee =>

  abstract override def getCost: Int = super.getCost + 5
  abstract override def getDescription: String = super.getDescription + "with milk "
}

// Decorator
trait SugarAdded {
  this: Coffee =>

  abstract override def getCost: Int = super.getCost + 3
  abstract override def getDescription: String = super.getDescription + "with sugar "
}

// Usage
val coffee = new SimpleCoffee with MilkAdded with SugarAdded
```

## Bridge

Bridge jest analogią do adaptera. Różnicą jest to, że bridge jest elementem designu aplikacji, a adapter formą przystosowania kodu legacy bądź z zewnętrznej biblioteki. Pozwala on na niezależny rozwój abstrakcji i jej implementacji. W Scali może być również realizowany przez self-type bądź implicity.

### Przykład

```scala 
// Bridge
abstract class PasswordConverter(hasher: Hasher) {
  def convert(password: String): String
}

class SimplePasswordConverter(hasher: Hasher) extends PasswordConverter(hasher) {
  override def convert(password: String): String = hasher.hash(password)
}

class SaltedPasswordConverter(salt: String, hasher: Hasher) extends PasswordConverter(hasher) {
  override def convert(password: String): String = hasher.hash(s"${salt}:${password}")
}
```

## Composite

Composite oznacza klasę, która składa się z wielu klas tego samego typu. Przykładem są foldery i pliki, które są węzłami systemu plików. Folder może zawierać inne foldery i pliki, czyli jest compositem.

### Przykład

```scala
trait Turn {
  def turn: Unit
}

class TurnRight extends Turn {
  override def turn: Unit = println("turn right")
}

class TurnLeft extends Turn {
  override def turn: Unit = println("turn left")
}

class CompositeTurn(turns: Turn*) extends Turn {
  override def turn: Unit = turns.foreach(_.turn)
}
```

## Facade

Facade ma za zadanie uprościć interfejs skomplikowanego systemu, aby użytkownik nie musiał przejmować się jego złożonością.

### Przykład

```scala
class DataReader extends DataDownloader with DataDecoder with DataDeserializer {
  def readPerson(url: String): Person = {
    val data = download(url)
    val json = decode(data)
    parse[Person](json)
  }
}
```

DataReader ukrywa złożoną implementację obejmującą pobranie, zdekodowanie i sparsowanie danych. Pozwala pobrać obiekt klasy wprost z podanego URL.

## Flyweight

Założeniem flyweight jest współdzielenie obiektów, które są identyczne, aby nie zajmowały dużej ilości pamięci. Ideą przypomina string pooling w JVM.

### Przykład

```scala
object Circle {
  val cache = Map.empty[Color, Circle]

  def apply(color: Color): Circle = cache.getOrElseUpdate(color, new Circle(color))

  def circlesCreated: Int = cache.size
}
```

## Proxy

Proxy ma za zadanie ograniczyć bądź zapewnić bezpieczeństwo użycia danej klasy. Jest wrapperem w pewnym sensie analogicznym do facade.

### Przykład

https://github.com/josephguan/scala-design-patterns/tree/master/structural/proxy

```scala
trait Computer {
  def run(command: String): String
}

// Real
class LinuxComputer extends Computer {
  override def run(command: String): String = s"running '$command' in linux"
}

// Proxy
class SecurityShell(realComputer: Computer) extends Computer {
  override def run(command: String): String =
    if (command == "shutdown") 
      "shutdown is prohibited"
    else
      realComputer.run(command)
}
```

# Behavioral (behawioralne)

Wzorce behawioralne implementują częste wzorce komunikacji pomiędzy obiektami. Zapewniają łatwość interakcji, zachowując przy tym ich niezależność.

## Value object

Value object to obiekt, którego wartości są niezmienne, a obiekty o takich samych wartościach uznaje się za ten sam obiekt. Scala realizuje ten wzorzec poprzez case class.

## Null object

Wzorzec ten pozwala na reprezentację braku wartości, która wymaga obsługi na poziomie kodu i może być sprawdzana podczas kompilacji. W Scali realizowany jest poprzez Option.

## Strategy

Strategy pozwala na zdefiniowanie rodziny algorytmów i wybranie konkretnego podczas runtime'u. W Scali może być zrealizowany poprzez przekazywanie funkcji jako argumentów metody.

### Przykład

```scala
// Strategy interface
trait Parser[T] {
  def parse(file: String): List[T]
}

// Strategy immplementation
class CSVParser extends Parser[Person] {
  override def parse(file: String): List[Person] = ???
}

// Strategy immplementation
class JsonParser extends Parser[Person] {
  override def parse(file: String): List[Person] = ???
}
```

## Command

Command pozwala na zdefiniowanie serii komend do wykonania na danym obiekcie. Komendy mogą być zapisywane w historii bądź nawet cofane/ponawiane. W Scali zamiast dedykowanych obiektów można wykorzystywać funkcje.

### Przykład

```scala
trait RobotCommand {
  def execute(): Unit
}

case class MakeSandwichCommand(robot: Robot) extends RobotCommand {
  override def execute(): Unit = robot.makeSandwich()
}

case class PourJuiceCommand(robot: Robot) extends RobotCommand {
  override def execute(): Unit = robot.pourJuice()
}

case class CleanUpCommand(robot: Robot) extends RobotCommand {
  override def execute(): Unit = robot.cleanUp()
}

class RobotController {
  val history = ListBuffer[RobotCommand]()

  def issueCommand(command: RobotCommand): Unit = {
    command +=: history
    command.execute()
  }

  def showHistory(): Unit = {
    history.foreach(println)
  }
}
```

Jeśli używamy zamiast obiektów funkcji, to historia może wtedy mieć postać:
```scala
val history = ListBuffer[() => Unit]()
```

## Chain of responsibility

Ideą chain of responsibility jest oddelegowanie konkretnych funkcji przekształcania danych do dedykowanych obiektów i spięcie ich w łańcuch przetwarzania. Logika może 
też opierać się o przekazanie odpowiedzialności za przetwarzanie niżej jeśli dany obiekt nie jest w stanie dokonać przekształcenia. W Scali wzorzec ten zamiast dedykowanych obiektów może wykorzystywać partial functions.

### Przykład

https://github.com/josephguan/scala-design-patterns/tree/master/behavioral/chain-of-responsibility

```scala
abstract class RequestHandler(next: RequestHandler) {
  def handleRequest(req: Request): Unit = 
    if (next != null) 
      next.handleRequest(req)
    else 
      println("No one is responsible for this request.")
}

class Developer(next: RequestHandler) extends RequestHandler(next) {
  override def handleRequest(req: Request): Unit = 
    req match {
      case FixBugRequest(desc) =>
        println(s"I am a developer. I can fix this bug: $desc")
        req.markHandled()
      case _ => super.handleRequest(req)
    }
}

class Architect(next: RequestHandler) extends RequestHandler(next) {
  override def handleRequest(req: Request): Unit = 
    req match {
      case FeatureRequest(desc) =>
        println(s"I am an architect. I can implement this feature: $desc")
        req.markHandled()
      case _ => super.handleRequest(req)
    }
}

class CTO(next: RequestHandler) extends RequestHandler(next) {
  override def handleRequest(req: Request): Unit = 
    req match {
      case ProductRequest(desc) =>
        println(s"I am a CTO. I can make this product: $desc")
        req.markHandled()
      case _ => super.handleRequest(req)
    }
}
```

## Interpreter

## Iterator

## Mediator

## Memento

## Observer

## State

## Template method

## Visitor

# Functional (funkcyjne)


# Specyficzne dla Scali

