# Założenia paradygmatu obiektowego
- Abstrakcja
- Hermetyzacja
- Polimorfizm
- Dziedziczenie

# SOLID
**S**ingle-responsibility - klasa powinna mieć tylko jedną odpowiedzialność, nigdy nie powinien istnieć więcej niż jeden powód do modyfikacji klasy.

**O**pen–closed - klasy (encje) powinny być otwarte na rozszerzenia i zamknięte na modyfikacje.

**L**iskov substitution - funkcje które używają referencji do klas bazowych, muszą być w stanie używać również obiektów klas dziedziczących po klasach bazowych, bez dokładnej znajomości tych obiektów.

**I**nterface segregation - wiele dedykowanych interfejsów jest lepsze niż jeden ogólny.

**D**ependency inversion - wysokopoziomowe moduły nie powinny zależeć od modułów niskopoziomowych, zależności między nimi powinny wynikać z abstrakcji (dziedziczenia).