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