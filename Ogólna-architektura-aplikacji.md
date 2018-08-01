## Cel aplikacji
Głównym celem aplikacji jest pomoc pacjentom, osobom odwiedzającym oraz pracownikom szpitali w odnajdywaniu się w rozległym budynku jakim niewątpliwie jest szpital. Aby aplikacja mogła zrealizować ten cel, powinna posiadać aktualne mapy budynku, a także powinna posiadać funkcjonalność odnajdywania najkrótszej drogi między lokacjami.
Ponieważ większość grupy docelowej niniejszej aplikacji stanowią osoby nietechniczne i starsze, interfejs graficzny użytkownika powinien cechować się nieskomplikowaną i intuicyjną budową. Zapewnienie aktualności informacji prezentowanych w aplikacji wymaga współpracy z serwerem.

## Architektura systemu

System zbudowany będzie z trzech głównych części:
* Mobilnej aplikacji na system Android (aplikacja kliencka)
* Aplikacji serwerowej
* Narzędzie administracyjne

![Architektura systemu](https://github.com/KNBEAN/inteligentna-mapa-szpitala/blob/docs_images/docs/images/database_sync.png)

**Aplikacja mobilna:** Wszystkie operacje takie jak przeglądanie lokacji na mapie szpitala czy odnajdywanie najkrótszej trasy odbywać się będą lokalnie na urządzeniu klienckim. Aplikacja będzie posiadać własną, lokalną kopię danych na której będzie pracować.

**Aplikacja serwerowa:** Aplikacja ta będzie serwować aplikacjom klienckim możliwie aktualne dane dotyczące map szpitala, opisów lokalizacji, informacji o niedostępności niektórych lokacji (np. remont zamykający jeden z korytarzy, awaria łazienki itd.)

**Narzędzie administracyjne:** Narzędzie to będzie wspomagać administrację w procesie przygotowywania danych dla systemu, a także będzie ułatwiać tworzenie aktualizacji. Aplikacja ta służyłaby do uploadowania danych na serwer.

## Architektura aplikacji klienckiej

![Architektura aplikacji](https://github.com/KNBEAN/inteligentna-mapa-szpitala/blob/docs_images/docs/images/architecture_overview.png)

Mobilna aplikacja kliencka składać się będzie z kilku głównych elementów. Są nimi:
* warstwa graficznego interfejsu użytkownika - W jej skład wchodzą wszystkie aktywności aplikacji, w tym moduł wyświetlający mapę.
* warstwa View Model - ta warstwa powinna stanowić część aplikacji, w której przechowywane są dane potrzebne dla interfejsu użytkownika. Pozwala na separację widoku od logiki biznesowej i warstwy danych
* moduł wyszukiwania trasy - moduł ten zawiera wszystkie metody potrzebne do wyszukiwania najkrótszej trasy (algorytmy).
* warstwa repozytorium - zadaniem tej warstwy jest oddzielenie wielu źródeł danych reszty aplikacji. Dostarcza ona jeden, wspólny interfejs niezależny od sposobu przechowywania danych.
* warstwa danych - ta część aplikacji jest odpowiedzialna za przechowywanie danych w lokalnej bazie, udostępnianie ich i aktualizację.