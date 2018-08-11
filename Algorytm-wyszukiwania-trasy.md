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

