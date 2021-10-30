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

TODO

## Replikacja

TODO