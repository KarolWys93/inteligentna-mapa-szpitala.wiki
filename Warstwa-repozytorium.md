Warstwa aplikacji jaką jest repozytorium ma na celu oddzielenie mechanizmów składowania danych od reszty aplikacji (logiki biznesowej, modelu widoku itd.).

Repozytorium będzie zbudowane w oparciu o interfejsy które powinny znajdować się w katalogu _**repository**_. Interfejsy te określają zestaw metod, które mogą być używane w celu uzyskania danych (np. określenie nazwy lokalizacji na podstawie współrzędnych).

Przykładem repozytorium może być interfejs _**IMapRepository**_. Interfejs ten jest implementowany przez klasę _**MapRepository**_. Przedstawię teraz prosty przykład użycia tego repozytorium w projekcie.

```
    //Pobranie instancji bazy danych i przekazanie jej do repozytorium.
    LocalDB dataBase = LocalDB.getDatabase(getApplicationContext());
    MapRepository repository = new MapRepositoryImpl(dataBase);

    //Pobranie wszystkich punktów znajdujących się w lokalizacji o ID = 5
    List<MapPoint> points = repository.getPointsByLocationID(5);
```
Aktualnie w aplikacji dostępne są trzy repozytoria:
- MapRepository
- MapGraphRepository
- FloorDataRepository

Pierwsze z wymienionych repozytoriów udostępnia dane związane z obiektami na mapie, takimi jak lokalizacje. Dzięki temu repozytorium można np. pobrać opis interesującej nas lokacji, wyszukiwać lokacje po nazwie, pobierać najbliższy względem podanych współrzędnych punkt itd. Ze względu na udostępnione metody, oraz to, że zdecydowana większość metod zwraca dane opakowane w `LiveData`, repozytorium to przeznaczone jest do wykorzystania w części aplikacji, która jest związana z interfejsem użytkownika.

Repozytorium `MapGraphRepository` udostępnia dane bezpośrednio związane z strukturą grafową mapy, tj. węzły, krawędzie. Głównym przeznaczeniem tego repozytorium jest współpraca z algorytmami wyszukiwania trasy. Ponieważ repozytorium to udostępnia dane w sposób blokujący, jego metod nie należy wywoływać z poziomu wątku interfejsu graficznego.

Dzięki repozytorium `FloorDataRepository` dostarczane wszelkich danych związanych z poszczególnymi piętrami, tj.: nazwy pięter, ich ilość, a także strumienie do grafik reprezentujących mapy danego poziomu budynku. Dane przekazywane są przy pomocy `LiveData`

Dostęp do wszystkich repozytoriów uzyskuje się w sposób zbliżony do tego przedstawionego w przykładzie na początku tego wpisu.