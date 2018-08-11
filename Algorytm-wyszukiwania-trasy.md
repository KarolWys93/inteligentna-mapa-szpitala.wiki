# Wyszukiwanie trasy
## Architektura
Klasy i interfejsy potrzebne do wyszukiwania trasy znajdują się w pakiecie `bean.pwr.imskamieskiego.path_search`.

### PathSearchAlgorithm
Wszystkie zaimplementowane algorytmy wyszukiwania trasy powinny implementować interfejs `PathSearchAlgorithm`. Posiada on dwie metody:
- `startSearch()` - metoda ta rozpoczyna wyszukiwanie trasy
- `getPath()` - zwraca listę punktów stanowiących odnalezioną trasę. Punkty na liście są uszeregowane od punktu początkowego do końcowego.

Jeżeli znalezienie trasy nie było możliwe lub też nie wywołano metody `startSearch()`, metoda `getPath` zwróci pustą listę.

### PathSearcher
Ponieważ wykonanie metody `startSearch` interfejsu `PathSearchAlgorithm` może zająć długi czas oraz może wykonywać operacje na bazie grafu, **nie wolno** wywoływać jej z poziomu wątku głównego aplikacji. W tej sytuacji z pomocą przychodzi klasa `PathSearcher`. Klasa ta jest niejako wrapperem na obiekty implementujące algorytmy wyszukiwania, który wywołuje je bezpiecznie w osobnym wątku. Dodatkowo umożliwia pobranie obiektu typu `LiveData` reprezentującego wyznaczoną trasę. Dzięki takiemu rozwiązaniu np. interfejs graficzny użytkownika (lub ViewModel) może zostać w łatwy sposób powiadomiony, że algorytm zakończył działanie, a także od razu otrzyma wynik poszukiwań.

PathSearcher posiada trzy metody publiczne:
- `startSearch`
- `isInProgress`
- `getPath`

Pierwsza z nich przyjmuje jako argument instancję algorytmu. Jej zadaniem jest rozpoczęcie wyszukiwania trasy używając podanego algorytmu. Nie blokuje ona wątku graficznego. Metoda `isInProgress` zwraca wartość logiczną `true`, gdy wyszukiwanie jest w toku. Trzecia, ostatnia, zwraca obiekt klasy `LiveData` w którym pojawi się wyszukana trasa.

**Uwaga!** - Obiekt klasy PathSearcher może obsługiwać tylko jedno wyszukiwanie trasy na raz! Próba wywołania metody `startSearch` zakończy się wyrzuceniem wyjątku `IllegalStateException`, jeżeli poprzednie wyznaczanie trasy nie zostało zakończone.

## Implementacja algorytmów
### DijkstraSearch 
Klasa `DijkstraSearch` implementuje zmodyfikowany [algorytm Dijkstry](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) wyszukujący trasę od konkretnego punktu startowego, do konkretnego punktu końcowego. Niniejsza implementacja, oparta o kolejkę priorytetową, w przeciwieństwie do klasycznego algorytmu Dijkstry, wyznacza  najkrótszą trasę tylko do zadanego punktu, a także ładuje graf do pamięci w sposób leniwy ([lazy loading](https://en.wikipedia.org/wiki/Lazy_loading)). Algorytm w przeważającej części pracuje na id węzłów pobieranych z kolekcji obiektów krawędzi, które to posiadają id obu końców tejże krawędzi, oraz jej długość. 
Poniżej przedstawiony został diagram przepływu:

![diagram przepływu algorytmu Dijkstry](https://github.com/KNBEAN/inteligentna-mapa-szpitala/blob/docs_images/docs/images/dijkstra_algorithm.svg)

Jak widać, jest to algorytm Dijkstry, który zostaje przerwany w momencie napotkania węzła docelowego. W tym momencie nie ma potrzeby dalszego rozwijania grafu, gdyż interesująca ścieżka została już wyznaczona.

Na diagramie przepływu można zobaczyć dwie funkcje wymagające szerszego opisu. Są to:
- generowanie ścieżki
- pobieranie krawędzi do grafu

**Funkcja generowania ścieżki** - przyjmuje strukturę zawierającą sekwencję odwiedzin węzłów. Z tej struktury wyciągana jest lista id węzłów tworzących trasę. Lista ta uporządkowana jest w kolejności od punktu docelowego do startu. Następnie na podstawie tej listy, z bazy danych pobierana jest lista odpowiednich punktów na mapie (obiekty MapPoint), które są następnie sortowane w kolejności od startu do punktu docelowego. Posortowana lista obiektów MapPoint stanowi wyznaczoną trasę.

**Funkcja pobierania krawędzi do grafu** - Aby algorytm wykorzystywał mniej pamięci operacyjnej urządzenia, zdecydowano, że graf krawędzi będzie pobierany z bazy danych stopniowo, w miarę postępu przeszukiwań. Dzięki temu, przy względnie nieodległych punktach startowym i docelowym, wczytana zostanie tylko niewielka część danych. Dane są pobierane i dodawane do lokalnej kopi grafu w dwóch sytuacjach: na początku algorytmu - w inicjalizacji, oraz wtedy, gdy algorytm próbuje pobrać z grafu krawędzie węzła, który w tym grafie nie istnieje. Wówczas następuje próba pobrania brakujących danych i rozszerzenie grafu o te właśnie dane.

Za pobieranie danych i dołączanie ich do grafu odpowiedzialna jest metoda `fetchEdges`. Przyjmuje ona dwa parametry: id węzła dla którego ma pobrać dane, oraz "głębokość" pobierania. Wartość głębokości pobierania określa, na ile w głąb grafu ma zostać dokonane pobrane. Dla wartości głębokości mniejszej lub równej 0, graf jest rozszerzony tylko o krawędzie wychodzące od węzła o podanym id. Poniższy rysunek przedstawia koncepcje głębokości pobierania:

![Schemat działania "głebokości wyszukiwania"](https://github.com/KNBEAN/inteligentna-mapa-szpitala/blob/docs_images/docs/images/dijkstra_algorithm_data_fetch.svg)

Kolorem zielonym oznaczony jest węzeł początkowy, dla którego chcemy rozszerzyć graf. Strzałki symbolizują krawędzie grafu.

## Przykład implementacji
Poniżej przedstawiony został przykład kodu wykorzystującego opisane funkcje. Kod ten ma za zadanie wyszukać najkrótszą trasę między punktami o ID 2 oraz ID 7.

```     
        List<MapPoint> pathSearchResult = new ArrayList<>();
        LocalDB database = LocalDB.getDatabase(getApplicationContext());
        PathSearcher pathSearcher = new PathSearcher(getApplicationContext());
        MapRepository repository = new MapRepositoryImpl(database);
    
        pathSearcher.getPath().observe(this, mapPoints -> {
            pathSearchResult = mapPoints;
            //Do other things when result is ready.
        });
        
        MapPoint startPoint = repository.getPointByID(2);
        MapPoint endPoint = repository.getPointByID(7);
        
        PathSearchAlgorithm algorithm = new DijkstraSearch(repository, startPoint, endPoint);

        pathSearcher.startSearch(algorithm);
```