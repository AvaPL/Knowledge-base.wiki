# Co to NoSQL?

NoSQL jest zbiorczym terminem dla baz danych wykraczających poza standardowy model relacyjny. Mimo nazwy NoSQL często mają swoje "structural query language". Najważniejszymi elementami, które wyróżnia bazy NoSQL są:
* niewykorzystywanie modelu relacyjnego
* przystosowanie do działania na klastrach
* schemaless - choć i tak schema pojawia się w pewnej formie w samym kodzie
* ukierunkowanie na polyglot persistence

# Modelowanie

## Agregaty

_Agregat_ jest kolekcją powiązanych obiektów, które chcemy traktować jako jedność. Jest to jednostka, którą posługujemy się podczas manipulowania danymi i w celu zachowania spójności danych. Zazwyczaj chcemy żeby operacje aktualizacji agregatów były atomic, wyznaczają one zatem granice transakcyjości.

### Modelowanie relacyjne vs agregaty

Przykład pokazuje model Customer i Order w modelu relacyjnym (w postaci tabel SQL) i w modelu nierelacyjnym (w postaci agregatu JSON).

**SQL**

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_agregaty_model_sql.jpg)

**NoSQL**

Customer:
```json
{
  "id": 1,
  "name": "Martin",
  "billingAddress": [
    {
      "city": "Chicago"
    }
  ]
}
```

Order:
```json
{
  "id": 99,
  "customerId": 1,
  "orderItems": [
    {
      "productId": 27,
      "price": 32.45,
      "productName": "NoSQL Distilled"
    }
  ],
  "shippingAddress": [
    {
      "city": "Chicago"
    }
  ],
  "orderPayment": [
    {
      "ccinfo": "1000-1000-1000-1000",
      "txnId": "abelif879rft",
      "billingAddress": {
        "city": "Chicago"
      }
    }
  ]
}
```

## Materialized views

_Materialized views_ są analogią do widoków z baz SQL. Często potrzeba mieć taką postać danych, która nie współgra dobrze z przyjętym modelem agregatów. Materialized views to cache odpowiednio przekształconych agregatów połączonych relacjami. W ogólności powinny one służyć tylko do odczytu i z założenia mogą być do pewnego stopnia nieaktualne. W NoSQL do ich tworzenia zazwyczaj wykorzystuje się podejście map-reduce.

# Sharding i replikacja

Głównym celem baz NoSQL jest uruchamianie na klastrach. Klastry mogą zapewnić możliwość operacji na większej ilości danych czy lepszą ich dostępność. Sharding i replikacja są mechanizmami, które ułatwiają dystrybucję danych pomiędzy wieloma maszynami.

## Sharding

_Sharding_ polega na rozłożeniu danych na części i umieszczanie ich na różnych serwerach. Każdy z serwerów osobno obsługuje odczyty i zapisy, optymalną sytuacją jest gdy zapytania do serwerów rozkładają się po równo. Zastosowanie samego shardingu nie poprawia odporności na awarie w znacznym stopniu, w przypadku błędu część danych staje się niedostępna.

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_sharding.jpg)

## Replikacja

_Replikacja_ polega na kopiowaniu danych pomiędzy serwerami. Główną zaletą jest zapewnienie większej dostępności i odporności na awarie, a główną wadą możliwość niespójności danych pomiędzy serwerami.

### Master-slave

Replikacja _master-slave_ zakłada istnienie serwera master, z którego serwery slave kopiują dane. Wszystkie aktualizacje danych są obsługiwane przez mastera, natomiast odczyty mogą być dokonywane z dowolnego serwera. Może się przydać w systemach, gdzie zapotrzebowanie na odczyt znacznie przewyższa zapotrzebowanie na zapis. Awaria mastera nie wpływa na odczyt, a zapis jest uniemożliwiony jedynie do momentu wyboru nowego mastera przez klaster.

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_replikacja_master_slave.jpg)

### Peer-to-peer

Model _peer-to-peer_ odpowiada na problem z zapisami realizowanymi tylko przez jeden serwer. Traktuje on każdy serwer w klastrze jednakowo, każdy obsługuje jednocześnie zapisy i odczyty. Wadą podejścia jest znów możliwość niespójności, w szczególności gdy równolegle na dwóch serwerach nastąpi zapis danych.

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_replikacja_peer_to_peer.jpg)

## Połączenie shardingu i replikacji

Użycie shardingu i replikacji w połączeniu ze sobą daje najlepsze rezultaty jeśli chodzi o odporność na awarie. W tym podejściu jeden serwer zawiera jedynie część shardów, gdzie każdy z nich może być oryginałem bądź repliką. Replikacja może działać na zasadzie master-slave jak i peer-to-peer. **Zazwyczaj replikację stosuje się w taki sposób, aby ilość shardów była nieparzysta.** Daje to później możliwość rozwiązywania niespójności na zasadzie "głosowania" pomiędzy serwerami.

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_replikacja_i_sharding_master_slave.jpg)

# Spójność

Niespójność danych może wystąpić pomiędzy:
- dwoma zapisami (write-write conflict) - może pojawić się zawsze i być obsłużona pesymistycznie (założenie blokady) bądź optymistycznie (zapisanie obu zmian i oznaczenie konfliktu)
- odczytem i zapisem (read-write conflict) - pojawia się, gdy baza nie obsługuje transakcji
- dwoma odczytami (read-read inconsistency) - pojawia się szczególnie przy replikacji

W bazach NoSQL, szczególnie opartych o agregaty, może pojawić się każda z tych niespójności.

## Eventual consistency
_Eventual consistency_ - odnosi się do spójności pomiędzy replikami. Jeśli dane są niespójne, to po pewnym czasie zmiana zostanie rozpropagowana na wszystkie serwery, a co za tym idzie osiągnięta zostanie spójność.

## Read-your-writes consistency
_Read-your-writes consistency_ - odnosi się do sytuacji, w której zmiana nie musi być propagowana od razu (np. komentarz na portalu), ale użytkownik dokonujący zmiany powinien ją widzieć od razu. Może być to obsłużone przez sesję (_session consistency_) czy version stampy.

## CAP theorem

_CAP theorem_ mówi, że z trzech własności baz danych: **C**onsistency, **A**vailability i **P**artition tolerance, możemy mieć tylko dwie. Przykładem jest pojedynczy serwer, który ma własności CA - zapewnia spójność, odpowiada na requesty, ale nie da się go spartycjonować. W rzeczywistości zazwyczaj CAP jest kompromisem i żadna z własności nie jest w pełni zapewniona.

_Consistency_ - każdy odczyt zwraca aktualne dane

_Availability_ - każdy request do działającego serwera (odczyt/zapis) zwraca odpowiedź bez błędu

_Partition tolerance_ - klaster może działać pomimo rozdziału na dwie niemogące się ze sobą skomunikować części

## Kworum

Aby zapewnić silną spójność zapisu/odczytu nie trzeba komunikować się ze wszystkimi serwerami. Wystarczy odpowiednio:

Dla zapisu: W > N/2

Dla odczytu: R + W > N

Gdzie:

W - serwery uczestniczące w zapisie

R - serwery uczestniczące w odczycie

N - stopień replikacji

## Optimistic locking i version stamps

_Optimistic locking_ jest założeniem, że w większości przypadków konflikty write-write nie występują, dlatego nie zakłada się blokad. Dodatkowo niektóre systemy wspierają _version stamps_, które przechowują informację o wersji danej encji w postaci np. countera. Jest to szczególnie istotne w przypadku klastrów, gdzie przechowywany jest wektor version stampów, który pozwala na łatwiejsze wykrywanie konfliktów write-write pomiędzy serwerami zapisującymi dane niezależnie.

# Map-reduce

_Map-reduce_ jest wzorcem, który pozwala na zrównoleglenie obliczeń na klastrze. Jest w szczególności przydatny, gdy klaster wykorzystuje sharding. Map-reduce jest częstym przypadkiem, którego wynik warto cache'ować jeśli jest często wykorzystywany, bądź zapisywać jako materialized view. Takie view może być następnie aktualizowane w sposób inkrementalny.

## Map

_Map_ zmienia agregat na potrzebny zbiór key-value. Agregaty są zamieniane niezależnie, co za tym idzie operację można zrównoleglić.

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_map.jpg)

## Reduce

_Reduce_ bierze jako wejście wiele wartości dla pojedynczego klucza i zamienia je na pojedyncze wyjście. Każdy reducer operuje na pojedynczym kluczu, można więc operacje zrównoleglać według klucza. 

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_reduce.jpg)

Klucz często determinuje dodatkowe partycjonowanie, aby zoptymalizować obliczenia.

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_partycjonowanie_reduce.jpg)

# Typy baz NoSQL

## Key-value store

_Key-value store_ to prosty hashtable. Każdy obiekt ma postać pary ID i tablicy bajtów. Interpretacja wartości zależy od aplikacji, bazy key-value zazwyczaj nie udostępniają języka do query'owania danych po czymś innym niż ID. Przykładem key-value store jest Redis.

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_key_value_vs_sql.jpg)

## Document store

_Document store_ zawiera obiekty w postaci XML, JSON lub innych struktur w postaci hierarchii/drzewa. Dokumenty nie muszą mieć tych samych pól, mogą być diametralnie różne. Bazy posiadają wiele operacji opartych o pola jak query'owanie czy indeksowanie. Przykładem document store jest MongoDB.

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_document_vs_sql.jpg)

## Column-family store

_Column-family store_ można traktować jako dwupoziomową mapę. Pierwszym poziomem są klucze z przypisanymi agregatami. Agregat ma natomiast postać kolejnej mapy, której kluczami są nazwy kolumn. Tym sposobem dane, nawet powiązane, mogą mieć różne kolumny. Kolumny są grupowane w families, które są zazwyczaj pobierane razem. Przykładem column-family store jest Cassandra.

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_column_family.jpg)

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_column_vs_sql.jpg)

## Bazy grafowe

Bazy grafowe są odmienne w stosunku do reszty baz NoSQL. Koncentrują się na relacjach pomiędzy obiektami, które są zazwyczaj niewielkie. Dane są reprezentowane jako graf skierowany (nodes & edges). Poruszanie się po relacjach i zapytania je uwzględniające są bardzo tanie obliczeniowo. Bazy grafowe nie są zorientowane na uruchamianie ich na klastrach, często też implementują transakcyjność i własności ACID. Przykładem bazy grafowej jest Neo4J.

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_graph.jpg)

# Migracje

Migracje w bazach NoSQL mają większą elastyczność ze względu na brak schemy. Najpopularniejszymi technikami migracji są:
* obsługa wielu wersji - kod aplikacji potrafi obsługiwać stare i nowe wersje encji
* migracja inkrementalna - kod aplikacji potrafi obsługiwać stare i nowe wersje encji, ale przy każdym odwołaniu do starej wersji konwertuje ją na nową
* migracja standardowa - konwersja każdej encji do nowej postaci, analogiczna do baz SQL - zazwyczaj niestosowana, ponieważ jest kosztowna i czasochłonna

# Polyglot persistence

Ideą _polyglot persistence_ jest użycie właściwej bazy do właściwego fragmentu logiki aplikacji. Zależnie od potrzeb w danym module należy użyć bazy, której model danych najlepiej będzie odpowiadał rozwiązywanemu problemowi. Przykładowo do relacji między użytkownikami odpowiednia jest baza grafowa, a do danych koszyka w sklepie internetowym key-value store. Encje w systemie mają też różne wymagania, na przykład dane użytkowników mają większe zapotrzebowanie na dostępność niż dane analityczne czy logi. Jedna aplikacja może mieć wiele baz, które często są wrappowane w serwisy HTTP, zastępując bezpośrednią interakcję z poziomu kodu. Dodatkowo do polyglot persistence można dołączyć event store'y takie jak Kafka. Mimo zwiększenia złożoności całego systemu, końcowo wykorzystanie właściwych narzędzi w każdym z modułów prowadzi do większej responsywności i mniejszych kosztów utrzymania.

![](https://github.com/AvaPL/Knowledge-base/blob/main/nosql_polyglot_persistence.jpg)