# Creational (kreacyjne)

Wzorce kreacyjne dotyczą mechanizmów tworzenia obiektów. Ich ideą jest ukrycie detali implementacyjnych i uproszczenie samego tworzenia.

## Abstract factory

Abstract factory pozwala na tworzenie fabryk powiązanych obiektów **przez dziedziczenie**.

### Do czego jest przydatny?

Wzorzec ten jest przydatny, gdy chcemy wyeksponować obiekt pozwalający na tworzenie rodziny powiązanych obiektów. 

### Alternatywy w Scali

Zamiast wykorzystania hierarchii fabryk można wykorzystać funkcje tworzące dane obiekty.

### Przykład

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

https://github.com/josephguan/scala-design-patterns/tree/master/creational/abstract-factory

## Factory method

## Lazy initialization

## Singleton

## Object pool

## Builder

## Prototype

# Structural (strukturalne)


# Behavioral (behawioralne)


# Functional (funkcyjne)


# Specyficzne dla Scali

