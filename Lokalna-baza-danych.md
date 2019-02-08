Struktura danych aplikacji została przedstawiona na poniższym rysunku:

![schemat bazy](images/entity_graph.png)

Tabela **nodes** - zawiera węzły reprezentujące poszczególne punkty na mapie po których może poruszać się użytkownik. Węzły mogą być przypisane do określonej lokalizacji. Każdy węzeł może należeć tylko do jednej lub żadnej lokalizacji. Jeżeli węzeł nie ma przypisanej lokalizacji, to location_ID przyjmuje wartość -1. Węzły posiadają pole `hardToReach` wykorzystywaną przy wyszukiwaniu trasy.

Tabela **locations** - reprezentuje lokalizacje w szpitalu. Przykładem lokalizacji może być sala chorych, szpitalny oddział ratunkowy itd. Jeżeli lokacja jest rozległa, może być przypisana do więcej niż jednego węzła.

Tabela **edges** - reprezentuje wszystkie możliwe przejścia między węzłami mapy. Ponieważ każda krawędź (edge) reprezentuje połączenie skierowane z punktu A do punktu B, to w przypadku połączenia dwukierunkowego (nieskierowanego) potrzebne są dwie krawędzie (A do B oraz B do A). Długość krawędzi musi przyjmować wartości nieujemne.

Tabela **floors** - reprezentuje strukturę pięter w budynku. Przechowuje tabelę pięter i ich nazwy. Numery pięter zawsze zaczynają się od 0.

Tabela **location_tags** - tabela ta przechowuje tagi lokacji. Tagiem jest nazwa po której można wyszukać daną lokację. Każda lokacja może mieć przypisane wiele tagów. Rozwiązuje to sytuację, w której daną lokację można wyszukać na wiele sposobów, np. szpitalny odział ratunkowy powinien być wyszukiwany jako "szpitalny odział ratunkowy", a także jako "sor". Wszystkie tagi muszą być zapisane małymi literami. Jeżeli jakaś lokacja nie powinna być wyszukiwalna po nazwie, należy nie umieszczać dal niej żadnego tagu.

Tabela **quick_access_locations** - tabela ta łączy lokacje w grupy o określonym id. Np. grupa o id 2 stanowiąca stanowiska asystenta pacjenta będzie grupowała wszystkie lokacje w których takie stanowisko się znajduje.

Tablea **locations_points** - przypisuje każdej lokacji dokładnie jeden węzeł określający jej główną pozycję. Tabela ta jest przydatna w sytuacji, w której wyszukujemy punktu na mapie korzystajac z nazwy lokacji. Dzięki tej tabeli uzyskamy konkrenty punkt na mapie, nawet jeśli lokacja jest rozłożona na wielu węzłach.

### Umieszczanie danych w bazie
Przy pierwszym uruchomieniu aplikacji, baza jest wypełniana danymi pochodzącymi z wcześniej przygotowanych plików znajdujących się w katalogu `assets`. Każdej tabeli bazy danych odpowiada jeden plik o nazwie skojarzonej z nazwą tabeli:
- `nodeList.json`
- `edgeList.json`
- `locationList.json`
- `tagList.json`
- `floorList.json`
- `quickAccessList.json`
- `locationPointsList.json`

Pliki zawierają dane w formacie json w postaci tabeli obiektów.

### Obrazy map

Obrazy map przechowywane są w katalogu `assets/map-img/`. Obrazy muszą być w formacie png, a nazwa pliku powinna korespondować z numerem piętra którego dotyczy, np. dla piętra 0 plik powinien nazywać się `0.png`. Dla piętra 1 nazwa to `1.png` itd.