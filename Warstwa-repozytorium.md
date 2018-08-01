Warstwa aplikacji jaką jest repozytorium ma na celu oddzielenie mechanizmów składowania danych od reszty aplikacji (logiki biznesowej, modelu widoku itd.).

Repozytorium będzie zbudowane w oparciu o interfejsy które powinny znajdować się w katalogu _**repository**_. Interfejsy te określają zestaw metod, które mogą być używane w celu uzyskania danych (np. określenie nazwy lokalizacji na podstawie współrzędnych).

Przykładem repozytorium może być interfejs _**MapRepository**_. Interfejs ten jest implementowany przez klasę _**MapRepositoryImpl**_. Przedstawię teraz prosty przykład użycia tego repozytorium w projekcie.

```
    //Pobranie instancji bazy danych i przekazanie jej do repozytorium.
    LocalDB dataBase = LocalDB.getDatabase(getApplicationContext());
    MapRepository repository = new MapRepositoryImpl(dataBase);

    //Pobranie wszystkich punktów znajdujących się w lokalizacji o ID = 5
    List<MapPoint> points = repository.getPointsByLocationID(5);
```

Należy mieć na uwadze, że metody udostępniane przez repozytoria mogą być blokujące i bezwzględnie należy je wywoływać poza głównym wątkiem aplikacji.