# Wyszukiwanie trasy
## Architektura
Klasy i interfejsy potrzebne do wyszukiwania trasy znajdują się w pakiecie `bean.pwr.imskamieskiego.path_search`.

### PathSearchAlgorithm
Wszystkie zaimplementowane algorytmy wyszukiwania trasy powinny implementować interfejs `PathSearchAlgorithm`. Posiada on dwie metody:
- `startSearch()` - metoda ta rozpoczyna wyszukiwanie trasy
- `getPath()` - zwraca listę punktów stanowiących odnalezioną trasę. Punkty na liście są uszeregowane od punktu początkowego do końcowego.

Jeżeli znalezienie trasy nie było możliwe lub też nie wywołano metody `startSearch()`, metoda `getPath` zwróci pustą listę.

### PatchSearcher
Ponieważ wykonanie metody `startSearch` interfejsu `PathSearchAlgorithm` może zająć długi czas oraz może wykonywać operacje na bazie grafu, **nie wolno** wywoływać jej z poziomu wątku głównego aplikacji. W tej sytuacji z pomocą przychodzi klasa PatchSearcher. Klasa ta jest niejako wrapperem na obiekty implementujące algorytmy wyszukiwania, który wywołuje je bezpiecznie w osobnym wątku. Dodatkowo umożliwia pobranie obiektu typu `LiveData` reprezentującego wyznaczoną trasę. Dzięki takiemu rozwiązaniu np. interfejs graficzny użytkownika (lub ViewModel) może zostać w łatwy sposób powiadomiony, że algorytm zakończył działanie, a także od razu otrzyma wynik poszukiwań. 