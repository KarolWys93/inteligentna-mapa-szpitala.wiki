Struktura danych dotycząca mapy szpitala została przedstawiona na poniższym rysunku:
![schemat bazy](https://github.com/KNBEAN/inteligentna-mapa-szpitala/blob/docs_images/docs/images/entity_graph.png)

Tabela **nodes** - zawiera węzły reprezentujące poszczególne punkty na mapie po których może poruszać się użytkownik. Węzły mogą być przypisane do określonej lokalizacji. Każdy węzeł może należeć tylko do jednej lub żadnej lokalizacji. Jeżeli węzeł nie ma przypisanej lokalizacji, to location_ID przyjmuje wartość -1.

Tabela **locations** - reprezentuje lokalizacje w szpitalu. Przykładem lokalizacji może być sala chorych, szpitalny oddział ratunkowy itd. Jeżeli lokacja jest rozległa, może być przypisana do więcej niż jednego węzła.

Tabela **edges** - reprezentuje wszystkie możliwe przejścia między węzłami mapy. Ponieważ każda krawędź (edge) reprezentuje połączenie skierowane z punktu A do punktu B, to w przypadku połączenia dwukierunkowego (nieskierowanego) potrzebne są dwie krawędzie (A do B oraz B do A). Długość krawędzi musi przyjmować wartości nieujemne.