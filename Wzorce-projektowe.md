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

## Iterator

Iterator pozwala na sekwencyjne przechodzenie po elementach kolekcji bez eksponowania sposobu wewnętrznej reprezentacji danej kolekcji. Składa się zazwyczaj z metod `hasNext()` oraz `next()`.

## Mediator

Mediator jest wzorcem, który ma za zadanie enkapsulacji interakcji obiektów między sobą i redukcję ich zależności. Definiuje on obiekt mediatora, przez który obiekty mogą się komunikować.

### Przykład

https://www.baeldung.com/java-mediator-pattern

```java
public class Mediator {
    private Button button;
    private Fan fan;
    private PowerSupplier powerSupplier;

    public void press() {
        if (fan.isOn()) {
            fan.turnOff();
        } else {
            fan.turnOn();
        }
    }

    public void start() {
        powerSupplier.turnOn();
    }

    public void stop() {
        powerSupplier.turnOff();
    }
}

public class Button {
    private Mediator mediator;

    public void press() {
        mediator.press();
    }
}

public class Fan {
    private Mediator mediator;
    private boolean isOn = false;

    public void turnOn() {
        mediator.start();
        isOn = true;
    }

    public void turnOff() {
        isOn = false;
        mediator.stop();
    }
}
```

W przykładzie Button kontrolujący Fan nie komunikuje się z nim bezpośrednio, a robi to przez obiekt mediatora.

## Memento

Memento jest wzorcem, który pomaga zachować historię zmian obiektu i wycofywać zmiany. Składa się z elementów nazywanych:
* Originator - obiekt, którego stan chcemy zachowywać
* Caretaker - obiekt, który wywołuje zmiany na obiekcie Originator i używa Memento jeśli potrzeba wycofania zmian
* Memento - obiekt, który zachowuje historię stanów obiektu Originator

### Przykład

```scala
trait Memento[T] {
  protected val state: T

  def getState(): T = state
}

trait Caretaker[T] {
  val states: mutable.Stack[Memento[T]] = mutable.Stack[Memento[T]]()
}

trait Originator[T] {
  def createMemento: Memento[T]

  def restore(memento: Memento[T])
}
```

Często Originator ma swoją własną reprezentację Memento, która nie jest wystawiana na zewnątrz, na przykład:

```scala
class TextEditor extends Originator[String] {

  /* ... */

  private class TextEditorMemento(val state: String) extends Memento[String]
}
```

## Observer

Observer zakłada istnienie obiektu (subject/observable), który może powiadomić inne obiekty (observery) o zmianie swojego stanu. Jest to element MVC, w którym view jest observerem zmian stanu w aplikacji.

### Przykład

```scala
trait Observer[T] {
  def handleUpdate(subject: T)
}

trait Observable[T] {
  this: T =>

  private val observers = ListBuffer[Observer[T]]()

  def addObserver(observer: Observer[T]): Unit = 
    observers += observer

  def notifyObservers(): Unit = 
    observers.foreach(_.handleUpdate(this))
}

case class User(name: String) extends Observer[Post] {
  override def handleUpdate(subject: Post): Unit = 
    System.out.println(s"Hey, I'm ${name}. The post got some new comments: ${subject.comments}")
}

case class Post(user: User, text: String) extends Observable[Post] {
  val comments = ListBuffer[Comment]()

  def addComment(comment: Comment): Unit = {
    comments += comment
    notifyObservers()
  }
}
```

## State

State jest w pewnym sensie analogiczny do strategy. Różnicą jest to, że w strategy określamy jakiego algorytmu używamy, a w state jaką akcję wykonujemy, w zależności od stanu obiektu.

### Przykład

https://github.com/josephguan/scala-design-patterns/tree/master/behavioral/state

```scala
trait KeyboardState {
  def write(word: String): Unit
}

class UpperCaseState extends KeyboardState {
  override def write(word: String): Unit = 
    println(word.toUpperCase)
}

class LowerCaseState extends KeyboardState {
  override def write(word: String): Unit = 
    println(word.toLowerCase)
}

class Keyboard {
  var state: KeyboardState = new LowerCaseState()

  def write(word: String): Unit = 
    state.write(word)

  def pressCapsLock(): Unit = state match {
    case lower: LowerCaseState => state = new UpperCaseState
    case upper: UpperCaseState => state = new LowerCaseState
  }
}
```

## Template method

Template zakłada zdefiniowanie abstrakcyjnego algorytmu, który opiera się o metody implementowane w klasach pochodnych.

### Przykład

https://github.com/josephguan/scala-design-patterns/tree/master/behavioral/template-method

```scala
abstract class Customer {

  def eat(): Unit = 
    println(s"I am eating $order.")

  protected def order: String // Template method
}

class Vegan extends Customer {
  override protected def order: String = "vegetable"
}

class MeatLover extends Customer {
  override protected def order: String = "steak"
}
```

## Visitor

Visitor pozwala na dodanie nowych operacji do istniejącego obiektu. Każdy obiekt, który można "odwiedzić" posiada odpowiednią metodę. W Scali często nie ma on zastosowania, ponieważ logikę można oprzeć o pattern matching.

### Przykład

```scala
abstract class Element(val text: String) {
  def accept(visitor: Visitor)
}

class Title(text: String) extends Element(text) {
  override def accept(visitor: Visitor): Unit = 
    visitor.visit(this)
}

class Text(text: String) extends Element(text) {
  override def accept(visitor: Visitor): Unit = 
    visitor.visit(this)
}
```

Klasycznie:
```scala
trait Visitor {
  def visit(title: Title)
  def visit(text: Text)
}

class HtmlExporterVisitor extends Visitor {
  val lineSeparator= System.getProperty("line.separator")
  val builder = new StringBuilder

  def getHtml: String = builder.toString

  override def visit(title: Title): Unit = 
    builder.append(s"<h1>${title.text}</h1>").append(lineSeparator)

  override def visit(text: Text): Unit = 
    builder.append(s"<p>${text.text}</p>").append(lineSeparator)
}
```

Z użyciem pattern matchingu:
```scala
trait Visitor {
  def visit(element: Element)
}

class HtmlExporterVisitor extends Visitor {
  val line = System.getProperty("line.separator")
  val builder = new StringBuilder

  def getHtml: String = builder.toString

  override def visit(element: Element): Unit = {
    element match {
      case Title(text) =>
        builder.append(s"<h1>${text}</h1>").append(line)
      case Text(text) =>
        builder.append(s"<p>${text}</p>").append(line)
    }
  }
}
```

# Functional (funkcyjne)

Opisane w: https://github.com/AvaPL/Knowledge-base/wiki/Programowanie-funkcyjne#wzorce-programowania-funkcyjnego

# Specyficzne dla Scali

## Lens

Lens pozwala na "zajrzenie" w zagnieżdżone pola obiektu i wykonanie jego kopii zmodyfikowanej jedynie o te pola. Przykładem implementacji jest ta z [Monocle](https://www.optics.dev/Monocle/docs/optics/lens) lub [Quicklens](https://github.com/softwaremill/quicklens).

### Przykład

```scala
import com.softwaremill.quicklens._

case class Street(name: String)
case class Address(street: Street)
case class Person(address: Address, age: Int)

val person = Person(Address(Street("1 Functional Rd.")), 35)

val person2 = person.modify(_.address.street.name).using(_.toUpperCase)
```

## Cake

Cake jest wzorcem, który umożliwia implementację dependency injection. Przykładowa implementacja może zawierać komponenty (klasy do wstrzyknięcia) i rejestry (zestawy klas), które następnie można wykorzystać w klasie wymagającej danych komponentów. Dependency injection pozwala też na proste mockowanie za pomocą cake - można utworzyć rejestr z mockami.

### Przykład

https://github.com/josephguan/scala-design-patterns/tree/master/creational/cake

```scala
// Components

trait EngineComponent {

  val engine: Engine

  trait Engine {
    def start(): Unit
  }

  class V6Engine extends Engine {
    override def start(): Unit = println("Vroom Vroom Vroom... V6 Engine started.")
  }

  class V8Engine extends Engine {
    override def start(): Unit = println("Vroom Vroom Vroom... V8 Engine started.")
  }
}

trait WheelComponent {

  val wheel: Wheel

  trait Wheel {
    def rotate(): Unit
  }

  class MichelinWheel extends Wheel {
    override def rotate(): Unit = println("Michelin wheel rotated.")
  }

  class DunlopWheel extends Wheel {
    override def rotate(): Unit = println("Dunlop wheel rotated.")
  }
}

trait BrandComponent {

  val brand: Brand

  trait Brand {
    def light(): Unit
  }

  class AudiBrand extends Brand {
    override def light(): Unit = println("I am Audi.")
  }

  class BMWBrand extends Brand {
    override def light(): Unit = println("I am BMW.")
  }
}

// Registries 

trait AudiCarComponentRegistry extends EngineComponent with WheelComponent with BrandComponent {
  override val engine: Engine = new V6Engine()
  override val wheel: Wheel = new DunlopWheel()
  override val brand: Brand = new AudiBrand()
}

trait BMWCarComponentRegistry extends EngineComponent with WheelComponent with BrandComponent {
  override val engine: Engine = new V8Engine()
  override val wheel: Wheel = new MichelinWheel()
  override val brand: Brand = new BMWBrand()
}

// Class that requires injection
abstract class Car {
  this: EngineComponent with WheelComponent with BrandComponent =>

  def drive(): Unit = {
    brand.light()
    engine.start()
    wheel.rotate()
  }
}

// Usage
val audi = new Car with AudiCarComponentRegistry
audi.drive()

val bmw = new Car with BMWCarComponentRegistry
bmw.drive()
```

## Pimp my library

Pimp my library jest wzorcem, który jest obejściem braku mechanizmu extension method w Scali 2. Opiera się o niejawną konwersję, na inny obiekt będący wrapperem i dodającym brakującą funkcjonalność.

### Przykład

```scala
  implicit class StringExtensions(val s: String) extends AnyVal {
    def removeDigits: String = s.replaceAll("\\d", "")
  }
```

## Stackable traits

Pokazany przy [Decorator](#decorator).

## Type class

Type class jest wzorcem wywodzącym się z Haskella, gdzie jest standardowym sposobem implementacji polimorfizmu. Jest to tzw. ad-hoc polymorphism. W tym rodzaju polimorfizmu możemy dodać funkcjonalność do klas, do których kodu źródłowego nie mamy dostępu. Najlepszy opis type class znajduje się tutaj: https://medium.com/virtuslab/typeclasses-scala-be35c0ef0ee9

### Przykład

```scala
trait Show[A] {
  def show(a: A): String
}

object Show {

  def apply[A: Show]: Show[A] = implicitly[Show[A]]

  object ops {
    def show[A: Show](a: A) = Show[A].show(a)

    implicit class ShowOps[A: Show](a: A) {
      def show = Show[A].show(a)
    }
  }

  implicit val intShow: Show[Int] =
    int => s"int $int"

  implicit val stringShow: Show[String] =
    str => s"string $str"
}
```

## Lazy evaluation

Opisany w [Lazy initialization](#Lazy-initialization)

## Partial functions

Partial function to funkcja zdefiniowana dla pewnej dziedziny argumentów. Nie działa ona dla argumentów spoza dziedziny. Przykładem może być pierwiastek kwadratowy.

### Przykład

```scala
val squareRoot: PartialFunction[Int, Double] = {
  case a if a >= 0 => Math.sqrt(a)
}
```

## Implicit injection

Implicit injection to niejawne przekazywanie parametrów. Przykład jego użycia przedstawiony jest w [Type class](#Type-class).

## Duck typing

Duck typing jest wzorcem, który pozwala na użycie obiektów niepołączonych hierarchią jako zamiennych. Ideą jest "skoro wygląda jak kaczka i kwacze jak kaczka, to musi być to kaczka". Wzorzec ten jest częstszy w językach dynamicznych, w Scali jest raczej nieczytelny i niezalecany.

### Przykład

```scala
def printSentenceParts(
  sentence: String,
  parser: { // Duck typing argument
    def parse(sentence: String): Array[String]
  }
) = 
  parser.parse(sentence).foreach(println)
```

Argument metody nie określa w jaki sposób parsowane jest zdanie. Może przykładowo ono być zamienione na ciąg znaków jak i wyrazów.

## Memoization

Memoization to wzorzec, który pozwala na zapamiętanie poprzednio obliczonych przez program wartości. Tym sposobem nie muszą być one obliczane ponownie, oszczędzając tym sposobem cykle CPU. Najlepszym memoizingu przykładem są nieskończone strumienie, które zapamiętują cały ciąg wartości.

### Przykład

```scala
lazy val primes: LazyList[Int] = 2 #:: LazyList.from(3, 2).filter(isPrime)

def isPrime(value: Int) =
  primes
    .takeWhile(prime => prime * prime <= value)
    .forall(prime => value % prime != 0)
```

Powyższy kod oblicza liczby pierwsze, zapamiętując każdą poprzednio obliczoną. Dzięki temu może też wykorzystać wcześniej obliczone wartości do skrócenia dalszych obliczeń.