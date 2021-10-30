# Postać normalna
## 1NF
- każda komórka zawiera pojedynczą wartość
- każdy wiersz jest unikalny

![](https://github.com/AvaPL/Knowledge-base/blob/main/sql_1nf.png)

## 2NF
- spełnia warunki 1NF
- żadna kolumna non-key nie ma partial functional dependencies od jakiegokolwiek candidate key

![](https://github.com/AvaPL/Knowledge-base/blob/main/sql_2nf_01.png)
![](https://github.com/AvaPL/Knowledge-base/blob/main/sql_2nf_02.png)

### Primary key
Primary key to wartość z pojedynczej kolumny identyfikująca unikalny rekord.

### Composite key
_Composite key_ to primary key skomponowany z wielu kolumn.

![](https://github.com/AvaPL/Knowledge-base/blob/main/sql_2nf_composite_key.png)

### Candidate key
Candidate key to minimalny zestaw kolumn jednoznacznie identyfikujący każdy rekord danej tabeli.

### Functional dependency
Functional dependency występuje, gdy kolumny są od siebie zależne. Rodzaje:
- _partial_ - zależność kolumny non-key od części candidate key
- _full_ - zależność kolumny non-key od całego candidate key
- _transitive_ - zależność kolumn non-key między sobą

Transitive functional dependency:

![](https://github.com/AvaPL/Knowledge-base/blob/main/sql_2nf_functional_dependency.png)

## 3NF
- spełnia warunki 2NF
- nie ma transitive functional dependencies

![](https://github.com/AvaPL/Knowledge-base/blob/main/sql_3nf_01.png)
![](https://github.com/AvaPL/Knowledge-base/blob/main/sql_3nf_02.png)
![](https://github.com/AvaPL/Knowledge-base/blob/main/sql_3nf_03.png)

# ACID
**A**tomicity - każda transakcja albo zostanie wykonana w całości, albo w ogóle.

**C**onsistency - transakcja może przenieść bazę danych tylko z jednego prawidłowego stanu do drugiego. Wszelkie dane zapisane w bazie danych muszą być zgodne ze zdefiniowanymi regułami, w tym constraintami, triggerami itp. oraz dowolną ich kombinacją.

**I**solation -  jeśli dwie transakcje wykonują się współbieżnie, to zwykle (w zależności od poziomu izolacji) nie widzą wprowadzanych przez siebie zmian. Typy izolacji:
- _read uncommitted_ – jedna transakcja może odczytywać wiersze, na których działają inne transakcje (najniższy poziom izolacji)
- _read committed_ – transakcja może odczytywać tylko wiersze zapisane
- _repeatable read_ – transakcja nie może czytać ani zapisywać na wierszach odczytywanych lub zapisywanych w innej transakcji
- _serializable_ – wyniki współbieżnie realizowanych zapytań muszą być identyczne z wynikami tych samych zapytań realizowanych szeregowo (pełna izolacja)

**D**urability - system potrafi uruchomić się i udostępnić spójne, nienaruszone i aktualne dane zapisane w ramach zatwierdzonych transakcji, nawet po awarii.